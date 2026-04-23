# Current State Architecture Report

## Snapshot Date

- 2026-04-22

## Executive Summary

The repository is currently strong in architecture definition and local infrastructure, but still weak in executable service code.

The platform direction is coherent:

- microservices
- database-per-service
- RabbitMQ for async integration
- Keycloak for workforce identity
- Redis for nonce replay defense and shared security state
- Gateway as edge policy enforcement only
- Clean Architecture plus vertical slices for service internals

The repo is no longer at day-zero. It already contains a working local platform foundation and a non-empty Keycloak realm import, so the earlier recommendation that "compose must be created first from scratch" is no longer literally true.

The correct interpretation now is:

- first technical step: validate and normalize the existing local platform foundation and Keycloak-as-code
- first actual business service: `services/1_organization-service.md`

That part of the earlier recommendation is still correct.

## What Exists Today

### Documentation

The documentation set is broad and internally consistent on the major architectural choices:

- service catalog and bounded contexts are defined
- event-driven rules are defined
- security model is defined
- deployment conventions are defined
- auth-first build order is defined

The service design documents for Organization, Device Registry, Gateway, Staff, Finance Governance, Cash Management, and Product Catalog already give enough direction to scaffold the first services without inventing new architecture.

### Local Infrastructure

`infra/local/docker-compose.yml` already exists and resolves successfully with `docker compose config`.

The compose file currently includes:

- `keycloak`
- `keycloak-postgres-db`
- `rabbitmq`
- `redis`
- `mailpit`
- `organization-db`
- `staff-db`
- `device-registry-db`
- `notifications-db`
- and Postgres instances for the remaining planned services

### Keycloak Configuration

The realm import is not empty.

It already includes:

- realm `hawk`
- realm roles `SUPER_ADMIN`, `OWNER`, `MANAGER`, `CASHIER`
- client `admin-web`
- required actions including `UPDATE_PASSWORD`

Important remaining gaps:

- `pos-android` is not yet present in the import
- `resetPasswordAllowed` is still `false`, which conflicts with the documented self-service reset direction

### Running Containers

At the time of the rescan, the Docker engine reported these project containers running:

- `keycloak`
- `keycloak-postgres-db`
- `rabbitmq`
- `redis`
- `mailpit`
- all currently declared service-database containers

There are still no executable business-service containers, because no microservice code has been scaffolded yet.

### Service Code

There is no actual microservice scaffold yet under `hawk/services`.

There are currently no detected:

- Spring Boot projects
- Maven or Gradle service builds
- service source folders
- tests for services

## Architectural Alignment

## What Is Strong

The architecture is strong in the following areas:

- clear bounded contexts and ownership
- strong async-first integration stance
- correct use of Outbox/Inbox and idempotency patterns
- good separation between authentication, device trust, and domain authorization
- correct decision to keep domain logic out of the Gateway
- explicit branch/device security model
- local projections instead of hot-path synchronous authorization lookups

This is a serious production-minded architecture, not a toy microservice decomposition.

## Main Drift and Gaps

### 1. Keycloak config is partial, not complete

The Keycloak realm import is useful, but it is not fully aligned with the auth roadmap yet:

- `admin-web` exists, but `pos-android` is not currently present
- `resetPasswordAllowed` is currently `false`, which conflicts with the documented self-service reset direction

### 2. Session bootstrap ownership is documented, but not implemented

The bootstrap/session payload now has a documented direction:

- it is a read-model/composition concern
- it is not a saga
- it is not owned by Gateway
- it is not owned by Organization or Staff

But there is still no read-model service or projection implementation for it.

### 3. No executable service baseline exists yet

The biggest practical gap is not architecture. It is delivery baseline:

- no first service scaffold
- no build convention locked in repo
- no common Spring Boot service template
- no migrations baseline
- no shared event envelope module or reference contract

## Architecture Decision Check

## Is `organization-service` still the first business service?

Yes.

That decision remains correct after rescanning the repo.

Why it still holds:

- company and branch are the domain anchor for the rest of the platform
- owner onboarding depends on it
- first-device setup token depends on it
- trusted bootstrap-device policy starts there
- Staff, Device Registry, and Gateway all attach to organization facts

