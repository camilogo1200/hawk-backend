# Management Web Client — Build Order

> **Version:** 2.1 (derived summary)
> **Date:** 2026-07-06
> **Sources:** [README.md](README.md) + docs `01–12` in this folder (authoritative for behavior), [startup_dependency_roadmap.md](../../refined_architecture/startup_dependency_roadmap.md) (backend phases), [project_overview_rules_and_workflow.md](../../ai_expertises/project_overview_rules_and_workflow.md) Part IX
> **Companion:** [microservices_build_order.md](../../refined_architecture/microservices_build_order.md), [android_pos_build_order.md](../pos/android_pos_build_order.md)

The client docs do not prescribe a build order; this one is **derived** from three documented constraints:

1. **Backend availability** — the app is **online-only** with no offline complexity, so each module can ship as soon as its backend phase lands ([roadmap](../../refined_architecture/startup_dependency_roadmap.md)).
2. **Provisioning before POS** — org/branches, staff, devices, and catalog administration must be usable *before* POS integration (backend Phase 7, Week 13–15): a POS device cannot even enroll or sell without them.
3. **Governance beside operations** — financial oversight and approvals must be live when POS money flows go live, because approval decisions and BFD exception resolution happen in this app.

This order covers both the **Management Web App** and the **Back-Office Web App** — per the [README](README.md) they share the same backend APIs and codebase concerns, differing in scope and permissions.

---

## M0 — SPA Foundation

Source: [01_app_architecture.md](01_app_architecture.md)

| Deliverable | Notes |
|-------------|-------|
| SPA scaffold | React (recommended; Angular evaluated) — stack profile in [react_frontend_expertise.md](../../ai_expertises/react_frontend_expertise.md) |
| Authentication | Keycloak Authorization Code + PKCE (`hawk-management-web`), refresh-token rotation, **tokens in memory only** (never localStorage), 30-min idle timeout, 8 h re-auth |
| API client layer | All calls via Spring Cloud Gateway; standard REST + error mapping (401→login, 403 role info, 409 conflict UI, 422 field errors); pagination pattern |
| Routing shell + RBAC guards | Route tree per [01](01_app_architecture.md); guards for ADMIN / REGIONAL_MANAGER / BRANCH_MANAGER / FINANCE_OFFICER / CATALOG_MANAGER |
| State management + UI kit | Store, layout, tables/forms/toasts — the primitives every module reuses |
| Security baseline | CSP, `state` param, `aud`/scope isolation assumptions per [01](01_app_architecture.md) |

---

## M1 — Organization & Branches — needs backend Phase 1

Source: [02_organization_and_branches.md](02_organization_and_branches.md)

- Organization lifecycle and settings
- Branch CRUD + configuration: currency, timezone, thresholds, offline policy, receipt template
- Operating schedule (**advisory** — never gates operations)
- Order/delivery/degraded-mode policies (`order_minimum_deposit_pct`, `require_settled_balance_before_handover`, `allow_unverified_cash_sales`)

---

## M2 — Staff Management — needs backend Phase 1

Source: [03_staff_management.md](03_staff_management.md)

- Staff CRUD, activate/deactivate
- Role and permission assignment
- PIN management (reset/rotation policy)

---

## M3 — Device Management — needs backend Phase 1

Source: [05_device_management.md](05_device_management.md)

- POS device enrollment flow (prerequisite for **any** POS usage)
- Device status monitoring (online/offline)
- Revocation

**Milestone:** backend Phase 1 exit criteria fully drivable from this UI — create org, add branches with schedule, register staff, enroll a device.

---

## M4 — Customer Management (CRM) — needs backend Phase 2

Source: [09_customer_management.md](09_customer_management.md)

The POS captures customers; this app **manages** them:

- Customer directory with search
- Customer 360: overview, merged activity timeline, orders, consent, data tabs
- Manual activity registration (calls, emails, visits, notes)
- Consent / habeas-data management
- Duplicate suspects + merge; anonymization (GDPR-style)

---

## M5 — Product Catalog — needs backend Phase 3

Source: [04_product_catalog.md](04_product_catalog.md)

- Product CRUD, categories, pricing, tax configuration
- Deactivation and catalog hygiene
- Catalog sync awareness (`commerce.catalog.updated` → device push)

**Critical-path note:** products must exist before the first sale — this module gates the backend Phase 3 exit criteria.

---

## M6 — Inventory Movements — needs backend Phase 3

Source: [11_inventory_movements.md](11_inventory_movements.md)

- Append-only stock movement journal review (PRODUCED / DELIVERED / ADJUSTED / WASTE)
- Manual ADJUST/WASTE entry with approval thresholds (approval decisions arrive with M8)
- **No stock levels at launch** — levels are a post-launch derived view

---

## M7 — Financial Oversight — needs backend Phase 4

Source: [06_financial_oversight.md](06_financial_oversight.md)

Must be live when POS money flows go live:

- BFD dashboard across branches, including the **CLOSING** ("last call") state
- Remote two-step close: begin-close → close, with **409 open-sessions handling** and session **force-close** (audited, UNCOUNTED variance)
- BFD exception queue (late/replayed operations against closed BFDs)
- Daily snapshots browser + post-close adjustments
- Cash positions view

---

## M8 — Approvals & Audit — needs backend Phase 4

Source: [07_approvals_and_audit.md](07_approvals_and_audit.md)

- Pending approvals inbox + decision flow (PENDING → APPROVED/REJECTED/EXPIRED/ESCALATED)
- Flagged operations review
- Offline activity review
- Audit trail (force-closes, exceptions, approval history, sensitive changes)

**Milestone:** a full POS day is governable from the web — approvals decided, sessions force-closed, BFD remotely closed, exceptions resolved.

---

## M9 — Fulfillment Oversight (OMS) — needs backend Phase 5

Source: [10_fulfillment_oversight.md](10_fulfillment_oversight.md)

- Orders board: statuses, promised-vs-actual (overdue badges), payment balances
- Order detail: timeline (append-only status history), payments, delivery
- Manufacturing queue oversight
- Delivery planning
- Balance-gate **override** (manager-audited)

---

## M10 — Notifications Admin — needs backend Phase 6

Source: [12_notifications_admin.md](12_notifications_admin.md)

- Template management (per tenant)
- Delivery log with retry/DLQ visibility
- Channel configuration per branch (SMTP, WhatsApp BSP, FCM), quiet hours

---

## M11 — Analytics & Dashboards (launch tier) — needs M7/M9 data

Source: [08_analytics_and_dashboards.md](08_analytics_and_dashboards.md)

- **Launch tier**: operational dashboard built from existing operational APIs (snapshots, positions, orders) — no Analytics service involved
- **Post-launch tier**: analytics views (sales analytics, comparisons) rendered **visible-but-locked** until backend Phase 9 ships the Analytics service

---

## Cross-Cutting Workstream — Real-Time Updates

Per [01_app_architecture.md](01_app_architecture.md), the client subscribes to `/ws/management` (WebSocket or SSE). Wire each signal as its module lands — not as a separate phase:

| Signal | Lands with |
|--------|-----------|
| BFD state changes across branches | M7 |
| Approval requests awaiting action | M8 |
| Device status changes | M3 |
| Sync completion notifications | M7/M8 (exception queue, offline activity) |
| Discrepancy alerts | M7 |

---

## Alignment with Backend Phases

| Client phase | Needs backend | Backend timing (roadmap) |
|--------------|--------------|--------------------------|
| M0 Foundation | — (Keycloak + Gateway from Phase 0) | Week 1–2 |
| M1 Organization & Branches | Phase 1 (Identity) | Week 3–4 |
| M2 Staff | Phase 1 (Identity) | Week 3–4 |
| M3 Devices | Phase 1 (Identity) | Week 3–4 |
| M4 Customers (CRM) | Phase 2 (Customer, Go) | Week 4–5 |
| M5 Product Catalog | Phase 3 (Commerce) | Week 5–8 |
| M6 Inventory Movements | Phase 3 (Commerce) | Week 5–8 |
| M7 Financial Oversight | Phase 4 (Finance) | Week 6–9 |
| M8 Approvals & Audit | Phase 4 (Finance) | Week 6–9 |
| M9 Fulfillment (OMS) | Phase 5 (Fulfillment) | Week 9–12 |
| M10 Notifications Admin | Phase 6 (Notifications, Go) | Week 11–13 |
| M11 Dashboards (launch tier) | operational APIs (Phases 4–5) | Week 9+ |

> M1–M3 track backend Phase 1 and can be built in parallel with each other once M0 exists. Everything through M5 must be **usable by Week 13** so the POS pilot (backend Phase 7) has an org, staff, enrolled devices, and a catalog to sell.

---

## Build Order at a Glance

| Order | Module | Doc | Backend dependency |
|-------|--------|-----|-------------------|
| 1 | SPA foundation (auth, API client, routing, RBAC) | 01 | Phase 0 |
| 2 | Organization & Branches | 02 | Phase 1 |
| 3 | Staff Management | 03 | Phase 1 |
| 4 | Device Management | 05 | Phase 1 |
| 5 | Customer Management (CRM) | 09 | Phase 2 |
| 6 | Product Catalog | 04 | Phase 3 |
| 7 | Inventory Movements | 11 | Phase 3 |
| 8 | Financial Oversight | 06 | Phase 4 |
| 9 | Approvals & Audit | 07 | Phase 4 |
| 10 | Fulfillment Oversight (OMS) | 10 | Phase 5 |
| 11 | Notifications Admin | 12 | Phase 6 |
| 12 | Analytics & Dashboards (launch tier; post-launch tier locked) | 08 | Phases 4–5 (9 later) |
