---
title: "REST, gRPC or GraphQL: choose by who calls you"
description: "Feature checklists make the three look interchangeable. Asking who sits on the other end of the wire (strangers, your own services, or your own frontends) usually settles it. Here's what each style costs, and a short decision guide."
pubDate: 2026-12-27
tags: [api-design, rest, grpc, graphql, architecture, http]
draft: true
---

Who is going to call this API?

Most REST vs gRPC vs GraphQL comparisons skip that question and go straight to features: binary or JSON, streaming or not, typed or untyped. On those tables the three look roughly equal. They stop looking equal when you ask who is on the other end, because each style was built for one kind of caller and charges the others for it.

There are really three kinds of caller:

<figure>
<svg viewBox="0 0 640 250" role="img" aria-label="Three kinds of caller and the API style that fits each: strangers such as third-party developers fit REST over HTTP and JSON; your own services fit gRPC; your own frontends with many screens fit GraphQL.">
  <text x="20" y="26" font-size="13" opacity=".7">who calls you</text>
  <text x="400" y="26" font-size="13" opacity=".7">what usually fits</text>
  <rect x="20" y="42" width="260" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="36" y="66" font-size="15">strangers</text>
  <text x="36" y="84" font-size="12" opacity=".7">partners, public developers</text>
  <rect x="20" y="112" width="260" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="36" y="136" font-size="15">your own services</text>
  <text x="36" y="154" font-size="12" opacity=".7">backend to backend</text>
  <rect x="20" y="182" width="260" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="36" y="206" font-size="15">your own frontends</text>
  <text x="36" y="224" font-size="12" opacity=".7">many screens, many shapes</text>
  <line x1="286" y1="68" x2="390" y2="68" stroke="var(--accent)" stroke-width="2"/>
  <polygon points="390,62 400,68 390,74" fill="var(--accent)"/>
  <line x1="286" y1="138" x2="390" y2="138" stroke="var(--accent)" stroke-width="2"/>
  <polygon points="390,132 400,138 390,144" fill="var(--accent)"/>
  <line x1="286" y1="208" x2="390" y2="208" stroke="var(--accent)" stroke-width="2"/>
  <polygon points="390,202 400,208 390,214" fill="var(--accent)"/>
  <rect x="404" y="42" width="216" height="52" rx="8" fill="none" stroke="var(--accent)" stroke-width="2"/>
  <text x="420" y="73" font-size="15">REST (HTTP + JSON)</text>
  <rect x="404" y="112" width="216" height="52" rx="8" fill="none" stroke="var(--accent)" stroke-width="2"/>
  <text x="420" y="143" font-size="15">gRPC</text>
  <rect x="404" y="182" width="216" height="52" rx="8" fill="none" stroke="var(--accent)" stroke-width="2"/>
  <text x="420" y="213" font-size="15">GraphQL</text>
</svg>
<figcaption>The starting point, not a rule. The rest of the post is about why, and when to break it.</figcaption>
</figure>

## Strangers: REST

When you don't know who your callers are, you can't hand them a code generator, a schema toolchain or a proxy. You can assume they have an HTTP client and can read JSON. That is REST's real advantage: anyone with `curl` can make a first call.

REST also gets the HTTP layer for free. RFC 9110 says "the response to a GET request is cacheable", so browser caches and CDNs can serve repeat reads without touching your servers. The same RFC defines which methods are safe (`GET`, `HEAD`, `OPTIONS`, `TRACE`) and which are idempotent (those plus `PUT` and `DELETE`), so a generic client knows what it may retry.

The costs land on you and on the caller. A fixed response shape means some callers get more fields than they need and others need two requests to build one screen. There's no contract unless you write one, usually as an OpenAPI document. And once strangers depend on a response, changing it is a versioning project.

## Your own services: gRPC

Between your own services, you control both ends. You can generate a client from a `.proto` file in every language you use, so a field removed from the contract breaks the build of every caller that still uses it, instead of breaking production. gRPC is built for that: Protocol Buffers as the interface definition and wire format, four call shapes (unary, server streaming, client streaming and bidirectional streaming), and deadlines carried on every request in a `grpc-timeout` header, so each hop knows how long the caller will wait.

The catch is how it uses HTTP. gRPC is defined over HTTP/2, and it puts the call's status in HTTP trailers, sent after the response body; the protocol spec says the status "must be sent in Trailers even if the status code is OK". Browsers don't give JavaScript that level of control: the gRPC-Web spec describes HTTP/2 framing as "not, and will never be, directly exposed by browsers". So a browser can't call a gRPC service directly. The gRPC-Web protocol exists for that gap, and it needs a translator in the middle:

