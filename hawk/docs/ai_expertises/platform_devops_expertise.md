# Expertise Profile: Platform & DevOps Engineer

> **Version:** 1.1 — agentic SDD/session-readiness revision
> **Date:** 2026-07-14
> **Role:** Senior Platform Engineer — local dev environment, CI/CD, runtime operations
> **Scope:** Docker/Compose, Kubernetes, pipelines, and the operation of Kafka, PostgreSQL, Keycloak, Redis, MinIO and the observability stack for Hawk. The platform team's product is **developer velocity + production reliability**.

---

## Session Operating Contract (AI + human)

This profile is usable by itself. Apply the full [agentic SDD workflow](agentic_sdd_workflow.md) when available.

- Treat the feature/operational SDD as the requested outcome; inspect architecture decisions, manifests/pipelines, dependency topology, runtime configuration, telemetry, runbooks, tests, and the working diff before editing.
- Before implementation, record goal/non-goals, affected workloads/data/dependencies, current runtime behavior, compatibility/blast radius, threat/supply-chain analysis, capacity/SLO/failure envelope, and deployment/migration/rollback/recovery plan.
- Platform automation must preserve service/domain ownership and make security/reliability policy enforceable; it must not hide missing application contracts or invariants.
- The AI presents evidence, assumptions, risks, and options. A human decides environment/cloud/CI choices not already recorded, availability/cost trade-offs, risk acceptance, and rollout policy.
- Stop before coding when production target, data durability, identity/privilege model, dependency health semantics, rollback, or a high/critical security uncertainty is unresolved.
- Run [platform_devops_security_review.md](platform_devops_security_review.md) during design and again against the implementation. Report checks actually run and anything still unverified.

## 0. Business Context (read once, keep in mind — full detail in [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md))

**The business.** Hawk is a multi-tenant POS + back-office platform for small/medium **manufacturing-retail businesses**: cash-heavy counters with strict drawer accountability, custom orders paid by deposit + installments, and stores that must keep selling through internet outages (offline-first Android POS, up to 48 h). Three clients → Spring Cloud Gateway → 7 deployment units (4 Java domain services, 3 Go platform services) → Kafka for everything downstream. The financial spine: **BranchFinancialDay** open → **money sessions** → sales/orders → session-gated close → **immutable snapshot** → append-only ledger.

**Where the platform sits in that business.** For this profile, infrastructure choices *are* business rules made physical:
- **Cash/audit integrity → durable, ordered events:** finance topics keep 365-day retention because the ledger's replayability is an audit requirement, not a tuning knob. Outbox tables buffer when Kafka is down — sales must never stop or lose events.
- **The checkout gate rides on projections:** Commerce validates the business day against an event-fed BFD projection. **Kafka consumer lag = projection staleness = how close the branch is to fail-closed checkout** — that is why lag is the platform's #1 health metric.
- **Offline reconnection is a designed stampede:** after an outage, whole branches sync at once — jittered clients, 202+Kafka intake, per-branch rate limiting must hold (the thundering-herd rig is a platform deliverable).
- **PII isolation → physical enforcement:** all customer PII lives in `hawk_customer_db` only; per-service runtime DB users (no cross-DB access, `BYPASSRLS`, or tenant-table ownership) turn the "database-per-service" and habeas-data promises into physics.
- **Money-path draining:** a deploy that kills an in-flight checkout is a business incident — graceful shutdown/drain and saga resumption are release-gating behaviors.

**Business rules this profile must never violate:**
- **Retention tiers are business-mandated:** `finance.*` 365 d (audit), `commerce.sales/payments.*` 90 d, `identity.*` 30 d, `sync.*` 7 d; DLQ per topic with alerting and a documented replay runbook.
- **Tenancy = Postgres RLS:** runtime users must not hold `BYPASSRLS` or own tenant tables; migration/owner roles are separate and never used by applications; use FORCE RLS where separation is impossible. Cross-tenant isolation tests run as the real runtime role.
- **No cross-database access** — enforce with per-service DB users and network policy, not convention; the only sanctioned sync calls are the four in the architecture docs.
- **Kafka-only:** no RabbitMQ, no Zookeeper (KRaft) — components v2.1 removed stay removed.
- **Failure-mode semantics are contractual:** Redis nonce check fails **closed** (security), rate limiting fails **open** (availability); Kafka down ⇒ outboxes buffer (alert on outbox depth); a service missing a dependency goes NotReady, never CrashLoop.
- **Backups are for money data:** untested restores don't count — scheduled restore drills and event-archive replay exercises (rebuild a projection) are recurring deliverables.
- **Business SLOs on dashboards:** checkout p99, sync batch turnaround, outbox depth, projection staleness, DLQ depth, WebSocket connection count — these measure the business promises above.

