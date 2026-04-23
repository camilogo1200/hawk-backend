# Authentication Architecture and Roadmap

## Objective

Use the existing platform architecture to deliver the first complete authentication slice:

- register company owners and employees
- authenticate with Keycloak
- enforce branch and device security at the Gateway
- support onboarding, password reset, disablement, logout, and near-immediate revocation

This document is derived from the current platform docs and narrows them into an auth-first implementation plan.

## Architecture Snapshot

The platform is already defined as:

- microservices with database-per-service
- RabbitMQ for async integration and local projections
- Redis for replay defense and shared gateway security state
- Keycloak for workforce identity and token issuance
- a custom API Gateway for edge enforcement
- a strict two-principal model:
  - user principal: Keycloak JWT
  - device principal: Device Session Token plus Proof-of-Possession signature

Authentication is therefore not owned by a single service. It is a cross-service capability with these responsibilities:

### Keycloak

- authenticates users
- manages credentials, sessions, required actions, and token issuance
- holds client definitions for `admin-web` and `pos-android`
- publishes identity-layer events that should be bridged into RabbitMQ

### Organization Service

- provisions the initial company owner identity
- owns company and branch lifecycle
- generates the first-device branch setup token
- defines the one-time trusted bootstrap device rule for the organization's first machine

### Staff Service

- owns employee business identity and branch-role assignments
- links employees to `keycloak_user_id`
- provisions employee users in Keycloak
- drives admin reset-password and disable/enable workflows

### Device Registry Service

- enrolls devices
- stores public keys
- issues device session tokens
- revokes devices and sessions
- auto-approves the first organization machine as the trusted bootstrap device

### API Gateway

- validates Keycloak JWTs offline
- validates DSTs offline
- verifies Proof-of-Possession signatures
- enforces nonce/timestamp replay defense with Redis
- blocks disabled devices and revoked sessions immediately

### Notifications Service

- sends onboarding and reset-password communications
- stays asynchronous so identity and domain workflows do not depend on email provider latency

## Auth-Critical Dependencies

The minimum platform dependencies for auth are:

1. Keycloak
2. RabbitMQ
3. Redis
4. Postgres per service
5. Organization Service
6. Staff Service
7. Device Registry Service
8. API Gateway
9. Notifications Service

Important dependency rules from the current architecture:

- services must not call Keycloak on every request
- services must not call Organization or Staff on every request for authorization
- Gateway must validate JWT and DST offline using cached keys
- services authorize with local projections fed by `org.*`, `staff.*`, `device.*`, and `auth.*` events

## End-to-End Flows

### 1. Company Owner Onboarding

1. Super admin creates company and first branch in Organization Service.
2. Organization provisions the owner in Keycloak.
3. Keycloak user is created with a temporary password and `UPDATE_PASSWORD` required action.
4. Notifications sends onboarding instructions.
5. Owner logs in through Keycloak and changes password on first login.

### 2. First Device Enrollment

1. Owner requests a branch setup token from Organization Service.
2. Organization issues a single-use, short-lived setup token.
3. Device generates its asymmetric keypair locally.
4. Device Registry validates the owner JWT plus setup token and registers the device public key.
5. If this is the organization's first machine, Device Registry auto-approves it as the trusted bootstrap device.
6. Device Registry binds the device to the branch and emits `device.registry.device_approved`.
7. Device performs challenge-response and receives a Device Session Token.

### 3. Employee Registration

1. Manager or owner creates an employee in Staff Service.
2. Staff creates the Keycloak user.
3. Staff assigns company, branch memberships, and branch roles.
4. Staff stores the `keycloak_user_id`.
5. Staff emits:
   - `staff.employee_created`
   - `staff.branch_assignment_added`
6. Notifications sends onboarding instructions.
7. Employee logs in and changes the temporary password on first login.

### 4. Employee Authentication

1. Client authenticates against Keycloak.
2. Client receives access token and refresh token.
3. Device obtains or renews DST from Device Registry.
4. Every protected API request includes:
   - `Authorization: Bearer <user_jwt>`
   - `X-Device-Session`
   - `X-Device-Signature`
   - `X-Device-Nonce`
   - `X-Device-Timestamp`
5. Gateway validates:
   - user JWT
   - client separation
   - DST
   - PoP signature
   - nonce uniqueness
   - timestamp freshness
   - device branch binding
6. Domain services authorize using local Staff and Organization projections.

### 5. Password Reset

Two reset flows should exist from the start:

#### Self-service reset

- use Keycloak's native reset or required-action email flow
- Keycloak remains the credential owner
- Staff does not store password state

#### Admin reset

1. Manager or owner triggers reset from Staff Service.
2. Staff calls Keycloak Admin APIs to:
   - set a temporary password or trigger required actions
   - expire the old password path as needed
   - optionally terminate active sessions
3. Staff records an audit entry.
4. Notifications sends the reset message.

### 6. Disablement, Logout, and Revocation

1. Staff disablement or role removal updates domain state first.
2. Staff triggers Keycloak user disable and session termination when needed.
3. Keycloak events are bridged into RabbitMQ as sanitized `auth.*` events.
4. Services and Gateway update local caches and projections.
5. Existing access tokens may remain valid until expiry, so near-immediate enforcement depends on:
   - short access token TTL
   - staff projection state
   - auth event propagation
   - device/session revocation at Gateway

## Bootstrap and Pre-Device Exceptions

The architecture requires both user and device principals for normal protected traffic, but a few flows happen before a device session exists. These must be modeled explicitly as narrow bootstrap paths:

- Keycloak login and callback flow
- first browser-device enrollment for Admin Web
- first branch-device enrollment using the branch setup token
- password reset initiation and reset completion paths

