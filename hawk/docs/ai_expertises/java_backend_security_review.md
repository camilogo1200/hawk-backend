# Security Review Companion: Java Backend (Spring)

> **Version:** 1.1 — **Date:** 2026-07-14 — agentic design-preflight and post-implementation revision
> **Mode:** REVIEW / VERIFY / ENFORCE — audit-mode counterpart of [java_backend_expertise.md](java_backend_expertise.md). Rolls up to [security_expertise.md](security_expertise.md).
> **Use:** run against any change in `hawk-identity-platform`, `hawk-commerce`, `hawk-finance`, `hawk-fulfillment`, the gateway, and shared starters. Verdict format in §7.

---

## Session Operating Contract (AI + human)

This companion is usable by itself and has two mandatory passes: **design-time preflight** before implementation and **post-implementation audit** before completion. Follow [agentic_sdd_workflow.md](agentic_sdd_workflow.md) when available.

- Inspect the SDD, authoritative documents, trust/data flow, current runtime path, contracts, dependencies, configuration, tests, and diff; do not review an isolated snippet as the whole security boundary.
- At design time, produce abuse cases, OWASP Top 10:2025 / API Top 10:2023 / ASVS 5.0.0 mappings as applicable, required controls/negative tests, and a security uncertainty register.
- After implementation, verify controls and failure paths, run applicable commands/tests, and report `SEVERITY | file:line | class | risk | fix` with evidence.
- The AI does not accept risk. Humans may accept it only through an owned, justified, compensating, expiring exception. Unresolved CRITICAL/HIGH findings block implementation or release.
- For OMS changes, include replay/reordering, stale balance/projection, override abuse, idempotency, reconciliation, and cross-tenant/branch object authorization.

## 1. Threat Surface

Money paths (checkout, refunds, BFD/session gates), approval workflows, the gateway's custom filters (PoP/nonce/tenant), JPA over financial data, Kafka consumption, PSP integration (token handling), Keycloak resource-server config. The Java services hold the money; the attacker's goal is unauthorized money movement or cross-tenant reads.

## 2. Ecosystem Vulnerability Classes (CVE watchlist)

| Class | Where it bites | Check |
|-------|---------------|-------|
| **Deserialization RCE** | Java native serialization, Jackson polymorphic typing | no `ObjectInputStream` on external data; **no `@JsonTypeInfo`/default typing enabled** on external DTOs |
| **Log injection / Log4Shell-class** | logging frameworks + JNDI | Logback per Boot default; no user input in log *format* strings; no JNDI lookups; keep logging deps patched |
| **SpEL/OGNL injection (Spring4Shell-class)** | SpEL evaluated with user input, data binding to unexpected fields | no dynamic SpEL from input; DTOs (records) not entities as `@RequestBody` — mass-assignment guard |
| **SQLi/JPQL injection** | string-concatenated JPQL/native queries | parameters only (`:param`); `Sprintf`-style query building = BLOCK |
| **XXE** | XML parsing (receipts? imports?) | any XML parser: external entities disabled explicitly |
| **SSRF** | outbound HTTP with user-influenced URLs (webhooks, asset fetch) | allow-lists; block metadata IPs; PSP endpoints pinned to config |
| **Path traversal / Zip Slip** | CSV import, file exports | sanitize names; no user paths on disk |
| **Actuator exposure** | Spring Boot actuators | only `health` (+scoped `prometheus`) exposed; `env`, `heapdump`, `threaddump`, `loggers` never public — heapdump exposed = CRITICAL |
| **CORS/CSRF misconfig** | gateway/API | CORS origins explicit (no `*` with credentials); stateless JWT APIs: CSRF disabled *because* no cookies — verify no cookie-based auth crept in |
| **Dependency CVEs** | Boot 4 early ecosystem | OWASP dependency-check/Snyk gate; watch spring-security advisories (spring.io/security) |

## 3. AuthN/AuthZ Checks (per endpoint/listener)

- [ ] Every route declared in the security config with explicit authority/scope — no `permitAll` beyond the documented public set; a new endpoint without an auth rule = BLOCK (default-deny asserted by test)
- [ ] `aud` validation per client type; POS-scoped routes require `pos` scope, management `management` (cross-audience negative tests exist)
- [ ] Method security (`@PreAuthorize`) on sensitive application services (approvals, force-close, overrides) — controller-only checks are insufficient (event/scheduler entry paths)
- [ ] **Object-level authorization (BOLA/IDOR):** every `findById` from a request verifies tenant + branch scope — id-guessing across branches must fail; RLS/tenancy filter active on the entity's table
- [ ] Approval semantics: approver ≠ requester enforced server-side; approval id single-use; expired approvals unusable
- [ ] Gateway PoP uses one versioned canonicalization for method, normalized path/query, exact body bytes/hash, selected headers, nonce, timestamp, and key/device; ambiguous/duplicate inputs and proxy rewrites are tested; nonce Redis check **fails closed** and DST revocation propagation is measured
- [ ] Internal synchronous calls use authenticated workload identity and explicit audience/authorization; client-supplied or gateway-style identity headers cannot be forged by direct service access
- [ ] Kafka listeners never trust envelope `performed_by` for authorization decisions — it's audit data

