# Service: Finance

> **Artifact:** `hawk-finance`
> **Database:** `hawk_finance_db`
> **Version:** 2.1 (Refined — session-gated close, force-close, BFD exception queue)

---

## Bounded Contexts

### 1. Finance Governance Module

**Responsibility:** BranchFinancialDay lifecycle, approval workflows, financial policies, daily snapshots.

**Domain Model:**
- `BranchFinancialDay` — aggregate root. States: `CLOSED → OPEN → CLOSING → CLOSED`. **v2.1:** `CLOSING` = "last call" (begin-close blocks new money sessions; final close requires zero open sessions — transactional row-lock gate; 409 with open-sessions list otherwise)
- `BranchDailySnapshot` — immutable daily financial summary (created at BFD close)
- `Approval` — approval workflow entity. States: `PENDING → APPROVED | REJECTED | EXPIRED | ESCALATED`
- `FinancialPolicy` — configurable rules (thresholds, timeouts)
- `ProvisionalBfdMapping` — tracks provisional → real BFD ID mappings from offline sync
- `BfdExceptionEntry` — **v2.1:** flagged entries for events violating the BFD invariant (sale against a closed BFD via force-closed sessions or offline replay) awaiting managerial resolution

See [Branch Business Day](../business_flows/01_branch_business_day.md) for BFD flows.
See [Daily Snapshots](../business_flows/08_daily_snapshots.md) for snapshot specification.
See [Approval Workflows](../business_flows/06_sync_and_approval_flows.md) for approval state machine.

### 2. Money Management Module

**Responsibility:** Cash position tracking, funding accounts, money movements, cashier sessions.

**Domain Model:**
- `MoneyPosition` — current balance per account per branch
- `Account` — named account (Main Cash Drawer, Card Receipts, Petty Cash, etc.)
- `MoneyMovement` — individual cash-in or cash-out record
- `CashierSession` — money session per cashier per BFD

**Key Operations:**
- Cash-in/out (synchronous command, updates position immediately)
- Money session open/close with cash count and discrepancy calculation
- **v2.1:** manager **force-close** of a session (audited, `UNCOUNTED` variance flag, device notified) — the escape hatch for crashed/offline devices that unblocks BFD close
- Session open validates BFD is `OPEN` under a row-level lock (same DB as BFD → no open/close race)
- Position query for POS bootstrap

See [Money Sessions](../business_flows/05_money_sessions.md) for session lifecycle.

### 3. Ledger Module

**Responsibility:** Double-entry journal, append-only audit trail, account balances.

**Domain Model:**
- `JournalEntry` — append-only. Contains debit and credit legs.
- `LedgerAccount` — chart of accounts (Revenue, Cash, Card Receipts, Liabilities, etc.)
- `AccountBalance` — running balance per account (materialized from journal entries)

**Key Rules:**
- All entries are **append-only** — no updates, no deletes
- Every entry has debit and credit legs that must balance
- Entries are idempotent by `event_id` — replaying events is safe
- Ledger posting is **asynchronous** — triggered by Kafka events, never blocks the cashier
- Kafka with long retention (365 days) enables replay for audit/reconciliation

**Example journal entry for a cash sale of $150:**
```
Debit:  Cash (Asset)         $150.00
Credit: Sales Revenue        $150.00
```

**Example journal entry for a card sale of $150:**
```
Debit:  Card Receipts (Asset)  $150.00
Credit: Sales Revenue          $150.00
```

**Example journal entry for a cash refund of $50:**
```
Debit:  Sales Revenue        $50.00
Credit: Cash (Asset)         $50.00
```

---

## Database Schema Highlights

