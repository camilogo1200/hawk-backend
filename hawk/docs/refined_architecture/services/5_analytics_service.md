# Service: Analytics

> **Artifact:** `hawk-analytics`
> **Database:** `hawk_analytics_db` (PostgreSQL first; columnar engine later if query latency proves it)
> **Version:** 2.1 (Refined)
> **Status:** **DEFERRED AT LAUNCH** — no Analytics service ships in the first release. Data capture is guaranteed from day one by Kafka retention + the [Event Archiver](8_event_archiver.md); this service is built post-launch by replaying the archive. It will be split into **Reporting** (operational read models, specified below) and **Insights** (RFM segmentation, cohort retention, churn risk, product affinity, order lead-time analysis → advice cards). This document remains the specification for that future build.

---

## Overview

The Analytics service is a **CQRS read-side** — it consumes events from all other services and builds materialized views optimized for reporting. It has no domain logic of its own. It is an ETL pipeline, not a business service.

---

## Architecture

```
All Kafka Topics ──→ Kafka Consumers ──→ Materialized Views (PostgreSQL/ClickHouse)
                                                │
                                         Report Query API
                                                │
                                    Management Web / Back-Office Web
```

---

## Materialized Views

### Sales Report View

```sql
CREATE MATERIALIZED VIEW mv_sales_daily AS
SELECT 
    branch_id,
    DATE(completed_at) AS sale_date,
    COUNT(*) AS sale_count,
    SUM(total) AS total_sales,
    SUM(CASE WHEN payment_method = 'CASH' THEN total ELSE 0 END) AS cash_sales,
    SUM(CASE WHEN payment_method = 'CARD' THEN total ELSE 0 END) AS card_sales,
    AVG(total) AS avg_sale_amount
FROM sales_fact
WHERE status = 'COMPLETED'
GROUP BY branch_id, DATE(completed_at);
```

### Product Mix View

```sql
CREATE MATERIALIZED VIEW mv_product_mix AS
SELECT 
    branch_id,
    product_id,
    product_name,
    DATE(sold_at) AS sale_date,
    SUM(quantity) AS units_sold,
    SUM(line_total) AS revenue
FROM sale_lines_fact
GROUP BY branch_id, product_id, product_name, DATE(sold_at);
```

### Cashier Performance View

```sql
CREATE MATERIALIZED VIEW mv_cashier_performance AS
SELECT 
    branch_id,
    staff_id,
    staff_name,
    DATE(session_start) AS work_date,
    COUNT(DISTINCT session_id) AS sessions,
    SUM(transaction_count) AS total_transactions,
    SUM(total_handled) AS total_amount,
    AVG(discrepancy) AS avg_discrepancy
FROM cashier_sessions_fact
GROUP BY branch_id, staff_id, staff_name, DATE(session_start);
```

---

## Report API

| Endpoint | Parameters | Description |
|----------|-----------|-------------|
| `GET /api/v1/reports/sales` | `branch_id`, `from`, `to`, `group_by` | Sales summary by period |
| `GET /api/v1/reports/revenue` | `branch_id`, `from`, `to` | Revenue and cash flow |
| `GET /api/v1/reports/product-mix` | `branch_id`, `from`, `to`, `top_n` | Best/worst selling products |
| `GET /api/v1/reports/cashier-performance` | `branch_id`, `from`, `to`, `staff_id` | Per-cashier metrics |
| `GET /api/v1/reports/branch-comparison` | `org_id`, `from`, `to` | Cross-branch comparatives |
| `GET /api/v1/reports/discrepancies` | `branch_id`, `from`, `to` | Cash discrepancy analysis |

---

## Event Consumption

The Analytics service consumes from ALL Kafka topics. It maintains no projections for other services — it only builds read models for reporting.

Events are consumed with a dedicated consumer group: `hawk-analytics.{topic-name}`.

Consumption is **eventually consistent** — reports may lag by seconds. This is acceptable for analytics use cases.