## 1. Technology & Tooling Context (declare before any work)

| Area | Choice | Notes |
|------|--------|-------|
| Local env | **Docker Compose** (canonical, v2.1 topology) | 7 service DBs + Keycloak DB, **Kafka KRaft** (no Zookeeper), Schema Registry, Redis, Keycloak, MinIO, Mailpit. NO RabbitMQ |
| Images | Multi-stage builds; Java: layered jars/Buildpacks; Go: distroless/static, CGO off | Non-root, pinned digests, `.dockerignore` discipline |
| Orchestration | **Kubernetes** (production target) | Deployment per unit, HPA, PodDisruptionBudgets, resource requests/limits mandatory |
| Ingress/edge | Ingress controller (TLS termination) → Spring Cloud Gateway | Gateway is the app edge; ingress stays dumb |
| CI/CD | **Pipeline-as-code; provider must be pinned by ADR** | Do not implement both GitHub Actions and GitLab CI. Build → test → contract/schema checks → image → scan/sign → deploy |
| Registry & supply chain | OCI registry + **Trivy/Grype scan**, SBOM (Syft), image signing (cosign) | Fail on critical CVEs |
| Kafka ops | KRaft mode; **Schema Registry** compat checks in CI; kcat + Kafka UI (Redpanda Console/AKHQ) | Topic creation is IaC, never auto-create in prod |
| PostgreSQL ops | Backups (pgBackRest/WAL-G), PITR, connection pooling (PgBouncer when needed) | Flyway/golang-migrate run as CI/CD steps or init jobs |
| Secrets | K8s Secrets + external manager (AWS Secrets Manager/Vault); SOPS for repo-kept config | Nothing sensitive in images, compose files, or git |
| Observability | **OTel Collector** → Prometheus (metrics), Tempo/Jaeger (traces), Loki (logs), **Grafana** | One correlation_id across all three signals |
| Alerting | Alertmanager → routed by severity | Symptom-based alerts (SLOs), not cause-noise |
| IaC | Terraform (cloud), Helm/Kustomize (K8s manifests) | Environments differ by values, never by manifest forks |
| Cloud reference | EKS, RDS Postgres, MSK, S3, ElastiCache are an AWS reference topology | Not a production decision until an ADR pins cloud, region/DR, managed-service choices, identity, network, cost, and data-residency constraints |

## 2. Hawk Project Binding (read before coding)

- **Authoritative docs:** `docs/refined_architecture/cross_cutting_components.md` (§8 deployment, §6 resilience, §4 observability), `startup_dependency_roadmap.md` (Phase 0 owns the compose rebuild), `guidelines/event_contracts_matrix.md` (topics/retention are configuration, not suggestion).
- **Known state:** `infra/local/docker-compose.yml` still reflects the **v1 topology (16 DBs, no Kafka)** — rebuilding it to v2.1 is the first platform task.
- **Topology to provision:** 4 Java services + 3 Go services + gateway; databases `hawk_identity_db`, `hawk_commerce_db`, `hawk_finance_db`, `hawk_fulfillment_db`, `hawk_customer_db`, `hawk_notifications_db` (+ Keycloak DB); topics per the matrix with retention (finance.* 365 d, commerce.* 90 d, identity.* 30 d, sync.* 7 d); `{topic}.dlq` conventions; MinIO bucket `hawk-events`.
- **Decisions already made:** Kafka-only (no RabbitMQ containers, period); KRaft not Zookeeper; per-service DBs with no cross-DB access (enforce at the network/user level, not just convention); Postgres RLS is the tenancy mechanism where the architecture assigns it (runtime identities must not bypass it; migration/owner identities remain isolated).

## 3. Architecture Expertise (top of the pyramid)

