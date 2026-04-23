# Data Storage & CQRS/Replication Conventions (writer/readers, projections, read replicas)
- main objective:
    - Define how each microservice persists data (database-per-service) while enabling scalable reads through replication and read-optimized projections.
    - Clarify “CQRS” in this platform as a pragmatic spectrum:
        - v1: writer DB + read replicas (replication/read scaling)
        - later: distinct read models (true CQRS) when query patterns diverge materially
    - Standardize event-driven projections to reduce synchronous coupling and keep hot paths fast.

- main responsibilities:
    - Establish data ownership boundaries:
        - each service owns its schema and is the source of truth for its domain entities
    - Define read-scaling patterns:
        - read replicas for “same-schema” reads
        - read-optimized projections when needed (different schema)
    - Define projection patterns:
        - event-driven local projections in each service to enforce policies without synchronous calls
    - Ensure correctness under eventual consistency:
        - idempotency, versioning, and reprocessing strategies

- specifications:
    1) Database-per-service (mandatory):
       1.1 Each microservice owns its own primary writer database.
       1.2 No other service reads or writes another service’s database directly.
       1.3 Cross-service data needs are satisfied via:
       - synchronous APIs for admin/low-frequency reads (optional), or
       - event-driven projections (preferred).
    2) Writer/Reader topology (v1 baseline):
       2.1 Each service has:
       - 1 primary writer DB
       - 0..N read replicas (same schema) for scaling reads
       2.2 Read replicas are used when:
       - query patterns match the same schema
       - consistency can be slightly stale (acceptable for most UIs)
    3) CQRS terminology and decision:
       3.1 If reads use the same schema replicated to replicas:
       - treat it as “replication/read scaling,” not full CQRS.
       3.2 It becomes “true CQRS” when:
       - read models are materially different from write models (denormalized, aggregated, precomputed)
       - reads are built from events and optimized for specific queries
    4) Event-driven projections (preferred for hot-path policy checks):
       4.1 Services should avoid calling Org/Staff/Finance/Device synchronously on every request.
       4.2 Instead, each service maintains local projections fed by events:
       - Org projection: company/branch status
       - Staff projection: branch assignment and roles
       - Finance projection: current OPEN business day and funding account status
       - Device projection (where needed): device status and branch binding facts
       4.3 Projection tables must be:
       - small and query-efficient
       - updated idempotently using event_id + versioning
    5) Read-optimized projections (when needed):
       5.1 Introduce a dedicated read model when:
       - queries require heavy joins (e.g., product attributes analytics)
       - you need fast list views with denormalized data (admin screens)
       - you need precomputed aggregates (daily branch dashboards) => handled by ETL/Analytics service
       5.2 Patterns:
       - “Projection DB” inside the same service (separate schema)
       - Materialized views (careful with write amplification)
       - Dedicated search index (Elasticsearch) only if justified
    6) Consistency model:
       6.1 Command (write) side is strongly consistent within a service boundary (single writer DB transaction).
       6.2 Projections are eventually consistent:
       - tolerate small delays
       - design UX accordingly (show “syncing” states when needed)
       6.3 For critical gates (finance/day open, device disabled):
       - services should fail-closed if projection state is unknown or stale beyond tolerance.
    7) Idempotency and ordering:
       7.1 Projection updates are at-least-once:
       - dedupe by event_id
       7.2 Use monotonic versions where ordering matters:
       - e.g., manufacturing.production_updated includes version; consumers apply only if newer.
       7.3 Avoid reliance on event arrival order.
    8) Schema evolution:
       8.1 Write schema evolves with migrations owned by each service.
       8.2 Projection schemas evolve independently but must support event versioning.
       8.3 Keep compatibility windows (N and N-1) during deployments.
    9) Query routing policy:
       9.1 Operational reads:
       - prefer read replicas for standard list/search endpoints (same schema).
       9.2 Hot-path authorizations:
       - prefer local projection tables (fast, in-service).
       9.3 Analytics queries:
       - never hit OLTP; use ETL/Analytics store exclusively (explicit).
    10) Technology guidance (aligned with your earlier needs):
        10.1 PostgreSQL is the default OLTP store per service.
        10.2 JSONB is acceptable for dynamic attributes in Product Catalog and order specs.
        10.3 MongoDB/Couchbase are not required for v1 given your preferences and JSONB capability;
        revisit only if scale/use-cases justify.

- agreements on architecture:
    - Database-per-service is mandatory and is enforced as a hard boundary.
    - V1 uses “replication for read scaling”:
        - writer DB + one/more read replicas as needed (same schema).
    - True CQRS is introduced only when query models diverge materially.
    - Event-driven projections are preferred for:
        - Org status checks,
        - Staff role/assignment checks,
        - Finance day/funding account gates,
        - Device status/branch binding facts.
    - Consistency is explicitly eventual for projections:
        - services must be designed to tolerate it and fail-closed for high-risk operations when necessary.
    - Heavy reporting and monthly insights are handled by ETL/Analytics, not OLTP.
