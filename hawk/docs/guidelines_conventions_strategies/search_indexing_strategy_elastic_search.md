# Search & Indexing Strategy (when/why Elasticsearch, what entities, sync patterns)
- main objective:
  - Provide fast, user-friendly search and filtering for Admin and POS workflows without overloading OLTP databases.
  - Introduce Elasticsearch (ELK) only when justified by clear requirements (full-text, complex filtering, large scale), not by default.
  - Standardize how search indexes are built and kept in sync with source-of-truth microservices using event-driven projections.

- main responsibilities:
  - Define the decision criteria for adding a search engine.
  - Define which entities are eligible for indexing and what fields are indexed.
  - Define sync patterns (event-driven indexer, outbox integration, idempotency) and failure recovery (rebuild/replay).

- specifications:
  1) Default stance (v1):
     1.1 Use PostgreSQL for:
         - primary OLTP reads
         - simple filtering and pagination
         - limited LIKE/ILIKE searches on small datasets
     1.2 Use JSONB indexes (GIN) for:
         - constrained querying over dynamic attributes where needed
     1.3 Avoid Elasticsearch until at least one of the “add ES” triggers is met.
  2) When Elasticsearch is justified (triggers):
     2.1 Full-text search requirements:
         - “search across many fields” with relevance scoring
         - partial matches, stemming, language analyzers
     2.2 High-cardinality filtering + sorting:
         - many filters combined with fast response times
     2.3 Large dataset scale:
         - millions of documents and frequent search queries
     2.4 Cross-domain search experience:
         - unified search across customers + orders + sales + products from Admin UI
     2.5 Analytics is not the right tool:
         - you need interactive search, not batch aggregates
  3) What entities to index (recommended candidates):
     3.1 Customers (company-scoped):
         - search by name, optional phone/email (with strict privacy controls)
         - show customer_id + safe display fields
     3.2 Orders:
         - search by order_id, customer_id, product type, state, date ranges
     3.3 Sales:
         - search by sale_id, customer_id, day_id, payment method, totals
     3.4 Products/Catalog:
         - search by product template/type and attribute keys (definitions), not necessarily values
     3.5 Device registry (Admin):
         - search by device_id, branch, status
  4) Privacy and PII constraints for search:
     4.1 Index should avoid storing raw PII if not required.
     4.2 If search by phone/email is required:
         - store normalized values in index with strict access controls
         - never publish these values through events broadly
         - ensure only Customer domain feeds the customer index
     4.3 Always enforce tenant filters (company_id) at query time.
  5) Index ownership model:
     5.1 The source-of-truth service owns the data semantics:
         - Customer Service owns customer fields
         - Orders Service owns order fields
     5.2 Search is a projection:
         - Search index is not authoritative
         - Search results must link back to authoritative IDs
  6) Sync pattern (event-driven indexer):
     6.1 Preferred: dedicated Search Indexer Service (or per-domain indexers):
         - consumes domain events from RabbitMQ
         - transforms into search documents
         - writes to Elasticsearch
     6.2 Publication reliability:
         - producers use Outbox when emitting index-relevant events
     6.3 Consumer correctness:
         - indexer uses event_id dedupe
         - supports schema_version handling
     6.4 Update semantics:
         - upsert by entity_id
         - delete/tombstone handling for deactivations/anonymization
  7) Rebuild and backfill:
     7.1 Indexer must support full rebuild:
         - reindex from authoritative service snapshots (bulk export endpoints) OR
         - replay from retained event logs (if available)
     7.2 Choose at least one deterministic rebuild path to handle:
         - missed events
         - mapping changes
         - index corruption
  8) Query patterns and API exposure:
     8.1 Admin UI typically benefits most from search.
     8.2 POS search should be constrained and low-latency; avoid over-powerful queries at the edge.
     8.3 Gateway routes /admin/search/* to Search API (if introduced).
  9) Operational concerns:
     9.1 Elasticsearch introduces operational complexity:
         - cluster sizing, shard strategy, mappings, upgrades, backups
     9.2 Use ILM (Index Lifecycle Management) for retention and cost control (if ES is used).
     9.3 Observability:
         - monitor indexing lag, error rate, queue depth, ES cluster health.
  10) Relationship to ELK:
      10.1 Elasticsearch for search is separate from “ELK for logs.”
      10.2 You may adopt:
         - Datadog/LGTM for observability
         - Elasticsearch only for domain search
         - or both (if justified).

- agreements on architecture:
  - V1 default is PostgreSQL + JSONB indexing for simple search/filter needs.
  - Elasticsearch is introduced only if triggers are met (full-text, complex filters, scale, cross-domain search).
  - If Elasticsearch is introduced:
    - it is fed via event-driven projections (RabbitMQ) using Outbox and idempotent consumers.
    - it is treated as a non-authoritative projection with deterministic rebuild/backfill capability.
  - PII minimization remains mandatory:
    - avoid indexing raw PII unless strictly required; enforce tenant scoping and role-based access.
