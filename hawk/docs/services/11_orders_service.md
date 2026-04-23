# 11. Orders Service (Manufacturing Orders)
- main objective:
    - Own the lifecycle of a manufacturing order as a whole (single-SKU for now), from creation through production completion and delivery completion.
    - Provide the canonical order state machine and domain language for manufacturing execution, including defect tracking at the order level.
    - Coordinate with Production/Manufacturing and Delivery domains via events (event-driven), while remaining the source of truth for the order aggregate.

- main responsibilities:
    - Order lifecycle and state machine ownership:
        - enforce valid transitions across the agreed manufacturing + delivery states
        - expose order status for POS/Admin
    - Quantities and quality facts at the order level:
        - ordered_qty (requested)
        - produced_qty (progress toward completion)
        - defective_qty (record of defects found; not necessarily reducing deliverable_qty under Option B)
        - deliverable_qty tracking per policy (Option B: defects reworked/replaced; deliverable_qty == ordered_qty)
    - Delivery readiness and completion tracking:
        - allow deliveries before the order is fully finished (partial deliveries permitted)
        - move order between delivery-related states including partial delivery status
    - Audit attribution:
        - every state transition and quantity update attributed to user_id + device_id + branch_financial_day_id (when relevant)

- specifications:
    1) Order aggregate scope:
       1.1 Entire order is a single manufacturing order entity (explicit decision).
       1.2 Current scope is single-SKU per order.
       - Future crucial decision: if/when orders become multi-SKU or require per-line manufacturing/fulfillment, revisit boundaries (order vs order-line aggregates), state model, and event vocabulary.
       1.3 Order is scoped to company_id + branch_id and is bound to device branch (strictest rule).
    2) Order state machine (explicit agreed list + refinements):
       2.1 Core states (as agreed):
       - CREATED
       - AWAITING_PAYMENT
       - PAID
       - FAILED_PAYMENT
       - CANCELLED
       - PENDING
       - CONFIRMED
       - RAW_MATERIAL_PROVISIONING
       - INVENTORY_ALLOCATED
       - WORK_IN_PROGRESS
       - FINISHED_ORDER   (renamed from FINISHED_PRODUCT; explicit decision)
       - PENDING_DELIVER
       - (Delivery completion statuses below)
       - DELIVERED
       - RETURNED_ITEM
       - WARRANTY_RETURN
       2.2 Partial delivery requirement:
       - Support PARTIALLY_DELIVERED (explicit requirement).
       - Replace “pending completion” ambiguity with a clear state:
       - PARTIALLY_DELIVERED indicates at least one delivery occurred and remaining_qty_to_deliver > 0.
       - PENDING_DELIVER is used when nothing has been delivered yet and the order is ready/allowed to deliver.
       2.3 Delivery can occur before FINISHED_ORDER (explicit decision):
       - Orders can transition into delivery states even while production is in progress, provided business rules allow.
    3) Quantities and defects:
       3.1 Track ordered_qty as the contractual quantity.
       3.2 Track produced_qty and defective_qty at the order level:
       - Example: defective_qty = 5 of 100 manufactured.
       3.3 Option B (explicit decision):
       - deliverable_qty equals ordered_qty (defects must be reworked/replaced).
       - defective_qty is retained for analysis but does not reduce the contractual deliverable amount.
       3.4 The service must maintain invariants:
       - 0 <= produced_qty
       - 0 <= defective_qty <= produced_qty
       - delivered_qty <= ordered_qty
       - remaining_qty_to_deliver = ordered_qty - delivered_qty
    4) Payment and order gating:
       4.1 Orders can require payment gating:
       - CREATED → AWAITING_PAYMENT → PAID or FAILED_PAYMENT
       4.2 Cancellation is allowed per policy (CANCELLED).
       4.3 Exact “when production starts relative to payment” is enforceable via transitions:
       - E.g., only PAID orders can move to RAW_MATERIAL_PROVISIONING (policy can be configured per business rule).
    5) Delivery tracking minimalism (explicit):
       5.1 No carrier/tracking workflow is modeled; however, delivery records store:
       - carrier_company (optional)
       - tracking_id (optional)
       - delivery note fields as needed
       5.2 DeliveryCancelled is required (explicit):
       - Used to cancel a delivery record without adding complex carrier workflows.
    6) Return/Warranty lifecycle:
       6.1 RETURNED_ITEM and WARRANTY_RETURN are recognized in the state list.
       6.2 However, returns/warranty are a separate lifecycle track and are out of current scope (explicit), to revisit later.
    7) Org/Staff/Device enforcement:
       7.1 Orders consumes Org events and keeps local projection for company/branch ACTIVE checks (async always).
       7.2 Orders consumes Staff events for role-based permissions (async always):
       - e.g., cashier can create order; manager approvals if needed (policy).
       7.3 Strict branch binding:
       - device branch must equal order.branch_id for writes.
    8) Event-driven integration (no synchronous orchestration as default):
       8.1 Orders emits domain events on state changes and quantity milestones.
       8.2 Production/Delivery services react to events and emit completion facts back as events.
       8.3 Orders handlers must be idempotent (at-least-once bus).

