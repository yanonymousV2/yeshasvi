---
title: "Postgres MVCC: why a table grows when you only run UPDATEs"
description: "A table of 100,000 rows went from 3.5 MB to 14 MB without gaining a single row. Here's what an UPDATE really does on disk, why Postgres keeps old row versions around, and what VACUUM can and can't do about it, shown with real output from Postgres 17."
pubDate: 2026-12-12
tags: [postgres, databases, internals, performance, sql]
draft: false
---

Here's a table with 100,000 counters, before and after bumping every counter three times:

```
 table_size | n_live_tup | n_dead_tup
------------+------------+------------
 3544 kB    |     100000 |          0     ← after the INSERT

 14 MB      |     100000 |     299935     ← after three UPDATEs
```

Same number of rows. Four times the size. No `DELETE`, no new data, just `UPDATE counters SET hits = hits + 1`, three times.

Nothing is broken. This is how Postgres is designed to work, and once you see why, a whole class of production mysteries (bloated tables, slow scans on "small" tables, disks filling up overnight) stop being mysterious.

All the output in this post comes from Postgres 17.12, run fresh in Docker.

## An UPDATE writes a new row

Start small: two rows, one update. Postgres has a few hidden system columns on every row. `ctid` is the row's physical location (page, slot), `xmin` is the ID of the transaction that created this version, and `xmax` is the ID of the transaction that deleted or replaced it (0 if none has).

```sql
CREATE TABLE accounts (id int PRIMARY KEY, owner text, balance int);
INSERT INTO accounts VALUES (1, 'ada', 100), (2, 'grace', 250);

SELECT ctid, xmin, xmax, * FROM accounts;
```

```
 ctid  | xmin | xmax | id | owner | balance
-------+------+------+----+-------+---------
 (0,1) |  741 |    0 |  1 | ada   |     100
 (0,2) |  741 |    0 |  2 | grace |     250
```

Both rows were created by transaction 741 and live in page 0, slots 1 and 2. Now change Ada's balance:

```sql
UPDATE accounts SET balance = 90 WHERE id = 1;

SELECT ctid, xmin, xmax, * FROM accounts;
```

```
 ctid  | xmin | xmax | id | owner | balance
-------+------+------+----+-------+---------
 (0,2) |  741 |    0 |  2 | grace |     250
 (0,3) |  742 |    0 |  1 | ada   |      90
```

Ada's row **moved**: it's now in slot 3, created by transaction 742. Postgres didn't change the old row in place. It wrote a new one.

The old one hasn't gone anywhere. The `pageinspect` extension shows what's physically on the page:

```sql
SELECT lp, t_xmin, t_xmax, t_ctid
FROM heap_page_items(get_raw_page('accounts', 0));
```

```
 lp | t_xmin | t_xmax | t_ctid
----+--------+--------+--------
  1 |    741 |    742 | (0,3)
  2 |    741 |      0 | (0,2)
  3 |    742 |      0 | (0,3)
```

Three row versions for two rows. Slot 1 is the old Ada: still there, with `xmax = 742` ("replaced by transaction 742") and a pointer to its successor at `(0,3)`.

<figure>
<svg viewBox="0 0 640 280" role="img" aria-label="Heap page 0 holding three row versions: the old Ada row in slot 1, marked replaced by transaction 742 and pointing to slot 3; Grace in slot 2; the new Ada row in slot 3.">
  <rect x="10" y="10" width="620" height="260" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="28" y="38" font-size="14" opacity=".7">heap page 0</text>
  <text x="320" y="48" font-size="12" text-anchor="middle" fill="var(--accent)">t_ctid → (0,3)</text>
  <path d="M118 84 C118 50, 522 50, 522 80" fill="none" stroke="var(--accent)" stroke-width="2"/>
  <polygon points="516,76 522,86 528,76" fill="var(--accent)"/>
  <g opacity=".45">
    <rect x="28" y="86" width="180" height="150" rx="8" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5"/>
    <text x="44" y="114" font-size="14">slot 1</text>
    <text x="44" y="146" font-size="16">ada · 100</text>
    <text x="44" y="176" font-size="13">xmin 741</text>
    <text x="44" y="200" font-size="13">xmax 742</text>
  </g>
  <text x="118" y="256" font-size="12" text-anchor="middle" fill="var(--accent)">old version, now dead</text>
  <rect x="230" y="86" width="180" height="150" rx="8" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="246" y="114" font-size="14" opacity=".7">slot 2</text>
  <text x="246" y="146" font-size="16">grace · 250</text>
  <text x="246" y="176" font-size="13">xmin 741</text>
  <text x="246" y="200" font-size="13">xmax 0</text>
  <rect x="432" y="86" width="180" height="150" rx="8" fill="none" stroke="var(--accent)" stroke-width="2.5"/>
  <text x="448" y="114" font-size="14" opacity=".7">slot 3</text>
  <text x="448" y="146" font-size="16">ada · 90</text>
  <text x="448" y="176" font-size="13">xmin 742</text>
  <text x="448" y="200" font-size="13">xmax 0</text>
