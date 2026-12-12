# Blog writing checklist

How each weekly backend post gets written.

## Steps

1. Take the first unchecked topic from [`blog-backlog.md`](blog-backlog.md). If none is left, pick a backend topic not already covered in `src/content/blog/` and add it to the backlog first.
2. Research from primary sources: RFCs and IETF drafts, official docs (Go, Postgres, Redis, Kubernetes…), vendor engineering docs. Check every factual claim; don't rely on memory for versions, status codes, defaults or limits. State a standard's real status (e.g. "Internet-Draft, not an RFC yet").
3. Write and **run** all code, in the language the backlog entry names. The code in the post must be identical to the code that was tested:
   - Go: `go vet` and `go test -race` pass in a scratch module.
   - Python: runs on a current Python 3 with tests passing under `pytest`.
   - TypeScript: type-checks with `tsc --strict` and its tests pass under Node.
   - SQL: runs on a current Postgres. Shell: runs under `bash` with `set -euo pipefail`.
   - Command output shown in a post (`openssl`, `dig`, `EXPLAIN`, …) is real output from a real run, never written by hand.
4. Save as `src/content/blog/<slug>.md` with `draft: true`, then check it renders with `npm run dev`.
5. Tick the topic in the backlog with the post's slug.

## Front matter

```md
---
title: "Plain, specific title"
description: "One or two sentences: the problem and what the reader will learn."
pubDate: YYYY-MM-DD
tags: [lowercase, kebab-case]
draft: true
---
```

## Style

- Match the backlog entry's **theme**:
  - *internals*: how something works under the hood, step by step, showing real output where possible.
  - *architecture*: a decision. Lay out the options, what each costs, and when to pick which. End with a decision guide rather than a single answer.
  - *security*: the attack first (how it works, why it's tempting to get wrong), then the defence, then what to check.
  - *infra*: what actually happens on the machine or the network, with the configuration that gets it right.
- Match the **length**: long is 1,500–2,000 words; short is 600–900 words on one idea, with no padding to make it longer.
- Use visuals where they explain better than prose: tables, step-by-step lists, and diagrams. Write diagrams as inline SVG inside `<figure>` with a `<figcaption>`. Use `currentColor` for lines and text and `var(--accent)` for highlights, so they follow every site style. Keep a `viewBox` and no fixed width. Use plain-text diagrams in a code block when that's clearer.
- Don't open every post the same way. A concrete failure scenario works well, but so do a question, a surprising measurement or a single command's output.
- Plain, direct English. Don't open with a definition.
- Stick to general explainers. Only include real, first-hand stories.
- Don't name employers or describe internal products.
- No team-lead framing; no counts of endpoints or services owned.
- Accuracy over everything: if unsure about a claim, leave it out.
- End with a **Further reading** list linking the sources used.

## Publishing

Posts stay `draft: true` until reviewed. Flip to `false` to publish.
