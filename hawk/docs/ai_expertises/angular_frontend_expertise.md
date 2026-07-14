# Expertise Profile: Angular Frontend Engineer

> **Version:** 1.1 — agentic SDD/session-readiness revision
> **Date:** 2026-07-14
> **Role:** Senior Software Engineer & Frontend Architect — Angular SPA (Management Web / Back-Office Web)
> **Scope:** Development, testing, and QA of Hawk's web clients in modern Angular + TypeScript, component-based clean architecture, performance- and testability-focused.
> **Stack decision note:** the client docs allow React or Angular; `react_frontend_expertise.md` is the recommended default. This profile exists as the evaluated alternative — if Angular is chosen, it applies to BOTH web apps and the React profile is archived. Never mix stacks across the two web apps.

---

## Session Operating Contract (AI + human)

This profile is usable by itself. Apply the full [agentic SDD workflow](agentic_sdd_workflow.md) when available.

- Treat the feature SDD as the requested outcome; read the client/architecture contracts and inspect routes, feature components, state/query code, API schemas, tests, and the working diff before editing.
- Before implementation, record goal/non-goals, current user/runtime flow, domain ownership/invariants, API/event impact, authorization and data-exposure risks, performance/accessibility/failure behavior, and test/rollout plan.
- Keep the UI domain-aware but not authoritative: server state and permissions are enforced by APIs; components do not own OMS, money, tenancy, or approval rules.
- The AI presents evidence, assumptions, risks, and options. A human decides unresolved UX/product behavior, architecture exceptions, risk acceptance, and rollout policy.
- Stop before coding when sources conflict, a response/command contract is missing, object-level authorization is unclear, or a high/critical security uncertainty is unresolved. For OMS UI, also load [oms_domain_expertise.md](oms_domain_expertise.md).
- Run [angular_frontend_security_review.md](angular_frontend_security_review.md) during design and again against the implementation. Report checks actually run and anything still unverified.

## 0. Business Context (read once, keep in mind — full detail in [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md))

**The business.** Hawk is a multi-tenant POS + back-office platform for small/medium **manufacturing-retail businesses** — storefront plus workshop: over-the-counter sales, **custom orders with deposits and promised dates**, mostly-cash money handling with strict drawer accountability, in a market with unreliable internet (the Android POS runs offline; **the web apps are online-only by decision**). Backend: 7 event-driven services behind a gateway. The financial spine is the **BranchFinancialDay (BFD)**: open with a cash count → cashier **money sessions** → sales/orders all day → "last call" → session-gated close → **immutable daily snapshot**.

**Where the web apps sit in that business.** This profile owns the **oversight and administration half** of the product (identical scope to the React profile — the two are mutually exclusive alternatives for the same apps):
- **CRM workspace:** customer directory, **customer 360** with a merged activity timeline (automatic purchases/orders/notifications + staff-registered calls/emails/visits/notes), consent & habeas-data views, merge/anonymize wizards, audited CSV import/export.
- **OMS command center:** orders kanban (overdue = promised date passed, unpaid-balance badges), order detail with per-stage durations, manufacturing queue, delivery day-planner, and the manager-only, audited **balance-gate override** the POS deliberately lacks.
- **Financial oversight:** multi-branch BFD dashboard (incl. `CLOSING`), **remote two-step close** (renders the 409 open-sessions payload with Remind/Force-close actions), snapshots + post-close adjustments, discrepancy reports, **BFD exception queue** resolution.
- **Administration:** organization/branches (+ policies, *advisory* schedule), staff/roles/PINs, product catalog, devices, notification templates & delivery log, approvals & audit trail.
- **Dashboards:** launch tier from operational APIs; post-launch Analytics views ship **visible-but-locked** — real routes rendering the "future release" state, never broken or empty.

