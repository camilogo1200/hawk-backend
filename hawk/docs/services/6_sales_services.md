# 6. Sales Service
- main objective:
    - Own the commercial “sale/receipt” record and its lifecycle, independent from payment provider mechanics.
    - Support POS workflows for creating sales, attaching line items, linking customers, and tracking whether a sale is paid.
    - Maintain a readable trace of payment/refund status from the sales perspective while delegating execution to Payments.

- main responsibilities:
    - Sale lifecycle:
        - create sale
        - add/update/remove line items
        - finalize totals (tax/discounts as applicable)
        - mark sale as PAID when Payments confirms full coverage
    - Customer association:
        - attach customer_id (optional)
    - Sales visibility:
        - provide read views for POS and Admin (separate API surfaces)
    - Refund trace (from Sales perspective):
        - maintain projections of refunds (refund_id, status, amount, executed_origin) by consuming Payments events

- specifications:
    1) Core invariants:
       1.1 A Sale is scoped to exactly one company_id and one branch_id.
       1.2 Sale may optionally reference customer_id (anonymous sales supported).
       1.3 Sale total is covered by one or more successful payments (split tender):
       - sum(successful payment amounts) == sale.total_amount ⇒ sale transitions to PAID.
    2) Sale state model (v1 pragmatic):
       2.1 Minimal states:
       - OPEN (editable)
       - PARTIALLY_PAID (some payments succeeded but not enough)
       - PAID (fully covered)
       - VOIDED/CANCELLED (if allowed in v1; can be deferred)
       2.2 Sale becomes PAID only via authoritative Payments events (not via client assertion).
    3) Separation from Payments:
       3.1 Sales does not integrate with payment providers.
       3.2 Sales does not own payment attempts; it references payment_ids for traceability.
       3.3 Sales consumes Payments events to update sale payment status.
    4) Branch/day/device governance:
       4.1 Sales operations require:
       - BranchFinancialDay OPEN (enforced in finance domains; Sales may enforce or defer to Payments gate depending on flow)
       - strict branch binding (device branch must equal sale.branch_id)
       4.2 Every write must capture device_id and actor user_id for audit.
    5) Org and Staff enforcement (async always):
       5.1 Sales keeps local Org projection to reject operations for inactive company/branch.
       5.2 Sales keeps local Staff projection to enforce employee is active and assigned to the device branch.
    6) Read/query patterns:
       6.1 POS queries are optimized for speed and simplicity (recent sales, current open sale, etc.).
       6.2 Admin queries can be richer (filters by date range, cashier, customer, payment status).
       6.3 For heavy analytics, the plan is to offload to ETL/data warehouse later (explicit intention).
    7) Refund trace:
       7.1 Refund requests and execution live in Payments, but Sales must show:
       - refund requested/approved/executed/failed
       - association to sale and reason/evidence (as references)
       7.2 Sales projections must be idempotent and event-driven.

- events generated on this domain:
    - sales.sale_created
        - specific functionality for the event:
            - Announces a sale exists; Payments can begin accepting payment attempts against it.
            - related services / domains :
                - Payments (payment initiation), Ledger (eventual posting via Payments), Analytics/ETL.
    - sales.sale_total_finalized
        - specific functionality for the event:
            - Signals totals are locked (tax/discount final). Payments should treat amount as authoritative.
            - related services / domains :
                - Payments, Ledger, Admin reporting.
    - sales.sale_paid
        - specific functionality for the event:
            - Emitted when Sales determines (from Payments events) the sale is fully covered.
            - related services / domains :
                - Orders (if sale triggers manufacturing order creation), Notifications (optional), Analytics/ETL.
    - sales.sale_voided_or_cancelled (if included in v1; otherwise defer)
        - specific functionality for the event:
            - Announces sale is voided/cancelled; Payments should stop accepting new attempts (policy).
            - related services / domains :
                - Payments, Ledger (no postings or reversal policies), Audit/reporting.

- events consumed (key dependencies):
    - payments.payment_succeeded / payments.payment_failed
        - used to update sale payment coverage state
    - payments.refund_requested / approved / executed / failed
        - used to build sales-side refund trace

- agreements on architecture:
    - Sales is separated from Payments (explicit): Sales owns the commercial record; Payments owns money movement execution.
    - Split payments are supported:
        - A single sale can have multiple payment parts with different tender types.
    - Strict device/branch rule applies:
        - The sale’s branch must match the device’s registered branch (enforced through gateway/device claims + service checks).
    - Sales must not call Payments synchronously for every read; it builds its view via events for trace where appropriate.
    - Async always for Org and Staff:
        - Sales consumes org.* and staff.* events to enforce company/branch active and branch assignment without hot-path calls.
    - Refunds:
        - Refund domain lives in Payments, but Sales must display refund operations linked to the sale for operational clarity.
    - Analytics:
        - Monthly insights and dashboards are intended to be offloaded via ETL (avoid heavy OLTP analytics).
