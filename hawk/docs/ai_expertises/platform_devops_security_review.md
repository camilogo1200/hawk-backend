# Security Review Companion: Platform & DevOps

> **Version:** 1.1 — **Date:** 2026-07-14 — agentic design-preflight and post-implementation revision
> **Mode:** REVIEW / VERIFY / ENFORCE — audit-mode counterpart of [platform_devops_expertise.md](platform_devops_expertise.md). Rolls up to [security_expertise.md](security_expertise.md).
> **Use:** run against any infra change (compose, Helm/K8s, pipelines, Terraform, broker/DB config). Framing: **infra misconfig is how good application security gets bypassed wholesale** — one public bucket or exposed actuator outranks a hundred code findings. Verdict format in §7.

---

## Session Operating Contract (AI + human)

This companion is usable by itself and has two mandatory passes: **design-time preflight** before implementation and **post-implementation audit** before completion. Follow [agentic_sdd_workflow.md](agentic_sdd_workflow.md) when available.

- Inspect the SDD, topology/trust boundaries, IAM and secret paths, manifests/pipelines/images/dependencies, data/broker configuration, telemetry, tests, runbooks, and diff.
- At design time, produce abuse/failure cases, OWASP Top 10:2025 and supply-chain/infrastructure mappings, required controls/tests, blast radius, and a security uncertainty register.
- After implementation, verify effective runtime configuration and failure paths, run applicable scans/tests, and report `SEVERITY | file:line | class | risk | fix` with evidence.
- The AI does not accept risk. Humans may accept it only through an owned, justified, compensating, expiring exception. Unresolved CRITICAL/HIGH findings block implementation or release.
- Treat CI, identities, artifacts, dependencies, backups, consoles, Kafka ACLs, DB roles/RLS, and observability data as production attack surfaces.

## 1. Threat Surface

Exposed management planes (Keycloak admin, Kafka UI, MinIO console, Grafana, actuators, pprof); secrets in git/images/CI logs; container escape/privilege escalation; cross-service lateral movement (shared DB users, flat networks); supply chain (base images, actions, charts); CI as an attack vector (runners with prod credentials); backup exfiltration.

## 2. Infrastructure Vulnerability Classes (watchlist)

| Class | Where it bites | Check |
|-------|---------------|-------|
| **Exposed management planes** | Keycloak `/admin`, Redpanda Console/AKHQ, MinIO console, Grafana, Prometheus, Schema Registry | none internet-reachable; authn on all (no anonymous Grafana); local compose binds `127.0.0.1` (already the repo pattern — keep it) |
| **Secrets in artifacts** | compose env, Dockerfiles, image layers, CI logs, tf state | gitleaks + history scan; `.env` gitignored (only `.env.example` committed); tf state encrypted backend; CI masks secrets |
| **Container hardening** | root containers, writable FS, privileged mode | non-root UID, `readOnlyRootFilesystem`, no `privileged`/`CAP_SYS_ADMIN`, no docker.sock mounts |
| **K8s RBAC/network** | default SA tokens, flat pod network | SA per workload with minimal RBAC, `automountServiceAccountToken: false` where unused; NetworkPolicies mirror the allowed-calls table (commerce→finance yes; commerce→customer-db NO) |
| **Public object storage** | MinIO/S3 `hawk-events` archive | bucket private, SSE on, no public policies; presigned URLs short-lived if ever used |
| **DB exposure & privilege** | Postgres superuser/owner reuse, BYPASSRLS, 0.0.0.0 binds | runtime roles least-privilege, no `BYPASSRLS` or tenant-table ownership; `FORCE ROW LEVEL SECURITY` if ownership cannot be separated; no public DB ports; TLS |
| **Kafka security** | PLAINTEXT listeners, no ACLs, auto-create topics | prod: SASL/mTLS + per-service ACLs (esp. the restricted `customer.contact_channels_changed` topic), `auto.create.topics.enable=false` |
| **Keycloak hardening** | admin exposure, weak realm config | admin console network-restricted; realm import reviewed (PKCE-only, rotation on, no test users/clients in prod import) |
| **Supply chain** | unpinned images/actions/charts | digests pinned; GH Actions pinned to SHA; Trivy/Grype gate; SBOM per image; cosign verify in deploy |
| **CI as attacker** | PR-triggered workflows with secrets | fork PRs get no secrets; prod credentials only on protected branches/environments with review gates; runner isolation |

## 3. Hawk-Specific Enforcement Checks

