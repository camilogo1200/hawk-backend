# Management Web — Analytics & Dashboards

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Overview

> **v2.1 scope split — the Analytics service is DEFERRED at launch.** This document now distinguishes two tiers:
>
> | Tier | Backed by | Availability |
> |------|-----------|-------------|
> | **Launch tier** | Operational APIs that exist day one: daily snapshots + money positions (Finance), order timeline/balances (Fulfillment), stock movements (Commerce), delivery log (Notifications) | First release |
> | **Post-launch tier** | The deferred Analytics service (Reporting + Insights, bootstrapped from the event archive) | Phase 9 |
>
> **UI rule:** post-launch views ship as **visible but locked** ("Available in a future release") — never broken or empty. The launch dashboard is assembled from operational queries only: today's BFD states, open sessions, sales count/total (snapshot + live position), open orders / overdue orders, outstanding balances, waste summary, pending approvals and exceptions.
>
> Sections below marked **[Post-launch]** are the specification for the future tier.

The Analytics service provides read-optimized views for reporting and dashboards. It consumes domain events from all services via Kafka and materializes them into reporting views. The management UI queries these endpoints for dashboards, charts, and exportable reports. **[Post-launch]**

---

## Dashboard Views

### Organization Dashboard (Admin/Executive)

```
GET /api/v1/analytics/dashboard/organization?org_id=org-001&period=TODAY

Response:
{
  "period": "2026-05-20",
  "organization": "Hawk Manufacturing Co.",
  "kpis": {
    "total_revenue_today": 12500.00,
    "total_transactions_today": 187,
    "average_ticket": 66.84,
    "branches_open": 3,
    "branches_total": 5,
    "active_sessions": 7,
    "pending_approvals": 2,
    "offline_devices": 1
  },
  "revenue_by_branch": [
    { "branch": "Downtown Store", "revenue": 5200.00, "transactions": 65 },
    { "branch": "Mall Outlet", "revenue": 4800.00, "transactions": 72 },
    { "branch": "Airport Kiosk", "revenue": 2500.00, "transactions": 50 }
  ],
  "revenue_by_payment_method": {
    "CASH": 7200.00,
    "CARD": 4500.00,
    "MIXED": 800.00
  }
}
```

### Dashboard UI

```
┌─────────────────────────────────────────────────────────────┐
│  Dashboard — Hawk Manufacturing Co.   Today: May 20, 2026   │
│                                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │ Revenue  │ │ Txns     │ │ Avg Tkt  │ │ Branches     │   │
│  │ $12,500  │ │ 187      │ │ $66.84   │ │ 3/5 open     │   │
│  │ ↑ 8%     │ │ ↑ 12%    │ │ ↓ 3%    │ │              │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │
│                                                              │
│  Revenue by Branch (today)                                   │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Downtown  ████████████████████████████  $5,200 (42%) │  │
│  │ Mall      ██████████████████████████    $4,800 (38%) │  │
│  │ Airport   █████████████                $2,500 (20%) │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  Payment Methods                 Active Alerts               │
│  ┌────────────────────┐         ┌────────────────────────┐  │
│  │  Cash: 58%         │         │ ⚠️ 1 device offline    │  │
│  │  Card: 36%         │         │ 🔴 2 pending approvals │  │
│  │  Mixed: 6%         │         │ ⚠️ 1 flagged operation │  │
│  └────────────────────┘         └────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

### Branch Dashboard (Branch Manager)

```
GET /api/v1/analytics/dashboard/branch?branch_id=branch-007&period=TODAY

Response:
{
  "period": "2026-05-20",
  "branch": "Downtown Store",
  "bfd_status": "OPEN",
  "kpis": {
    "revenue_today": 5200.00,
    "transactions_today": 65,
    "average_ticket": 80.00,
    "cash_position": 2200.00,
    "card_receipts": 1800.00,
    "active_sessions": 2,
    "voids_today": 1,
    "refunds_today": 1
  },
  "hourly_revenue": [
    { "hour": "08:00", "revenue": 350.00, "transactions": 5 },
    { "hour": "09:00", "revenue": 720.00, "transactions": 10 },
    { "hour": "10:00", "revenue": 580.00, "transactions": 8 },
    { "hour": "11:00", "revenue": 900.00, "transactions": 12 },
    { "hour": "12:00", "revenue": 1100.00, "transactions": 14 },
    { "hour": "13:00", "revenue": 650.00, "transactions": 8 },
    { "hour": "14:00", "revenue": 500.00, "transactions": 6 }
  ],
  "top_products": [
    { "product": "Widget A", "quantity": 45, "revenue": 1125.00 },
    { "product": "Widget B", "quantity": 12, "revenue": 1200.00 },
    { "product": "Case XL", "quantity": 18, "revenue": 900.00 }
  ],
  "staff_performance": [
    { "staff": "Ana Rodriguez", "transactions": 42, "revenue": 3500.00 },
    { "staff": "Carlos Martinez", "transactions": 23, "revenue": 1700.00 }
  ]
}
```

---

## Sales Analytics

### Sales Trend Report

```
GET /api/v1/analytics/sales/trend?branch_id=branch-007&from=2026-05-01&to=2026-05-20&granularity=DAILY