Without Organization Service, the rest of the security model has no stable business root.

## Is Docker Compose still the first technical step?

Yes, but with updated wording.

The correct step is not "create compose from nothing."

The correct step is:

- validate the existing compose topology
- normalize Keycloak-as-code and service configuration
- verify the local dependency graph end to end

## Recommended Immediate Build Order

### Phase 0. Normalize contracts before code

Lock these decisions once:

- external API prefix: prefer `/api/v1/admin/*` and `/api/v1/pos/*`
- Keycloak client IDs: prefer `admin-web` and `pos-android`
- branch role name: prefer `MANAGER` unless there is a strong reason to distinguish branch vs company manager in the role model
- realm naming: make `.env` and import agree
- event envelope: publish one canonical envelope example

### Phase 1. Validate local infrastructure

Keep the current `infra/local/docker-compose.yml` topology working and verified:

- `keycloak`
- `keycloak-postgres-db`
- `rabbitmq`
- `redis`
- `mailpit`
- service databases already declared for the planned domains

### Phase 2. Normalize Keycloak-as-code

Align the realm import with the roadmap:

- add `pos-android`
- decide reset-password behavior
- align realm name with env
- confirm token TTLs

### Phase 3. Scaffold `organization-service`

First technical deliverables:

- Spring Boot app
- health endpoints
- DB migrations
- Dockerfile
- package structure following feature-first hexagonal architecture

### Phase 4. Implement first Organization use cases

- create company
- create branch
- provision owner in Keycloak
- issue first-device setup token
- write audit records
- prepare outbox table

## Suggested Service Order After Organization

There are two valid sequences depending on the milestone you want to prove first.

### Path A: prove secure bootstrap first

1. Organization Service
2. thin notifications capability or Mailpit-backed adapter
3. Device Registry Service
4. Gateway Service
5. Staff Service

Use this path if the immediate goal is:

- owner onboarding
- first trusted machine enrollment
- dual-principal gateway validation

### Path B: prove workforce onboarding first

1. Organization Service
2. Staff Service
3. thin notifications capability
4. Device Registry Service
5. Gateway Service

Use this path if the immediate goal is:

- employee registration
- branch assignments
- role governance

Given the current repository emphasis on auth bootstrap and trusted first device, Path A is slightly stronger for the very next implementation milestone.

## Recommendation on the Bootstrap Session Payload

The proposed JSON payload is not a good fit for a saga.

Reason:

- it is a read/composition concern, not a distributed write transaction
- sagas are better for coordinating multi-step state changes with compensations
- this payload is a composed view across several bounded contexts

The payload currently mixes data from multiple domains:

- identity and branch assignments from Staff plus Keycloak
- company and branches from Organization
- current branch details from Organization
- products from Product Catalog or inventory-facing read model
- business day from Finance Governance
- cash drawer session from Cash Management
- ledger references from Ledger or a finance projection

That means it should not be owned by Organization Service, Staff Service, or Gateway.

### Recommended pattern

Use a dedicated read/composition boundary later, such as:

- `session-context-service`
- `bootstrap-context-service`
- `pos-workstation-context-service`

That component should:

- consume domain events
- build its own read model
- answer one low-latency bootstrap endpoint per selected branch/device/user

### What Gateway should do

Gateway should only:

- validate user JWT offline
- validate DST offline
- verify PoP signature
- enforce nonce/timestamp replay protection
- enforce branch/device binding
- generate or propagate request and correlation IDs
- route the request to the right downstream service

Gateway should not become the domain composer for this payload.

### What Redis should and should not store

Redis should store:

- used nonces
- revocation markers
- disabled-device/session flags if needed
- short-lived shared edge cache entries

Redis should not become the system of record for user JWTs.

JWT validation should remain:

- offline with Keycloak JWKS
- short TTL based
- backed by event-driven revocation handling where needed

## Practical Next Step

The best next implementation step remains:

1. align Keycloak realm import with the roadmap
2. keep the existing docker-compose topology green
3. scaffold `organization-service`

That sequence is still the safest and most leverage-heavy place to start from the current repo state.