```sql
-- BranchFinancialDay
CREATE TABLE branch_financial_days (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID NOT NULL,
    business_date   DATE NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'OPEN',
    opened_by       UUID NOT NULL,
    opened_at       TIMESTAMPTZ NOT NULL,
    closed_by       UUID,
    closed_at       TIMESTAMPTZ,
    opening_cash    DECIMAL(15,2) NOT NULL,
    closing_cash    DECIMAL(15,2),
    expected_cash   DECIMAL(15,2),
    cash_discrepancy DECIMAL(15,2),
    snapshot_id     UUID,
    
    CONSTRAINT uq_bfd_branch_date UNIQUE(branch_id, business_date),
    CONSTRAINT valid_status CHECK (status IN ('OPEN','CLOSING','CLOSED','PROVISIONALLY_OPEN','RECONCILED'))
);

-- Provisional BFD Mappings
CREATE TABLE provisional_bfd_mappings (
    provisional_id  UUID PRIMARY KEY,
    real_bfd_id     UUID,
    branch_id       UUID NOT NULL,
    business_date   DATE NOT NULL,
    device_id       UUID NOT NULL,
    opened_by       UUID NOT NULL,
    opened_at       TIMESTAMPTZ,
    auth_method     VARCHAR(20),
    reconciled_at   TIMESTAMPTZ,
    status          VARCHAR(20)
);

-- Money Accounts
CREATE TABLE money_accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID NOT NULL,
    account_name    VARCHAR(100) NOT NULL,
    account_type    VARCHAR(30) NOT NULL,   -- CASH, CARD, WALLET, etc.
    is_active       BOOLEAN NOT NULL DEFAULT true,
    
    CONSTRAINT uq_account_branch_name UNIQUE(branch_id, account_name)
);

-- Money Position (current balance)
CREATE TABLE money_positions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id      UUID NOT NULL REFERENCES money_accounts(id),
    branch_id       UUID NOT NULL,
    bfd_id          UUID NOT NULL,
    balance         DECIMAL(15,2) NOT NULL DEFAULT 0,
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_position_account_bfd UNIQUE(account_id, bfd_id)
);

-- Money Movements
CREATE TABLE money_movements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID NOT NULL,
    bfd_id          UUID NOT NULL,
    account_id      UUID NOT NULL REFERENCES money_accounts(id),
    type            VARCHAR(20) NOT NULL,   -- CASH_IN, CASH_OUT, SALE_RECEIPT, REFUND
    amount          DECIMAL(15,2) NOT NULL,
    reason          TEXT,
    performed_by    UUID NOT NULL,
    approved_by     UUID,
    money_session_id UUID,
    reference_type  VARCHAR(50),            -- SALE, REFUND, MANUAL
    reference_id    UUID,
    client_operation_id TEXT UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Cashier Sessions
CREATE TABLE cashier_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID NOT NULL,
    bfd_id          UUID NOT NULL,
    staff_id        UUID NOT NULL,
    device_id       UUID NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'OPEN',
    opening_cash    DECIMAL(15,2) NOT NULL,
    closing_cash    DECIMAL(15,2),
    expected_cash   DECIMAL(15,2),
    discrepancy     DECIMAL(15,2),
    transaction_count INT DEFAULT 0,
    total_handled   DECIMAL(15,2) DEFAULT 0,
    opened_at       TIMESTAMPTZ NOT NULL,
    closed_at       TIMESTAMPTZ,
    client_operation_id TEXT UNIQUE,
    
    CONSTRAINT uq_session_staff_bfd UNIQUE(staff_id, bfd_id)
);

-- Ledger Journal Entries (append-only)
CREATE TABLE journal_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID NOT NULL,
    bfd_id          UUID NOT NULL,
    entry_date      DATE NOT NULL,
    description     TEXT NOT NULL,
    event_id        UUID NOT NULL UNIQUE,   -- source event (for idempotency)
    event_type      VARCHAR(200) NOT NULL,
    reference_type  VARCHAR(50),
    reference_id    UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Ledger Entry Legs (debit/credit)
CREATE TABLE journal_entry_legs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entry_id        UUID NOT NULL REFERENCES journal_entries(id),
    account_id      UUID NOT NULL,
    account_name    VARCHAR(100) NOT NULL,
    debit_amount    DECIMAL(15,2) NOT NULL DEFAULT 0,
    credit_amount   DECIMAL(15,2) NOT NULL DEFAULT 0,
    
    CONSTRAINT debit_or_credit CHECK (
        (debit_amount > 0 AND credit_amount = 0) OR
        (credit_amount > 0 AND debit_amount = 0)
    )
);

-- Approvals
CREATE TABLE approvals (
    approval_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type            VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    requested_by    UUID NOT NULL,
    decided_by      UUID,
    branch_id       UUID NOT NULL,
    bfd_id          UUID NOT NULL,
    target_entity   VARCHAR(50),
    target_id       UUID,
    reason          TEXT,
    decision_notes  TEXT,
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    decided_at      TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ NOT NULL,
    executed_at     TIMESTAMPTZ,
    approval_method VARCHAR(20)
);

-- Daily Snapshots
CREATE TABLE branch_daily_snapshots (
    snapshot_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id           UUID NOT NULL,
    bfd_id              UUID NOT NULL,
    business_date       DATE NOT NULL,
    snapshot_data       JSONB NOT NULL,
    total_sales         DECIMAL(15,2) NOT NULL,
    total_cash_sales    DECIMAL(15,2) NOT NULL,
    total_card_sales    DECIMAL(15,2) NOT NULL,
    total_refunds       DECIMAL(15,2) NOT NULL,
    total_cash_ins      DECIMAL(15,2) NOT NULL,
    total_cash_outs     DECIMAL(15,2) NOT NULL,
    total_voids         DECIMAL(15,2) NOT NULL,
    net_revenue         DECIMAL(15,2) NOT NULL,
    net_cash_flow       DECIMAL(15,2) NOT NULL,
    cash_discrepancy    DECIMAL(15,2) NOT NULL,
    transaction_count   INT NOT NULL,
    opening_cash        DECIMAL(15,2) NOT NULL,
    closing_cash        DECIMAL(15,2) NOT NULL,
    opened_by           UUID NOT NULL,
    closed_by           UUID NOT NULL,
    opened_at           TIMESTAMPTZ NOT NULL,
    closed_at           TIMESTAMPTZ NOT NULL,
    snapshot_version    VARCHAR(10) NOT NULL DEFAULT '1.0',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_snapshot_branch_date UNIQUE(branch_id, business_date)
);

-- Snapshot Adjustments (post-close corrections)
CREATE TABLE snapshot_adjustments (
    adjustment_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    snapshot_id     UUID NOT NULL REFERENCES branch_daily_snapshots(snapshot_id),
    branch_id       UUID NOT NULL,
    business_date   DATE NOT NULL,
    type            VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,
    amount          DECIMAL(15,2) NOT NULL,
    created_by      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    approved_by     UUID,
    approved_at     TIMESTAMPTZ
);
```
