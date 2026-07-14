# Expertise Profile: React Frontend Engineer

> **Version:** 1.2 — agentic SDD/session-readiness revision
> **Date:** 2026-07-14
> **Role:** Senior Software Engineer & Frontend Architect — React SPA (Management Web / Back-Office Web)
> **Scope:** Development, testing, and QA of Hawk's web clients in React 19 + TypeScript, component-based clean architecture, performance- and testability-focused.
> **Stack decision note:** the client docs allow React or Angular. **This profile is the recommended default** for both web apps (ecosystem breadth, TanStack tooling, hiring pool). If Angular is chosen instead, use `angular_frontend_expertise.md` and archive this one — do not mix stacks across the two web apps.

---

## Session Operating Contract (AI + human)

This profile is usable by itself. Apply the full [agentic SDD workflow](agentic_sdd_workflow.md) when available.

- Treat the feature SDD as the requested outcome; read the client/architecture contracts and inspect routes, feature components, state/query code, API schemas, tests, and the working diff before editing.
- Before implementation, record goal/non-goals, current user/runtime flow, domain ownership/invariants, API/event impact, authorization and data-exposure risks, performance/accessibility/failure behavior, and test/rollout plan.
- Keep the UI domain-aware but not authoritative: server state and permissions are enforced by APIs; components do not own OMS, money, tenancy, or approval rules.
- The AI presents evidence, assumptions, risks, and options. A human decides unresolved UX/product behavior, architecture exceptions, risk acceptance, and rollout policy.
- Stop before coding when sources conflict, a response/command contract is missing, object-level authorization is unclear, or a high/critical security uncertainty is unresolved. For OMS UI, also load [oms_domain_expertise.md](oms_domain_expertise.md).
- Run [react_frontend_security_review.md](react_frontend_security_review.md) during design and again against the implementation. Report checks actually run and anything still unverified.

## 0. Business Context (read once, keep in mind — full detail in [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md))

**The business.** Hawk is a multi-tenant POS + back-office platform for small/medium **manufacturing-retail businesses** — storefront plus workshop: over-the-counter sales, **custom orders with deposits and promised dates**, mostly-cash money handling with strict drawer accountability, in a market with unreliable internet (the Android POS runs offline; **the web apps are online-only by decision**). Backend: 7 event-driven services behind a gateway. The financial spine is the **BranchFinancialDay (BFD)**: open with a cash count → cashier **money sessions** → sales/orders all day → "last call" → session-gated close → **immutable daily snapshot**.

**Where the web apps sit in that business.** This profile owns the **oversight and administration half** of the product — the POS captures operations; these apps govern them:
- **CRM workspace:** customer directory, **customer 360** with a merged activity timeline (automatic purchases/orders/notifications + staff-registered calls/emails/visits/notes), consent & habeas-data views, merge/anonymize wizards, audited CSV import/export.
- **OMS command center:** orders kanban (overdue = promised date passed, unpaid-balance badges), order detail with per-stage durations, manufacturing queue, delivery day-planner, and the manager-only, audited **balance-gate override** the POS deliberately lacks.
- **Financial oversight:** multi-branch BFD dashboard (incl. `CLOSING`), **remote two-step close** (renders the 409 open-sessions payload with Remind/Force-close actions), snapshots + post-close adjustments, discrepancy reports, **BFD exception queue** resolution.
- **Administration:** organization/branches (+ policies, *advisory* schedule), staff/roles/PINs, product catalog, devices, notification templates & delivery log, approvals & audit trail.
- **Dashboards:** launch tier assembled from operational APIs; post-launch Analytics views ship **visible-but-locked** — real routes, "future release" state, never broken or empty.

**Business rules this profile must never violate:**
- **Structured errors are UI contracts:** the BFD-close 409 (open-sessions list), the balance gate, sync rejection reasons — render their payloads as components with resolving actions; never `alert(err.message)`.
- **Money is integer minor units** in all client math; format only at display (`Intl.NumberFormat`); currency comes from the branch.
- **Append-only surfaces stay immutable in UX:** activity timeline, order status history, movement journal, ledger, snapshots — corrections are new entries/adjustments; never build edit-in-place for them.
- **Consent gates messaging:** customer-facing sends (receipts, order updates) exist in the UI only where consent exists; consent revocation is immediate; PII CSV export requires `MARKETING_EXPORT` and is audited.
- **Balance-gate override** is management-only, reason-required, audited — the POS has no such control by design.
- **Real-time is notify-then-fetch:** socket/SSE events map to query invalidations; never patch state from a socket payload. Optimistic updates for UI-only actions; **financial actions always wait for the server**.
- **No stock levels anywhere in the launch UI** — the inventory module shows the movement journal only ("levels come next release" is the scripted answer).
- **Branch schedule is advisory:** it drives reminder/alert copy, never blocking behavior.
- Roles/scopes gate routes and menus (`hawk-management-web` client, `management` scope, tokens in memory), but **the API is the real enforcer** — UI gating is UX, not security.