- events generated on this domain:
    - orders.order_created
        - specific functionality for the event:
            - Announces a new manufacturing order exists and is in CREATED state.
            - related services / domains :
                - Payments (if order triggers payment flows),
                - Production/Manufacturing (prep planning),
                - Delivery (planning),
                - Analytics/ETL.
    - orders.order_payment_required
        - specific functionality for the event:
            - Signals transition to AWAITING_PAYMENT; used to initiate payment UX/workflows.
            - related services / domains :
                - Payments, Sales (if sale linked), Notifications (optional).
    - orders.order_paid
        - specific functionality for the event:
            - Signals order is PAID; production may begin depending on business rules.
            - related services / domains :
                - Production/Manufacturing, Inventory (future), Delivery.
    - orders.order_payment_failed
        - specific functionality for the event:
            - Signals FAILED_PAYMENT; may trigger retry/cancel policies.
            - related services / domains :
                - Payments, Notifications, Admin UI.
    - orders.order_cancelled
        - specific functionality for the event:
            - Signals CANCELLED; downstream services stop work and may compensate.
            - related services / domains :
                - Production/Manufacturing (stop), Delivery (cancel deliveries), Payments (refund policy), Analytics/ETL.
    - orders.order_state_changed
        - specific functionality for the event:
            - Generic state transition event (from_state → to_state) with reason and actor attribution.
            - related services / domains :
                - Production/Manufacturing, Delivery, Analytics/ETL, Observability.
    - orders.production_progress_updated
        - specific functionality for the event:
            - Publishes produced_qty and defective_qty updates for reporting and downstream planning.
            - related services / domains :
                - Production/Manufacturing (coordination), Analytics/ETL, Admin dashboards.
    - orders.order_ready_for_delivery
        - specific functionality for the event:
            - Signals transition to PENDING_DELIVER (first delivery can be created).
            - related services / domains :
                - Delivery service, Notifications (optional).
    - orders.order_partially_delivered
        - specific functionality for the event:
            - Signals PARTIALLY_DELIVERED with delivered_qty and remaining_qty_to_deliver.
            - related services / domains :
                - Delivery service (subsequent deliveries), Analytics/ETL.
    - orders.order_delivered
        - specific functionality for the event:
            - Signals DELIVERED (delivered_qty == ordered_qty).
            - related services / domains :
                - Delivery service (finalization), Analytics/ETL, Notifications (optional).
    - orders.delivery_cancelled (order-level signal; delivery-level detail lives in Delivery service)
        - specific functionality for the event:
            - Announces a delivery attempt was cancelled (minimal workflow).
            - related services / domains :
                - Delivery, Admin UI, Observability.

- agreements on architecture:
    - Orders Service is the source of truth for the manufacturing order aggregate and its state machine.
    - Entire order is the lifecycle unit (single-SKU for now), with an explicit future boundary warning if multi-SKU emerges.
    - State model includes the agreed statuses and adds:
        - FINISHED_ORDER (renamed from FINISHED_PRODUCT)
        - PARTIALLY_DELIVERED (explicit requirement)
        - PENDING_DELIVER reserved for “ready to start deliveries, none delivered yet”
    - Partial deliveries are modeled by creating delivery records, not by adding complex carrier workflows.
    - Deliveries can occur before FINISHED_ORDER (explicit decision).
    - Defects are recorded at order level:
        - defective_qty tracked for analysis
        - Option B chosen: deliverable_qty remains ordered_qty; defects must be reworked/replaced.
    - Return/warranty are acknowledged but out of current scope as a separate lifecycle track.
    - Async always:
        - Orders enforces Org and Staff constraints via local projections fed by events.
        - Integration with Production/Delivery is event-driven, idempotent, and at-least-once safe.
