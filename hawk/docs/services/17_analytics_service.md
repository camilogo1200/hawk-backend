# 17. ETL / Analytics Service
- main objective:
    - Provide analytics, dashboards, and monthly insights without impacting OLTP microservice databases.
    - Build read-optimized, time-partitioned datasets for branch operations, money movement, product mix, defects, and operational KPIs.
    - Enable “branch business day” visibility (open-day movement volume, payment method distribution, funding account balances) and historical insights.

- main responsibilities:
    - Ingest operational facts:
        - primarily from domain events on RabbitMQ (preferred)
        - optionally from periodic snapshots for backfills/corrections
    - Transform and model analytics data:
        - normalize/enrich events (join with dimensions like branch, product type)
        - compute aggregates (daily/monthly)
        - handle schema evolution (event versions)
    - Load into analytics store:
        - start simple (PostgreSQL dedicated analytics DB) for v1
        - keep the design compatible with later migration to a columnar warehouse (ClickHouse/BigQuery/Snowflake)
    - Serve dashboards and reporting:
        - provide admin-facing reporting API (or connect BI tools)
        - implement branch/day financial dashboards, payment methods analysis, and funding account movement insights
    - Maintain data quality:
        - dedupe, watermarking, late event handling, reprocessing windows

- specifications:
    1) Architectural positioning:
       1.1 ETL/Analytics is not part of the OLTP domain command path.
       1.2 It must never be required for POS operations to succeed.
       1.3 It consumes facts asynchronously and produces read-only datasets/APIs for dashboards.
    2) Inputs (event-driven preferred):
       2.1 Primary event sources:
       - finance.* (business day opened/closed, funding account lifecycle)
       - cash.* (cash sessions opened/closed, cash movements, variances)
       - payments.* (payment succeeded/failed, refund executed/failed, refund approvals)
       - ledger.* (journal entries posted, posting failures)
       - sales.* (sale created/finalized/paid)
       - orders.* (state changes, production progress, delivery readiness)
       - delivery.* (delivery created/cancelled)
       - catalog.* (product types and schema changes)
       2.2 ETL must support event versioning:
       - schema_version and backward-compatible parsing
    3) Data modeling (dashboard-friendly):
       3.1 Dimensions (examples):
       - dim_company, dim_branch
       - dim_business_day (branch_financial_day_id + open/close timestamps)
       - dim_payment_method
       - dim_funding_account
       - dim_product_type (and optionally dim_attribute_key)
       - dim_employee (optional, minimal for cashier/manager performance insights)
       3.2 Facts (examples):
       - fact_payments (one row per payment part)
       - fact_refunds (one row per executed refund)
       - fact_cash_sessions (open/close, variance)
       - fact_cash_movements (drops/payouts/adjustments)
       - fact_ledger_entries (journal postings by account/category)
       - fact_sales (sale totals and paid timestamps)
       - fact_orders (order lifecycle durations, produced/defective, delivered totals)
       - fact_deliveries (partial/full delivery quantities)
    4) Branch “open day” dashboards (explicit requirements):
       4.1 Business day operational view per branch:
       - day status (OPEN/CLOSED)
       - open timestamp, close timestamp
       - number of active cash sessions (and whether closing is blocked)
       4.2 Money movement volume for the day:
       - total sales amount
       - total payments succeeded
       - total refunds executed (negative impact)
       - net movement by payment method
       4.3 Payment methods distribution:
       - percentage and absolute amounts by method (cash/wallet/bank/card)
       4.4 Funding accounts activity:
       - movements per funding_account_id
       - day opening declared balances vs closing declared balances
       - (if settlement modeled later) clearing vs bank reconciliation
       4.5 Daily balances (analytics perspective):
       - computed daily net flows
       - declared balances snapshots from finance.bfd_opened/closed
       - (optional) ledger-derived balances per account category
    5) Data correctness and idempotency:
       5.1 At-least-once events require deduplication:
       - use event_id + domain identifiers (payment_id, journal_entry_id, business_day_id)
       5.2 Late events handling:
       - allow small reprocessing window (e.g., last N days) to incorporate late deliveries/refunds
       5.3 Backfills:
       - support replays from event logs/queues or snapshot endpoints (future)
    6) Performance and isolation:
       6.1 Analytics store is isolated from OLTP:
       - separate database instance/container
       6.2 Queries for dashboards run only against analytics store.
       6.3 Large scans/aggregations must never hit OLTP services directly.
    7) Security and tenancy:
       7.1 Analytics data is tenant-scoped:
       - queries filtered by company_id and branch_id
       7.2 Admin-only access through /admin/v1 reporting endpoints (or via future Admin BFF).
    8) Observability:
       8.1 Track ETL pipeline metrics:
       - lag (event time vs processed time)
       - throughput
       - failure rate
       - retry/dead-letter volume
       8.2 Provide health checks for ingestion and storage.

- events generated on this domain:
    - analytics.pipeline_lag_alerted (optional)
        - specific functionality for the event:
            - Signals ETL is falling behind beyond threshold.
            - related services / domains :
                - Notifications (manager/admin alerts), Observability.
    - analytics.daily_branch_summary_computed
        - specific functionality for the event:
            - Publishes that a daily summary is ready (mostly for internal reporting).
            - related services / domains :
                - Admin UI dashboards, Notifications (optional reports).
    - analytics.monthly_insights_computed
        - specific functionality for the event:
            - Publishes monthly insights availability (e.g., product mix, defects trends, payment method shifts).
            - related services / domains :
                - Admin dashboards, Notifications (optional).

- agreements on architecture:
    - ETL/Analytics is a separate service because analytics workloads must not impact OLTP performance (explicit intention).
    - It consumes events from RabbitMQ (event-driven), and is not in the command path.
    - It will support:
        - branch open-day dashboards (movement volumes)
        - money movement insights (payments/refunds)
        - payment method distribution
        - funding account activity and declared day balances
        - product type + attribute insights (monthly), including defects and delivery performance
    - Storage starts simple (PostgreSQL analytics DB) and can evolve to a warehouse later without changing OLTP services.
    - Data science/mining will occur on analytics datasets, not on transactional stores.
