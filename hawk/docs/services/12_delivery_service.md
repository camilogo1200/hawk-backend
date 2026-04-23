# 12. Delivery Service
- main objective:
    - Own delivery records for manufacturing orders, enabling partial and full deliveries with minimal workflow complexity.
    - Provide a clear, auditable record of what quantities were delivered, when, by whom, and from which device.
    - Support delivery cancellation and lightweight tracking fields without modeling a full carrier/tracking workflow.

- main responsibilities:
    - Delivery record lifecycle:
        - create a delivery for an order (partial or full)
        - cancel a delivery (DeliveryCancelled)
        - (optionally) mark delivery as completed if you choose a two-step create/complete; v1 can be single-step “created = completed”
    - Delivery quantity tracking:
        - record delivered_qty per delivery
        - ensure cumulative delivered_qty across deliveries never exceeds order.ordered_qty
    - Minimal package tracking fields:
        - carrier_company (optional)
        - tracking_id (optional)
        - notes/metadata
    - Emit delivery facts back to Orders service via events for state transitions:
        - transition Orders from PENDING_DELIVER → PARTIALLY_DELIVERED → DELIVERED

- specifications:
    1) Scope and invariants:
       1.1 Delivery is scoped to a single order_id (manufacturing order).
       1.2 Delivery is scoped to company_id + branch_id derived from the order context (strict branch binding).
       1.3 Delivery records must enforce:
       - delivered_qty > 0
       - delivered_qty <= remaining_qty_to_deliver at time of creation (based on local projection of order state/qty)
       - sum(delivered_qty for non-cancelled deliveries) <= order.ordered_qty
       1.4 Delivery is allowed before FINISHED_ORDER (explicit decision).
    2) Partial and full deliveries:
       2.1 Partial deliveries are first-class:
       - Multiple deliveries can exist for the same order.
       2.2 Full delivery occurs when cumulative delivered_qty == ordered_qty.
       2.3 Orders state naming agreement:
       - PENDING_DELIVER: ready to deliver but nothing delivered yet
       - PARTIALLY_DELIVERED: at least one delivery completed and remaining_qty_to_deliver > 0
       - DELIVERED: cumulative delivered_qty == ordered_qty
    3) Workflow minimalism (explicit):
       3.1 No carrier/tracking workflow:
       - We do not model shipment states, checkpoints, or carrier callbacks.
       3.2 We only store optional fields:
       - carrier_company, tracking_id
       3.3 DeliveryCancelled exists to handle operational mistakes or reversals without complex flows.
    4) Cancellation semantics:
       4.1 Cancelling a delivery:
       - does not delete the record; sets status=CANCELLED with reason and actor attribution.
       4.2 Cancellation emits events so Orders can recompute delivered totals and correct order state if needed.
    5) Dependencies and projections:
       5.1 Delivery service maintains a local projection of Orders:
       - order_id, ordered_qty, delivered_qty_total, remaining_qty_to_deliver, current_state, branch_id
       5.2 This projection is fed by orders.* events (async always).
       5.3 Delivery never calls Orders synchronously on the hot path.
    6) Org/Staff enforcement (async always):
       6.1 Delivery consumes Org events for local company/branch ACTIVE checks.
       6.2 Delivery consumes Staff events for role checks (e.g., who can create/cancel deliveries).
       6.3 Strict branch binding:
       - device branch must match order.branch_id for delivery creation/cancellation writes.
    7) Audit requirements:
       7.1 Every delivery mutation captures:
       - order_id, company_id, branch_id
       - actor keycloak_user_id
       - device_id
       - request_id/correlation_id
       - optional carrier/tracking metadata
    8) Idempotency:
       8.1 Delivery creation and cancellation must be idempotent (client retries expected).
       8.2 Events are at-least-once; consumers must dedupe by event_id and/or delivery_id.

- events generated on this domain:
    - delivery.created
        - specific functionality for the event:
            - Announces a delivery record was created with delivered_qty and optional tracking fields.
            - related services / domains :
                - Orders (state transitions + delivered totals),
                - Analytics/ETL,
                - Notifications (optional).
    - delivery.cancelled
        - specific functionality for the event:
            - Announces a delivery was cancelled; includes reason and actor attribution.
            - related services / domains :
                - Orders (recompute delivered totals and state),
                - Analytics/ETL,
                - Observability.
    - delivery.tracking_updated (optional, if you allow updates to carrier/tracking fields)
        - specific functionality for the event:
            - Announces carrier_company/tracking_id changes (no workflow semantics).
            - related services / domains :
                - Orders (optional display), Admin UI.

- agreements on architecture:
    - Delivery is a separate microservice to keep “delivery records” simple and auditable, without expanding Orders aggregate complexity.
    - Partial deliveries are supported explicitly and are implemented by creating multiple delivery records.
    - DeliveryCancelled is required (explicit decision).
    - No carrier/tracking workflow is modeled; only optional tracking fields exist (carrier_company, tracking_id).
    - Deliveries can occur before FINISHED_ORDER (explicit decision).
    - Orders remains the source of truth for the overall order state machine; Delivery emits facts that Orders consumes to transition:
        - PENDING_DELIVER → PARTIALLY_DELIVERED → DELIVERED
    - Async always:
        - Delivery consumes Orders events to maintain a local order projection.
        - Delivery consumes Org and Staff events for authorization and status enforcement without synchronous calls.
