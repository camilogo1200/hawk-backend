# 8. Cash Management Service
- main objective:
    - Own cashier drawer sessions (cash custody) and cash operations for a branch during an open business day.
    - Provide strict controls for cash handling: opening float, per-session tracking, and end-of-session reconciliation.
    - Ensure branch day closure is impossible until all drawers (cash sessions) are closed.

- main responsibilities:
    - CashSession lifecycle (per cashier, concurrent per branch):
        - open drawer session with declared opening cash (float)
        - track cash movements (optional payouts/drops/adjustments)
        - close session with counted cash and computed variance
    - Custody tracking:
        - attribute every cash payment to a specific cash_session_id (enforced jointly with Payments/Gateway)
    - Reconciliation support:
        - provide expected vs counted cash totals and variances per session
        - provide branch-level summary to support end-of-day processes
    - Governance:
        - cashier can close their own drawer
        - manager cannot close BranchFinancialDay if any cash sessions are open (enforced in finance governance)

- specifications:
    1) Scope and invariants:
       1.1 CashSession is scoped to exactly one branch_id and one BranchFinancialDay (business_day_id).
       1.2 Multiple cash sessions can be active concurrently within a branch day.
       1.3 A cashier must have an active CashSession to accept/record CASH payments (explicit decision).
    2) Session state model (v1):
       2.1 OPEN → CLOSED
       2.2 Include timestamps, opened_by, closed_by (usually same cashier), device_id attribution.
    3) Opening float:
       3.1 Opening float is declared at CashSessionOpened and is a financial fact (used for expected cash computation).
       3.2 The opening float is included in reconciliation calculations.
    4) Cash movements:
       4.1 Optional operations:
       - payout (cash leaves drawer)
       - drop (cash moved to safe)
       - adjustment (exception handling with reason)
       4.2 Each movement must capture:
       - amount, reason, actor user_id, device_id, request_id
    5) Close session reconciliation:
       5.1 At close, cashier declares counted cash.
       5.2 Service computes expected cash:
       - opening_float + sum(cash_in) - sum(cash_out) ± adjustments
       5.3 Service records variance (counted - expected) and requires reason for non-zero variance.
       5.4 Settlement semantics:
       - cash custody is cleared at session close (as per agreed model).
    6) Business-day gate:
       6.1 BranchFinancialDay must be OPEN to open a CashSession.
       6.2 Manager cannot close BranchFinancialDay if any CashSession remains OPEN (explicit decision).
    7) Org/Staff enforcement (async always):
       7.1 Maintain local Org projection; deny operations for inactive company/branch.
       7.2 Maintain local Staff projection:
       - only CASHIER role can open/close their own drawer
       - manager may have view/reporting permissions but does not close cashier drawers.
    8) Integration constraints:
       8.1 Cash payments are executed/recorded by Payments service but must reference cash_session_id.
       8.2 Cash Management provides validation surfaces (or event-driven checks) to ensure session is OPEN.

- events generated on this domain:
    - cash.cash_session_opened
        - specific functionality for the event:
            - Announces a new drawer session is open with opening float.
            - related services / domains :
                - Payments (cash payment validation), Ledger (opening float posting if modeled), BranchFinancialDay governance (day cannot close while any session open), Analytics/ETL.
    - cash.cash_movement_recorded
        - specific functionality for the event:
            - Announces payouts/drops/adjustments; impacts expected cash.
            - related services / domains :
                - Ledger (journal entries), Admin reporting, Branch-level reconciliation.
    - cash.cash_session_closed
        - specific functionality for the event:
            - Announces session closure, expected vs counted and variance.
            - related services / domains :
                - Ledger (variance posting), BranchFinancialDay close precondition checks, Analytics/ETL.

- agreements on architecture:
    - Cash Management is a separate microservice, distinct from Payments:
        - Payments records CASH payments but must attribute them to cash_session_id.
        - Cash Management owns the drawer lifecycle and reconciliation.
    - Governance:
        - cashier can close their own drawer session.
        - manager closes BranchFinancialDay, but only after all cashier sessions are closed (explicit precondition).
    - Strict enforcement:
        - CASH payments require an active CashSession (explicit decision).
        - CashSession is tied to a branch business day (business_day_id).
    - Event-driven integration:
        - emits session opened/closed and cash movements.
        - Ledger consumes for double-entry postings.
        - Finance day closing logic (likely owned by a finance governance component or Payments/Ledger) enforces “no open sessions” rule via events/projections.
    - Async always:
        - consumes Org and Staff events for authorization and status enforcement.
