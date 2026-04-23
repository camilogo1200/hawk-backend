# Session Bootstrap Context

## Objective

Define the ownership, security rules, and composition pattern for the session/bootstrap payload used by POS and cashier workflows.

This document exists to prevent three implementation mistakes:

- treating the payload as a saga
- making the Gateway the payload composer
- making a source-of-truth microservice own data from unrelated domains

## Final Position

The session/bootstrap payload is a read-model concern, not a write orchestration concern.

That means:

- do not implement it as a saga
- do not make Organization Service own it
- do not make Staff Service own it
- do not make Gateway compose it

The correct long-term owner is a dedicated read/composition boundary, for example:

- `session-context-service`
- `bootstrap-context-service`
- `pos-workstation-context-service`

## Why This Is Not a Saga

A saga is appropriate when:

- multiple services perform writes
- the workflow spans multiple local transactions
- partial failure requires compensation

The bootstrap payload does not fit that pattern.

It is a read-time composition of already-owned facts across bounded contexts. There is no distributed write transaction to coordinate, and there is nothing to compensate.

## Domain Ownership of the Payload

Your sample payload mixes data from multiple domains:

- user identity and branch assignments:
  - Keycloak plus Staff
- company and branches:
  - Organization
- selected branch details:
  - Organization
- product definitions:
  - Product Catalog or a read model built from Product Catalog facts
- product pricing and availability:
  - not currently owned by Product Catalog alone in the existing docs
- business day:
  - Finance Governance
- cash drawer session:
  - Cash Management
- ledger references:
  - Ledger or a finance-facing projection

Because of this, the payload must come from a composed read model rather than any single source-of-truth service.

## Ownership Guardrails

### Gateway

Gateway must:

- validate user JWT offline
- validate DST offline
- verify PoP signatures
- enforce nonce and timestamp replay defense
- enforce device to branch binding
- generate or propagate request and correlation IDs
- route requests to downstream services

Gateway must not:

- own company, staff, finance, or product state
- become the bootstrap/session payload composer
- turn Redis into the primary session database

### Redis

Redis should store:

- used nonces
- revocation markers
- disabled device and revoked-session hints
- short-lived shared edge cache entries

Redis should not store:

- full JWTs as canonical session state
- the authoritative bootstrap payload

## Recommended Payload Shape by Phase

### Phase 1: security-first bootstrap

Return only what is needed to establish secure operation:

- authenticated user summary
- company summary
- allowed branches
- selected branch summary
- device summary
- security/session metadata needed by the client

### Phase 2: operational context

Add branch-scoped operational context once the source domains exist:

- current business day
- current drawer session
- funding-account summary
- product bootstrap summary

### Phase 3: enriched workstation context

Add richer read-model data only when the supporting projections exist and the ownership is clear:

- operational pricing
- branch-specific availability
- finance and ledger references
- summary counters for fast UI rendering

## Branch Scope Rule

The payload should be branch-scoped and device-scoped.

That means:

- one selected branch per response
- one validated device per response
- one authenticated user per response

Do not return a giant multi-branch operational payload for a branch-bound device.

## Request and Field Naming Rules

To avoid ambiguity between different kinds of sessions, use explicit names:

- `device_session_id`: the session identifier carried by the Device Session Token
- `cash_session_id`: the drawer session identifier from Cash Management
- `branch_financial_day_id`: the day boundary from Finance Governance
- `request_id`: the per-request identifier
- `correlation_id`: the workflow identifier

Avoid a generic `sessionId` when multiple session types exist in the same platform.

## Product, Pricing, and Inventory Clarification

The current Product Catalog documentation defines:

- product templates
- product types
- attribute schemas

It explicitly does not define inventory ownership.

Therefore:

- do not make Product Catalog the implicit owner of branch stock
- do not make Product Catalog the implicit owner of operational pricing unless the boundary is expanded intentionally
- use a read model or a separate owner when `availableQuantity` and branch-specific sell price become part of the bootstrap payload

## Recommended Implementation Sequence

1. Keep the bootstrap/session rules documented first.
2. Build source-of-truth services in dependency order.
3. Let those services emit events.
4. Build the dedicated session-context read model after the required facts exist.
5. Expose one low-latency bootstrap endpoint for the selected branch and validated device.

## Relationship to the Current Build Order

This document does not change the implementation priority.

The dependency order still starts with:

1. local platform foundation
2. Keycloak configuration
3. Organization Service

The session/bootstrap read model comes later, after enough source-of-truth domains exist to populate it correctly.