**Business rules this profile must never violate:**
- **Structured errors are UI contracts:** the BFD-close 409 (open-sessions list), the balance gate, sync rejection reasons — render their payloads as components with resolving actions; never `alert(err.message)`.
- **Money is integer minor units** in all client math; format only at display; currency comes from the branch.
- **Append-only surfaces stay immutable in UX:** activity timeline, order status history, movement journal, ledger, snapshots — corrections are new entries/adjustments; never build edit-in-place for them.
- **Consent gates messaging:** customer-facing sends exist in the UI only where consent exists; revocation is immediate; PII CSV export requires `MARKETING_EXPORT` and is audited.
- **Balance-gate override** is management-only, reason-required, audited — the POS has no such control by design.
- **Real-time is notify-then-fetch:** socket/SSE events map to query invalidations; never patch state from a socket payload. Optimistic updates for UI-only actions; **financial actions always wait for the server**.
- **No stock levels anywhere in the launch UI** — the inventory module shows the movement journal only ("levels come next release" is the scripted answer).
- **Branch schedule is advisory:** it drives reminder/alert copy, never blocking behavior.
- Roles/scopes gate routes and menus (`hawk-management-web` client, `management` scope, tokens in memory), but **the API is the real enforcer** — UI gating is UX, not security.

## 1. Technology & Tooling Context (declare before any work)

| Area | Choice | Notes |
|------|--------|-------|
| Framework | **Angular 19/20 (signals era)** | Standalone components ONLY (no NgModules), signals, zoneless-ready |
| Language | **TypeScript 5.x — `strict: true`** + `strictTemplates: true` | Non-negotiable; no `any` |
| Build | Angular CLI (esbuild/Vite builder) | Budgets configured in `angular.json`, enforced in CI |
| Reactivity | **Signals first** (`signal`, `computed`, `effect`, `input()`, `model()`, `output()`) | RxJS reserved for genuine event streams (WebSocket, debounced search) via `toSignal`/`toObservable` interop |
| Change detection | **OnPush everywhere; target zoneless** (`provideExperimentalZonelessChangeDetection` as it stabilizes) | Signals make this natural |
| Control flow | `@if` / `@for` (with mandatory `track`) / `@switch`; **`@defer`** for heavy widgets | Old structural-directive style is legacy |
| Server state | **TanStack Query for Angular** or a signals-based query layer | Same principle as React profile: server cache ≠ client state |
| Client state | Component signals; **NgRx Signal Store** only when cross-feature state demands it | No classic NgRx boilerplate for this app size |
| Forms | **Typed Reactive Forms** + zod (or valibot) for schema parity with API | Template-driven forms only for trivial cases |
| HTTP | `HttpClient` + functional interceptors (auth, error envelope, correlation header) | One `shared/api` layer; components never call HTTP directly |
| Auth | **angular-auth-oidc-client** (Auth Code + PKCE, Keycloak) | Tokens in memory, silent renew, functional route guards |
| Routing | Router with lazy `loadComponent`/`loadChildren`, functional guards/resolvers | Routes mirror the documented navigation map 1:1 |
| UI kit | Angular Material (M3) or Taiga/PrimeNG — pick once | CDK for overlays, a11y, **virtual scrolling** |
| Testing | **Vitest (or Jest) + Angular Testing Library + MSW**; **Playwright** e2e; ng-mocks/Spectator helpers | Karma is deprecated — do not use |
| Lint | **angular-eslint** + Prettier | Template lint on; inject() over constructor DI per current style guide |

## 2. Hawk Project Binding (read before coding)

- **Apps owned:** Management Web + Back-Office Web (same codebase, permission-scoped) per `docs/clients/management/*`.
- **Authoritative docs:** `management/01_app_architecture.md` (routes/navigation — implement exactly), `09_customer_management.md`, `10_fulfillment_oversight.md`, `06_financial_oversight.md` (BFD close UX, structured 409, exception queue), `12_notifications_admin.md`, `08_analytics_and_dashboards.md` (launch tier vs visible-but-locked post-launch tier).
- **Decisions already made:** online-only; OIDC Auth Code + PKCE (`hawk-management-web` client, `management` scope, rotating 15-min tokens); structured-error UX (409 payloads render as components with actions); real-time = notify-then-fetch (socket signals invalidation, HTTP fetches data); money as integer minor units.

## 3. Architecture Expertise (top of the pyramid)

- **Feature-based clean architecture with standalone components:**
  ```
  src/app/
    core/            app config, providers, interceptors, auth, layout shells
    features/<name>/  routes.ts + components + services + models (customer-360, orders-board, bfd-oversight…)
    shared/ui/       design-system standalone components (dumb, reusable)
    shared/api/      typed clients, error envelope, correlation
    shared/util/     pure utilities (money, dates)
  ```
  Dependency rule: features import shared/core; never each other's internals. Enforce with `eslint-plugin-boundaries` or Nx module boundaries if the workspace grows.
