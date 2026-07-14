# Security Review Companion: React Frontend

> **Version:** 1.1 — **Date:** 2026-07-14 — agentic design-preflight and post-implementation revision
> **Mode:** REVIEW / VERIFY / ENFORCE — audit-mode counterpart of [react_frontend_expertise.md](react_frontend_expertise.md). Rolls up to [security_expertise.md](security_expertise.md).
> **Use:** run against any change in the Management/Back-Office web apps. Remember the prime directive: **the browser is enemy territory — every UI check is UX, the API is the enforcement.** Verdict format in §7.

---

## Session Operating Contract (AI + human)

This companion is usable by itself and has two mandatory passes: **design-time preflight** before implementation and **post-implementation audit** before completion. Follow [agentic_sdd_workflow.md](agentic_sdd_workflow.md) when available.

- Inspect the SDD, browser/API trust flow, current routes/components/query/auth code, response schemas, dependencies, tests, edge headers, and diff; UI permission checks are never the enforcement boundary.
- At design time, produce abuse cases and OWASP Top 10:2025 / API Top 10:2023 / ASVS 5.0.0 mappings, required controls/negative tests, and a security uncertainty register.
- After implementation, verify controls and failure paths, run applicable checks, and report `SEVERITY | file:line | class | risk | fix` with evidence.
- The AI does not accept risk. Humans may accept it only through an owned, justified, compensating, expiring exception. Unresolved CRITICAL/HIGH findings block implementation or release.
- For OMS/CRM UI, test stored XSS, CSV/formula injection, BOLA via forced requests, stale version/authorization, unbounded exports, and exposure of PII or privileged errors.

## 1. Threat Surface

