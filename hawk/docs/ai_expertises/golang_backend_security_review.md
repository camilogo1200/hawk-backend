# Security Review Companion: Golang Backend

> **Version:** 1.1 — **Date:** 2026-07-14 — agentic design-preflight and post-implementation revision
> **Mode:** REVIEW / VERIFY / ENFORCE — the audit-mode counterpart of [golang_backend_expertise.md](golang_backend_expertise.md). Rolls up to [security_expertise.md](security_expertise.md).
> **Use:** run this checklist against any Go change (or full service audit) in `hawk-customer`, `hawk-notifications`, `hawk-event-archiver`, `hawk-eda-go`, sync transport. Findings are reported with a severity verdict (see §7).

---

## Session Operating Contract (AI + human)

This companion is usable by itself and has two mandatory passes: **design-time preflight** before implementation and **post-implementation audit** before completion. Follow [agentic_sdd_workflow.md](agentic_sdd_workflow.md) when available.

- Inspect the SDD, authoritative documents, trust/data flow, current runtime path, contracts, dependencies, configuration, tests, and diff; do not review an isolated snippet as the whole security boundary.
- At design time, produce abuse cases, OWASP Top 10:2025 / API Top 10:2023 / ASVS 5.0.0 mappings as applicable, required controls/negative tests, and a security uncertainty register.
- After implementation, verify controls and failure paths, run applicable commands/tests, and report `SEVERITY | file:line | class | risk | fix` with evidence.
- The AI does not accept risk. Humans may accept it only through an owned, justified, compensating, expiring exception. Unresolved CRITICAL/HIGH findings block implementation or release.
- For OMS projections/sync transport, include duplicate/reordered events, idempotency, PII boundaries, reconciliation, and cross-tenant/branch object authorization.

## 1. Threat Surface (what Go code can get wrong here)

