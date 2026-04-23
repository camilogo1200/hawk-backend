# 10. Finance Governance Service (BranchFinancialDay + FundingAccounts)
- main objective:
    - Own the financial control-plane for each branch: when a branch is allowed to transact (Business Day) and which money containers are valid (Funding Accounts).
    - Provide the canonical “business day boundary” used to isolate and attribute all financial transactions (sales, payments, refunds, cash movements, ledger postings) to a specific operational day.
    - Enforce governance rules (manager approvals, prerequisites, and close constraints) with strong auditability.

- main responsibilities:
    - BranchFinancialDay lifecycle:
        - open a business day for a branch (manager-only)
        - record opening declared balances for every active funding account
        - close a business day (manager-only) with declared closing balances
        - enforce close preconditions (e.g., no open cashier sessions)
    - FundingAccounts lifecycle (per branch):
        - create/activate/deactivate branch-owned accounts: BANK, WALLET, CASH_SAFE (extendable)
        - manager-only creation and activation decisions (governance)
        - support multiple wallets per branch (explicit requirement)
    - Provide business-day attribution:
        - allow services to determine what day a transaction belongs to
        - require/validate branch_financial_day_id on operations (as per your decision)
    - Audit and compliance:
        - append-only audit for day open/close and account changes, attributed to user_id + device_id

- specifications:
    1) BranchFinancialDay (BFD) as the canonical day boundary:
       1.1 BFD is scoped to (company_id, branch_id) and has a unique business_day_id.
       1.2 BFD status: OPEN | CLOSED (minimum).
       1.3 Only one OPEN BFD per branch at a time.
       1.4 All branch operations that move/recognize money MUST be attributable to a BFD.
       - Preferred: request includes branch_financial_day_id.
       - Service must validate the day is OPEN and belongs to the same branch.
       1.5 BFD is the source for “what day a transaction belongs to”:
       - refunds posted on executed_business_day_id (already agreed).
    2) Day opening governance:
       2.1 Manager must open the day before allowing operations that affect balances.
       2.2 Opening requires declaring starting balances for:
       - every ACTIVE FundingAccount (bank, wallet, cash safe)
       - and optionally initial cash float policies (as configured)
       2.3 Opening is blocked if:
       - branch/company is not ACTIVE (via Org projection).
    3) Day closing governance:
       3.1 Only manager can close the day.
       3.2 Close preconditions:
       - all CashSessions (drawers) for the branch day must be CLOSED (explicit requirement).
       3.3 Closing requires declaring end-of-day balances for each active FundingAccount (and optionally cash safe).
       3.4 Closing “finalizes” the business day boundary for reporting and reconciliation.
    4) FundingAccounts:
       4.1 FundingAccount is scoped to (company_id, branch_id) and has:
       - type: BANK | WALLET | CASH_SAFE (extendable)
       - status: PENDING | ACTIVE | INACTIVE (minimum)
       4.2 Manager is the only actor who can:
       - create funding accounts
       - activate/deactivate them
       4.3 Multiple wallets per branch are supported (explicit requirement).
       4.4 Payments must reference funding_account_id for non-cash methods.
    5) Idempotency and eventing:
       5.1 Open/close commands must be idempotent (client retries expected).
       5.2 Service emits events for BFD state changes and account lifecycle changes.
       5.3 Other services maintain local projections (async always) to avoid hot-path calls.
    6) Audit requirements:
       6.1 Every mutation captures: company_id, branch_id, business_day_id (if applicable),
       actor keycloak_user_id, device_id, request_id/correlation_id, and reason/notes where relevant.
       6.2 Audit is append-only and queryable.

- events generated on this domain:
    - finance.bfd_opened
        - specific functionality for the event:
            - Announces branch financial day is OPEN and provides business_day_id and opening balances snapshot metadata.
            - related services / domains :
                - Payments (allow execution + day attribution),
                - Cash Mgmt (allow opening drawers tied to this day),
                - Ledger (day context for postings),
                - Sales (operational checks if needed),
                - Analytics/ETL.
    - finance.bfd_closing_blocked (optional but useful)
        - specific functionality for the event:
            - Signals close failed due to preconditions (e.g., open drawers).
            - related services / domains :
                - Cash Mgmt (to highlight still-open sessions),
                - Admin UI/Notifications (manager alert),
                - Observability.
    - finance.bfd_closed
        - specific functionality for the event:
            - Announces business day is CLOSED with declared closing balances snapshot metadata.
            - related services / domains :
                - Payments (deny new executions for that day),
                - Cash Mgmt (deny new sessions under closed day),
                - Ledger (end-of-day reconciliation/reporting),
                - Analytics/ETL.
    - finance.funding_account_created
        - specific functionality for the event:
            - Announces a new funding account exists in PENDING state.
            - related services / domains :
                - Payments (account selection lists),
                - Ledger (account mapping),
                - Admin UI.
    - finance.funding_account_activated
        - specific functionality for the event:
            - Makes the funding account usable for payment execution and day-opening balance declarations.
            - related services / domains :
                - Payments, Ledger, Admin UI.
    - finance.funding_account_deactivated
        - specific functionality for the event:
            - Removes the funding account from allowed payment origins and day-opening requirements.
            - related services / domains :
                - Payments (deny selection), Ledger (prevent postings), Admin UI.

- agreements on architecture:
    - Finance Governance is a dedicated microservice (explicit decision) because it is a cross-domain consistency anchor.
    - Business day attribution is mandatory:
        - Branch operations require branch_financial_day_id (or must be deterministically derived and validated).
        - This isolates the set of transactions by day and prevents “floating” transactions without day context.
    - Governance rules are enforced here:
        - manager opens/closes business day,
        - opening requires balances across all active funding accounts,
        - closing is blocked until all cashier drawer sessions are closed.
    - Async always:
        - Payments/Cash/Ledger/Sales consume finance.* events to keep local projections and enforce rules without synchronous calls.
    - This service is the canonical authority for:
        - which funding accounts exist and are ACTIVE,
        - whether the branch is currently allowed to transact (BFD OPEN),
        - and which business day a transaction belongs to.