## 4. Data & Money Protection Checks

- [ ] No PII in logs/traces/events (MDC carries IDs only); exception messages to clients are generic (problem-details), stack traces never serialized out
- [ ] Money: `BigDecimal`/minor-units per convention; no float/double on amounts (grep); rounding centralized
- [ ] PSP boundary: only approved provider references/display metadata are persisted; grep for PAN-like handling (`cardNumber`, `cvv`, `pan`) = CRITICAL. Tokenization minimizes PCI scope but the assessed integration/merchant obligations are documented
- [ ] Idempotency keys enforced on POS-facing writes (replay of a checkout must not double-charge — test exists)
- [ ] Ledger/append-only tables: no `UPDATE`/`DELETE` repository methods on journal/status-history entities (grep for setters/save-after-mutate on them)
- [ ] Outbox payloads reviewed: same PII rules as events (they ARE the events)

## 5. Greppable Alert Patterns

| Pattern | Severity | Why |
|---------|----------|-----|
| `createNativeQuery(".*" \+` / string-concat JPQL | **BLOCK** | SQLi |
| `enableDefaultTyping\|@JsonTypeInfo` on external DTOs | **BLOCK** | deser RCE |
| `new ObjectInputStream` on request/message data | **BLOCK** | deser RCE |
| `permitAll()` outside the documented public routes | **BLOCK** | auth bypass |
| `@RequestBody\s+\w*Entity` (JPA entity as request body) | **BLOCK** | mass assignment |
| `management.endpoints.web.exposure.include=\*` | **BLOCK** | actuator exposure |
| `setAllowedOrigins(List.of("\*"))` with credentials | **BLOCK** | CORS |
| `double\|float` in money-related classes | **BLOCK** | money corruption |
| `Random(` in token/id-secret contexts (not `SecureRandom`) | **BLOCK** | predictable secrets |
| `@PreAuthorize` absent on approval/override/force-close services | HIGH | authz gap |
| `printStackTrace\|e.getMessage()` returned to client | WARN | info disclosure |
| `TrustAllStrategy\|NoopHostnameVerifier` | **BLOCK** (prod) | TLS bypass |
| `@Transactional` method containing RestClient/PSP call | HIGH | pool exhaustion + broken compensation (also a reliability rule) |
| `System.out.println` / logging raw request bodies | WARN | PII leak channel |

## 6. Verification Commands

```bash
./gradlew dependencyCheckAnalyze          # OWASP dep-check — no criticals
semgrep --config p/java --config p/spring # SAST baseline
gitleaks detect --source .
./gradlew test --tests "*SecurityConfig*" --tests "*TenancyIsolation*" --tests "*AudienceValidation*"
# ArchUnit security rules: default-deny route coverage, no-entity-as-DTO, append-only repos
./gradlew test --tests "*ArchSecurity*"
curl -s localhost:8080/actuator | jq      # verify exposure set on a running instance
```

## 7. Verdict Format

`SEVERITY | file:line | class | one-line risk | required fix` — severities and actions identical to the Go companion (§7 there): CRITICAL/HIGH block merge; MEDIUM ticketed with owner+deadline; LOW advisory. Suppressions need inline justification + `SECURITY_EXCEPTIONS.md` entry with expiry.

## 8. Sources

- **Spring Security reference** + **spring.io/security** (advisory feed — subscribe)
- **OWASP Cheat Sheets:** Java, Deserialization, SQL Injection Prevention, REST Security, Mass Assignment
- **OWASP Top 10:2025, ASVS 5.0.0, API Security Top 10:2023** (BOLA is API1 — cite versioned controls)
- **Jackson security notes** — github.com/FasterXML/jackson-databind (polymorphic typing advisories)
- **Semgrep Spring rulesets** — semgrep.dev/p/spring; **Find Security Bugs** — find-sec-bugs.github.io
- osv.dev / GitHub Advisory DB (Maven ecosystem); NVD for Boot/Framework CVE tracking