</svg>
<figcaption>After the UPDATE: the page holds both versions of Ada. Only one is visible to new queries.</figcaption>
</figure>

A `DELETE` works the same way minus the new version: it sets `xmax` and leaves the row where it is.

## Why keep the old version?

Because someone might still need it. This is **MVCC**, multi-version concurrency control: instead of making readers wait for writers, Postgres keeps several versions of a row and shows each transaction the one that matches its **snapshot**, its view of which transactions had committed when it started looking.

Here are two sessions running at the same time. The reader opens a `REPEATABLE READ` transaction, reads Ada's balance, waits two seconds, and reads it again. One second in, the writer sets the balance to 50 and commits.

```sql
-- reader
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT balance, xmin FROM accounts WHERE id = 1;
SELECT pg_sleep(2);  -- meanwhile, another session updates the row and commits
SELECT balance, xmin FROM accounts WHERE id = 1;
COMMIT;
SELECT balance, xmin FROM accounts WHERE id = 1;
```

```sql
-- writer
SELECT pg_sleep(1);
UPDATE accounts SET balance = 50 WHERE id = 1;
```

The reader's output:

```
 balance | xmin
---------+------
      90 |  742      ← first read

      90 |  742      ← after the writer committed: still 90

      50 |  743      ← after COMMIT, a new snapshot sees 50
```

<figure>
<svg viewBox="0 0 640 210" role="img" aria-label="Timeline: the reader takes a snapshot at the start and reads 90 twice, even after the writer commits 50 halfway through; only after the reader commits does a new read return 50.">
  <text x="20" y="62" font-size="14">reader</text>
  <text x="20" y="152" font-size="14">writer</text>
  <line x1="100" y1="58" x2="620" y2="58" stroke="currentColor" stroke-width="1.5" opacity=".5"/>
  <line x1="100" y1="148" x2="620" y2="148" stroke="currentColor" stroke-width="1.5" opacity=".5"/>
  <rect x="110" y="40" width="370" height="36" rx="6" fill="none" stroke="var(--accent)" stroke-width="2"/>
  <text x="122" y="32" font-size="12" fill="var(--accent)">one snapshot for the whole transaction</text>
  <circle cx="140" cy="58" r="5" fill="currentColor"/><text x="140" y="96" font-size="12" text-anchor="middle">reads 90</text>
  <circle cx="440" cy="58" r="5" fill="currentColor"/><text x="440" y="96" font-size="12" text-anchor="middle">reads 90</text>
  <circle cx="560" cy="58" r="5" fill="var(--accent)"/><text x="560" y="96" font-size="12" text-anchor="middle">reads 50</text>
  <text x="480" y="32" font-size="12" text-anchor="middle">COMMIT</text>
  <line x1="480" y1="38" x2="480" y2="78" stroke="currentColor" stroke-width="1.5"/>
  <circle cx="290" cy="148" r="5" fill="currentColor"/>
  <text x="290" y="182" font-size="12" text-anchor="middle">UPDATE → 50, COMMIT</text>
  <line x1="290" y1="140" x2="290" y2="76" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity=".6"/>
</svg>
<figcaption>The writer's commit lands in the middle of the reader's transaction, but the reader's snapshot predates it, so it keeps reading the old version.</figcaption>
</figure>

The writer never waited for the reader, and the reader never saw a half-finished change. That's the payoff, and it's why Postgres readers don't block writers and writers don't block readers. The price is that old versions have to stick around until **no snapshot anywhere** could still want them.

## Where the 14 MB came from

Back to the counters. Autovacuum is switched off on this table so we can watch the mechanics:

```sql
CREATE TABLE counters (id int PRIMARY KEY, hits int NOT NULL)
  WITH (autovacuum_enabled = off);  -- so we can watch it happen
INSERT INTO counters SELECT g, 0 FROM generate_series(1, 100000) g;

CREATE VIEW size AS
SELECT pg_size_pretty(pg_relation_size('counters')) AS table_size,
       n_live_tup, n_dead_tup
FROM pg_stat_user_tables WHERE relname = 'counters';
```

Every `UPDATE counters SET hits = hits + 1` writes 100,000 new versions and marks 100,000 old ones dead. Three of them leave 300,000 dead versions behind (the statistics count 299,935; they're maintained asynchronously and aren't exact). The table has to hold all of it, so it grows to 14 MB.

## What VACUUM does

`VACUUM` finds row versions that are dead to every possible snapshot and marks their space as free:

```
VACUUM counters;

 table_size | n_live_tup | n_dead_tup
------------+------------+------------
 14 MB      |     100000 |          0
```

The dead versions are gone, and the table is **still 14 MB**. That surprises people, and it's by design. The docs put it plainly: the space is "not returned to the operating system (in most cases); it's just kept available for re-use within the same table" ([VACUUM](https://www.postgresql.org/docs/17/sql-vacuum.html)). The one exception is when pages at the very end of the table become completely empty.

Re-use is the point. Two more full-table updates after the vacuum:

```
 table_size | n_live_tup | n_dead_tup
------------+------------+------------
 14 MB      |     100000 |     199872
```

No growth. The new versions went into the space VACUUM freed. A table that's vacuumed regularly settles at a steady size with some free space inside it, and that's healthy.

To actually shrink the file there's `VACUUM FULL`, which rewrites the table into a new file:

```
VACUUM FULL counters;

 table_size | n_live_tup | n_dead_tup
------------+------------+------------
 3544 kB    |     100000 |     199872
```