PII custody (customer service is the platform's PII vault), JWT/OIDC validation in middleware, RLS session variables, Kafka consumption of untrusted-ish payloads, S3 writes, HTTP handlers exposed via gateway, outbound calls to providers (SMTP/WhatsApp/FCM — SSRF surface).

## 2. Ecosystem Vulnerability Classes (CVE watchlist)

| Class | Where it bites in Go | Check |
|-------|---------------------|-------|
| **Path traversal / Zip Slip** | file handling, archive extraction, `filepath.Join` with user input | any user-controlled path → `filepath.Clean` + prefix check; no `..` reachable |
| **SSRF** | `http.Get(userURL)`, webhook/provider URLs | outbound URLs allow-listed; no user-controlled hosts; block link-local/metadata IPs (169.254.169.254) |
| **Template injection / XSS** | `text/template` used where `html/template` needed | server-rendered anything → `html/template` only |
| **SQL injection** | string-built SQL despite pgx | ONLY parameterized queries (`$1`); string concat/Sprintf into SQL = BLOCK |
| **ReDoS / resource exhaustion** | `regexp` is safe (RE2) but decompression bombs, unbounded `io.ReadAll`, missing `http.MaxBytesReader` | request body limits on every handler; `io.LimitReader` on external streams |
| **Deserialization pitfalls** | `encoding/gob` from untrusted sources, YAML custom unmarshalers | JSON only at trust boundaries; `DisallowUnknownFields` where strictness matters |
| **Integer/size abuse** | slice prealloc from user-supplied lengths | never `make([]T, userN)` unvalidated |
| **Crypto misuse** | `math/rand` for tokens, homemade compares | `crypto/rand` for anything secret; `subtle.ConstantTimeCompare` for MACs/tokens |
| **Goroutine/DoS** | goroutine-per-message unbounded, missing timeouts | server `ReadHeaderTimeout` (Slowloris), client `Timeout`, bounded worker pools |
| **Dependency CVEs** | transitive modules | `govulncheck` (call-graph aware) green; osv.dev / GitHub Advisory DB for the module set |

## 3. AuthN/AuthZ Checks (per handler/consumer)

- [ ] JWT middleware validates: signature (JWKS cached w/ rotation), `iss`, `aud`, `exp`, and **scope** for the route class — a missing `aud` check is BLOCK
- [ ] Tenant id derives from validated claims ONLY — grep for tenant read from body/query/header: BLOCK
- [ ] RLS: every request-scoped transaction executes `SET LOCAL app.tenant_id` from validated claims before queries; the actual runtime role has neither `BYPASSRLS` nor tenant-table ownership. Where ownership cannot be separated, `FORCE ROW LEVEL SECURITY` is enabled and negative-tested
- [ ] Kafka consumers treat envelope claims as data, not authority — a consumed event never elevates privileges
- [ ] Admin/ops endpoints (`/debug/pprof`, metrics, DLQ replay) not on the public listener — pprof exposed to internet = BLOCK

## 4. Data Protection Checks

- [ ] No PII in: logs (grep handlers/consumers for phone/email/name fields flowing into `slog` args), events (contract tests), error messages returned to clients, traces
- [ ] Identity values encrypted at rest; lookup uses a versioned **keyed HMAC/blind index**, not an unkeyed hash of low-entropy phone/email values; lookup/encryption keys are separate, secret-managed, rotatable, and never committed
- [ ] `customer.contact_channels_changed` producer/consumer only where sanctioned; topic ACL asserted in config
- [ ] S3/MinIO: bucket not public, server-side encryption on, archiver writes only (no read API added casually)

## 5. Greppable Alert Patterns

| Pattern (regex-ish) | Severity | Why |
|---------------------|----------|-----|
| `fmt.Sprintf(.*SELECT|INSERT|UPDATE|DELETE` into query calls | **BLOCK** | SQLi |
| `math/rand` in auth/token/id-secret contexts | **BLOCK** | predictable secrets |
| `InsecureSkipVerify:\s*true` | **BLOCK** (prod paths) | TLS bypass |
| `exec.Command(` with variable args from input | **BLOCK** | command injection |
| `http.ListenAndServe(` without server timeouts configured | WARN | Slowloris/DoS |
| `io.ReadAll(r.Body)` without `MaxBytesReader` | WARN | memory DoS |
| `text/template` in packages that render to browsers | WARN | XSS |
| `os.Getenv("` for secrets accessed far from main/config | WARN | secret sprawl |
| `context.Background()` inside request-path functions | WARN | cancellation bypass |
| `//nolint` on gosec/errcheck findings without justification comment | WARN | suppressed findings |
| `_ = someErr` / ignored error on state-changing calls | WARN→BLOCK if money/PII path | silent failure |
| `unsafe.` anywhere | WARN | justify or remove |

## 6. Verification Commands (run, don't trust)

```bash
govulncheck ./...                          # call-graph-aware CVE scan — must be clean
golangci-lint run --enable gosec           # gosec rules on
gitleaks detect --source .                 # secrets in tree/history
go test -race ./...                        # races are security bugs in auth caches
grep -rn "InsecureSkipVerify\|math/rand\|exec.Command" --include="*.go"
# RLS negative test suite (per service): cross-tenant read/write must fail
go test ./... -run TestRLSIsolation
```

## 7. Verdict Format (what this profile outputs)

Report findings as: `SEVERITY | file:line | class | one-line risk | required fix`.

| Severity | Meaning | Action |
|----------|---------|--------|
| **CRITICAL** | exploitable now (SQLi, auth bypass, PII leak, secret committed) | block merge, fix immediately, check history/rotation |
| **HIGH** | exploitable with conditions (missing aud check, SSRF-able URL) | block merge |
| **MEDIUM** | weakens defense-in-depth (missing limits, timeouts) | fix in PR or ticket with owner+deadline |
| **LOW/INFO** | hygiene, hardening advice | advisory |

False-positive suppressions require an inline justification comment + entry in the service's `SECURITY_EXCEPTIONS.md` with expiry.

## 8. Sources

- **gosec rules** — github.com/securego/gosec; **govulncheck / Go vuln DB** — vuln.go.dev
- **OWASP Go Secure Coding Practices** — github.com/OWASP/Go-SCP
- **osv.dev**, GitHub Advisory Database (Go ecosystem)
- Go blog: "Secure randomness in Go", `net/http` timeout guidance
- **OWASP Top 10:2025, ASVS 5.0.0, API Security Top 10:2023** — cite versioned control IDs in findings