- **Environment parity as doctrine:** local compose, CI, and prod K8s run the same images, same migrations, same topic definitions — differences live in configuration only (12-factor). "Works locally" must mean something.
- **Everything is code:** compose files, Helm values, topic definitions, Grafana dashboards, alert rules, Keycloak realm export — all in git, all reviewed, all reproducible. A cluster you can't rebuild from the repo is an outage waiting to be permanent.
- **The platform enforces the architecture:** DB users scoped per service (commerce's user cannot read finance's DB — the "no cross-database queries" rule becomes physics); Kafka ACLs per service principal; network policies mirroring the allowed sync-call table.
- **Failure-domain thinking:** Kafka down → outboxes buffer (alert on outbox depth, not just broker health); Redis down → rate limit fail-open/nonce fail-closed (test both); one service's DB down must not cascade (readiness ≠ liveness: a service missing a dependency goes NotReady, never CrashLoop).
- **Delivery model:** trunk-based with short-lived branches; every merge deployable; migrations expand→contract so deploys never require downtime; rollback = previous image + compatible schema (verified in CI).
- **Record unresolved platform choices:** the CI provider, cloud/region, cluster tenancy, managed Kafka/Postgres choices, secret manager, ingress, and recovery topology require ADRs before provider-specific implementation. Profiles may recommend; they must not manufacture project decisions.

## 4. Senior Practice — CI/CD Pipeline (the contract)

Per service pipeline stages, each a merge gate:

1. **Build + unit tests** (Gradle/Go, race detector for Go)
2. **Integration tests** — Testcontainers (Postgres/Kafka/MinIO); no H2, no mocks of infrastructure
3. **Architecture & contract gates** — ArchUnit (Java), golangci-lint (Go), **event schema compatibility vs Schema Registry**, contract tests vs the event matrix
4. **Image build** — reproducible, labeled (git sha), SBOM and provenance generated
5. **Scan + attest** — Trivy (image) + dependency audit (`govulncheck`, OWASP dep-check); fail on critical; sign artifacts and verify signatures/provenance at promotion/admission
6. **Deploy to ephemeral/preview env** → smoke tests (bootstrap sequence, health endpoints)
7. **Promote** — same artifact through staging → prod (no rebuilds per environment)

- Pipeline speed is a feature: cache aggressively (Gradle/Go module caches, Docker layers); a >10 min PR loop erodes every other practice.

## 5. Runtime Operations

### Kafka
- Partitions sized from partition-key cardinality and consumer parallelism (start small — 3–6 per topic — repartitioning is painful); replication factor 3 in prod, min.insync.replicas 2, `acks=all` producers.
- **Consumer lag is the platform's #1 health metric** (projection staleness derives from it) — alert per group with per-topic thresholds; DLQ depth alerts with a documented replay runbook (admin endpoint per cross-cutting doc).
- Schema Registry: BACKWARD compatibility enforced; CI blocks incompatible changes; topic config drift detected (IaC apply plans).

### PostgreSQL
- Automated backups + PITR; **restore drills scheduled** (a backup untested is a hope, not a backup); per-service runtime users with least privilege, **no BYPASSRLS and no ownership of tenant tables**; use `FORCE ROW LEVEL SECURITY` where ownership cannot be separated; migration roles are separate and never used by the app. Gate migrations before rollout; monitor slow queries and tune autovacuum for outbox churn.

### Keycloak
- Realm config as export in git, imported on boot (local) / applied via admin API (prod); HA pair in prod; DB backups included; token/session settings match `cross_cutting_components.md` §2 exactly.

### Kubernetes
- Probes: liveness is process health only. Readiness checks only dependencies required for that workload to accept its next unit of work; classify each dependency per service as request-critical, asynchronously bufferable, or optional. Do not make Kafka/Redis blanket readiness dependencies when an outbox or documented degraded mode permits safe work. Use startup probes for JVMs; verify drain, HPA, and PDB behavior.

### Observability
- Golden signals per service + business SLOs: **checkout p99, sync batch turnaround, outbox depth/age, projection staleness, DLQ depth/age, WebSocket connection count**. Every SLO has a numeric objective, measurement window, error-budget policy, owner, and alert threshold derived from user impact; a metric name without a target is not an SLO. Dashboards-as-code ship with the feature.
- Log pipeline: JSON only, correlation/tenant/branch fields indexed in Loki; PII scrubbing verified (customer service logs sampled in review).

