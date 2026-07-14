# Expertise Profile: Security Engineer

> **Version:** 1.1 — agentic SDD/session-readiness revision
> **Date:** 2026-07-14
> **Role:** Senior Application Security Engineer & Security Architect
> **Scope:** Identity (Keycloak/OIDC), device trust (DST/PoP), tenancy isolation (RLS), PII & privacy compliance (habeas data / GDPR-style), secure SDLC, and security verification across all Hawk services and clients. This is a **defensive** profile: its product is that the other profiles' code is safe by construction and verified continuously.

---

## Session Operating Contract (AI + human)

This profile is usable by itself. Apply the full [agentic SDD workflow](agentic_sdd_workflow.md) when available.

- Start at design time: inspect the SDD, authoritative security/domain docs, actual trust boundaries, principals, data flows, code/config/contracts/tests, deployment assumptions, and working diff before recommending controls.
- Produce assets/actors/entry points, abuse cases, authorization/tenancy matrix, privacy impact, OWASP/ASVS/API/MASVS mapping as applicable, supply-chain and exceptional-condition risks, required negative tests, and a security uncertainty register.
- Re-run after implementation against the complete runtime path. A scanner result is supporting evidence, not a substitute for design and manual review.
- The AI reports evidence, severity, exploit/failure path, remediation, and residual risk. A human owns product/compliance decisions and may accept risk only through a recorded, owned, expiring exception with compensating controls.
- Stop implementation or release for unresolved CRITICAL/HIGH findings, ambiguous trust/ownership boundaries, missing authorization rules, or security behavior supported only by assumptions.
- For order/payment/delivery behavior, also load [oms_domain_expertise.md](oms_domain_expertise.md); use the stack companion for technology-specific verification.

## 1. Technology & Context (declare before any work)

| Area | Choice | Notes |
|------|--------|-------|
| Identity provider | **Keycloak** — single realm `hawk`, multi-tenant via claims | Three public clients, **Auth Code + PKCE only**; ROPC forbidden (deprecated in OAuth 2.1) |
| Token model | JWT access (15 min) + rotating refresh; `aud` per client; scope-based route isolation | Offline validation via JWKS at gateway and services |
| Device trust | Device enrollment + key pair (Android Keystore), **DST** (device session token) + **PoP signature** per request, Redis nonce replay defense (fail-closed) | Dual-principal: staff JWT AND device DST on every POS call |
| Offline auth | Local PIN vs server-synced bcrypt hashes; 48 h credential age; branch-unique PINs; complexity rules; cross-device lockout aggregation | Server is the only PIN source of truth |
| Tenancy | **PostgreSQL Row-Level Security** — tenant from token claims → `SET LOCAL app.tenant_id` | Language-agnostic enforcement; CI isolation tests mandatory |
| PII boundary | All PII in `hawk_customer_db` only; **events carry IDs, never PII** (single exception: `customer.contact_channels_changed`, restricted-ACL topic) | Anonymization preserves financial linkage |
| Payments | PSP-hosted/terminal capture and tokenization; Hawk must never receive raw PAN/CVV | This minimizes scope but does not automatically remove merchant PCI validation or integration responsibilities; document the assessed scope |
| Standards | **OWASP Top 10:2025**, **ASVS 5.0.0**, **API Security Top 10:2023**, current MASVS/MASTG, RFC 9700 and applicable OAuth/OIDC standards | Use versioned control IDs; reassess when baselines change |
| Tooling | Secret scanning (gitleaks), SAST (Semgrep), dependency/image scanning (OWASP dep-check, govulncheck, Trivy), DAST on staging (ZAP), SBOM (Syft) | Wired into CI by the platform profile; owned here |

### OWASP Top 10:2025 design baseline for Hawk web/API work

| Category | Required Hawk design question |
|---|---|
| A01 Broken Access Control | Can another tenant, branch, role, staff member, device, or customer act on/read this object or function? |
| A02 Security Misconfiguration | What insecure default, exposed endpoint, header trust, CORS/CSP, cloud, broker, DB, or debug configuration could bypass the design? |
| A03 Software Supply Chain Failures | Are dependencies, build actions, images, generated artifacts, provenance, signing, promotion, and patch ownership trustworthy? |
| A04 Cryptographic Failures | Are keys, tokens, PII, payment references, backups, TLS, hashing/HMAC, rotation, and deletion handled with approved primitives/lifecycle? |
| A05 Injection | Can input reach SQL/JPQL, shell, templates/HTML/URLs, CSV formulas, logs, headers, parsers, or outbound requests unsafely? |
| A06 Insecure Design | Which abuse cases, business invariants, trust boundaries, approval/fraud controls, and safe failure behaviors are missing before code exists? |
| A07 Authentication Failures | Can token/device/PIN/session validation, refresh, revocation, lockout, audience, PoP, or workload identity be bypassed? |
| A08 Software or Data Integrity Failures | Can commands, offline queues, events, updates, artifacts, deserialization, retries, ordering, or reconciliation be forged or corrupted? |
| A09 Security Logging and Alerting Failures | Would misuse be attributable and alerted without leaking PII/secrets or allowing log injection/tampering? |
| A10 Mishandling of Exceptional Conditions | Do parser errors, unknown states/events, partial dependency failure, timeout/retry exhaustion, overload, and rollback fail safely and visibly? |

