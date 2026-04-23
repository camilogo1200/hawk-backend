# 7. Payments Service
- main objective:
    - Own the lifecycle of payments (split tender), payment attempts, and money-movement execution (cash/wallet/bank/card).
    - Provide a unified interface for POS/Admin to record/execute payments while isolating provider integrations.
    - Own the Refund domain lifecycle (request → manager approval → execution), including evidence references and origin selection.
    - Emit authoritative events consumed by Sales (sale-paid determination), Ledger (double-entry postings), and Orders (compensations when needed).

- main responsibilities:
    - Payment operations:
        - create payment attempts against a sale (or other payable reference)
        - support multiple payment methods per sale (split payments)
        - record success/failure and execution references
    - Money source tracking:
        - for wallet/bank payments: link to a specific FundingAccount (branch-owned)
        - for cash payments: require an active CashSession (drawer) and include cash_session_id
    - Refund operations:
        - cashier initiates refund request (with original sale/order reference, amount, proposed origin, customer, reason, evidence)
        - manager approves
        - cashier executes after approval (and only on the business day of execution)
        - refunds can be executed from a different origin than the original payment
    - Provider isolation (future):
        - integrate with card processors / wallet providers later via adapters
        - keep the core payment state machine provider-agnostic

- specifications:
    1) Split tender model:
       1.1 A single sale can be paid by multiple payment parts (method + amount).
       1.2 Payment methods include at least:
       - CASH, WALLET, BANK_TRANSFER, CARD (expandable)
       1.3 Each payment part is its own entity:
       - payment_id, sale_id, method, amount, status, timestamps, provider references (if any)
       1.4 Payment success is authoritative in Payments; Sales uses Payments events to compute sale coverage.
    2) Branch and business-day governance:
       2.1 Payments execution requires BranchFinancialDay OPEN (for the branch).
       2.2 Payment requests must operate strictly within the device’s registered branch.
       2.3 Cash payment rules:
       - require active CashSession
       - payment must include cash_session_id to attribute cash to the drawer
       2.4 Wallet/bank rules:
       - require ACTIVE FundingAccount for the branch (wallet/bank is branch-owned)
    3) Clearing accounts (industry-aligned accounting):
       3.1 Non-cash methods (card/wallet/bank transfer where settlement is delayed) should use clearing/receivable assets conceptually:
       - e.g., Asset:CardClearing:Provider or Asset:Receivable:PSP
       3.2 Settlement events (future) move funds from clearing into bank and record fees.
    4) Refund domain (planned for next iteration, shaped now):
       4.1 Refund request fields (minimum agreed):
       - origin selection (cash/wallet/bank/card), amount, customer, reason/description,
       original sale/order reference, and evidence asset references
       4.2 Refund state machine:
       - REQUESTED → APPROVED → EXECUTED
       - plus REJECTED / FAILED / CANCELLED as needed
       4.3 Governance:
       - cashier initiates
       - manager must approve
       - cashier executes only after approval
       4.4 Timing rule:
       - refund can be requested on any day
       - refund is recorded on the business day it is executed (executed_business_day_id)
       4.5 Origin flexibility:
       - refund may use a different origin than the original payment method (explicit decision)
       4.6 Execution constraints:
       - requires BranchFinancialDay OPEN
       - if cash origin: requires active CashSession
       - if wallet/bank: requires ACTIVE FundingAccount
    5) Evidence attachments:
       5.1 Payments stores evidence as references (asset_id), not raw blobs.
       5.2 Uploads use upload-token flow (signed JSON authorize → upload → asset_id).
    6) Org/Staff enforcement (async always):
       6.1 Payments keeps local Org projection to deny operations for inactive company/branch.
       6.2 Payments keeps local Staff projection to enforce:
       - employee active
       - employee has the required role (manager approval vs cashier actions)
    7) Idempotency and eventing:
       7.1 Payment and refund commands must be idempotent (client retries are expected).
       7.2 Events must be at-least-once safe; consumers must dedupe by event_id and domain identifiers.
       7.3 Use Outbox for event publication to RabbitMQ.

- events generated on this domain:
    - payments.payment_initiated
        - specific functionality for the event:
            - Announces a payment attempt started (useful for audit and UI progress).
            - related services / domains :
                - Sales (optional UI state), Observability, Admin reporting.
    - payments.payment_succeeded
        - specific functionality for the event:
            - Authoritative confirmation that a payment part succeeded (method, amount, sale_id, cash_session_id/funding_account_id).
            - related services / domains :
                - Sales (coverage computation), Ledger (post journal entries), Cash Mgmt (cash attribution checks), Analytics/ETL.
    - payments.payment_failed
        - specific functionality for the event:
            - Authoritative failure signal with error reason code.
            - related services / domains :
                - Sales (payment status), Admin UI, Observability.
    - payments.refund_requested
        - specific functionality for the event:
            - New refund request created by cashier, includes proposed origin and evidence references.
            - related services / domains :
                - Sales (refund trace), Ledger (no posting yet), Orders (potential future compensation policy), Notifications (manager alert).
    - payments.refund_approved
        - specific functionality for the event:
            - Manager approval granted; refund becomes executable.
            - related services / domains :
                - Sales (refund trace), Notifications (cashier alert), Audit/reporting.
    - payments.refund_executed
        - specific functionality for the event:
            - Authoritative signal that money has moved; includes executed origin and executed_business_day_id.
            - related services / domains :
                - Ledger (contra-revenue posting + origin asset reduction),
                - Sales (refund trace),
                - Orders (if linked and policies require cancellation/compensation),
                - Analytics/ETL.
    - payments.refund_failed
        - specific functionality for the event:
            - Execution failed; includes error codes.
            - related services / domains :
                - Sales, Admin UI, Observability.
    - payments.refund_cancelled
        - specific functionality for the event:
            - Refund request cancelled (policy).
            - related services / domains :
                - Sales, Audit/reporting.

- agreements on architecture:
    - Payments is a separate microservice (explicit) and is the source of truth for payment/refund lifecycles.
    - Split payments are supported and are first-class.
    - Branch ownership of settlement targets:
        - card settles into the branch’s own bank account (explicit decision).
        - wallet payments are credited to the specific branch wallet FundingAccount.
    - Business-day gate:
        - all payment execution requires BranchFinancialDay OPEN.
        - cash payments require an active CashSession and must be attributed to cash_session_id.
    - Refund governance:
        - cashier initiates; manager approves; cashier executes after approval.
        - refunds can be executed using a different origin than the original payment.
        - refunds are accounted on the day of execution (executed_business_day_id).
        - evidence attachments are references (asset_id), not stored inline.
    - Sales perspective trace:
        - Sales must track refunds/payments by consuming Payments events (Payments remains authoritative).
    - Event-driven integration:
        - Payments emits events; Ledger posts double-entry; Sales updates sale state; Orders may compensate based on refund executed.
    - Provider integrations are deferred:
        - v1 can record payments without external provider flows; adapters come later without changing core domain contracts.
