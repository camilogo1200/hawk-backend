# API Contracts — Placeholder

> **Version:** 2.1
> **Status:** Planned — to be filled during each build phase, before implementation of the corresponding endpoints.

These directories hold the request/response JSON contract examples per service surface (the v1 docs had these for the old customer-service; they were removed with the v1 architecture and will be recreated against the v2.1 API surfaces).

| Directory | Covers | Fill during |
|-----------|--------|-------------|
| `gateway/` | Gateway broker health probes, operational diagnostics, and future route-management API | Phase 0 |
| `identity/` | Organizations, branches (+schedule), staff, devices, DST | Phase 1 |
| `customer/` | Registration, quick-enroll, lookup, consent, merge, anonymize, directory snapshot | Phase 2 |
| `commerce/` | Sales (customer attach), checkout, payments (order_id), catalog, stock movements | Phase 3 |
| `finance/` | BFD open/begin-close/close (409 open-sessions), money sessions (+force-close), positions, snapshots, approvals | Phase 4 |
| `fulfillment/` | Orders, order payments/balance, manufacturing, deliveries, handover | Phase 5 |
| `sync_api/` | Push/pull/status, operation batch schema, reconciliation results | Phase 8 |

Contract rule: every example here must match the [Event Contracts Matrix](../guidelines/event_contracts_matrix.md) and be covered by CI contract tests once the endpoint exists.