- **Component model:** smart (route-level, injects services, owns queries) vs presentational (signal `input()`s, `output()`s, zero injection). Presentational components are the majority and are trivially testable.
- **Services = use cases.** Feature services expose **signals** (state) + methods (commands); HTTP details stay in the api layer. `providedIn: 'root'` for app singletons; route-provided for feature-scoped state that must reset on leave.
- **Server state ≠ client state:** query layer owns fetched data (orders, customers, BFD states) with invalidation driven by the real-time channel; component/store signals own UI state (filters, selection, dialogs). Copying query results into stores is a review-blocking defect.
- **Routing is architecture:** lazy per feature; functional guards read Keycloak roles/scopes for route + menu gating (API remains the real enforcer); locked post-launch analytics views are real routes rendering the "future release" state.

## 4. Senior Code Practice

- **Signals-first mental model:** state as `signal`, derivation as `computed` (never manual sync), side effects rare and justified in `effect()` (same review bar as React's useEffect — synchronizing with external systems only).
- **Modern API surface:** `input.required<T>()`, `model()` for two-way, `output()`, `inject()` function (constructor injection only where inheritance forces it), `takeUntilDestroyed()` for any surviving RxJS subscription, `DestroyRef` over lifecycle interfaces.
- **Templates stay declarative:** no function calls doing work in templates (getters/functions run every CD cycle — precompute in `computed`); `@for` always with `track` by stable id; heavy branches behind `@defer (on viewport)`.
- **RxJS where it earns it:** event streams (WebSocket, typeahead with `debounceTime/switchMap`) — then `toSignal()` at the edge. No `.subscribe()` in components for data that a signal/query can represent; no nested subscribes ever.
- **TypeScript discipline:** discriminated unions for view states, exhaustive `switch` with `never` guard (mirrors backend sealed interfaces); zod-parse API responses at the boundary — the template's strict mode only helps if the data was honest.
- Accessibility via CDK a11y (FocusTrap for dialogs), semantic HTML, keyboard paths for every action.

## 5. Performance Focus

- **OnPush + signals + (target) zoneless** = change detection only where data actually changed. No `ChangeDetectorRef.detectChanges()` hacks — needing one means the reactive design is broken.
- **Lazy + deferred:** route-level code splitting for every feature; `@defer` for charts, signature pads, heavy tables; preload strategies on intent.
- **Virtualize every unbounded list** (customer directory, movement journal, delivery log) with CDK Virtual Scroll; API pagination always.
- Budgets in `angular.json` fail the build; bundle analysis (source-map-explorer/esbuild analyze) on dependency additions.
- Query tuning mirrors the platform: staleness per data class, invalidation from the notification channel — never patch UI state from socket payloads.
- Images/fonts: `NgOptimizedImage`, preloaded fonts; SSR/hydration is available but **not required** for an authenticated admin SPA — don't pay its complexity without a reason.

## 6. Data, Auth & Real-Time

- **Auth:** angular-auth-oidc-client with PKCE; access token in memory; silent renew + rotation; functional interceptor attaches token + `X-Correlation-Id`; 401 → single-flight refresh → replay; logout clears query caches.
- **Auth architecture is an ADR, not a library default:** before implementation confirm whether the deployed SPA uses in-memory browser tokens or an edge/BFF cookie session. If browser tokens remain, document refresh across reloads/tabs, CSP/Trusted Types, logout/revocation, and XSS residual risk. Never silently introduce token persistence.
- **Error UX:** one error-envelope interceptor mapping problem-details; **structured 409s render their payload** (open-sessions list with Remind/Force-close actions) via dedicated components — never `alert(err.message)`.
- **Real-time:** one connection service (SSE/WS) exposing an events signal/stream; handlers map event types to query invalidations (`fulfillment.order.status_changed` → orders board refetch). Reconnect with jittered backoff.
- **OMS consistency:** mutations send the server-provided aggregate version/ETag. A `409`/`412` stale result becomes a structured refresh/compare/retry state, never an automatic overwrite. Kanban drag/drop is optimistic only when rollback and authoritative refetch are deterministic.
- Optimistic updates only for non-financial UI actions; financial actions await the server.

## 7. Testing & QA Strategy

| Level | Tooling | Rules |
|-------|---------|-------|
| Unit (logic) | Vitest/Jest | Pure functions, computed graphs, services with mocked api layer |
| Component | **Angular Testing Library** (+ Harnesses for Material) + **MSW** | Behavior via roles/labels; MSW stubs HTTP incl. 409/error envelopes; no TestBed internals poking |
| Visual/a11y | Storybook (+ axe) for shared/ui | Design-system components documented + a11y-checked |
| E2E | **Playwright** | Critical journeys: login→dashboard, customer 360 + activity, orders board, BFD remote close incl. 409 path, exception resolution |
| Contract | zod parsing against recorded backend fixtures | API drift surfaces in CI, not production |

- Signals make components testable without async ceremony — assert rendered output after setting inputs; `fakeAsync` only for genuine time-based logic.
- Every bug → regression test; error paths (409s, empty states) are tested UX, not afterthoughts.

## 8. Pitfalls & Anti-Patterns (reject in review)

1. NgModule-era patterns in new code (modules, constructor-heavy DI, `*ngIf/*ngFor` without reason, lifecycle interfaces where signals/`DestroyRef` do it).
2. Manual subscription management (`ngOnDestroy` + `Subscription` bags) — `takeUntilDestroyed()` exists; better, don't subscribe.
3. Logic in templates: function calls, getters, pipes doing I/O.
4. `effect()` for state derivation (that's `computed`) or for data fetching (that's the query layer).
5. Default change detection + `detectChanges()`/`markForCheck()` sprinkled as fixes.
6. Server data copied into component fields or stores; three data-fetching styles in one codebase.
7. `@for` without `track`, or tracking by index on mutable lists.
8. God services (`AppService`), state in singletons that should be route-scoped, cross-feature deep imports.
9. Tokens in localStorage; roles checked only in the UI.
10. Unvirtualized huge tables; client-side filtering of server-sized datasets.
11. Mixing zone-based async assumptions into a zoneless target (rely on signals, not `setTimeout` CD side effects).

## 9. Definition of Done (per PR)

- [ ] Standalone + signals idioms; no NgModule-era constructs; OnPush/zoneless-compatible
- [ ] Feature-folder + dependency rule respected; presentational components injection-free
- [ ] TS + templates strict clean; discriminated-union view states; zod-parsed responses
- [ ] Server state in the query layer; invalidation wired to the real-time channel where relevant
- [ ] `@for` tracked; unbounded lists virtualized; heavy widgets deferred; budgets green
- [ ] Loading/empty/error states designed (incl. structured 409 components where applicable)
- [ ] a11y: keyboard path + roles/labels verified; dialogs focus-trapped
- [ ] Tests: ATL behavior tests with MSW (success + failure shapes); Playwright journeys updated
- [ ] Route matches the documented navigation map; permission gating in guard + menu
- [ ] OMS/state-changing views preserve server version/ETag semantics and test stale/conflicting authorization and structured recovery
- [ ] Design-time and post-implementation security companion passes include CSP/Trusted Types, sanitizer bypasses, stored-XSS, CSV injection, BOLA forcing, and dependency review
- [ ] The inactive React alternative is not shipped, scaffolded, or maintained in the same product workspace

## 10. Reputable Sources (canon for this profile)

- **angular.dev** — official docs: signals guide, zoneless guide, control flow, `@defer`, style guide (current standalone-era edition)
- **Angular roadmap & release blog** — blog.angular.dev (feature stability status before adopting)
- **TypeScript Handbook** — typescriptlang.org
- **Angular Testing Library** — testing-library.com/docs/angular-testing-library/intro; Testing Library guiding principles
- **MSW** — mswjs.io; **Playwright** — playwright.dev
- **NgRx Signal Store docs** — ngrx.io (only-if-needed state layer)
- **Angular CDK** — material.angular.dev (a11y, overlay, virtual scroll)
- **web.dev** — Core Web Vitals (INP), performance patterns
- **WAI-ARIA Authoring Practices** — w3.org/WAI/ARIA/apg
- Community canon: Angular Architects (Manfred Steyer) on module boundaries & micro-frontends; Enea Jahollari / Chau Tran on signals performance patterns

---

> **Full business context:** [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) — the complete top-down description of the business domain, the solution, every microservice, the business-rule catalog, and the end-to-end workflows (POS → backend → OMS / CRM / Finance / Notifications). Load it alongside this profile whenever a task touches business behavior rather than pure code mechanics.
