# 9. Ledger Service
- main objective:
    - Provide an append-only, double-entry accounting journal per branch (“separate books per branch”).
    - Record all financial facts (sales revenue, cash custody, wallet/bank assets, refunds, variances) as immutable journal entries.
    - Enable reconciliation at cashier-session close and branch business-day close without mutating historical facts (use reversals/adjustments).

- main responsibilities:
    - Maintain the canonical accounting journal:
        - JournalEntry (header) + JournalLines (debits/credits)
        - strict double-entry: total debits == total credits
    - Define and manage chart-of-accounts (CoA) per company/branch (v1 can start simple):
        - Assets: Cash drawers, Wallets, Banks, Clearing accounts
        - Liabilities: Cashier custody (if modeled), Taxes payable
        - Revenue and Contra-revenue (refunds)
        - Expense categories (later: fees, chargebacks)
    - Post entries derived from domain events:
        - payment succeeded, refund executed, cash movement recorded, variances, funding transfers (future)
    - Provide read/reporting views for Admin (operational, not heavy analytics):
        - daily summaries, cash variances, wallet/bank movements, refund totals
    - Support audit:
        - every entry tied to business_day_id, branch_id, device_id, actor user_id, and correlation/request ids.

- specifications:
    1) Separate books per branch (explicit decision):
       1.1 Ledger entries are always scoped to branch_id (and company_id).
       1.2 Branch-level reporting is the default; company-level rollups are a reporting concern (ETL later).
    2) Append-only semantics:
       2.1 No in-place edits of posted journal entries.
       2.2 Corrections occur via:
       - reversing entries and posting corrected entries, or
       - explicit adjustment entries with reason codes.
    3) Business day alignment:
       3.1 Every financial posting must reference the BranchFinancialDay (business_day_id) of execution.
       3.2 Refund rule alignment:
       - refunds requested earlier are posted on executed_business_day_id (explicit decision).
    4) Posting sources and idempotency:
       4.1 Ledger consumes events from Payments and Cash Management (and later others).
       4.2 Must be idempotent:
       - dedupe by event_id and/or deterministic posting_key (e.g., payment_id/refund_id).
       4.3 At-least-once delivery is assumed; ledger must not double-post.
    5) Core posting rules (conceptual, not final CoA):
       5.1 Cash payment succeeded:
       - Dr Asset:Cash:Drawer:<cash_session_id>
       - Cr Revenue:Sales (+ taxes payable if applicable)
       5.2 Wallet payment succeeded:
       - Dr Asset:Wallet:<funding_account_id>
       - Cr Revenue:Sales (+ taxes payable)
       5.3 Bank transfer succeeded:
       - Dr Asset:Bank:<funding_account_id> (or clearing if delayed)
       - Cr Revenue:Sales
       5.4 Refund executed (contra-revenue):
       - Dr ContraRevenue:Refunds (and/or tax adjustments as policy)
       - Cr Asset:<origin> (cash drawer / wallet / bank / clearing)
       5.5 Cash session variance:
       - Over: Dr Asset:Cash:Drawer, Cr Income:CashOverShort (or separate)
       - Short: Dr Expense:CashOverShort, Cr Asset:Cash:Drawer
       - (Exact accounts can be chosen in the CoA design)
    6) Relationship to Payments/Cash:
       6.1 Ledger is not the execution authority; it reflects execution facts.
       6.2 Payments is authoritative for payment/refund success; Cash Mgmt is authoritative for drawer reconciliation.
    7) Org/Staff enforcement (async always):
       7.1 Maintain local Org projection to ensure branch/company is valid for postings.
       7.2 Actor identity is carried from upstream events; ledger does not re-authorize human actions but records them.
    8) Reporting and OLTP boundaries:
       8.1 Ledger provides operational queries (day totals, account balances).
       8.2 Heavy analytics (monthly insights, dashboards) is offloaded via ETL to protect OLTP (explicit intention).
    9) Security and audit:
       9.1 Every entry must include:
       - branch_id, company_id, business_day_id
       - actor keycloak_user_id
       - device_id
       - correlation_id/request_id
       - source identifiers (payment_id/refund_id/cash_session_id)

- events generated on this domain:
    - ledger.journal_entry_posted
        - specific functionality for the event:
            - Announces a journal entry was posted (for downstream reporting/ETL).
            - related services / domains :
                - Analytics/ETL, Admin reporting, Observability.
    - ledger.posting_failed
        - specific functionality for the event:
            - Signals ledger could not post due to validation/idempotency/config issues.
            - related services / domains :
                - Payments (compensation/alert), Cash Mgmt (alert), Observability, Admin UI.
    - ledger.branch_day_reconciled (optional, if Ledger computes reconciliation summaries)
        - specific functionality for the event:
            - Publishes end-of-day reconciliation metrics per branch and business day.
            - related services / domains :
                - Organization/Finance governance, Admin reporting, Notifications.

- events consumed (key dependencies):
    - payments.payment_succeeded
    - payments.refund_executed
    - cash.cash_movement_recorded
    - cash.cash_session_closed
    - (optional future) funding.transfer_recorded, settlement.completed

- agreements on architecture:
    - Ledger is a separate microservice (decision pending earlier was raised; now aligned with broader finance complexity).
    - Separate books per branch is an explicit requirement; ledger enforces branch scoping.
    - Append-only journal and double-entry semantics are required.
    - Event-driven postings:
        - Ledger consumes execution facts (Payments, Cash Mgmt) and posts deterministic journal entries.
        - Idempotency is mandatory (at-least-once bus).
    - Refund accounting:
        - Refund requests can occur any day; journal postings occur on the business day of execution.
        - Refunds are posted as contra-revenue (not by mutating historical sales).
    - Operational boundaries:
        - Ledger offers OLTP-friendly operational queries.
        - Monthly insights and heavier analytics are planned via ETL/data warehouse to avoid OLTP burden.
