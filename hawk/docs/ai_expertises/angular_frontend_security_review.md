# Security Review Companion: Angular Frontend

> **Version:** 1.1 — **Date:** 2026-07-14 — agentic design-preflight and post-implementation revision
> **Mode:** REVIEW / VERIFY / ENFORCE — audit-mode counterpart of [angular_frontend_expertise.md](angular_frontend_expertise.md). Rolls up to [security_expertise.md](security_expertise.md).
> **Use:** run against any change in the web apps (if Angular is the chosen stack). Prime directive unchanged: **the browser is enemy territory — UI checks are UX, the API is the enforcement.** Verdict format in §7.

---

## Session Operating Contract (AI + human)

This companion is usable by itself and has two mandatory passes: **design-time preflight** before implementation and **post-implementation audit** before completion. Follow [agentic_sdd_workflow.md](agentic_sdd_workflow.md) when available.

- Inspect the SDD, browser/API trust flow, current routes/components/query/auth code, response schemas, dependencies, tests, edge headers, and diff; UI permission checks are never the enforcement boundary.
- At design time, produce abuse cases and OWASP Top 10:2025 / API Top 10:2023 / ASVS 5.0.0 mappings, required controls/negative tests, and a security uncertainty register.
- After implementation, verify controls and failure paths, run applicable checks, and report `SEVERITY | file:line | class | risk | fix` with evidence.
- The AI does not accept risk. Humans may accept it only through an owned, justified, compensating, expiring exception. Unresolved CRITICAL/HIGH findings block implementation or release.
- For OMS/CRM UI, test stored XSS, CSV/formula injection, BOLA via forced requests, stale version/authorization, unbounded exports, and exposure of PII or privileged errors.

## 1. Threat Surface

Same as the React companion (SPA tokens, XSS via user-entered CRM content, CSV import/export, npm supply chain, privileged admin actions, WebSocket handling) — plus Angular-specific escape hatches: `DomSanitizer.bypassSecurityTrust*`, `[innerHTML]`, direct DOM access via `ElementRef.nativeElement`.

## 2. Ecosystem Vulnerability Classes (CVE watchlist)

| Class | Where it bites | Check |
|-------|---------------|-------|
| **Sanitizer bypass** | `bypassSecurityTrustHtml/Url/ResourceUrl/Script/Style` | each usage individually justified + input provably trusted/sanitized (DOMPurify for HTML); unjustified bypass = BLOCK |
| **`[innerHTML]` XSS** | rendering rich text (activity notes, template previews) | Angular sanitizes `[innerHTML]` by default — the risk is bypassing, or sanitizer-stripped content pushed via `nativeElement.innerHTML` (unsanitized!) |
| **Direct DOM writes** | `ElementRef.nativeElement.innerHTML/outerHTML/insertAdjacentHTML` | bypasses Angular sanitization entirely — banned; use Renderer2/templates |
| **URL-based XSS / open redirect** | dynamic `href`, post-login `returnUrl` | scheme allow-list; relative-path allow-list for redirects |
| **Token theft** | tokens in localStorage | angular-auth-oidc-client configured for in-memory/session-limited storage; rotating refresh; localStorage token = BLOCK |
| **npm supply chain** | same as React | lockfile, audit/osv gate, dependency-addition review |
| **Template injection (server-side)** | not applicable to prebuilt SPA — but beware runtime-compiled templates | JIT/runtime template compilation from strings = BLOCK (also why AOT-only builds) |
| **CSV formula injection** | exports | `= + - @` guarded (verify backend or frontend actually does it) |
| **Zone/interceptor gaps** | auth interceptor scope | token attached only to Hawk API base URL, not third-party calls |
| **Clickjacking** | admin app framed | CSP `frame-ancestors 'none'` verified at the edge |
| **CSP/Trusted Types regression** | edge headers, UI/chart/editor libraries, bypass APIs | nonce/hash-based CSP tested on the deployed app; enforce Trusted Types where compatible; exceptions are narrow, owned, and expiring |

## 3. AuthN/AuthZ Checks