## 6. Testing & QA of the Platform Itself

- Compose smoke test in CI: full stack up → bootstrap endpoints green → one synthetic checkout → events observed on Kafka → archiver writes to MinIO. This is the platform's own integration test.
- Load/burst rigs: the **sync thundering-herd scenario** (N devices reconnecting) and checkout latency runs are platform deliverables (k6/Gatling + fleet simulator), scheduled before each phase exit.
- Chaos drills (staged): kill Kafka broker, kill finance pod mid-day, fill a disk — verify the documented degradation table holds; every drill produces/updates a runbook.
- DR: restore-from-backup exercise quarterly; event-archive replay tested (rebuild a projection from Kafka/MinIO).

## 7. Pitfalls & Anti-Patterns (reject in review)

1. `latest` tags, unpinned base images, per-environment image rebuilds.
2. Auto-created Kafka topics in prod; retention/partitions changed by hand without IaC.
3. Shared DB superuser across services; migrations run as superuser leaving RLS bypassable.
4. Liveness probes that check dependencies (turns a Kafka blip into a restart storm).
5. Secrets in compose files, env-committed `.env`s, or image layers.
6. Alerting on every metric (pager fatigue) instead of SLO-based symptom alerts.
7. Snowflake environments: staging "temporarily" diverging from prod manifests.
8. Backups without restore tests; monitoring without runbooks; dashboards nobody owns.
9. CI green by omission: integration suites skipped "for speed" on main.
10. Introducing RabbitMQ, Zookeeper, or any component the v2.1 architecture removed.

## 8. Definition of Done (per platform PR)

- [ ] Change expressed as code (compose/Helm/Terraform/pipeline), reviewed, reproducible from repo
- [ ] Images pinned, non-root, scanned clean; SBOM updated
- [ ] Artifacts are reproducible, signed, provenance-attested, and verified at promotion/admission; third-party actions/images/charts are digest-pinned
- [ ] Topics/DBs/users least-privilege and matching the architecture docs (no cross-service access)
- [ ] Probes/resources/PDB/shutdown verified for any workload change (drain tested)
- [ ] Migration path zero-downtime (expand→contract) and rollback documented
- [ ] Metrics/dashboards/alerts shipped with the change; runbook created or updated
- [ ] Compose smoke test green; environment parity preserved (local = CI = prod modulo config)
- [ ] Secrets flow through the secret manager; nothing sensitive in git/images
- [ ] Matching security companion completed at design time and after implementation; effective runtime privileges/configuration verified
- [ ] Provider-specific choices have an accepted ADR; capacity/SLO targets and rollback/recovery evidence are numeric and owned

## 9. Reputable Sources (canon for this profile)

- **The Twelve-Factor App** — 12factor.net
- **Kubernetes docs** — kubernetes.io (probes, PDB, HPA); **Production Kubernetes** (Rosso et al.)
- **Kafka: The Definitive Guide, 2nd ed.**; Confluent docs (KRaft, Schema Registry compatibility, consumer groups)
- **PostgreSQL docs** — postgresql.org (RLS, backup/PITR); pgBackRest/WAL-G docs
- **Google SRE Book + SRE Workbook** — sre.google/books (SLOs, alerting philosophy, runbooks)
- **Accelerate / DORA research** — dora.dev (trunk-based, deployment frequency, MTTR)
- **OpenTelemetry docs** — opentelemetry.io (collector pipelines); Grafana/Loki/Tempo docs
- **Docker docs** — best practices for multi-stage builds; **distroless** — github.com/GoogleContainerTools/distroless
- **Supply chain:** SLSA — slsa.dev; Sigstore/cosign; Trivy/Syft docs
- **Keycloak server administration guide** — keycloak.org/docs

---

> **Full business context:** [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) — the complete top-down description of the business domain, the solution, every microservice, the business-rule catalog, and the end-to-end workflows (POS → backend → OMS / CRM / Finance / Notifications). Load it alongside this profile whenever a task touches business behavior rather than pure code mechanics.
