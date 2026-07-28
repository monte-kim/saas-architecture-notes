# Running a Multi-Tenant SaaS as a One-Person Platform Team — Architecture Notes

Design decisions, trade-offs, and production results from the fitness-platform SaaS at **Moty** (Seoul), where I'm the sole engineer behind the platform layer of all three company products — the API, both web apps, the data layer, and the AWS infrastructure. (The tablet and member apps are each owned by a dedicated Flutter developer.)

> **Why this repo exists:** the code is proprietary and lives in a private company org, so I document the architecture instead. All numbers are real production figures (the same ones on my CV). Code, schemas, and internal identifiers are intentionally left out.

---

## The system at a glance

| Area | Details |
|------|---------|
| API | 183 REST endpoints across 22 business domains |
| Clients | 4 surfaces — member app, gym machines (shared-device clients), trainer analytics web, admin console — on one OAuth2 scope-based account system |
| Backend | Java 21, Spring Boot 3 — CQRS-style command/query separation in data-heavy domains |
| Data | PostgreSQL + TimescaleDB hypertable (10 Hz bilateral sensor data), Valkey |
| Infra | AWS on Graviton (ARM64), 100% Terraform-managed |
| Delivery | GitHub Actions (OIDC, keyless) → ECS, zero-downtime |

```mermaid
flowchart LR
    subgraph Clients
        A[Member app] & B[Gym machines<br/>shared devices] & C[Trainer analytics web] & D[Admin console]
    end
    Clients -->|OAuth2, scoped tokens| ALB
    ALB --> API[Spring Boot API<br/>ECS on Graviton]
    API --> PG[(PostgreSQL<br/>+ TimescaleDB)]
    API --> VK[(Valkey)]
    GH[GitHub Actions<br/>OIDC, keyless] -->|deploy| API
    TF[Terraform] -.->|provisions| ALB & API & PG & VK
```

---

## 1. Analytics reads up to ~480× cheaper: aggregate at write time, not read time

**The context.** Digital weight machines stream bilateral (left/right) force, velocity, and position samples at 10 Hz — six channels — during every set. That raw stream lands in a TimescaleDB hypertable, partitioned by timestamp. The product's analytics — daily summaries, balance analysis, power scores, monthly reports — all derive from this data.

**The risk I designed against.** Computing analytics by scanning raw samples on every read means report latency grows with the dataset: a member's report over months of 10 Hz data touches tens of thousands of rows, and it gets worse every day the product succeeds. I decided to prevent that class of problem structurally rather than fix it later.

**The design.** Do the expensive work once, at ingest. When a set is saved, the API:

1. Segments the raw stream into repetitions using a velocity-based state machine (idle → concentric → eccentric), so each rep gets its own start/transition/end boundaries.
2. Computes ~30 per-set statistics — volume, average and peak force/velocity per side, range of motion — and persists them as typed columns on the set record, with per-rep detail stored as structured JSONB.
3. Only then stores the raw samples into the hypertable.

Reads split cleanly in two (CQRS-style — the codebase separates command and query services): every analytics feature reads the pre-aggregated set records, and the raw hypertable is touched only when a user drills into a single set's time-series chart — a query bounded to one set, never a scan.

**Then I measured what the design avoids** — same member, same query shape, on production data (`EXPLAIN ANALYZE`, warm cache), aggregated reads vs. recomputing from raw:

| Range | Aggregated | Raw recompute | Time | Rows scanned |
|---|---|---|---|---|
| Monthly | 0.245 ms · 58 rows | 40.7 ms · 19,886 rows | **166×** | **343×** |
| Yearly | 0.96 ms · 227 rows | 460 ms (parallel seq-scan over the full raw table) | **~480×** | — |

The yearly case is the one that matters: at that range the query planner gives up on index scans and walks the entire raw table, so recompute cost scales with the *total dataset*, while aggregated reads stay bounded to one member's slice. The gap widens as the product grows. (To be precise: no raw-recompute version ever shipped — these numbers quantify the cost the design avoids, measured with a saved, re-runnable benchmark script.)

**Trade-offs I accepted.** Ingestion does more work (segmentation + aggregation per save), and pre-computed aggregates must evolve with the analytics features — new metrics mean backfill/recompute migrations, which I've actually shipped (the aggregate schema has evolved several times in production).

**Result.** Analytics reads **166–480× cheaper** than raw recomputation on production data — and read latency stays flat as the raw dataset grows.

---

## 2. Multi-tenant authorisation: what goes in the token, and what deliberately doesn't

**The context.** One account system serves four client surfaces. A staff member can work at several fitness centres with a different role in each (owner / manager / staff). Roles change when real-world contracts change — and must take effect immediately.