<figure>
<svg viewBox="0 0 640 170" role="img" aria-label="A browser sends gRPC-Web over HTTP/1.1 or HTTP/2 to a proxy such as Envoy, which translates it into native gRPC over HTTP/2 to the service. Server-to-server callers talk native gRPC directly.">
  <rect x="20" y="30" width="150" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="95" y="63" font-size="15" text-anchor="middle">browser</text>
  <rect x="245" y="30" width="150" height="56" rx="8" fill="none" stroke="var(--accent)" stroke-width="2"/>
  <text x="320" y="56" font-size="15" text-anchor="middle">proxy</text>
  <text x="320" y="75" font-size="12" text-anchor="middle" opacity=".7">e.g. Envoy</text>
  <rect x="470" y="30" width="150" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="545" y="63" font-size="15" text-anchor="middle">gRPC service</text>
  <line x1="172" y1="58" x2="235" y2="58" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="235,52 245,58 235,64" fill="currentColor"/>
  <text x="208" y="22" font-size="12" text-anchor="middle">gRPC-Web</text>
  <line x1="397" y1="58" x2="460" y2="58" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="460,52 470,58 460,64" fill="currentColor"/>
  <text x="433" y="22" font-size="12" text-anchor="middle">gRPC / HTTP/2</text>
  <rect x="470" y="110" width="150" height="44" rx="8" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4"/>
  <text x="545" y="137" font-size="13" text-anchor="middle">another service</text>
  <line x1="545" y1="108" x2="545" y2="96" stroke="currentColor" stroke-width="1.5"/>
  <polygon points="539,96 545,86 551,96" fill="currentColor"/>
  <text x="460" y="137" font-size="12" text-anchor="end" opacity=".7">native gRPC, no proxy</text>
</svg>
<figcaption>Services call each other directly. A browser needs a proxy that speaks gRPC-Web on one side and gRPC on the other.</figcaption>
</figure>

The official gRPC-Web client defaults to Envoy as that proxy, and its README is upfront that client-side and bidirectional streaming are "not currently supported"; you get unary calls, and server streaming only in its text wire mode. Add the binary payloads, which are harder to read in a log or poke at with `curl`, and the fact that every call is a `POST`, so ordinary HTTP caches don't help, and gRPC becomes a poor fit for strangers and for browsers. Behind your own front door, those costs mostly disappear.

## Your own frontends: GraphQL

A web app and two mobile apps usually want the same data in different shapes, and the shapes keep changing. GraphQL lets each client ask for exactly the fields it needs in one request, against a typed schema, without a new endpoint per screen.

The costs show up on the server:

- **Caching.** GraphQL serves everything from one URL, usually `/graphql`, and the draft GraphQL-over-HTTP spec requires `POST` while making `GET` optional for queries. One URL and a `POST` body give a CDN nothing to key on. The graphql.org performance guide's answer is `GET` for queries plus persisted documents, where the client sends a hash instead of the full query text.
- **N+1 queries.** Resolvers run field by field, so a list of 50 items with a nested field can mean 51 calls to the database unless you batch them, typically with DataLoader.
- **Demand control.** A client can write an expensive query on purpose or by accident. The graphql.org security guide recommends limits on depth, breadth and aliases, plus query cost analysis. For first-party clients it recommends *trusted documents*: an allowlist of the operations your apps actually send, which public APIs can't use because they don't know the queries in advance.

That last point is the caller question again. GraphQL is at its strongest when you know who writes the queries.

## Side by side

| | REST | gRPC | GraphQL |
|---|---|---|---|
| Best caller | anyone | your services | your frontends |
| Contract | optional (OpenAPI) | required (`.proto`) | required (schema) |
| HTTP caching | built in for `GET` | none | needs `GET` + persisted documents |
| Browser support | native | via gRPC-Web proxy | native |
| Streaming | not part of the style | 4 call shapes | subscriptions, transport not standardised |
| Main server cost | versioning | proxy for browsers | N+1, demand control |

## A decision guide

1. **Will people outside your organisation call it?** Start with REST and an OpenAPI document. Make reads cacheable and writes idempotent where you can.
2. **Is it only called by your own backends?** Start with gRPC. Propagate deadlines, and put a REST or GraphQL layer in front if a browser ever needs the same data.
3. **Is it called by several of your own frontends with different needs?** GraphQL earns its server-side costs. Use trusted documents, because you can.
4. **More than one of the above?** That's normal. A common shape is gRPC between services, with REST at the public edge or GraphQL behind your own apps, each translating to the same internal calls.

When the callers change, revisit the choice.

## Further reading

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) (§9.2 for safe and idempotent methods, §9.3.1 for GET caching)
- [gRPC: Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [gRPC over HTTP/2 protocol spec](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)
- [gRPC-Web protocol](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md) and the [gRPC-Web client README](https://github.com/grpc/grpc-web)
- [GraphQL specification](https://spec.graphql.org/) (latest release: September 2026 edition)
- [GraphQL over HTTP](https://github.com/graphql/graphql-over-http) (Stage 2: Draft)
- [graphql.org: Serving over HTTP](https://graphql.org/learn/serving-over-http/), [Performance](https://graphql.org/learn/performance/) and [Security](https://graphql.org/learn/security/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
