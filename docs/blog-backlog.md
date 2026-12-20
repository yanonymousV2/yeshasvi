# Blog backlog

One post per week, top to bottom. Tick a topic and add the slug when its draft is written.

Each topic is tagged **theme · length · main language**. The order rotates through four themes, so no two weeks in a row share one, and alternates long and short posts.

- **Themes:** internals (how something works under the hood), architecture (a decision and its trade-offs), security, infra (cloud, containers, deploys)
- **Lengths:** long = 1,500–2,000 words; short = 600–900 words on one sharp idea
- **Language:** whatever fits the topic best; "diagrams" means the post leans on visuals more than code

## Published

- [x] Idempotency keys: making retries safe → `idempotency-keys`
- [x] Timeouts, retries and circuit breakers: getting the order right → `timeouts-retries-circuit-breakers`
- [x] The outbox pattern: reliable events without distributed transactions → `outbox-pattern`
- [x] Connection pooling: why your database falls over at 200 requests → `connection-pooling`
- [x] Reading `EXPLAIN ANALYZE`: Postgres indexes in practice → `reading-explain-analyze`
- [x] Backpressure in Go with bounded channels → `backpressure-bounded-channels`
- [x] Rate limiting: token bucket vs sliding window → `rate-limiting-token-bucket-sliding-window`
- [x] Consistent hashing, visually → `consistent-hashing`
- [x] gRPC deadlines and cancellation propagation → `grpc-deadlines-cancellation`
- [x] Cache stampedes and how to stop them → `cache-stampedes`

## Up next

- [x] Postgres MVCC: why a table grows when you only run UPDATEs, and what VACUUM does (*internals · long · SQL*) → `postgres-mvcc-vacuum`
- [ ] Sessions vs JWTs: what you give up with stateless tokens (*security · short · TypeScript*)
- [x] Graceful shutdown on Kubernetes: SIGTERM, readiness probes and the endpoints race (*infra · long · Go + YAML*) → `graceful-shutdown-kubernetes`
- [ ] REST, gRPC or GraphQL: choosing by who calls you (*architecture · short · diagrams*)
- [ ] What happens in a TLS 1.3 handshake (*internals · long · diagrams + openssl*)
- [ ] SSRF: how a URL field reaches your cloud metadata service, and how to stop it (*security · long · Python*)
- [ ] Containers are just processes: namespaces and cgroups by hand (*infra · short · shell*)
- [ ] Multi-tenancy: shared tables, schema per tenant or database per tenant (*architecture · long · SQL*)
- [ ] Go's scheduler in one picture: G, M and P (*internals · short · Go + diagrams*)
- [ ] Password hashing today: argon2id, bcrypt and the parameters that matter (*security · short · Python*)
- [ ] VPC networking for backend developers: subnets, NAT, endpoints and where the bill comes from (*infra · long · diagrams*)
- [ ] Zero-downtime schema changes with expand/contract (*architecture · long · SQL + Go*)
- [ ] B-trees vs LSM trees: why databases write so differently (*internals · long · Python + diagrams*)
- [ ] OAuth 2.0 with PKCE, step by step (*security · long · TypeScript*)
- [ ] Observability basics: RED/USE metrics, structured logs and traces (*infra · long · Go*)
- [ ] API versioning: in the URL, in a header, or never break anything (*architecture · short · diagrams*)
- [ ] DNS resolution end to end: reading `dig +trace` (*internals · short · shell + diagrams*)
- [ ] CORS doesn't protect your server (*security · short · TypeScript*)
