# Release & Versioning Strategy (API/event compatibility, migrations, rollout discipline)
- main objective:
    - Enable safe, repeatable releases across many services without breaking clients or consumers.
    - Maintain compatibility for both synchronous APIs (REST/OpenAPI) and asynchronous contracts (events).
    - Apply database migrations safely in a distributed environment while supporting rolling deployments.

- main responsibilities:
    - Define versioning conventions for:
        - services (build/version tags)
        - REST APIs (v1/v2)
        - event schemas (schema_version)
        - database migrations (expand/contract)
    - Define rollout discipline:
        - backward-compatible changes first
        - support N and N-1 during transitions
        - safe feature rollouts and toggles (where needed)
    - Provide operational runbooks for deployment and rollback strategies.

- specifications:
    1) Service versioning and artifact tagging:
       1.1 Container images must be immutable:
       - tag with git sha (mandatory)
       - optional semver tag for releases
       1.2 Service should expose /version:
       - git sha, build timestamp, supported API/event schema versions
    2) REST API compatibility:
       2.1 Additive changes are backward compatible:
       - add optional fields to responses
       - add new endpoints
       - add new optional request fields
       2.2 Breaking changes require major API version bump:
       - /api/v1 -> /api/v2
       2.3 Deprecation:
       - announce and support a transition window (policy defined later)
       - run v1 and v2 in parallel during migration where feasible
    3) Event schema compatibility:
       3.1 Events are contracts; changes must be managed carefully.
       3.2 Prefer additive evolution:
       - add new fields with defaults
       - avoid renaming/removing fields
       3.3 Breaking changes:
       - bump schema_version
       - support consumers parsing N and N-1 during rollout
       3.4 Event naming stability:
       - do not change event_type names once published unless you publish a new event_type
    4) Rollout discipline for producers/consumers (critical):
       4.1 Safe order:
       - deploy consumers first (able to handle new fields/versions)
       - then deploy producers emitting new fields/versions
       4.2 During rollout:
       - consumers must tolerate:
       - duplicate events
       - out-of-order events
       - mixed schema versions
    5) Database migrations (expand/contract pattern):
       5.1 Expand phase:
       - add new columns/tables (nullable or with defaults)
       - write both old and new fields if needed
       5.2 Migrate data:
       - backfill in background job (if needed)
       5.3 Contract phase:
       - once all instances use new fields, remove old columns/constraints
       5.4 Avoid blocking locks:
       - prefer non-blocking migrations
       - schedule heavy migrations carefully
    6) Rollback strategy:
       6.1 Prefer “roll-forward” fixes for event schema issues (since events persist).
       6.2 If rollback is necessary:
       - ensure DB schema is backward compatible before deploying old code
       - keep contract compatibility windows
       6.3 Outbox/inbox considerations:
       - outbox publisher must tolerate transient failures
       - inbox dedupe prevents replay damage after rollbacks
    7) Feature flags and configuration toggles:
       7.1 Use externalized configuration for:
       - enabling/disabling new endpoints
       - changing timeouts/rate limits safely
       7.2 Introduce feature flags only where rollout risk is high:
       - gateway policy changes
       - finance workflow gates
       - security enforcement changes
    8) Release process (baseline):
       8.1 CI builds:
       - unit + integration + contract verification must pass
       8.2 Generate artifacts:
       - OpenAPI docs
       - event schema docs
       - SBOM (later, recommended)
       8.3 Deploy:
       - rolling updates (K8s-ready)
       - monitor SLO dashboards and queue lag
    9) Observability gates during rollout:
       9.1 Monitor:
       - error rate per route/service
       - latency percentiles
       - circuit breaker open rates
       - queue backlog and DLQ growth
       9.2 Rollout should halt/rollback if:
       - sustained error spikes
       - rising DLQ/backlog beyond threshold
    10) Contract catalog governance:
        10.1 Maintain a catalog of:
        - REST endpoints per service (OpenAPI)
        - event types + schema versions
          10.2 Changes require documented notes:
        - “what changed, why, and compatibility impact”

- agreements on architecture:
    - APIs are versioned in the URL path (v1/v2) for breaking changes; additive changes stay within the same major version.
    - Events are versioned via schema_version, and consumers must support N and N-1 during rollouts.
    - Deploy consumers first, then producers, to prevent contract breaks.
    - DB migrations follow expand/contract to support rolling deployments and minimize downtime.
    - Roll-forward is preferred over rollback for event-contract issues.
    - Rollouts are governed by observability signals (error rate, latency, queue lag, DLQ).