Token handling in an SPA (OIDC PKCE), XSS (the frontend's #1 class), CRM screens rendering user-entered content (customer names, activity notes — stored-XSS vectors), CSV import/export, npm supply chain, role-gated UI over privileged APIs (force-close, overrides, exports), WebSocket/SSE handling.

## 2. Ecosystem Vulnerability Classes (CVE watchlist)

| Class | Where it bites | Check |
|-------|---------------|-------|
| **XSS via dangerouslySetInnerHTML** | rendering rich text, notification template previews | banned by default; if unavoidable → **DOMPurify** with strict config, reviewed individually |
| **URL-based XSS (`javascript:`)** | `href`/`src` from data (customer links, template variables) | scheme allow-list (`http/https/mailto/tel`) on any dynamic URL |
| **Stored XSS via API data** | activity notes, customer names, template content | React escapes by default — the risk is escaping *around* React (innerHTML, portals into non-React DOM, chart libs taking HTML strings) |
| **Token theft** | localStorage/sessionStorage tokens | tokens in memory only (oidc-client-ts store); refresh via rotation; grep for `localStorage.setItem` with token-ish keys = BLOCK |
| **npm supply chain** | typosquats, compromised postinstall, prototype pollution | lockfile committed, `npm audit`/osv-scanner gate, dependency-addition review, no install scripts from unknown packages (`--ignore-scripts` posture where viable) |
| **Prototype pollution** | deep-merge utilities, query-string parsers | avoid vulnerable merge libs; zod-parse inputs; keep lodash et al. patched |
| **Open redirect** | post-login `returnUrl` | allow-list relative paths only |
| **CSV formula injection** | customer/movement exports | prefix `= + - @` cells with `'` on export (backend does it too — verify one of them actually does) |
| **Sensitive data exposure** | tokens/PII in URLs, console logs, error reporters | no PII in query params; Sentry/analytics scrubbers configured |
| **Clickjacking** | admin app framed | CSP `frame-ancestors 'none'` (delivered by gateway/hosting — verify presence) |
| **CSP/Trusted Types regression** | edge headers, third-party UI/chart/editor libraries | nonce/hash-based CSP tested on the deployed app; enforce Trusted Types where compatible; exceptions are narrow, owned, and expiring |

## 3. AuthN/AuthZ Checks

- [ ] OIDC: Auth Code + **PKCE** only; `state` and `nonce` handled by the library (no hand-rolled OAuth); silent renew with rotation; logout revokes + clears Query cache
- [ ] Access token attached only to the Hawk API base URL — never to third-party requests (interceptor scoped, not global fetch patch)
- [ ] Role/scope gating on routes AND menus — but every privileged action (force-close, balance-gate override, anonymize, export) assumes the API re-checks; UI-only enforcement found = HIGH (report against the API too)
- [ ] No secrets in the bundle: API keys, provider tokens — anything in `import.meta.env` is public by definition; grep for suspicious `VITE_*` values
- [ ] Session UX: token expiry handled gracefully (single-flight refresh), no infinite retry loops that hammer Keycloak
- [ ] Accepted auth ADR implemented: in-memory browser token or BFF cookie session. For cookies verify Secure/HttpOnly/SameSite, CSRF, and CORS; for browser tokens verify reload/tabs, logout/revocation, and XSS residual risk

## 4. Data Protection Checks

- [ ] PII discipline: customer PII rendered only where the spec allows; masked contacts in the notifications log (`300•••4567`) — full values must not arrive in that payload (verify API, not just UI)
- [ ] No PII/tokens in: console.log (strip in prod build), error-reporter breadcrumbs, analytics events, URL params (routes use IDs, never names/phones)
- [ ] Exports (CSV) permission-gated in UI and confirmed audited server-side; formula-injection guard verified
- [ ] WebSocket/SSE messages treated as *signals*: no HTML/content from the socket rendered; data always re-fetched via the authenticated API (platform rule — also a security property)

## 5. Greppable Alert Patterns

| Pattern | Severity | Why |
|---------|----------|-----|
| `dangerouslySetInnerHTML` without adjacent `DOMPurify.sanitize` | **BLOCK** | XSS |
| `localStorage\.\|sessionStorage\.` with `token\|jwt\|auth` keys | **BLOCK** | token theft |
| `href={` / `window.open(` with unvalidated dynamic value | HIGH | `javascript:` XSS / open redirect |
| `eval(\|new Function(` | **BLOCK** | code injection |
| `target="_blank"` without `rel="noopener"` (old browsers) | LOW | tab-nabbing hygiene |
| `console.log(` shipping in prod paths with API payloads | WARN | PII leak |
| `fetch(` outside `shared/api` | WARN | bypasses auth/error/zod boundary |
| `as any` on API responses (skips zod) | WARN | trust-boundary bypass |
| `VITE_` env var that looks like a secret | **BLOCK** | bundled secret |
| new dependency in package.json without PR justification | WARN | supply chain |
| `disable` of eslint `react/no-danger`, `jsx-a11y` security-adjacent rules | WARN | suppressed findings |

## 6. Verification Commands

```bash
npm audit --omit=dev --audit-level=high    # or: osv-scanner --lockfile package-lock.json
npx eslint . --rule '{"react/no-danger":"error"}'
gitleaks detect --source .
grep -rn "dangerouslySetInnerHTML\|localStorage\|eval(" src/
npm ls --all | grep -iE "postinstall"      # spot-check install scripts on new deps
# CSP / headers check against the deployed app:
curl -sI https://<app-host> | grep -iE "content-security-policy|frame-ancestors|x-content-type"
# Playwright security journeys: expired-token refresh, role-hidden routes return API 403 when forced
npx playwright test --grep @security
```

## 7. Verdict Format

`SEVERITY | file:line | class | one-line risk | required fix` — CRITICAL/HIGH block merge; MEDIUM ticketed with owner+deadline; LOW advisory. Any finding of the form "UI hides it but API allows it" is filed as **HIGH against the backend**, with this review as evidence. Suppressions: inline justification + `SECURITY_EXCEPTIONS.md` entry with expiry.

## 8. Sources

- **OWASP Cheat Sheets:** XSS Prevention, DOM-based XSS, HTML5 Security, CSV Injection, OAuth 2.0 for SPAs
- **OWASP Top 10:2025, ASVS 5.0.0, API Security Top 10:2023** — use versioned controls in findings
- **React docs** — react.dev (`dangerouslySetInnerHTML` guidance); **DOMPurify** — github.com/cure53/DOMPurify
- **OAuth 2.0 for Browser-Based Apps (IETF BCP draft)** — token-in-memory + PKCE rationale
- **CSP** — MDN Content-Security-Policy; web.dev/csp
- **npm/supply chain:** osv.dev, GitHub Advisory DB (npm), Socket.dev research on install-script attacks
- oidc-client-ts docs — authenticated SPA patterns
