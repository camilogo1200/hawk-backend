# 1) Overview (domain brief + services)

This platform supports multi-company, multi-branch operations for a manufacturing + POS environment, with strict auditability and strong device security. The system is event-driven for service-to-service coordination, while clients (POS and Admin Web) use REST through a custom Gateway. The model enforces: (a) branch-registered devices, (b) user identity via IAM, (c) branch business-day gates for financial operations, and (d) append-only audit/ledger semantics for money movement.

## Primary services (current agreed set)
- API Gateway (custom, reverse-proxy + edge policies only)
- Organization Service (Company + Branch lifecycle, branch audit, bootstrap tokens)
- Staff Service (Employees + branch assignments + branch roles)
- Customer Service (Company-scoped customers)
- Device Registry Service (device enrollment, key management, device sessions)
- Notifications Service (email/whatsapp/etc., async)
- Sales Service (commercial sale/receipt record, references customers)
- Payments Service (payment lifecycle + split tenders + refunds lifecycle; provider adapters later)
- Cash Management Service (cashier sessions/drawers; cash movements; drawer reconciliation)
- Ledger Service (per-branch books; double-entry journal; append-only + reversals)
- Orders Service (manufacturing order lifecycle; defects; delivery tracking)
- Delivery Service (delivery records for partial/full deliveries; minimal workflow, no carrier process)
- Manufacturing/Production Service (work-in-progress tracking; defects/rework; emits production facts)
- Assets/Attachments Service (upload authorization + asset references for evidence/images)

## Cross-cutting platform agreements (global)
- Architecture: microservices, database-per-service, event-driven integration.
- Message bus: shared RabbitMQ cluster (simplest ops) for async service-to-service messaging.
- Reliability: Outbox (publish) + Inbox/Processed (consume) + idempotent handlers; at-least-once delivery.
- API style: REST + OpenAPI; separate external surfaces: /api/v1/pos/* and /api/v1/admin/*.
- IAM: separate OAuth clients `pos-android` and `admin-web`; username/password for v1; environment separation planned later.
- Device security: every business request requires BOTH user JWT and device credential (device session token + PoP signature).
- Gateway: pure reverse proxy + policies (routing, CORS, auth, rate limit, circuit breaker, request signing verification).
- Replay protection: used nonces stored in Redis (atomic set-if-not-exists + TTL).
- Uploads: JSON calls are signed; file uploads use short-lived upload tokens (scoped, single-use).
- Org validation: services enforce company/branch ACTIVE using async local projections (no sync calls to Org).
- Local dev first: docker-compose only for v1; multi-env deployments later.
- Observability: Datadog is preferred; LGTM optional; ELK added only if a clear search/log analytics scenario emerges.
- Future flags: multi-SKU orders and returns/warranty lifecycle expansions are recognized as future boundary decisions.

## Working guidance documents
- `authentication_roadmap.md`: auth-first implementation map, dependency order, and bootstrap/trusted-device rules.
- `development_expertise_profile.md`: persistent architecture and engineering guidance profile for future sessions.
- `architecture_review_and_bootstrap_report.md`: architecture evaluation, improvements, and the recommended bootstrap sequence starting with `organization-service`.
- `contracts/README.md`: folder and example-file conventions for all contract documents.
- `contracts/customer-service/customer_response_contracts.md`: recommended JSON contracts for customer detail and customer search/list retrieval through the Gateway.
- `contracts/customer-service/customer_create_contracts.md`: recommended JSON contracts for creating person and business customers through the Gateway.
- `current_state_architecture_report.md`: repository rescan and architecture-decision check based on the current repo state.
- `session_bootstrap_context.md`: ownership, security, and composition rules for the session/bootstrap payload and why it is a read-model concern instead of a saga.
- `startup_dependency_roadmap.md`: actionable dependency-first build order, with `organization-service` confirmed as the first business service.

---