- [ ] OIDC: Auth Code + **PKCE** via angular-auth-oidc-client; no hand-rolled OAuth; silent renew + rotation; logout revokes + clears query caches
- [ ] Functional guards gate routes; menus hide by role — and every privileged action (force-close, override, anonymize, export) is re-verified by the API (UI-only enforcement found = HIGH, filed against the API too)
- [ ] Interceptor chain order verified: auth → correlation → error-envelope; token never logged by the error interceptor
- [ ] No secrets in `environment.ts`/bundle — everything there is public; grep for key-like values
- [ ] 401 handling: single-flight refresh, no retry storms against Keycloak
- [ ] Accepted auth ADR implemented: in-memory browser token or BFF cookie session. For cookies verify Secure/HttpOnly/SameSite, CSRF, and CORS; for browser tokens verify reload/tabs, logout/revocation, and XSS residual risk

## 4. Data Protection Checks

- [ ] PII only where the client spec allows; masked contacts in notification log payloads (verify API sends masked, UI doesn't unmask)
- [ ] No PII/tokens in console logs (prod build strips), error-reporter breadcrumbs, analytics, or route params (IDs only)
- [ ] Exports permission-gated + server-audited; WebSocket/SSE payloads treated as signals only — no content from the socket rendered, data re-fetched via authenticated HTTP
- [ ] Strict template type-checking ON (`strictTemplates`) — typed templates close data-shape confusion that becomes injection when combined with bypasses

## 5. Greppable Alert Patterns

| Pattern | Severity | Why |
|---------|----------|-----|
| `bypassSecurityTrust` (any variant) without adjacent justification comment + sanitization | **BLOCK** | XSS |
| `nativeElement\.(innerHTML\|outerHTML\|insertAdjacentHTML)` | **BLOCK** | unsanitized DOM write |
| `localStorage\.\|sessionStorage\.` with `token\|jwt\|auth` keys | **BLOCK** | token theft |
| `eval(\|new Function(` | **BLOCK** | code injection |
| `[src]\|[href]` bound to unvalidated dynamic values | HIGH | URL XSS / redirect |
| `HttpClient` usage outside `shared/api` | WARN | bypasses auth/error boundary |
| `as any` on API responses (skips zod parse) | WARN | trust-boundary bypass |
| `environment.` values that look like secrets | **BLOCK** | bundled secret |
| runtime `Compiler`/JIT template construction from strings | **BLOCK** | template injection |
| eslint-disable on `@angular-eslint` security-adjacent rules | WARN | suppressed findings |
| new dependency without PR justification | WARN | supply chain |

## 6. Verification Commands

```bash
npm audit --omit=dev --audit-level=high     # or osv-scanner --lockfile package-lock.json
npx ng lint                                  # angular-eslint incl. template rules
gitleaks detect --source .
grep -rn "bypassSecurityTrust\|nativeElement\.\(inner\|outer\)HTML\|localStorage" src/
# Build must be AOT (default) — verify no JIT flags:
grep -rn "JitCompiler\|COMPILER_OPTIONS" src/ angular.json
# Headers at the edge:
curl -sI https://<app-host> | grep -iE "content-security-policy|frame-ancestors|x-content-type"
# Playwright security journeys: expired-token refresh, guard-hidden routes force API 403
npx playwright test --grep @security
```

## 7. Verdict Format

`SEVERITY | file:line | class | one-line risk | required fix` — CRITICAL/HIGH block merge; MEDIUM ticketed with owner+deadline; LOW advisory. "UI hides it but API allows it" findings are filed **HIGH against the backend** with this review as evidence. Suppressions: inline justification + `SECURITY_EXCEPTIONS.md` entry with expiry.

## 8. Sources

- **Angular Security Guide** — angular.dev/best-practices/security (sanitization model, trusted types, bypass APIs)
- **OWASP Cheat Sheets:** XSS Prevention, DOM-based XSS, CSV Injection, OAuth 2.0 for SPAs
- **OWASP Top 10:2025, ASVS 5.0.0, API Security Top 10:2023** — use versioned controls in findings
- **DOMPurify** — github.com/cure53/DOMPurify (when sanitized HTML rendering is genuinely required)
- **OAuth 2.0 for Browser-Based Apps (IETF BCP)**; angular-auth-oidc-client docs
- **Trusted Types** — web.dev/trusted-types (Angular supports TT — enable via CSP when the UI kit allows)
- osv.dev / GitHub Advisory DB (npm); Socket.dev supply-chain research