- [ ] **DB user matrix:** each service authenticates with its own runtime role; cross-service DB access physically denied. Migration/owner role is separate and never used by the app; runtime role has neither `BYPASSRLS` nor tenant-table ownership; FORCE RLS and cross-tenant negatives cover exceptions
- [ ] **Workload identity:** every sanctioned service call and Kafka producer/consumer uses a distinct authenticated principal with least-privilege audience/ACL; network location and gateway-added headers are not credentials
- [ ] **Kafka ACL matrix mirrors the contracts matrix:** each service principal can produce/consume exactly its declared topics; archiver is consume-only-everything + write-nothing; `*.dlq` restricted to owner + ops
- [ ] **Restricted topic:** `customer.contact_channels_changed` — produce: customer service only; consume: notifications only; verified in ACL config, not just convention
- [ ] **Gateway is the only app ingress:** services have no public Ingress/LoadBalancer of their own; actuator/pprof ports not exposed beyond the mesh/scrape network
- [ ] **Nonce/rate-limit Redis:** requirepass set (compose already does), no public exposure, fail-closed semantics preserved by deployment (Redis outage must not silently disable nonce checks — alert exists)
- [ ] **Observability privacy:** Loki/Tempo retention configured; log pipeline PII scrubbing verified by sampled query; Grafana viewers scoped (dashboards can leak PII too)
- [ ] **Backups:** encrypted at rest + in transit, access-logged, restore-tested; backup credentials distinct from runtime credentials

## 4. Greppable / Scannable Alert Patterns

| Pattern | Severity | Why |
|---------|----------|-----|
| `password\|secret\|api[_-]?key` literal values in compose/helm/tf (not var refs) | **CRITICAL** | committed secret |
| `privileged: true` / `hostNetwork: true` / docker.sock volume | **BLOCK** | escape vector |
| `runAsUser: 0` or no `securityContext` on new workloads | HIGH | root container |
| image tags `:latest` or unpinned action versions (`@main`) | HIGH | supply chain |
| `0.0.0.0:` port bindings in local compose for DBs/brokers | WARN | repo convention is 127.0.0.1 |
| `allow_anonymous\|auth.enabled: false` in any chart values | **BLOCK** | open plane |
| `BYPASSRLS\|SUPERUSER` in migration/user SQL for service roles | **BLOCK** | tenancy bypass |
| `auto.create.topics.enable=true` (prod values) | HIGH | topic sprawl bypasses ACL review |
| K8s Secret manifests with inline base64 data committed | **CRITICAL** | secret in git |
| `management.endpoints.web.exposure.include: "*"` in any values file | **BLOCK** | actuator exposure |
| Terraform: `acl = "public-read"` / missing SSE on buckets | **BLOCK** | data exposure |
| NetworkPolicy absent for a new namespace/workload | WARN | flat network |

## 5. Verification Commands

```bash
gitleaks detect --source . --log-opts="--all"          # includes history
trivy config .                                          # IaC misconfig scan (compose/k8s/tf)
trivy image <image>                                     # CVEs — no criticals
checkov -d infra/                                       # or kics: IaC policy scan
kubectl auth can-i --list --as=system:serviceaccount:<ns>:<sa>   # RBAC review per SA
# DB privilege audit:
psql -c "\du+"                                          # no unexpected SUPERUSER/BYPASSRLS
psql -U commerce_user -h finance-db -c "select 1"       # must FAIL
# Kafka ACLs:
kafka-acls --list                                        # matches the contracts matrix
# Edge headers/TLS:
curl -sI https://<gateway-host> | grep -iE "strict-transport|content-security"
cosign verify <image>                                    # signed images in deploy path
```

## 6. Drills (scheduled, not aspirational)

- Secret-leak fire drill: plant a canary secret → confirm gitleaks/CI catches → rotation runbook exercised
- Restore-from-backup with integrity verification (quarterly, alternating Postgres/Keycloak)
- "Revoked device/staff" propagation timing measured end-to-end (gateway cache → enforcement)
- Tabletop: stolen POS tablet — enumerate what the attacker gets (should be: encrypted DB, revocable device key, nothing else) and how fast revocation lands

## 7. Verdict Format

`SEVERITY | resource/file:line | class | one-line risk | required fix` — CRITICAL: block + rotate + history check; HIGH: block merge; MEDIUM: ticket with owner+deadline; LOW: advisory. Suppressions require justification in `SECURITY_EXCEPTIONS.md` with expiry. Application-layer findings discovered here (e.g., a service exposing actuators by config) are filed against the owning service profile with this review as evidence.

## 8. Sources

- **CIS Benchmarks** — Docker, Kubernetes, PostgreSQL (cisecurity.org)
- **Kubernetes hardening:** NSA/CISA Kubernetes Hardening Guide; kubernetes.io security docs; Pod Security Standards
- **Trivy / Checkov / KICS** docs (IaC + image scanning); **gitleaks** — github.com/gitleaks/gitleaks
- **SLSA** — slsa.dev; **Sigstore/cosign** — sigstore.dev; GitHub Actions security hardening guide
- **Confluent/Kafka security docs** (SASL, ACLs); **PostgreSQL docs** (roles, RLS, pg_hba)
- **Keycloak hardening guide** — keycloak.org/docs (production, admin console isolation)
- **OWASP Kubernetes Top 10**; Google SRE Book ch. on security-reliability intersection
- **OWASP Top 10:2025** and current software supply-chain guidance; map CI/artifact failures to versioned controls where applicable
