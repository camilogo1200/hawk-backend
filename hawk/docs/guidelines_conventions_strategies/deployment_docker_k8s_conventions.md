# Deployment & Docker/K8s Conventions (multi-stage builds, compose, readiness/liveness, env config)
- main objective:
    - Provide consistent, production-aligned deployment practices for all microservices and infrastructure components.
    - Ensure services are lightweight, reproducible, secure-by-default, and Kubernetes-ready while remaining easy to run locally with docker-compose.
    - Standardize health probes, configuration management, and release practices to reduce operational drift.

- main responsibilities:
    - Container build standards:
        - multi-stage builds producing minimal runtime images (OS + executable only)
        - SBOM-ready, reproducible builds, minimal attack surface
    - Local environment orchestration:
        - docker-compose that runs all services, databases, RabbitMQ, Redis, and optional observability stack
    - Kubernetes readiness:
        - readiness/liveness endpoints used for probes
        - config via env/config maps/secrets
        - resource limits/requests conventions
    - Operational safety:
        - safe rollouts, backward-compatible event schema changes, and startup ordering best practices

- specifications:
    1) Container image strategy (Java 21 + Spring Boot):
       1.1 Build stage:
       - use an official JDK 21 builder image
       - resolve dependencies with Maven or Gradle
       - produce an executable Spring Boot jar
       1.2 Runtime stage:
       - minimal JRE image or distroless Java base
       - copy only the application jar or extracted jar layers plus required CA certs/timezone data
       1.3 Run as non-root user by default.
       1.4 Avoid shipping Maven, Gradle, compilers, shells, or package managers in runtime images unless required.
       1.5 Tagging:
       - immutable tags per commit/version
       - optional semantic version tags for releases
    2) Docker-compose conventions (local dev):
       2.1 Compose must include:
       - all microservices
       - PostgreSQL instances per service (database-per-service)
       - Redis (Gateway nonce + optional caches)
       - RabbitMQ cluster (single-node for local)
       - Keycloak (for auth) (local dev)
       2.2 Optional stacks:
       - Datadog agent (if feasible locally) OR
       - LGTM (Grafana + Loki + Tempo + Mimir) for local observability
       - ELK only if explicitly needed for log-search experimentation
       2.3 Networking:
       - internal Docker network for service-to-service traffic
       - Gateway is the only exposed entry point for API traffic (plus Admin UIs if needed)
       2.4 Volumes:
       - persistent volumes for databases and RabbitMQ
       - local volumes for Assets service storage (dev)
    3) Configuration management (externalized config):
       3.1 Configuration must be injected via:
       - environment variables as the baseline
       - optional config files mounted as volumes (dev)
       - Kubernetes ConfigMaps/Secrets (prod)
       3.2 Never bake environment-specific configuration into images.
       3.3 Config categories:
       - service ports/hosts
       - DB connection strings
       - RabbitMQ/Redis endpoints
       - Keycloak issuer/JWKS endpoints and client IDs
       - security windows (nonce/timestamp skew), DST TTL, rotation thresholds
       - rate limit and circuit breaker thresholds
    4) Health endpoints (standardized across services):
       4.1 Liveness: GET /healthz
       - returns OK if process is alive
       - must not depend on external systems
       4.2 Readiness: GET /readyz
       - returns OK only if service can handle traffic safely
       - checks: DB connectivity, RabbitMQ connectivity (if consumer), critical config loaded
       4.3 Optional: GET /version
       - returns git sha/version, build timestamp, schema versions supported
    5) Kubernetes conventions:
       5.1 Probes:
       - livenessProbe -> /healthz
       - readinessProbe -> /readyz
       5.2 Rolling updates:
       - services must tolerate parallel versions (blue/green/canary later)
       5.3 Resources:
       - set requests/limits (CPU/memory)
       - set horizontal scaling targets based on request rate and queue lag
       5.4 Service discovery:
       - internal DNS names for upstreams (gateway routes via config)
       5.5 Secrets:
       - never store secrets in container images
       - use K8s Secrets or external secret manager later (Vault/KMS)
    6) Startup and dependency management:
       6.1 Avoid strict startup ordering assumptions.
       6.2 Services must retry connections to DB/RabbitMQ/Redis with backoff.
       6.3 Consumers must handle reconnects gracefully; avoid message loss.
    7) Messaging and schema rollout safety:
       7.1 Producers must be backward-compatible during deployments:
       - additive changes first
       - schema_version bump for breaking changes
       7.2 Consumers must support N and N-1 versions during rollout.
    8) Logging in containers:
       8.1 Log to stdout/stderr (12-factor) with structured JSON logs.
       8.2 Avoid writing logs to local files in containers.
    9) Environment strategy (dev/stage/prod):
       9.1 For solo dev velocity:
       - start with a single deployment environment (dev) with docker-compose
       - add staging/prod later when more services exist (explicit plan)
       9.2 If/when multiple environments exist:
       - isolate Keycloak and secrets per environment (strong security posture)
    10) Gateway hot-reload config:
        10.1 Gateway supports hot reload of upstream URLs (explicit requirement).
        10.2 In K8s, config changes can be delivered via:
        - ConfigMap reload strategy (atomic swap) or
        - controlled admin endpoint (protected) later.

- agreements on architecture:
    - All services and infrastructure components are dockerized (explicit).
    - Java 21 plus Spring Boot services use multi-stage Docker builds producing minimal runtime images.
    - Database-per-service is followed, including separate Postgres instances (or schemas) per microservice.
    - RabbitMQ is the shared cluster; services are resilient to reconnects and retries.
    - Health endpoints are standardized:
        - /healthz for liveness, /readyz for readiness.
    - Configuration is externalized via environment variables and K8s ConfigMaps/Secrets; no env-specific config in images.
    - Local-first with docker-compose is the starting point; Kubernetes-ready conventions are applied from day one.
    - Datadog is preferred for centralized observability; LGTM optional; ELK only if justified by specific log search/retention needs.
