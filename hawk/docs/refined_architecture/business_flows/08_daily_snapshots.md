# Business Flow: Daily Financial Snapshots

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20
> **Owner:** Finance Service (Finance Governance module)

---

## Overview

At BFD close, the Finance service creates an immutable **BranchDailySnapshot** — a pre-computed summary of the entire business day. This snapshot is the authoritative record for reporting, audit, and historical queries. It is created once and never modified.

---

## Why Snapshots

| Approach | Query Speed | Storage | Accuracy |
|----------|-------------|---------|----------|
| Reconstruct from events | Slow (replay all day's events) | Low | Always accurate but expensive |
| **Snapshot (pre-computed)** | **Instant (single row read)** | Moderate | Accurate at creation, immutable |

Snapshots eliminate the need to replay events for daily reports. If a correction is needed post-close, it is recorded as a **next-day adjustment**, not a mutation to the snapshot.

---

## Snapshot Data Model

```java
public record BranchDailySnapshot(
    UUID snapshotId,
    UUID branchId,
    UUID bfdId,
    LocalDate businessDate,
    
    OpeningState opening,
    List<TransactionRecord> transactions,
    ClosingState closing,
    MoneySummary consolidatedSummary,
    List<SessionRecord> cashierSessions,
    
    Instant snapshotCreatedAt,
    String snapshotVersion
) {

    public record OpeningState(
        Map<String, Money> accountBalances,
        Map<String, Money> walletBalances,
        Money totalOpeningCash,
        String openedBy,
        String openedByName,
        Instant openedAt,
        Map<String, Integer> denominationBreakdown
    ) {}

    public record TransactionRecord(
        UUID transactionId,
        String clientOperationId,
        String type,
        Money amount,
        String paymentMethod,
        String performedBy,
        String performedByName,
        String approvedBy,
        String approvedByName,
        String moneySessionId,
        Instant performedAt,
        String authenticatedVia,
        Map<String, Object> details
    ) {}

    public record ClosingState(
        Map<String, Money> accountBalances,
        Map<String, Money> walletBalances,
        Money totalClosingCash,
        Money expectedCash,
        Money cashDiscrepancy,
        String discrepancyType,
        String closedBy,
        String closedByName,
        Instant closedAt,
        Map<String, Integer> denominationBreakdown
    ) {}

    public record MoneySummary(
        Money totalSales,
        Money totalCashSales,
        Money totalCardSales,
        Money totalMixedSales,
        Money totalRefunds,
        Money totalCashRefunds,
        Money totalCardRefunds,
        Money totalCashIns,
        Money totalCashOuts,
        Money totalVoids,
        Money netCashFlow,
        Money netRevenue,
        int transactionCount,
        int saleCount,
        int refundCount,
        int voidCount,
        int cashInCount,
        int cashOutCount
    ) {}

    public record SessionRecord(
        UUID sessionId,
        String staffId,
        String staffName,
        String role,
        Instant sessionStart,
        Instant sessionEnd,
        int transactionCount,
        Money totalHandled,
        Money openingCash,
        Money closingCash,
        Money expectedCash,
        Money discrepancy,
        String discrepancyType,
        List<UUID> transactionIds
    ) {}
}
```

---

## Database Schema

```sql
CREATE TABLE branch_daily_snapshots (
    snapshot_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id           UUID NOT NULL,
    bfd_id              UUID NOT NULL,
    business_date       DATE NOT NULL,
    
    -- Full snapshot as JSONB (the complete record above)
    snapshot_data       JSONB NOT NULL,
    
    -- Denormalized fields for fast queries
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
    
    -- Metadata
    opened_by           UUID NOT NULL,
    closed_by           UUID NOT NULL,
    opened_at           TIMESTAMPTZ NOT NULL,
    closed_at           TIMESTAMPTZ NOT NULL,
    snapshot_version    VARCHAR(10) NOT NULL DEFAULT '1.0',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT uq_branch_date UNIQUE(branch_id, business_date)
);

CREATE INDEX idx_snapshots_branch_date ON branch_daily_snapshots(branch_id, business_date DESC);
CREATE INDEX idx_snapshots_discrepancy ON branch_daily_snapshots(branch_id) 
    WHERE cash_discrepancy != 0;
```

---

## Snapshot Creation (At BFD Close)

```
BFD Close request arrives
  │
  ├─ 1. Validate: all cashier sessions closed
  ├─ 2. Validate: no pending sync operations for this branch
  ├─ 3. Record closing cash count
  │
  ├─ 4. Build snapshot:
  │     ├─ Query BFD opening record → OpeningState
  │     ├─ Query ALL transactions for this BFD (ordered by time)
  │     │   - Sales, payments, cash-ins, cash-outs, refunds, voids
  │     │   - Include: who performed each, who approved, which session
  │     ├─ Query money position at close → ClosingState
  │     ├─ Calculate MoneySummary (aggregate totals)
  │     ├─ Query all cashier sessions → SessionRecords
  │     └─ Calculate expected vs actual cash → discrepancy
  │
  ├─ 5. Persist snapshot (single INSERT, same transaction as BFD close)
  │
  ├─ 6. Publish event: finance.snapshot.created (Kafka)
  │
  └─ 7. Return: { bfd_id, status: CLOSED, snapshot_id, discrepancy }
```

---

## API for Snapshot Retrieval

### List Snapshots (Summary)

```
GET /api/v1/snapshots?branch_id=branch-007&from=2026-05-01&to=2026-05-20

Response (200):
{
  "branch_id": "branch-007",
  "snapshots": [
    {
      "snapshot_id": "snap-001",
      "business_date": "2026-05-01",
      "total_sales": 15420.00,
      "net_revenue": 14800.00,
      "transaction_count": 87,
      "cash_discrepancy": 0.00,
      "opened_by": "Carlos M.",
      "closed_by": "Carlos M."
    },
    {
      "snapshot_id": "snap-002",
      "business_date": "2026-05-02",
      "total_sales": 12380.00,
      "net_revenue": 12100.00,
      "transaction_count": 72,
      "cash_discrepancy": -25.00,
      "opened_by": "Carlos M.",
      "closed_by": "Ana R."
    }
  ],
  "period_totals": {
    "total_sales": 278400.00,
    "total_refunds": 3200.00,
    "net_revenue": 275200.00,
    "avg_daily_transactions": 79,
    "total_discrepancy": -25.00
  }
}
```

### Single Snapshot (Full Detail)

```
GET /api/v1/snapshots/2026-05-20?branch_id=branch-007

Response (200):
{
  "snapshot_id": "snap-020",
  "branch_id": "branch-007",
  "business_date": "2026-05-20",
  "opening": {
    "account_balances": { "Main Cash Drawer": 500.00 },
    "total_opening_cash": 500.00,
    "opened_by": "Carlos M.",
    "opened_at": "2026-05-20T08:00:00Z"
  },
  "transactions": [
    {
      "transaction_id": "txn-001",
      "type": "CASH_SALE",
      "amount": 150.00,
      "payment_method": "CASH",
      "performed_by": "Ana R.",
      "money_session_id": "session-5001",
      "performed_at": "2026-05-20T09:15:00Z"
    }
  ],
  "closing": {
    "account_balances": { "Main Cash Drawer": 1250.00, "Card Receipts": 3400.00 },
    "total_closing_cash": 1250.00,
    "expected_cash": 1200.00,
    "cash_discrepancy": 50.00,
    "discrepancy_type": "OVER",
    "closed_by": "Carlos M.",
    "closed_at": "2026-05-20T18:00:00Z"
  },
  "consolidated_summary": {
    "total_sales": 8500.00,
    "total_cash_sales": 4200.00,
    "total_card_sales": 4300.00,
    "total_refunds": 150.00,
    "total_cash_ins": 0.00,
    "total_cash_outs": 200.00,
    "total_voids": 50.00,
    "net_cash_flow": 3850.00,
    "net_revenue": 8300.00,
    "transaction_count": 65,
    "sale_count": 58,
    "refund_count": 3,
    "void_count": 1,
    "cash_in_count": 0,
    "cash_out_count": 3
  },
  "cashier_sessions": [
    {
      "session_id": "session-5001",
      "staff_name": "Ana R.",
      "role": "CASHIER",
      "session_start": "2026-05-20T08:15:00Z",
      "session_end": "2026-05-20T14:00:00Z",
      "transaction_count": 35,
      "total_handled": 4200.00,
      "opening_cash": 500.00,
      "closing_cash": 850.00,
      "expected_cash": 850.00,
      "discrepancy": 0.00
    }
  ]
}
```

---

## POS Local Caching of Snapshots

The POS device caches recent snapshots locally for quick access:

- **Retention:** Up to 30 days (configurable, max 30 days)
- **Source:** Pulled from server via `GET /api/v1/snapshots/{date}`
- **Cleanup:** Background job deletes snapshots older than the configured retention
- **Beyond retention:** Retrieve from server on demand

```
Manager opens "Daily Reports" on POS:
  → Check local cache for requested date
  → Found? Display immediately
  → Not found? Fetch from server → cache locally → display
```

---

## Post-Close Adjustments

If an error is discovered after BFD close:

1. The snapshot is **NEVER modified**
2. An **adjustment record** is created referencing the original snapshot:

```sql
CREATE TABLE snapshot_adjustments (
    adjustment_id   UUID PRIMARY KEY,
    snapshot_id     UUID NOT NULL REFERENCES branch_daily_snapshots(snapshot_id),
    branch_id       UUID NOT NULL,
    business_date   DATE NOT NULL,
    type            VARCHAR(50) NOT NULL,  -- CORRECTION, LATE_SYNC, DISPUTE
    description     TEXT NOT NULL,
    amount          DECIMAL(15,2) NOT NULL,
    created_by      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    approved_by     UUID,
    approved_at     TIMESTAMPTZ
);
```

3. Reports show: `original snapshot + adjustments = adjusted total`