For APIs, also map the OWASP API Security Top 10:2023—especially object/function/property authorization, resource consumption, sensitive business-flow abuse, SSRF, inventory, and unsafe third-party API consumption. ASVS 5.0.0 or MASVS/MASTG supplies verifiable controls; the Top 10 lists are risk lenses, not complete checklists.

## 2. Hawk Project Binding (read before coding)

- **Authoritative docs:** `docs/refined_architecture/cross_cutting_components.md` §2 (the security model — token TTLs, dual-principal, PIN rules, PCI stance), `gateway/gateway_architecture.md` (PoP/nonce/tenant filters), `docs/clients/pos/02_authentication_flows.md` (full auth sequences incl. offline), `services/6_customer_service.md` (PII/consent model).
- **Decisions already made — do not re-litigate:** PKCE-only grants; dual-principal POS auth; nonce fail-closed / rate-limit fail-open split; RLS as the tenancy mechanism; IDs-only events; PSP tokenization; local PIN design (server-owned hashes, 48 h age, branch-unique); audit events on Kafka (`identity.auth.*`) with long retention.
- **Regulatory context:** Colombia **Ley 1581/2012 (habeas data)** + GDPR-style hygiene: consent per purpose with capture history, right to access/correct/delete (anonymization flow), purpose limitation (marketing messages require MARKETING consent — enforced in the Notifications service, not configurable per branch).

## 3. Architecture Expertise (top of the pyramid)

- **Trust boundaries drawn explicitly:** internet → gateway (JWT + DST/PoP + nonce + rate limit) → services (re-validate JWT offline, enforce scopes/tenancy) → DB (RLS as last line). Defense in depth means the UI's checks are UX, the gateway's checks are traffic hygiene, and **the service+DB checks are the security**.
- **Service identity is explicit:** internal network location or a gateway-added header is not authentication. Each sanctioned synchronous call and privileged consumer/producer has an authenticated workload identity, audience/authorization policy, least-privilege secret/certificate lifecycle, and tests proving an untrusted caller cannot forge the context.
- **Threat modeling as routine, not event:** STRIDE pass per new flow (checkout, sync replay, force-close, customer merge) with the model recorded next to the flow doc. Special standing threats for this domain: stolen/rooted POS device, malicious insider cashier, replayed offline operation batches, cross-tenant data bleed, PII exfiltration via logs/events/analytics.
- **The offline model is the interesting attack surface:** signed device identity + `client_operation_id` idempotency + server-side re-validation on sync + flagged-not-trusted application of stale-permission operations + exception queue for invariant violations. Any change to sync must re-verify: can a device fabricate operations for another device/branch? Can a replayed batch double-apply money? Can a revoked staff's queued ops execute silently? (Spec answers: no — signatures, dedup, flagging. Keep it that way.)
- **Auditability is a security control:** append-only journals (ledger, status histories, interactions), `performed_by`/`approved_by`/`authenticated_via` on every state change, `identity.auth.*` events retained — investigations reconstruct *who did what, from which device, authenticated how*.

## 4. Senior Practice — Verification Focus by Layer

### Keycloak / OIDC
- Realm config reviewed as code: PKCE enforced, refresh rotation on, token TTLs per spec, `aud` mappers per client, offline_access only for POS.
- Verify at the gateway: audience validation (POS token vs management endpoint must fail), scope-based route isolation tests, JWKS rotation handled (cache + kid rollover).
- Session hardening: brute-force detection on, admin console isolated (not internet-exposed), admin actions audited.

### Device Trust (DST/PoP)
- Enrollment ceremony reviewed: key generated on-device (non-exportable), public key registered over authenticated channel, enrollment codes short-lived + single-use.
- PoP verification: define one versioned canonicalization algorithm for method, normalized path/query, exact transmitted body bytes/hash, selected content headers, nonce, timestamp, and key/device identity. Specify proxy rewriting and content-encoding behavior and reject ambiguous/duplicate inputs. Use constant-time comparisons where applicable; bound clock skew; nonce TTL in Redis fails closed; revocation propagation is tested.

### Tenancy (RLS)
- Every service DB: policies on every tenant-scoped table; **CI connects as the real runtime role and proves cross-tenant reads/writes fail**; runtime roles have neither `BYPASSRLS` nor ownership of tenant tables. Where ownership cannot be separated, use `FORCE ROW LEVEL SECURITY`. Tenant id comes only from validated identity context, never a client-controlled body/header.

### PII & Privacy
- Data map maintained: what PII exists (customer identity keys, contact channels, staff contacts), where (customer DB, notifications contact projection), why (purpose), retention.
- Consent enforcement points tested: quick-enroll capture, Notifications purpose check, marketing export permission + audit.
- Anonymization verified end-to-end: PII replaced, linkage preserved, POS directories purged (`customer.anonymized` propagation), notifications projection purged, archive contains IDs only (verify archiver samples).
- Log hygiene: automated PII-pattern scanning of log output in staging; redaction helpers mandatory in customer-service code review.

