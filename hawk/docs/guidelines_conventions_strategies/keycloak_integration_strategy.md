# Keycloak Integration Strategy (realms, roles, events, revocation semantics)
- main objective:
    - Provide centralized identity (SSO) for Admin Web and POS (Android) while keeping microservices stateless and avoiding Keycloak as a hot-path dependency.
    - Standardize how we model employees/roles in Keycloak and how services authorize actions using JWT claims + local projections.
    - Enable “near-immediate” access revocation and session invalidation via Keycloak events + platform caches (without per-request introspection).

- main responsibilities:
    - Identity and session issuance:
        - authenticate employees (owner/manager/cashier)
        - issue user JWTs used by Gateway for authorization
    - Role and permission modeling:
        - define realm/client roles and group membership conventions
        - standardize JWT claims needed by services
    - Session lifecycle signaling:
        - publish Keycloak user/admin events for logout/session termination/credential changes
        - integrate with platform revocation mechanisms (gateway caches, projections)
    - Configuration-as-code (later):
        - realm configuration export/import to avoid manual drift across environments

- specifications:
    1) Realm strategy (tenancy + environments):
       1.1 Tenant isolation model:
       - Companies are NOT separate realms in v1. Company scoping is enforced by platform domain data and branch/device binding.
       - Keycloak realm holds workforce identities; “company_id/branch_id” can be carried as claims via mappers (or resolved in Staff Service).
       1.2 Environment separation:
       - Best security posture: separate Keycloak deployments per environment (dev/staging/prod) when we reach multi-env maturity.
       - V1 (solo-dev velocity): one Keycloak deployment for dev is acceptable; avoid over-building infra early.

    2) Clients (OIDC) and applications:
       2.1 Define distinct clients:
       - admin-web (browser-based)
       - pos-android (installed app / kiosk)
       - optional: gateway (if needed for specific flows; gateway is mainly a resource server)
       2.2 Recommended auth flows (high-level):
       - admin-web: Authorization Code + PKCE
       - pos-android: Authorization Code + PKCE where feasible; fallback to Direct Access Grants only if kiosk constraints demand it (tighter policies).
       2.3 Token settings:
       - short-lived access tokens to reduce exposure window
       - refresh tokens for session continuity (handled by client)

    3) Workforce identity lifecycle (your onboarding rules):
       3.1 Employee creation:
       - manager/admin creates employee credentials in a “Register Employee” UI (Staff domain).
       - platform sets a one-time temporary password and enforces “change password on first login” (Keycloak required action).
       3.2 Owner onboarding:
       - platform emails owner a one-time password; must change on first login (same required action).
       3.3 Deprovisioning:
       - disabling an employee in Staff domain triggers:
       - Keycloak user disable and/or session termination
       - domain projections update so services deny operations even if a token remains valid briefly.

    4) Roles, groups, and claims:
       4.1 Roles (baseline):
       - SUPER_ADMIN (platform)
       - OWNER (company)
       - MANAGER (branch/company)
       - CASHIER (branch)
       4.2 Prefer groups for assignment (policy), roles for enforcement.
       4.3 JWT claim conventions:
       - sub = keycloak_user_id
       - realm_access / resource_access roles as standard
       - optional custom claims via mappers:
       - company_id and/or branch_id (if you want them directly in JWT)
       4.4 Authorization model alignment:
       - Gateway: validates tokens and device proof; enforces coarse checks
       - Services: enforce fine-grained authorization using local Staff projections (async), not repeated Keycloak calls.

    5) Keycloak as NOT a hot path:
       5.1 Gateway validates JWT offline using cached JWKS (no per-request introspection).
       5.2 Services do not call Keycloak for routine authorization.
       5.3 Keycloak availability must not block POS operations, except at login/refresh boundaries.

    6) Revocation and “immediate logout” semantics (reality and strategy):
       6.1 Access tokens are JWTs and are immutable once issued:
       - resource servers validating offline cannot “discover” token revocation instantly without extra mechanisms.
       6.2 What we can revoke reliably:
       - user sessions (logout / session termination)
       - refresh tokens (revocation endpoint)
       6.3 Platform strategy for near-immediate enforcement:
       - keep access token TTL reasonably short
       - rely on Keycloak events (logout, user disabled, credential change) to update platform caches/projections
       - gateway/services fail-closed for disabled users based on Staff projection state (async)
       6.4 Token revocation endpoint:
       - can revoke refresh/access tokens in Keycloak, but offline validators won’t automatically know unless we add introspection or revocation lists.
       6.5 For V1, prioritize:
       - short TTL + event-driven enforcement via Staff projection updates
       - avoid per-request introspection to prevent bottlenecks.

    7) Keycloak events → platform (for revocation + audit signals):
       7.1 Enable Keycloak events:
       - user events (login, logout, refresh, errors)
       - admin events (user disable, role changes, password resets)
       7.2 Bridge approach:
       - implement a Keycloak Event Listener Provider (SPI) or use built-in event mechanisms and export to a platform consumer.
       - forward selected events to RabbitMQ (as sanitized security events), e.g.:
       - auth.user_logged_out
       - auth.user_disabled
       - auth.user_role_changed
       - auth.refresh_token_revoked
       7.3 Event filtering and minimization:
       - do not publish secrets/tokens
       - publish identifiers and timestamps only (user_id, realm, client_id, session_id if safe)

    8) Operational audit vs Keycloak audit:
       8.1 Keycloak events are identity-layer signals.
       8.2 Business audit remains per-service append-only (platform source of truth).
       8.3 Correlation:
       - propagate request_id/correlation_id from Gateway into domain services for consistent investigations.

    9) Configuration and drift control (later):
       9.1 Prefer “configuration as code”:
       - realm export/import for repeatable environments
       9.2 Avoid manual UI drift across environments when staging/prod exists.

- agreements on architecture:
    - Keycloak provides user authentication, not device authentication (device proof is handled by Device Registry + Gateway PoP).
    - Keycloak must not be a hot-path dependency for API requests:
        - offline JWT validation at Gateway
        - services authorize via Staff projections
    - “Immediate revocation” is achieved via:
        - short-lived access tokens + Keycloak events + Staff domain projection updates
        - not via constant introspection calls.
    - Keycloak events are integrated into the event-driven architecture (sanitized) to drive cache/projection updates and security posture.