Response:
{
  "data": [
    { "date": "2026-05-01", "revenue": 4800.00, "transactions": 58 },
    { "date": "2026-05-02", "revenue": 5100.00, "transactions": 62 },
    ...
    { "date": "2026-05-20", "revenue": 5200.00, "transactions": 65 }
  ],
  "summary": {
    "total_revenue": 98500.00,
    "total_transactions": 1205,
    "average_daily_revenue": 4925.00,
    "best_day": { "date": "2026-05-15", "revenue": 6200.00 },
    "worst_day": { "date": "2026-05-07", "revenue": 3200.00 }
  }
}
```

### Granularity Options

| Granularity | Use Case |
|-------------|----------|
| `HOURLY` | Intraday peak analysis |
| `DAILY` | Daily trend (default) |
| `WEEKLY` | Week-over-week comparison |
| `MONTHLY` | Monthly summary |

---

## Product Performance Report

```
GET /api/v1/analytics/products/performance?branch_id=branch-007&from=2026-05-01&to=2026-05-20&sort=revenue&limit=20

Response:
{
  "products": [
    {
      "product_id": "prod-200",
      "name": "Widget B",
      "sku": "WDG-002",
      "category": "Widgets",
      "units_sold": 120,
      "revenue": 12000.00,
      "cost": 6000.00,
      "margin": 6000.00,
      "margin_pct": 50.0,
      "refund_count": 2,
      "refund_amount": 200.00
    },
    {
      "product_id": "prod-100",
      "name": "Widget A",
      "sku": "WDG-001",
      "units_sold": 380,
      "revenue": 9500.00,
      "cost": 4560.00,
      "margin": 4940.00,
      "margin_pct": 52.0,
      "refund_count": 0,
      "refund_amount": 0.00
    }
  ]
}
```

---

## Staff Performance Report

```
GET /api/v1/analytics/staff/performance?branch_id=branch-007&from=2026-05-01&to=2026-05-20

Response:
{
  "staff": [
    {
      "staff_id": "staff-456",
      "name": "Ana Rodriguez",
      "role": "CASHIER",
      "days_worked": 15,
      "total_transactions": 630,
      "total_revenue": 42000.00,
      "avg_transactions_per_day": 42,
      "avg_ticket": 66.67,
      "voids": 3,
      "refunds": 2,
      "discrepancy_total": 75.00,
      "discrepancy_days": 2
    }
  ]
}
```

---

## Cross-Branch Comparison

```
GET /api/v1/analytics/comparison?org_id=org-001&from=2026-05-01&to=2026-05-20

Response:
{
  "branches": [
    {
      "branch_id": "branch-007",
      "branch_name": "Downtown Store",
      "total_revenue": 98500.00,
      "total_transactions": 1205,
      "avg_daily_revenue": 4925.00,
      "avg_ticket": 81.74,
      "total_discrepancy": 125.00,
      "offline_operations": 47,
      "void_rate_pct": 0.5,
      "refund_rate_pct": 0.3
    },
    {
      "branch_id": "branch-012",
      "branch_name": "Mall Outlet",
      "total_revenue": 92000.00,
      "total_transactions": 1380,
      "avg_daily_revenue": 4600.00,
      "avg_ticket": 66.67,
      "total_discrepancy": 0.00,
      "offline_operations": 0,
      "void_rate_pct": 0.2,
      "refund_rate_pct": 0.1
    }
  ]
}
```

---

## Report Export

All reports support export in multiple formats:

```
GET /api/v1/analytics/sales/trend?branch_id=branch-007&from=2026-05-01&to=2026-05-20&format=csv
GET /api/v1/analytics/sales/trend?branch_id=branch-007&from=2026-05-01&to=2026-05-20&format=pdf
GET /api/v1/analytics/sales/trend?branch_id=branch-007&from=2026-05-01&to=2026-05-20&format=xlsx
```

| Format | Use Case |
|--------|----------|
| `JSON` | Default API response for in-app rendering |
| `CSV` | Data export for spreadsheet analysis |
| `PDF` | Printable formatted report |
| `XLSX` | Excel file with charts and formatting |

---

## Analytics Architecture (Backend)

The Analytics service is a CQRS read-side that consumes events and maintains materialized views:

```
Kafka events → Analytics consumers → Materialized views → Report API

Materialized views (PostgreSQL):
  - mv_daily_sales_summary (branch, date, totals)
  - mv_hourly_revenue (branch, date, hour, revenue)
  - mv_product_performance (branch, period, product metrics)
  - mv_staff_performance (branch, period, staff metrics)
  - mv_discrepancy_history (branch, date, discrepancy details)
  - mv_branch_comparison (org, period, branch-level metrics)

Views are refreshed:
  - Real-time: as events arrive (within seconds)
  - Periodic: full refresh every 15 minutes for consistency
```

### Event Sources

| Event | Source Service | Analytics Action |
|-------|---------------|-----------------|
| `commerce.sale.completed` | Commerce | Update sales totals, product counts, staff metrics |
| `commerce.sale.voided` | Commerce | Adjust totals, increment void count |
| `commerce.refund.executed` | Commerce | Adjust totals, increment refund count |
| `finance.bfd.closed` | Finance | Finalize daily summary |
| `finance.money.session_closed` | Finance | Record session metrics, discrepancy |
| `finance.money.cash_in_recorded` | Finance | Update cash flow metrics |
| `finance.money.cash_out_recorded` | Finance | Update cash flow metrics |
| `identity.staff.created` | Identity | Add to staff dimension table |
| `commerce.product.price_changed` | Commerce | Update product dimension table |

---

## Dashboard Refresh Strategy

| Data Type | Refresh Method | Latency |
|-----------|---------------|---------|
| KPIs (revenue, transactions) | WebSocket push on event | ~1-3 seconds |
| Hourly breakdown | WebSocket push + periodic poll | ~5 seconds |
| Charts/trends | Periodic poll (30 seconds) | ~30 seconds |
| Historical reports | On-demand (user-initiated) | ~1-5 seconds |