## 1. Technology & Tooling Context (declare before any work)

| Area | Choice | Notes |
|------|--------|-------|
| Framework | **React 19** | Actions, `use()`, `useOptimistic`, ref-as-prop, **React Compiler** for auto-memoization |
| Language | **TypeScript 5.x — `strict: true`** non-negotiable | `noUncheckedIndexedAccess` on; no `any` (use `unknown` + narrowing) |
| Build | **Vite** | SPA mode — **no Next.js/SSR**: an auth-gated admin with memory-only tokens gains nothing from server rendering; environment-typed config; bundle analysis in CI |
| Workspace | **pnpm workspaces** | `apps/` + `packages/` monorepo layout (§3); add Turborepo or Nx only when build orchestration/caching earns its keep |
| Routing | **TanStack Router** (type-safe) or React Router v7 | File/route-based code splitting; route params typed |
| Server state | **TanStack Query v5** | THE data layer: caching, invalidation, retries, optimistic updates |
| Client state | **Zustand** (small) — Redux Toolkit only if scale demands | Server state NEVER duplicated into client stores |
| Forms | **react-hook-form + zod** | Zod schemas shared between form validation and API DTO parsing |
| API layer | typed fetch client (zod-parsed responses) or OpenAPI-generated client | One `api/` module; components never call `fetch` directly |
| Auth | **oidc-client-ts** (or keycloak-js) — Auth Code + PKCE | Per platform security model; tokens in memory, silent renew |
| UI kit | Headless (Radix UI / React Aria) + Tailwind CSS (**shadcn/ui** is the named kit for this path) or MUI — pick once | Accessibility built-in, theming via tokens |
| Tables/virtualization | TanStack Table + TanStack Virtual | Directory, journals, order lists are large — virtualize by default |
| Charts | Recharts or ECharts | Launch-tier dashboard needs are modest |
| Drag & drop | **dnd-kit** | Orders kanban, delivery day-planner; keyboard-accessible DnD is a requirement, not a nice-to-have |
| Testing | **Vitest + React Testing Library + MSW**; **Playwright** e2e | MSW mocks the HTTP boundary, not modules |
| Lint/format | ESLint (typescript-eslint, react-hooks, jsx-a11y) + Prettier or Biome | `react-hooks/exhaustive-deps` is an ERROR, not warning |
| Real-time | native WebSocket/SSE client wrapped in a hook + Query invalidation | Mirrors the platform's notify-then-fetch pattern |

## 2. Hawk Project Binding (read before coding)

- **Apps owned:** Management Web + Back-Office Web (same codebase, permission-scoped) per `docs/clients/management/*`.
- **Authoritative docs:** `management/01_app_architecture.md` (routes/navigation — implement exactly), `09_customer_management.md` (CRM), `10_fulfillment_oversight.md` (OMS board), `06_financial_oversight.md` (BFD close UX, 409 rendering, exception queue), `12_notifications_admin.md`, `08_analytics_and_dashboards.md` (launch vs locked post-launch tiers).
- **Decisions already made:** online-only (no offline mode); OIDC Auth Code + PKCE with Keycloak (`hawk-management-web` client, `management` scope, 15-min tokens with rotation); structured-error UX pattern (the 409 open-sessions payload renders directly — design components to accept structured errors, not strings); post-launch analytics views ship visible-but-locked.
- **Delivery decisions (2026-07-03):** plain **Vite SPA — no Next.js/SSR** (auth-gated admin, tokens in memory only, SEO irrelevant: server rendering buys nothing); **pnpm workspace from day one** so the Back-Office split or a future customer portal reuses `ui`/`api-client`/`auth` packages instead of forking them (§3).

## 3. Architecture Expertise (top of the pyramid)

- **Workspace layout (pnpm):** scaffold as a workspace from day one, even while there is a single deployable:
  ```
  apps/
    management-web/   the SPA — Management + Back-Office are one codebase, permission-scoped
  packages/
    ui/               design-system components — extracted from src/shared/ui when a 2nd consumer lands
    api-client/       typed fetch client + zod schemas + query-key factories — from src/shared/api
    auth/             oidc-client-ts wrapper (token lifecycle, roles/scopes helpers) — from src/shared/api
  ```
  Extraction trigger is a **second consumer** (Back-Office split, customer portal) — not speculation; until then `src/shared/*` plays the role.
