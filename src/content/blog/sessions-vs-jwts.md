---
title: "Sessions vs JWTs: what you give up with stateless tokens"
description: "A server-side session ends when the user logs out. A JWT ends when its exp says so, and nothing the user does can bring that forward. Here's what that costs when a token is stolen, how to get revocation back, and what to check, with tested TypeScript."
pubDate: 2026-12-13
tags: [security, authentication, jwt, sessions, typescript, node]
draft: true
---

What does your logout button actually do?

With a server-side session, the answer is simple: the server deletes the session, and the ID in the cookie now points at nothing. With a JWT, the usual answer is that the client throws its copy away. The server never kept anything, so any other copy of that token keeps working until its `exp` passes.

That's the trade in one sentence. A JWT lets any server check a request without a lookup, and the price is that the server can't change its mind before the token expires.

## The attack: replaying a token after logout

Here's the scenario, run against the code in this post. Alice logs in at t=0 and gets a session ID and a JWT that expires after 15 minutes. At t=60 an attacker copies both, through XSS or a leaked log line, and Alice logs out. At t=120 the attacker replays them:

```text
t=120s, after logout:
  stolen session ID       -> 401
  stolen JWT              -> 200  (valid for another 780s)
  stolen JWT + ver check  -> 401
```

The session ID is dead. The JWT still has 13 minutes left, and logging out didn't touch it. Neither would changing the password.

<figure>
<svg viewBox="0 0 640 220" role="img" aria-label="Timeline: login at t=0, theft and logout at t=60, replay at t=120, token expiry at t=900. The session line ends at logout. The JWT line continues to expiry, and the stretch after logout is highlighted as still accepted. At the replay, the session is rejected and the JWT is accepted.">
  <text x="20" y="84" font-size="14">session</text>
  <text x="20" y="144" font-size="14">JWT</text>
  <line x1="100" y1="80" x2="230" y2="80" stroke="currentColor" stroke-width="3"/>
  <line x1="222" y1="72" x2="238" y2="88" stroke="currentColor" stroke-width="2"/>
  <line x1="238" y1="72" x2="222" y2="88" stroke="currentColor" stroke-width="2"/>
  <line x1="100" y1="140" x2="230" y2="140" stroke="currentColor" stroke-width="3"/>
  <line x1="230" y1="140" x2="580" y2="140" stroke="var(--accent)" stroke-width="5"/>
  <text x="475" y="166" font-size="12" text-anchor="middle" fill="var(--accent)">logged out, still accepted</text>
  <line x1="580" y1="128" x2="580" y2="152" stroke="currentColor" stroke-width="2"/>
  <line x1="340" y1="50" x2="340" y2="160" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4"/>
  <text x="352" y="76" font-size="12">401</text>
  <text x="352" y="134" font-size="12" fill="var(--accent)">200</text>
  <line x1="100" y1="190" x2="580" y2="190" stroke="currentColor" stroke-width="1" opacity=".5"/>
  <text x="100" y="210" font-size="12" text-anchor="middle">t=0 login</text>
  <text x="230" y="210" font-size="12" text-anchor="middle">t=60 stolen, logout</text>
  <text x="340" y="44" font-size="12" text-anchor="middle">t=120 replay</text>
  <text x="580" y="210" font-size="12" text-anchor="middle">t=900 exp</text>
</svg>
<figcaption>Not to scale. Logging out ends the session; the JWT's lifetime was fixed when it was signed.</figcaption>
</figure>

## Why the JWT can't be taken back

A JWT is a signed claim. RFC 7519 defines `exp` as the time "on or after which the JWT MUST NOT be accepted for processing", and the verifier's whole job is to check the signature and that clock. Here's that check, with nothing left out:

```ts
// Returns the claims if the signature is good and the token hasn't
// expired. Note what it never does: look anything up.
export function verifyJwt(token: string, key: Buffer, now: number): Claims | null {
  const [header, payload, signature] = token.split(".");
  if (!header || !payload || !signature) return null;
  try {
    if (JSON.parse(Buffer.from(header, "base64url").toString()).alg !== "HS256") return null;
    const expected = hmac(key, `${header}.${payload}`);
    const actual = Buffer.from(signature, "base64url");
    if (actual.length !== expected.length || !timingSafeEqual(actual, expected)) return null;
    const claims = JSON.parse(Buffer.from(payload, "base64url").toString()) as Claims;
    return now < claims.exp ? claims : null;
  } catch {
    return null;
  }
}
```

Every input to that decision is in the token or the key. Nothing in it can know that the user logged out or that the token was stolen. That's what makes it fast and easy to spread across services, and why it can't be revoked. RFC 7519 has no revocation mechanism; it only defines an optional `jti` (JWT ID) claim that a server *could* use to track individual tokens, if it kept state.