**The decision.** Three declarative annotations, each enforced by a Spring AOP aspect, each answering a different question:

- **App-level scope** — *what is this client allowed to do?* Checked against the JWT's scopes. This is static per client, so it belongs **in** the token.
- **Per-centre role** — *what is this person in this centre?* Deliberately **not** in the token. The aspect resolves the user's staff–centre mapping from the database on each request and checks it against the roles the endpoint allows.
- **Admin** — *is this a platform administrator?* Verified against the admin registry, not a token claim.

**Why role-in-DB instead of role-in-token (i.e., why not `hasRole()`).** Anything baked into a JWT is stale until the token is reissued. A centre-role change would silently not apply until re-login — unacceptable when a staffing change needs to lock someone out *now*. Keeping tenant roles out of the token makes every request reflect the current contract state, at the cost of one bounded lookup per request (with short-TTL caching as the planned mitigation if traffic demands it).

**A wrinkle worth mentioning:** gym machines are shared devices. The auth model supports a *pre-auth* token state that a shared device holds before a user steps up to a fully authenticated, centre-bound session — the same scope machinery gates what a pre-auth token can reach.

**Result.** Role and contract changes apply instantly — no redeploy, no forced re-login — and authorisation reads as one annotation per endpoint instead of logic scattered through services.

---

## 3. Cutting the AWS bill 58% without losing sleep

**The problem.** $493/month, mostly managed-service premiums and x86 pricing — not capacity we actually used.

**What I did.**
- **Everything on Graviton (ARM64):** ECS container instances, NAT, PostgreSQL, Valkey — all on `t4g`-family instances. CI builds run on ARM64-native runners, so images are single-arch with no emulation anywhere.
- **Replaced managed services where the premium wasn't buying anything at this scale:** NAT Gateway → self-hosted NAT instance; RDS / ElastiCache → **self-hosted PostgreSQL and Valkey on EC2**, provisioned by Terraform launch templates, data on dedicated EBS volumes, with **automated EBS snapshot lifecycle policies** for backups.
- **Right-sized the dev environment** — dev doesn't need prod's instance classes.
- **Cost anomaly detection wired to Slack** (anomaly event → SNS → Lambda → webhook) plus AWS Budgets, so a misconfigured resource surfaces as a message the same day — not on next month's invoice.

**Trade-offs I accepted.** Self-hosting moves patching, backups, and failover onto me. That's manageable here because every piece is codified in Terraform, backups are automated at the volume level, and the sizing fits the platform's current scale. This is a *stage-appropriate* decision, not a universal one — at a different scale I'd re-evaluate managed services.

**Result.** **$493 → $209/month (-58%)**, production reliability maintained.

---

## 4. Zero-downtime delivery as a one-person platform team

When you're the only engineer on the platform, the pipeline has to catch what a reviewer would.

- **Keyless deploys:** GitHub Actions assumes a per-environment IAM role via **OIDC** — no long-lived AWS credentials to leak or rotate, and the prod role can only be assumed from release tags.
- **Two paths, different friction:** dev deploys on every push to the integration branch; **prod deploys only from a published GitHub Release**, validated by a tag-format check and a branch guard, with a concurrency lock so two prod deploys can't overlap. Prod image tags are immutable in ECR.
- **Self-healing rollout:** ECS deployment **circuit breaker with auto-rollback** — a bad release reverses itself instead of paging me.
- **Flyway expand–contract migrations:** schema changes ship in backwards-compatible phases, because during a rolling deploy old and new app versions briefly run side by side.

---

## Also in the codebase

Things I've built into the platform that don't fit a headline number:

- **Rate limiting** — Redis sliding-window limiter (ZSET + atomic Lua), keyed by IP, account, or both per endpoint; only allowed requests are recorded (so attack traffic can't grow the window), and rejections return `Retry-After`.
- **An OAuth2-style token endpoint** — one endpoint, multiple grant types via a strategy-pattern handler per grant, with refresh-token rotation (reuse of a rotated token is rejected atomically via Redis).
- **i18n across 7+ locales** — BCP 47 tags resolved from `Accept-Language`, with a single source-of-truth locale enum and fallback chain.
- **Hardened presigned uploads** — every presigned PUT enforces an allowed content-type / max-size pair, with the declared size signed into the URL so clients can't upload more than they declared.

---

## About me

I'm Monte — Software Engineer at Moty (Seoul), relocating to **London in October 2026** on a Youth Mobility visa (no sponsorship needed).

[LinkedIn](https://www.linkedin.com/in/monte-kim) · [GitHub profile](https://github.com/monte-kim) · [Blog](https://www.monte-log.com) · monte6198@gmail.com