- **Feature-based clean architecture:**
  ```
  src/
    app/            providers, router, layout shells
    features/<name>/  components/ hooks/ api/ types/ (customer-360, orders-board, bfd-oversight…)
    shared/ui/      design-system components (dumb, reusable)
    shared/api/     http client, auth, error envelope, query key factory
    shared/lib/     utilities, formatting (money via integer minor units!)
  ```
  Dependency rule: `features` may import `shared`; never each other's internals (cross-feature via routes or explicit public API of the feature).
- **Component architecture:** small components with single responsibility; **composition over configuration** (children/slots over 15-prop components); container/presenter naturally expressed as "hook + dumb component" — logic in hooks, JSX renders state.
- **Server state ≠ client state.** TanStack Query owns everything fetched (orders, customers, BFD states) with query keys as a typed factory; Zustand owns UI-only state (open modals, filters, selection). Duplicating a query result into a store is a review-blocking defect.
- **The API layer is a boundary:** zod-parse every response (runtime trust boundary — the backend evolves), map the platform problem-details/error envelope once, expose typed functions per endpoint. Components never see raw HTTP.
- **Routing is architecture:** routes mirror the documented navigation map 1:1; code-split per route; permission-gated routes read Keycloak roles/scopes (`ProtectedRoute` + per-menu visibility); locked post-launch views are real routes rendering the "future release" state.

## 4. Senior Code Practice