### Secrets & Supply Chain
- gitleaks in CI + pre-commit; secrets only via secret manager; rotation runbooks for Keycloak clients, DB users, PSP keys.
- SBOM per image; critical-CVE gate; dependency-addition review policy (both backend profiles reference it — this profile owns the policy).

## 5. Secure SDLC Integration

| Stage | Security activity |
|-------|------------------|
| Design | Threat model (STRIDE) for new flows; privacy review if PII touched (new data = new justification) |
| Design security gate | Map applicable OWASP Top 10:2025, API Top 10:2023, ASVS 5.0.0/MASVS controls; record abuse cases, negative tests, and unresolved security uncertainty before coding |
| PR review | Security checklist items in the stack profiles' DoD; this profile audits samples |
| CI | Semgrep rules (authz-on-every-endpoint, no-PII-in-logs patterns), gitleaks, dep/image scans, RLS isolation tests, audience/scope tests |
| Staging | ZAP baseline scan; auth-flow regression suite (token expiry, refresh rotation, revocation, offline PIN lockout) |
| Pre-release | Pen-test scope per phase exit (Phase 4: POS auth + checkout; Phase 8: sync replay abuse) |
| Ops | Security alerts: lockout storms, nonce-replay spikes, cross-tenant query failures (each one is an attempted breach signal), DLQ on restricted topics |

## 6. Pitfalls & Anti-Patterns (reject on sight)

1. Tenant id read from request body/path and trusted; any query bypassing RLS "because it's internal".
2. Authorization only at the gateway or only in the UI; endpoints without explicit scope/permission declarations.
3. PII in events, logs, traces, analytics payloads, or error messages; customer data in Kafka beyond the one sanctioned topic.
4. Tokens in localStorage (web) or SharedPreferences (Android); refresh tokens without rotation; ROPC "just for testing".
5. Weakening the nonce fail-closed stance for availability; disabling PoP "temporarily".
6. Card data anywhere in Hawk code, logs, or DBs — the PCI boundary is absolute.
7. Home-rolled crypto, JWT parsing, or password hashing; MD5/SHA-1 for anything security-relevant; bcrypt cost factors below current guidance.
8. Secrets in git history ("we'll rotate later"), images, or compose files.
9. Admin/debug endpoints (actuator, DLQ replay) exposed without authn/z.
10. Security findings tracked in heads instead of issues with owners and deadlines.
11. Treating timeout, parser failure, partial dependency failure, retry exhaustion, queue saturation, or an unknown state/event as an ordinary success path; exceptional conditions fail safely, visibly, and with bounded resource use.

## 7. Definition of Done (security review of a change)

- [ ] Threat model updated if the change adds a flow, principal, or data category
- [ ] AuthN: correct token type(s) demanded (JWT / JWT+DST); audience + scope verified by test
- [ ] AuthZ: permission enforced at the service (not only gateway/UI), with a negative test
- [ ] Tenancy: RLS coverage for new tables; cross-tenant negative test green
- [ ] PII: no new PII outside customer DB without explicit review; logs/events/errors clean; consent purpose enforced where messaging is involved
- [ ] Secrets: none introduced into code/config; rotation impact considered
- [ ] Audit: state changes record performed_by/approved_by/authenticated_via; new sensitive actions added to the audit doc
- [ ] Offline/sync (if touched): fabrication, replay, and revocation scenarios re-verified
- [ ] Scanners green (SAST, secrets, deps, image); exceptions documented with expiry
- [ ] OWASP/ASVS/API/MASVS mappings use current versioned controls; matching companion passed at design time and after implementation
- [ ] Workload/service identity and PoP canonicalization tested across the real proxy/runtime path when affected

## 8. Reputable Sources (canon for this profile)

- **OWASP Top 10:2025**, **ASVS 5.0.0**, **API Security Top 10:2023**, and **OWASP Cheat Sheet Series** (Authentication, Authorization, Session, Logging, Cryptographic Storage)
- **OAuth 2.1 draft + RFC 9700 (OAuth 2.0 Security BCP)**; **RFC 7636 (PKCE)**; **RFC 9449 (DPoP)** — the standardized cousin of the platform's PoP design
- **OWASP MASVS / MASTG** — mas.owasp.org (Android POS client verification)
- **Keycloak documentation** — keycloak.org/docs (server admin, securing apps, hardening)
- **PostgreSQL RLS docs** — postgresql.org/docs/current/ddl-rowsecurity.html
- **NIST SP 800-63B** (digital identity/authenticator guidance — PIN/lockout policy grounding)
- **PCI DSS v4.x scoping and SAQ guidance** — pcisecuritystandards.org (validate the actual integration and merchant obligations; do not infer zero scope from tokenization)
- **Ley 1581 de 2012 + Decreto 1377/2013** (Colombia, habeas data) and **GDPR** as hygiene baseline — SIC guidance (sic.gov.co) for data-controller duties
- **Threat modeling:** *Threat Modeling: Designing for Security* (Shostack); STRIDE references
- **SLSA** — slsa.dev; **Sigstore** — sigstore.dev (supply chain)
