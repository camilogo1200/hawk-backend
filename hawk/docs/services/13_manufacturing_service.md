# 13. Manufacturing / Production Service
- main objective:
  - Own execution tracking of manufacturing work for an order: work progress, produced quantity updates, and defect recording signals.
  - Emit authoritative production facts that Orders uses to update its aggregate state and quantities (produced_qty/defective_qty).
  - Keep manufacturing execution concerns separate from Orders’ core lifecycle rules and Delivery recordkeeping.

- main responsibilities:
  - Production workflow tracking (lightweight in v1):
    - start/stop work on an order
    - record progress increments (produced units)
    - record defect observations (defective units) for analysis and quality feedback
  - Production state reporting:
    - reflect whether an order is in WORK_IN_PROGRESS and related operational statuses
  - Emit production events:
    - produced progress updates
    - defect counts
    - “production complete” signals (to drive Orders → FINISHED_ORDER when appropriate)

- specifications:
  1) Scope and relationship to Orders:
     1.1 Production is scoped to order_id and inherits company_id/branch_id from the order.
     1.2 Orders remains the source of truth for the order state machine.
     1.3 Production emits facts; Orders consumes them and decides state transitions and invariant enforcement.
  2) Execution model (v1 pragmatic):
     2.1 Minimal production statuses (local to Production):
         - NOT_STARTED
         - IN_PROGRESS
         - PAUSED (optional)
         - COMPLETED
     2.2 Orders states impacted (conceptually):
         - RAW_MATERIAL_PROVISIONING
         - INVENTORY_ALLOCATED
         - WORK_IN_PROGRESS
         - FINISHED_ORDER
     2.3 Whether Production drives transitions into RAW_MATERIAL_PROVISIONING / INVENTORY_ALLOCATED is a policy choice:
         - v1 can treat those as Orders-controlled states with manual/administrative transitions.
         - Production mainly drives WORK_IN_PROGRESS and completion signals.
  3) Quantities and defects:
     3.1 Production emits incremental facts:
         - produced_increment or produced_total (choose one style; totals are simpler for idempotency)
         - defective_increment or defective_total
     3.2 Orders is responsible for enforcing invariants:
         - defective_qty <= produced_qty
         - produced_qty can exceed ordered_qty only if explicitly allowed (default: clamp/deny)
     3.3 Option B alignment (explicit):
         - defects must be reworked/replaced; deliverable_qty remains ordered_qty.
         - defective_qty remains tracked for analysis and reporting.
  4) Allow deliveries before completion:
     4.1 Production completion is not a hard prerequisite for deliveries (explicit decision).
     4.2 Therefore, Production must not assume “completed” implies “fully delivered” or vice versa.
  5) Org/Staff/Device enforcement (async always):
     5.1 Maintain local Org projection (company/branch ACTIVE checks).
     5.2 Maintain local Staff projection for role-based permissions:
         - who can start/stop work, record production, record defects (roles to be defined; can start with manager/operator).
     5.3 Strict branch binding:
         - device branch must match order.branch_id for production writes.
  6) Idempotency:
     6.1 Production updates must be safe under retries.
     6.2 Prefer emitting “totals” with a monotonic version (recommended):
         - produced_total, defective_total, version
         - Orders applies only if version is newer.
  7) Observability and audit:
     7.1 Every production update records:
         - actor keycloak_user_id
         - device_id
         - request_id/correlation_id
         - timestamp and optional workstation identifier (future)
     7.2 Production events are critical for operational dashboards and ETL.

- events generated on this domain:
  - manufacturing.work_started
    - specific functionality for the event:
      - Signals production has begun for order_id.
      - related services / domains :
        - Orders (may transition into WORK_IN_PROGRESS),
        - Analytics/ETL,
        - Observability.
  - manufacturing.production_updated
    - specific functionality for the event:
      - Publishes produced_total (and optionally produced_increment) and defective_total, plus a monotonic version.
      - related services / domains :
        - Orders (update produced_qty/defective_qty and possibly state),
        - Admin dashboards/ETL.
  - manufacturing.defect_recorded (optional if separated from production_updated)
    - specific functionality for the event:
      - Publishes defect details/metrics (counts, reason codes) for analysis.
      - related services / domains :
        - Orders (defective_qty update),
        - Analytics/ETL,
        - Quality reporting (future).
  - manufacturing.work_completed
    - specific functionality for the event:
      - Signals manufacturing is complete for order_id (production perspective).
      - related services / domains :
        - Orders (may transition to FINISHED_ORDER),
        - Delivery (optional planning),
        - Notifications (optional).

- events consumed (key dependencies):
  - orders.order_created / orders.order_state_changed
    - used to initialize production tracking context and ensure the order is eligible for production updates.

- agreements on architecture:
  - Manufacturing/Production is a separate microservice to keep execution tracking and operational telemetry decoupled from Orders’ lifecycle aggregate.
  - Orders remains authoritative for:
    - final order state transitions
    - enforcing invariants on quantities and delivery totals
  - Production provides authoritative facts:
    - produced_qty progress
    - defective_qty observations (tracked for analysis)
    - completion signal
  - Option B alignment is enforced at the Orders aggregate:
    - deliverable_qty remains ordered_qty; defects must be reworked/replaced.
  - Deliveries can occur before FINISHED_ORDER (explicit decision), so Production is not a delivery gate.
  - Async always:
    - Manufacturing consumes Org and Staff events for authorization and status checks.
    - Orders consumes manufacturing.* events to update order state/quantities idempotently.