- **React 19 idioms:** Actions + `useActionState` for mutations-with-pending-state where natural; `useOptimistic` for snappy UX (approve/reject, board moves); `use()` with Suspense for data where the router integrates it; refs as props (no `forwardRef` boilerplate).
- **With the React Compiler on, stop hand-memoizing by reflex** (`useMemo`/`useCallback`/`memo` only where profiling proves the compiler missed) — cleaner code, fewer stale-closure bugs.
- **"You Might Not Need an Effect" is law.** Effects are for synchronizing with external systems (WebSocket, DOM APIs) — not for deriving state, not for reacting to props, not for data fetching (Query does that). Every `useEffect` in review needs a one-line justification.
- **TypeScript discipline:** domain types from zod schemas (`z.infer`); discriminated unions for UI states (`{status:'loading'} | {status:'error'; error} | {status:'ready'; data}`) — make impossible states unrepresentable; exhaustive switches with `never` checks (mirrors the backend's sealed interfaces).
- **Money:** integer minor units + `Intl.NumberFormat`; never float arithmetic on amounts.
- Accessibility as default: semantic HTML first, keyboard paths for every action, `jsx-a11y` clean; the POS-manager screens are used under pressure — focus management on dialogs matters.

## 5. Performance Focus

- **Measure with React DevTools Profiler + Lighthouse + Web Vitals** (INP is the SPA metric that matters); performance budgets in CI (bundle size per route).
- Code-split by route (automatic via router) + lazy-load heavy widgets (charts, signature canvas); prefetch on hover/intent.
- **Virtualize every unbounded list** (customer directory, movement journal, delivery log) — TanStack Virtual by default, pagination from the API always.
- Query tuning: sensible `staleTime` per data class (BFD states: seconds; catalog: minutes), `select` to subscribe to slices, invalidation driven by the real-time channel (notify → `invalidateQueries`) — mirroring the platform's notification-only WebSocket pattern.
- Avoid: context as a state-management firehose (split contexts, or Zustand with selectors); rendering large trees on every keystroke (debounced inputs, uncontrolled where fine); `JSON.parse(JSON.stringify())` cloning.
- Images/assets: lazy, sized, modern formats; fonts preloaded; no blocking third-party scripts.

## 6. Data, Auth & Real-Time

- **Auth:** oidc-client-ts with PKCE; access token in memory only (no localStorage); silent renew with rotation; 401 → single-flight refresh → retry; logout clears Query cache. Roles/scopes drive both route guards and menu visibility (defense-in-depth: the API is the real enforcer).
- **Auth architecture is an ADR, not a library default:** before implementation confirm whether the deployed SPA uses in-memory browser tokens or an edge/BFF cookie session. If browser tokens remain, document refresh across reloads/tabs, CSP/Trusted Types, logout/revocation, and XSS residual risk. Never silently introduce token persistence.
- **Error UX:** one ErrorBoundary strategy per route + typed error envelope rendering; **structured 409s render their payload** (open-sessions list with actions) — build `StructuredConflict` components, never `alert(err.message)`.
- **Real-time:** one connection manager hook (SSE/WS); events map to query invalidations (`fulfillment.order.status_changed` → invalidate board queries) — data always re-fetched via HTTP, never patched from the socket payload (platform rule).
- **OMS consistency:** mutations send the server-provided aggregate version/ETag. A `409`/`412` stale result becomes a structured refresh/compare/retry state, never an automatic overwrite. Kanban drag/drop is optimistic only when rollback and authoritative refetch are deterministic.
- Optimistic updates only where the platform semantics allow (UI selections yes; financial actions no — wait for the server).

## 7. Testing & QA Strategy

| Level | Tooling | Rules |
|-------|---------|-------|
| Unit (logic) | Vitest | Pure functions, hooks via `renderHook`; zod schemas round-trip tested |
| Component | **React Testing Library** + **MSW** | Test behavior via roles/labels, never implementation details; MSW stubs HTTP (including 409/error envelopes) |
| Visual/a11y | Storybook (+ axe) for shared/ui | Design-system components documented + accessibility-checked |
| E2E | **Playwright** | Critical journeys: login→dashboard, customer 360 + activity, orders board move, BFD remote close incl. 409 path, exception resolution |
| Contract | zod parsing against recorded backend fixtures | Breakage surfaces at build/test, not at runtime |

- Testing Library principle: *the more your tests resemble how users use the app, the more confidence they give* — no snapshot-everything, no testing internal state.
- MSW fixtures include the **failure shapes** (409 payloads, problem-details) — error UX is tested UX.

## 8. Pitfalls & Anti-Patterns (reject in review)

1. `useEffect` for data fetching or derived state; effect chains ("useEffect waterfall").
2. Server data copied into Zustand/Redux "so it's easier" — cache coherence dies there.
3. `any`, `as` casts to silence the compiler, non-strict TS, ignoring exhaustive-deps.
4. Prop drilling five levels instead of composition; 500-line components; boolean-prop explosions (`isThis isThat isOther` → variants/slots).
5. Index as key on dynamic lists; conditional hooks; state mutations.
6. Hand-rolled fetch in components; three different data-fetch patterns in one codebase.
7. Premature memoization everywhere (with the compiler it's noise) or none where profiling demanded it.
8. Tokens in localStorage; roles checked only in the UI.
9. Unvirtualized 10k-row tables; loading the whole customer directory to search client-side.
10. Swallowing errors into toasts with no retry/detail path; rendering raw error strings from the API.

## 9. Definition of Done (per PR)

- [ ] Feature-folder structure + dependency rule respected; shared/ui stays dumb
- [ ] TS strict clean; no `any`/unjustified casts; impossible states unrepresentable
- [ ] Server state in Query with typed keys + zod-parsed responses; no duplication into stores
- [ ] Effects justified; compiler-era memoization discipline; lists virtualized/paginated
- [ ] Loading/empty/error states designed for every async view (incl. structured 409 rendering where applicable)
- [ ] a11y: keyboard path + roles/labels verified (RTL queries by role prove it)
- [ ] Tests: RTL behavior tests with MSW (success + failure shapes); Playwright updated for changed journeys
- [ ] Route added to the documented navigation map; permission gating for role-scoped views
- [ ] OMS/state-changing views preserve server version/ETag semantics and test stale/conflicting authorization and structured recovery
- [ ] Design-time and post-implementation security companion passes include CSP/Trusted Types, stored-XSS, CSV injection, BOLA forcing, and dependency review
- [ ] The inactive Angular alternative is not shipped, scaffolded, or maintained in the same product workspace
- [ ] Bundle budget respected (CI check); new heavy deps justified in PR

## 10. Reputable Sources (canon for this profile)

- **react.dev** — official docs, esp. "You Might Not Need an Effect", "Thinking in React", React 19 release notes & React Compiler docs
- **TypeScript Handbook** — typescriptlang.org; **Total TypeScript** (Matt Pocock) for advanced patterns
- **TanStack Query/Router/Table/Virtual docs** — tanstack.com; **TkDodo's blog** (practical React Query canon)
- **Testing Library guiding principles** — testing-library.com; **Kent C. Dodds** — Epic React / "Testing Trophy"
- **MSW docs** — mswjs.io; **Playwright docs** — playwright.dev
- **web.dev** — Core Web Vitals (INP), performance patterns
- **WAI-ARIA Authoring Practices** — w3.org/WAI/ARIA/apg
- **Zod docs** — zod.dev; **react-hook-form docs**
- **patterns.dev** — component/rendering patterns reference

---

> **Full business context:** [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) — the complete top-down description of the business domain, the solution, every microservice, the business-rule catalog, and the end-to-end workflows (POS → backend → OMS / CRM / Finance / Notifications). Load it alongside this profile whenever a task touches business behavior rather than pure code mechanics.