Back to 3.5 MB. (The `n_dead_tup` counter wasn't updated by the rewrite. The size is what to look at.) But read the cost before reaching for it: `VACUUM FULL` "requires an `ACCESS EXCLUSIVE` lock" on the table while it runs, which blocks every read and write, and it needs enough free disk for a complete second copy of the table until it finishes. On a large, busy table that's an outage. For routine bloat, plain `VACUUM` (or autovacuum) is the tool. `VACUUM FULL` is for one-off recovery, like after deleting most of a table.

## The transaction that holds everyone back

"Dead to every possible snapshot" is the catch. If any transaction is still open with an old snapshot, VACUUM can't remove anything that snapshot might need, even if the transaction has been sitting idle for an hour.

Here a second session opens a `REPEATABLE READ` transaction, reads the table and just sits there. Meanwhile we update every row and vacuum:

```
VACUUM (VERBOSE) counters;
INFO:  vacuuming "postgres.public.counters"
INFO:  finished vacuuming "postgres.public.counters": index scans: 0
pages: 0 removed, 885 remain, 885 scanned (100.00% of total)
tuples: 0 removed, 200000 remain, 100000 are dead but not yet removable
removable cutoff: 764, which was 1 XIDs old when operation ended
```

(Excerpt.) **"100000 are dead but not yet removable"**: VACUUM ran, did all the work of scanning, and removed nothing. As soon as the idle transaction committed, the same command reported `tuples: 100000 removed, 100000 remain, 0 are dead but not yet removable`.

In production this is the classic cause of runaway bloat: a forgotten transaction in a script, a connection pool that leaves sessions `idle in transaction`, a long analytics query, or a replica or replication slot that holds back cleanup on the primary. To find the open transactions holding back the cleanup, look for the oldest `backend_xmin`:

```sql
SELECT pid, state, backend_xmin,
       now() - xact_start AS open_for,
       left(query, 40) AS last_query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY xact_start
LIMIT 5;
```

```
 pid |        state        | backend_xmin |    open_for     |            last_query
-----+---------------------+--------------+-----------------+----------------------------------
 157 | idle in transaction |          765 | 00:00:03.017446 | SELECT count(*) FROM counters;
 166 | active              |          765 | 00:00:00        | SELECT pid, state, backend_xmin,+
```

Row 157 is the culprit: `idle in transaction`, with a snapshot (`backend_xmin`) older than anything else. (Row 166 is the query itself.) In a real system the `open_for` column is what jumps out: minutes or hours, not seconds.

Postgres can enforce this for you. `idle_in_transaction_session_timeout` terminates "any session that has been idle … within an open transaction for longer than the specified amount of time" ([Client Connection Defaults](https://www.postgresql.org/docs/17/runtime-config-client.html)). Its default is zero, meaning off. Setting it for your application's role, for example to a minute, is cheap insurance.

## Autovacuum is already doing this

You rarely run `VACUUM` by hand, because autovacuum does it in the background. It vacuums a table when its dead rows pass a threshold ([Routine Vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html)):

```
vacuum threshold = autovacuum_vacuum_threshold
                 + autovacuum_vacuum_scale_factor × number of rows
```

With the defaults on this server (`50` and `0.2`), the 100,000-row table gets vacuumed after about 20,050 dead rows. That scales badly: a 100-million-row table waits for 20 million dead rows. For big, frequently updated tables, lower the scale factor per table:

```sql
ALTER TABLE counters SET (autovacuum_vacuum_scale_factor = 0.01);
```

Vacuum has a second job, too. Transaction IDs are 32 bits, so they wrap around after about 4 billion transactions. VACUUM **freezes** old rows, marking them as visible to every future transaction, so the wrap-around can never make old data look like it's from the future. If autovacuum can't keep up, for example because a long-open transaction is holding it back, Postgres eventually forces aggressive anti-wraparound vacuums. That's the same root cause as bloat, with higher stakes.

One cheap trick reduces the work: **HOT updates**. When an update changes no indexed column and the new version fits on the same page, Postgres can skip adding new index entries and clean up the old version during normal page access ([Heap-Only Tuples](https://www.postgresql.org/docs/17/storage-hot.html)). Keeping frequently updated columns out of indexes, and leaving free space in each page with a lower `fillfactor`, makes HOT updates more likely.

## Keeping an eye on it

The statistics views already track all of this per table. A query worth keeping in your toolbox:

```sql
SELECT relname,
       n_live_tup,
       n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 1) AS dead_pct,
       last_vacuum,
       last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 5;
```

On the demo database, after one more round of updates:

```
 relname  | n_live_tup | n_dead_tup | dead_pct |          last_vacuum          | last_autovacuum
----------+------------+------------+----------+-------------------------------+-----------------
 counters |     100000 |     100000 |     50.0 | 2026-12-12 04:23:30.729032+00 |
 accounts |          2 |          2 |     50.0 |                               |
```

Half of `counters` is dead, and `last_autovacuum` is empty because autovacuum is switched off for it. On a real system you'd read this the other way round: a large table with a high `dead_pct` and a `last_autovacuum` from days ago is the one to look at first, and the oldest `backend_xmin` query above usually tells you why. Tracking `n_dead_tup` for your biggest tables on a dashboard turns bloat from a surprise into a slow-moving line you can see coming.

## Quick reference

| You see | What's happening | What to do |
|---|---|---|
| A table keeps growing, row count doesn't | Dead versions aren't being removed | Check `n_dead_tup` and `last_autovacuum` in `pg_stat_user_tables` |
| `VACUUM VERBOSE` says rows are "dead but not yet removable" | An old snapshot is pinning them | Find the oldest `backend_xmin` in `pg_stat_activity`; set `idle_in_transaction_session_timeout` |
| A big table goes a long time between autovacuums | The 20% scale factor is too lazy at that size | Lower `autovacuum_vacuum_scale_factor` for that table |
| The table is huge after a mass `DELETE` | Free space is reusable, not returned | Usually nothing; `VACUUM FULL` only if you can afford the exclusive lock and the extra disk |
| Lots of index churn on an update-heavy table | Updates aren't HOT | Don't index columns that change constantly; consider a lower `fillfactor` |

An `UPDATE` in Postgres is an insert plus a note saying the old version has been replaced. MVCC is what lets readers and writers stay out of each other's way, and VACUUM is the cleanup cost that comes with it. Most of the time autovacuum pays that cost quietly. When it can't keep up, the reason is usually a transaction that should have finished long ago.

---

**Further reading**

- [PostgreSQL: Routine Vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- [PostgreSQL: VACUUM](https://www.postgresql.org/docs/17/sql-vacuum.html)
- [PostgreSQL: Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/17/storage-hot.html)
- [PostgreSQL: Concurrency Control (MVCC)](https://www.postgresql.org/docs/17/mvcc.html)
- [PostgreSQL: pageinspect](https://www.postgresql.org/docs/17/pageinspect.html)
