# Service Catalog Summary (final consolidated list + responsibilities)

## Main objective
- Provide a concise “table of contents” for the platform’s microservices and cross-cutting components.
- Clarify ownership boundaries (“who owns what”) to prevent scope drift and reduce coupling.
- Offer a quick reference for primary responsibilities and integration style (events-first, minimal sync).

## Services list (authoritative)
| # | Service | Primary responsibility (1-liner) |
|---:|---|---|
| 1 | Organization Service | Company + branch lifecycle, status/locks, emits org.* events for projections |
| 2 | Device Registry Service | Device enrollment/approval, device keys, DST issuance, disable/revocation, emits device.* |
| 3 | API Gateway | Single entrypoint: routing, auth (JWT+DST+PoP), replay defense, rate limit, circuit breaker, caching, health aggregation |
| 4 | Staff Service | Employee profiles, branch assignments, roles/permissions mapping, emits staff.* |
| 5 | Customer Service | Customer CRUD + PII ownership (company-scoped), anonymization rules, emits customer.* (IDs only) |
| 6 | Sales Service | Sales transactions and line items; links to customer/order references; emits sales.* |
| 7 | Payments Service | Payments (split methods), refund workflow (request/approve/execute), emits payments.* |
| 8 | Cash Management Service | Cashier drawer sessions, cash movements, variances, emits cash.* |
| 9 | Ledger Service | Double-entry journal posting and immutable accounting entries, emits ledger.* |
| 10 | Finance Governance Service | BranchFinancialDay open/close gating + FundingAccounts per branch; provides business_day_id; emits finance.* |
| 11 | Orders Service | Order lifecycle state machine; ordered/produced/defective tracking; delivery state coordination; emits orders.* |
| 12 | Delivery Service | Delivery records (partial/full), cancellation, optional tracking fields; emits delivery.* |
| 13 | Manufacturing / Production Service | Production progress facts; produced/defective counts; emits manufacturing.* |
| 14 | Assets / Attachments Service | Upload authorization tokens, file ingestion/storage, asset metadata, emits assets.* |
| 15 | Notifications Service | Email/WhatsApp (future), templates, retries, delivery tracking, emits notifications.* (optional) |
| 16 | Product Catalog Service | Product templates/types + attribute schemas; validates order specs; emits catalog.* |
| 17 | ETL / Analytics Service | Event ingestion → aggregates/dashboards (branch open-day volumes, payment methods, balances, product insights) |

## Services (expanded one-liners)
### 1) Organization Service (Company/Branch Governance)
- Responsibility: company lifecycle, branch lifecycle, branch status/locks (active/inactive), branch metadata.
- Integration: emits org.* events used by all services for local projections (async).

### 2) Device Registry Service
- Responsibility: device enrollment and approval, device keys, device sessions (DST), device disable/revocation.
- Integration: emits device.* events consumed by Gateway and services (async).

### 3) API Gateway
- Responsibility: single entry point; routing; auth (Keycloak JWT + DST + PoP); replay defense; rate limit; circuit breaker; caching; health aggregation; hot reload.
- Integration: consumes device.* and org.* updates for caching and enforcement (async).

### 4) Staff Service
- Responsibility: employee profile, branch assignment, roles/permissions mapping; workforce lifecycle (activate/deactivate).
- Integration: emits staff.* events; services consume for authorization projections (async).

### 5) Customer Service
- Responsibility: customer CRUD and PII ownership (company-scoped); anonymization policy.
- Integration: emits customer.* events with IDs only (no PII) (async).

### 6) Sales Service
- Responsibility: record sales transactions and sale line items; link customer and order references; track “sale happened” facts.
- Integration: emits sales.* events; consumed by Payments/Ledger/Analytics (async).

### 7) Payments Service
- Responsibility: payment capture recording (split by payment methods), refund workflow (request/approve/execute), payment status facts.
- Integration: emits payments.*; consumed by Ledger/Cash/Analytics/Notifications (async).

### 8) Cash Management Service
- Responsibility: cashier session (drawer) open/close; cash movements (drops/payouts/adjustments); variances.
- Integration: emits cash.*; consumed by Ledger/FinanceGov/Analytics/Notifications (async).

### 9) Ledger Service
- Responsibility: double-entry journal posting; immutable accounting entries; financial truth for internal books.
- Integration: consumes sales.* / payments.* / cash.*; emits ledger.* (async).

### 10) Finance Governance Service (BranchFinancialDay + FundingAccounts)
- Responsibility: branch business day lifecycle (open/close approvals, gating rules); funding accounts per branch (cash/bank/wallet); provide business_day_id required for branch operations and transaction grouping.
- Integration: emits finance.*; consumed by all operational services to enforce “day is open” policies (async projection).

### 11) Orders Service (Manufacturing Order Aggregate)
- Responsibility: order lifecycle state machine; ordered_qty, produced_qty, defective_qty; business invariants; ties to product type + selected attributes; supports partial and full delivery semantics via state changes.
- Integration: emits orders.*; consumes manufacturing.* and delivery.* (async).

### 12) Delivery Service
- Responsibility: delivery records (including partial deliveries), delivery cancellation; optional tracking fields (carrier, tracking_id).
- Integration: emits delivery.*; consumed by Orders/Analytics/Notifications (async).

### 13) Manufacturing / Production Service
- Responsibility: production execution tracking; produced and defective counts as facts.
- Integration: emits manufacturing.*; consumed by Orders/Analytics (async).

### 14) Assets / Attachments Service
- Responsibility: secure file ingestion and storage; short-lived upload tokens; asset metadata; evidence attachments references.
- Integration: emits assets.*; referenced by Payments (refund evidence) and other services as needed (async).

### 15) Notifications Service
- Responsibility: outbound messaging (email/WhatsApp/future); templates; retries; delivery tracking.
- Integration: consumes domain events to notify managers/owners/cashiers; emits notifications.* (async).

### 16) Product Catalog Service
- Responsibility: product templates/types; dynamic attribute schema definitions; validation rules for order specs.
- Integration: emits catalog.*; consumed by Orders/POS/Admin UI and Analytics (async).

### 17) ETL / Analytics Service
- Responsibility: event ingestion and transformations; daily/monthly summaries; dashboards (branch open-day movement volumes, payment method distribution, funding account activity, balances, product insights).
- Integration: consumes most domain events; optionally emits analytics.* signals (async).


## Agreements on architecture
- Services are decomposed by domain ownership; no shared databases between services.
- Gateway is policy enforcement only; domain logic remains in services.
- Inter-service communication is async-first via RabbitMQ; sync calls are minimized.
- Finance Governance (BranchFinancialDay + FundingAccounts) gates branch operations through business_day_id usage.
- Audit is per-service append-only; centralized observability is used for investigations.
