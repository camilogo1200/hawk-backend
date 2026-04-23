# Architecture Review and Bootstrap Report

## Final Position

The architecture is fundamentally sound and worth keeping.

The strongest decisions that should remain unchanged are:

- microservices by bounded context
- database-per-service
- RabbitMQ as the event backbone
- Outbox plus Inbox plus idempotent consumers
- Keycloak for workforce identity
- Device Registry for device trust and DST issuance
- Gateway as edge enforcement only
- Org and Staff projections for domain authorization instead of hot-path sync calls

This is a good architecture for the problem you are solving.

## Main Improvements Before Coding

### 1. Normalize names before generating code

Pick one answer for each of these and freeze it:

- API paths:
  - recommend `/api/v1/admin/*`
  - recommend `/api/v1/pos/*`
- Keycloak clients:
  - recommend `admin-web`
  - recommend `pos-android`
- role naming:
  - recommend `SUPER_ADMIN`, `OWNER`, `MANAGER`, `CASHIER`
- realm naming:
  - make env and import match

This is the cheapest place to remove implementation drift.

### 2. Treat Notifications as a capability first, not necessarily a standalone service on day one

The architecture supports a dedicated Notifications Service, and that still makes sense.

But for the first milestone, a thin adapter plus Mailpit can be enough if your goal is:

- owner onboarding email
- password-reset testing
- observing the flow locally

That keeps the first milestone smaller without changing the long-term boundary.

### 3. Do not overuse synchronous composition

Your docs are right to prefer async projections.

That matters especially for:

- authorization
- branch status enforcement
- business-day validation
- device state

Do not let the first implementation quietly drift into synchronous fan-out from service to service.

## Decision on the Bootstrap/Coordinator Pattern

## Short answer

Do not use a saga for the bootstrap JSON response.

Use a read composition pattern instead.

## Why not a saga

A saga is appropriate when:

- multiple services perform writes
- partial failure needs compensation
- a long-running business process must converge

Your proposed JSON payload is not that.

It is a read-time composition of already-owned facts.

That makes it a poor fit for:

- orchestration saga
- choreography saga
- gateway-owned composition

## Better pattern

Use a dedicated composition/read-model service for the session bootstrap payload.

Recommended role:

- it is not the source of truth for any domain
- it consumes events and builds a read model
- it returns a ready-to-use session context for the UI or cashier workstation

Good names:

- `session-context-service`
- `bootstrap-context-service`
- `workstation-context-service`

## Ownership of the current JSON payload

Your sample response mixes at least six domains:

- Keycloak plus Staff:
  - user identity
  - roles
  - branch assignments
- Organization:
  - company
  - branches
  - selected branch details
- Product Catalog or inventory-facing read model:
  - products
  - prices
  - stock summary
- Finance Governance:
  - business day
  - funding account
- Cash Management:
  - drawer session
- Ledger:
  - ledger account references

That is precisely the kind of payload that should come from a read model, not from one of the source-of-truth services.

## Recommended bootstrap flow

### Phase 1 response

Return only what is required to establish secure operation:

- authenticated user summary
- company and allowed branches
- selected branch
- device summary
- security/session metadata

### Phase 2 response

Once finance and operations services exist, expand the composed response with:

- current business day
- current drawer session
- funding account summary
- product bootstrap summary

### Keep the payload branch-scoped

For cashier use, this payload should be for one selected branch and one validated device.

Do not return a giant multi-branch operational payload if the device is branch-bound anyway.

## Security Position for the Bootstrap Flow

The bootstrap endpoint should require:

- user JWT
- device session token
- PoP signature
- nonce
- timestamp
- request ID
- correlation ID

The Gateway should:

- validate JWT with Keycloak JWKS
- validate DST with Device Registry keys
- verify PoP signature
- reject replay via Redis nonce store
- check device branch binding

The Gateway should not:

- store whole JWTs as canonical session state
- become the domain response aggregator

Redis should be used for:

- replay defense
- revocation hints
- shared edge cache entries

not for primary token ownership.

## Recommended Build Order

The first two decisions remain correct:

1. finish local compose
2. build `1_organization-service.md` first

After that, I recommend this implementation order for the secure-bootstrap milestone:

1. `organization-service`
2. thin notification delivery through Mailpit
3. `device-registry-service`
4. `gateway-service`
5. `staff-service`

If your next milestone changes to employee administration first, swap steps 3 and 5.

## First Milestone I Recommend

Prove this exact path before anything else:

1. create company
2. create branch
3. provision owner in Keycloak
4. issue first-device setup token
5. enroll the first trusted bootstrap device
6. obtain DST
7. send one signed request through the Gateway

If that works, the platform foundation is real.

Only after that would I expand toward:

- employee onboarding
- cashier session bootstrap
- finance day controls
- product and operational context composition