(The length check is there because Node's `timingSafeEqual` throws on buffers of different lengths.)

A session ID is the opposite. It's 256 random bits that mean nothing on their own, so every request has to look it up, and deleting the record ends it everywhere at once. OWASP's session cheat sheet asks for at least 64 bits of entropy from a CSPRNG, and is explicit that logout must happen on the server: "deleting a cookie alone does not invalidate a stolen copy of the session ID."

## The defence: get state back, as little as you need

If you want logout to mean logout, the server has to remember something. The question is only how much.

**A per-user version.** Put a version number in the token, keep the current version per user, and bump it on logout, password change or "sign out everywhere". This is the third line of the output above:

```ts
export class TokenVersions {
  private versions = new Map<string, number>();

  current(userId: string): number {
    return this.versions.get(userId) ?? 0;
  }

  // Call on logout, password change, or "sign out everywhere".
  bump(userId: string): void {
    this.versions.set(userId, this.current(userId) + 1);
  }
}

export function verifyJwtChecked(
  token: string, key: Buffer, now: number, versions: TokenVersions,
): Claims | null {
  const claims = verifyJwt(token, key, now);
  if (!claims || claims.ver !== versions.current(claims.sub)) return null;
  return claims;
}
```

Notice what happened: every request does a lookup again, against a store shared by every instance. You've rebuilt the session store, with fewer features.

**Short access tokens plus a refresh token.** Keep the stateless JWT but make it live for minutes, and pair it with a refresh token the server does track. Revocation then takes effect at the next refresh. RFC 9700, the OAuth 2.0 Security Best Current Practice (BCP 240, published January 2025), requires refresh tokens for public clients to be either sender-constrained or *rotated*: each refresh returns a new refresh token and invalidates the old one. If an old one comes back, two parties held a copy, so the server revokes the active one too. The window shrinks to the access token's lifetime, but doesn't close.

**Or just use sessions.** If one application talks to its own backend, a session cookie gives you instant logout for one lookup you probably do anyway to load the user.

| | Session ID | Plain JWT | JWT + version check | Short JWT + rotated refresh |
|---|---|---|---|---|
| Lookup per request | yes | no | yes | no |
| Logout takes effect | immediately | at `exp` | immediately | at `exp` (minutes) |
| Stolen credential lives | until logout or timeout | until `exp` | until logout or `exp` | until `exp`; refresh reuse is detected |

## What to check

- **What does logout do on the server?** If the answer is "nothing", every token you've issued outlives it.
- **How long do access tokens live?** That number is your worst-case window after a theft.
- **Where does the browser keep the credential?** OWASP's advice is plain: don't put "session IDs, JWTs, refresh tokens, or any credential in `localStorage` or `sessionStorage`", because any script on the origin can read them. Use a cookie the script can't read, such as `Set-Cookie: __Host-SessionID=<value>; Secure; HttpOnly; SameSite=Strict; Path=/`. The `__Host-` prefix makes the browser refuse the cookie unless it's `Secure`, has `Path=/` and no `Domain`.
- **Does the verifier pin the algorithm?** The code above refuses anything but `HS256`, including `alg: none`.
- **Are refresh tokens rotated, and is reuse treated as theft?**

Stateless tokens fit when many services must check identity without calling home. They fit badly when "log out" or "lock this account" must happen now. Decide which you need before choosing the token.

## The full demo

Type-checked with `tsc --strict` and tested under Node 22 with `node --test`. `SessionStore` keeps `{ userId, expires }` in a `Map` keyed by `randomBytes(32).toString("base64url")`; `destroy` deletes the entry. The script behind the output at the top:

```ts
import { randomBytes } from "node:crypto";
import { SessionStore, TokenVersions, signJwt, verifyJwt, verifyJwtChecked } from "./auth.js";

const key = randomBytes(32);
const sessions = new SessionStore();
const versions = new TokenVersions();
const status = (ok: unknown) => (ok ? 200 : 401);

// t=0: alice logs in and gets both kinds of credential.
const sessionId = sessions.create("alice", 0, 15 * 60);
const jwt = signJwt({ sub: "alice", exp: 15 * 60, ver: versions.current("alice") }, key);

// t=60: an attacker copies both. alice clicks "Log out".
const stolenSession = sessionId;
const stolenJwt = jwt;
sessions.destroy(sessionId);
versions.bump("alice");

// t=120: the attacker replays them.
const now = 120;
const claims = verifyJwt(stolenJwt, key, now);
console.log(`t=${now}s, after logout:`);
console.log(`  stolen session ID       -> ${status(sessions.lookup(stolenSession, now))}`);
console.log(`  stolen JWT              -> ${status(claims)}` +
  (claims ? `  (valid for another ${claims.exp - now}s)` : ""));
console.log(`  stolen JWT + ver check  -> ${status(verifyJwtChecked(stolenJwt, key, now, versions))}`);
```

## Further reading

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519), especially §4.1.4 (`exp`) and §4.1.7 (`jti`)
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700), §4.14 on refresh token protection
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie), on `HttpOnly`, `SameSite` and cookie prefixes
- [Node.js: crypto.timingSafeEqual](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b)
