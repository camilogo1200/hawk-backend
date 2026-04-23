# Startup Dependency Roadmap

## Objective

Provide the practical build order to start the project safely from the current repository state.

This roadmap assumes:

- the architecture remains microservices plus event-driven integration
- local development is Docker Compose first
- the first actual business service is `services/1_organization-service.md`

## Decision Confirmed

### First technical step

Validate and normalize the existing local platform foundation:

- `infra/local/docker-compose.yml`
- `infra/local/.env`
- `infra/keycloak/import/hawk-realm.json`

### First actual business service

Start with `services/1_organization-service.md`.

### Why this is still the right first service

Organization Service unlocks the whole auth/bootstrap chain:

- company exists
- branch exists
- owner can be provisioned in Keycloak
- the first-device setup token can be issued

Without this service, Staff, Device Registry, and Gateway have no stable domain anchor.

## Current Start Point

Before beginning service code, assume the project is currently at:

- documentation ready
- local infra defined and running
- Keycloak realm import already present
- RabbitMQ, Redis, and Mailpit already present in the local topology
- no executable business services yet

Current blockers:

- Keycloak realm import is partial rather than empty
- `pos-android` client is not yet present in realm import
- `resetPasswordAllowed` is still `false`
- no service scaffold exists yet
- the session/bootstrap composition boundary is documented but not implemented

## Recommended Build Order

## Phase 0. Normalize the baseline

### Deliverables

- one naming convention for routes, Keycloak clients, and roles
- deployment conventions aligned to the Java/Spring implementation baseline
- agreement on the first event envelope shape

### Tools

- repository docs
- OpenAPI planning
- event contract examples

### Why first

This is cheaper to fix now than after service code, gateway routing, and Keycloak configuration start diverging.

### Exit criteria

- route prefixes chosen once
- client IDs chosen once
- role names chosen once
- event envelope fields written down in one authoritative place

## Phase 1. Validate the local dependency topology

### Deliverables

`infra/local/docker-compose.yml` should keep at least:

- `keycloak`
- `keycloak-postgres-db`
- `rabbitmq`
- `redis`
- `organization-db`
- `staff-db`
- `device-registry-db`
- `notifications-db`
- optional `mailpit`

It should also:

- mount the Keycloak realm import correctly
- keep health checks on all stateful services
- keep configuration externalized through `.env`

### Tools

- Docker
- Docker Compose
- Keycloak
- PostgreSQL
- RabbitMQ
- Redis
- Mailpit

### Why this phase matters

This gives you the real platform boundary before you write service logic.

It prevents building services against imagined infrastructure and forces early feedback on ports, env vars, volumes, startup health, and credential wiring.

### Exit criteria

- `docker compose config` resolves cleanly
- all containers start locally
- Keycloak is reachable
- RabbitMQ management UI is reachable
- Redis is reachable
- Mailpit is reachable if enabled

## Phase 2. Make Keycloak configuration real

### Deliverables

- non-empty realm import JSON
- realm name
- clients:
  - `admin-web`
  - `pos-android`
- baseline roles:
  - `SUPER_ADMIN`
  - `OWNER`
  - `MANAGER`
  - `CASHIER`
- required actions for first login password change
- token TTL decisions

### Tools

- Keycloak realm import
- Docker Compose volume mounts
- Keycloak admin console only for validation, not as the source of truth

### Why this phase matters

Organization Service and Staff Service both depend on predictable Keycloak behavior.

If you skip this step, owner and employee onboarding will become manual and drift-prone immediately.

### Exit criteria

- realm imports automatically on local startup
- both client definitions exist
- required actions exist
- a bootstrap admin workflow is documented
- `.env` and realm import agree on the realm name

## Phase 3. Scaffold the first service: Organization Service

### Deliverables

- service folder under `services/organization-service`
- project build file
- Dockerfile
- health endpoints:
  - `GET /healthz`
  - `GET /readyz`
- DB connection and migrations
- initial package structure using vertical slices and ports/adapters

### Tools

- Java and Spring
- Spring Boot
- Spring Web
- Spring Data JPA
- Flyway or Liquibase
- Testcontainers

### Why this phase matters

This is the smallest meaningful business service that unlocks the auth/bootstrap domain.

### Exit criteria

- app starts locally
- readiness depends on DB connectivity
- migration runs cleanly
- basic container image builds

## Phase 4. Implement the first Organization use cases

### Deliverables

- create company
- create branch
- provision owner in Keycloak
- issue first-device setup token
- append-only audit records
- outbox table and publisher stub

### Tools

- PostgreSQL
- Keycloak admin integration
- secure token generation
- audit and outbox persistence

### Why this phase matters

These use cases create the first real business path instead of only technical scaffolding.

### Exit criteria

- company can be created
- branch can be created
- owner user can be provisioned in Keycloak
- branch setup token can be generated with TTL and single-use rules

## Phase 5. Build the next auth-adjacent services

Recommended default order for the secure-bootstrap milestone:

1. thin notifications capability
2. `device-registry-service`
3. `gateway-service`
4. `staff-service`

### Why this default order works

- Notifications keeps onboarding and reset flows realistic without adding SMTP/provider code to domain services.
- Device Registry is mandatory for the dual-principal model and trusted bootstrap device flow.
- Gateway comes after domain facts and device facts exist, so it can enforce real rules instead of placeholders.
- Staff can follow once the secure owner/bootstrap path is proven end to end.

### Acceptable variation

If your immediate goal changes to workforce onboarding before secure device bootstrap, move `staff-service` ahead of `device-registry-service` and `gateway-service`.

## First Milestone to Target

Do not try to prove the entire platform at once.

The first milestone should be:

1. create company
2. create branch
3. provision owner in Keycloak
4. generate first-device setup token
5. verify onboarding email flow through Mailpit or a thin notification adapter
6. enroll the first trusted bootstrap device
7. obtain DST
8. verify one signed request through the Gateway

That milestone is enough to confirm the platform foundation is real and that `organization-service` was the correct first business service.

## Coaching Notes for the Build

When we start implementation, each step should answer four questions:

- what is the deliverable?
- why is this step before the next one?
- what tools and dependencies are involved?
- what is the exit criterion that proves we can move on?

That keeps the project incremental and prevents jumping into a large service graph too early.