Rules for these bootstrap paths:

- keep them isolated from normal business APIs
- require the strongest available proof for the phase:
  - Keycloak-authenticated user
  - setup token or pairing code where applicable
  - challenge-response for device key registration
- allow exactly one trusted bootstrap-device exception for the first machine of a new organization
- return the system to the normal dual-principal model immediately after enrollment

If this is not made explicit up front, the first-login and first-device flows will deadlock logically.

## Recommended Microservice Priority

If the immediate goal is "employees can be registered and then authenticate safely with Keycloak", the build order should be:

### Phase 0. Platform Foundation

- local `docker-compose`
- Keycloak
- RabbitMQ
- Redis
- Postgres
- base observability

### Phase 1. Identity Configuration

- Keycloak realm
- Keycloak clients:
  - `admin-web`
  - `pos-android`
- role model:
  - `SUPER_ADMIN`
  - `OWNER`
  - `MANAGER`
  - `CASHIER`
- required actions
- token TTLs
- event-listener bridge strategy

### Phase 2. Organization Service

- company creation
- branch creation
- owner provisioning
- branch setup token issuance
- trusted bootstrap-device policy
- `org.*` events

This phase is required because owner onboarding and first-device bootstrap start here.

### Phase 3. Staff Service

- employee CRUD
- employee to Keycloak linkage
- branch assignments and roles
- employee onboarding workflow
- admin-triggered reset password
- disable and re-enable flows
- `staff.*` events

This is the main domain service for employee registration.

### Phase 4. Notifications Service

- email delivery
- onboarding templates
- reset-password templates
- retry and DLQ support

You can defer this briefly for local development, but not for a realistic end-to-end auth flow.

### Phase 5. Device Registry Service

- first device enrollment via branch setup token
- auto-approval of the organization's first machine as the trusted bootstrap device
- later device pairing codes
- public key storage
- DST issuance
- device disable and session revocation
- `device.*` events

This phase is required because the architecture does not allow user-only requests for normal protected flows.

### Phase 6. API Gateway

- JWT validation with Keycloak JWKS
- DST validation with Device Registry JWKS
- PoP verification
- Redis-backed nonce replay defense
- route separation for `/api/v1/admin/*` and `/api/v1/pos/*`
- error taxonomy and observability

This is where the full security model becomes real.

### Phase 7. Projection Adoption in Downstream Services

- consumers for `org.*`
- consumers for `staff.*`
- consumers for `auth.*` where needed
- fail-closed enforcement on missing or stale projections

This can start with the auth-adjacent services first and expand later.

## What Is Not Required for Auth-MVP

These services can wait until after the authentication slice is stable:

- Customer Service
- Sales Service
- Payments Service
- Cash Management Service
- Ledger Service
- Orders Service
- Delivery Service
- Manufacturing Service
- Assets Service
- Product Catalog Service
- Analytics Service
- Finance Governance Service

Finance Governance is critical for operations, but not for the first employee registration and login slice.

## Decisions to Normalize Before Coding

Several docs are aligned conceptually but still use different names in a few places. Lock these decisions before scaffolding:

1. API path convention
   - some docs use `/pos/v1/*` and `/admin/v1/*`
   - others use `/api/v1/pos/*` and `/api/v1/admin/*`
2. Keycloak client IDs
   - some docs use `admin-web` and `pos-android`
   - others use `admin-web-client` and `pos-client`
3. Role names
   - some docs use `MANAGER`
   - staff language also refers to `BRANCH_MANAGER`
4. Runtime baseline
   - most architecture is implementation-agnostic
   - deployment conventions are still written with Go-specific build assumptions

These are not architecture blockers, but they should be made consistent before service generation and OpenAPI contracts start.

## Java and Spring Recommendation

For this repository, a Spring-based implementation is compatible with the architecture, but one platform detail must be updated:

- the current deployment convention document still assumes Go-specific container builds
- the architectural rules remain valid, but the implementation baseline should be rewritten for Java and Spring Boot

Recommended application stack:

- Java 21 or Java 25
- Spring Framework 7
- Spring Boot 4
- Spring Security OAuth2 Resource Server for JWT validation
- Spring Security OAuth2 Client for interactive login flows where needed
- Keycloak Admin REST integration for user provisioning and reset flows
- Spring AMQP for RabbitMQ
- Spring Data JPA plus Flyway or Liquibase
- Testcontainers for Postgres, RabbitMQ, Redis, and Keycloak

Important implementation note:

- prefer standards-based OIDC integration through Spring Security
- do not build around legacy Keycloak adapters

## First Implementation Milestone

The first milestone should prove this exact path:

1. Create company and branch.
2. Provision owner in Keycloak.
3. Send owner onboarding email.
4. Register the organization's first machine as the trusted bootstrap device.
5. Create employee from Staff Service.
6. Provision employee in Keycloak with temporary password.
7. Send employee onboarding email.
8. Employee logs in through Keycloak.
9. Device gets DST.
10. Gateway accepts a signed request only when user JWT and device credentials are both valid.

If this milestone works, the authentication foundation is correct and the rest of the platform can attach to it.

## Suggested Next Build Steps

1. Convert the deployment conventions from Go-oriented wording to Java and Spring Boot.
2. Define the Keycloak realm, clients, roles, groups, required actions, and token TTLs as configuration.
3. Scaffold these services first:
   - `organization-service`
   - `staff-service`
   - `device-registry-service`
   - `gateway-service`
   - `notifications-service`
4. Encode the one-time trusted bootstrap-device rule explicitly in Organization and Device Registry.
5. Add the auth event bridge from Keycloak to RabbitMQ.
6. Implement the first milestone flow before touching finance or manufacturing domains.
