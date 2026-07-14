# Management Web — App Architecture

> **Version:** 3.0 (Refined — Login Review)
> **Date:** 2026-06-09

---

## Architecture Pattern

The Management Web App is a **Single Page Application (SPA)** that communicates with the Hawk backend exclusively through the **Spring Cloud Gateway**. It follows a standard frontend architecture:

```
┌──────────────────────────────────────────────────┐
│                  SPA (Browser)                    │
│                                                   │
│  ┌────────────┐  ┌──────────┐  ┌──────────────┐ │
│  │ UI Layer   │  │ State    │  │ API Client   │ │
│  │ Components │←→│ Mgmt     │←→│ Layer        │ │
│  │ Pages      │  │ (Store)  │  │ (HTTP)       │ │
│  └────────────┘  └──────────┘  └──────────────┘ │
│                                       │          │
└───────────────────────────────────────│──────────┘
                                        │
                                        ▼
                              ┌────────────────┐
                              │ Spring Cloud   │
                              │ Gateway        │
                              │ (JWT + CORS)   │
                              └───────┬────────┘
                                      │
                        ┌─────────────┼─────────────┐
                        ▼             ▼             ▼
                   Identity      Commerce      Finance
                   & Platform    Service       Service
```

---

## Authentication

### Keycloak OAuth2/OIDC (Authorization Code + PKCE)

The management client authenticates via Keycloak using the **Authorization Code flow with PKCE**. This is the only grant type configured for web clients — no implicit flow, no ROPC.

**Keycloak client:** `hawk-management-web` (Public client, no client secret)

```
1. User clicks "Login"
2. SPA generates code_verifier + code_challenge (S256)
3. Browser redirects to Keycloak authorization endpoint:
   GET /realms/hawk/protocol/openid-connect/auth
     ?client_id=hawk-management-web
     &response_type=code
     &redirect_uri=https://admin.hawk-pos.com/auth/callback
     &scope=openid management
     &code_challenge=...
     &code_challenge_method=S256
     &state=... (CSRF protection)
4. User enters credentials on Keycloak login page
5. Keycloak redirects back: /auth/callback?code=AUTH_CODE&state=...
6. SPA verifies state parameter (CSRF check)
7. SPA exchanges code + code_verifier for tokens:
   POST /realms/hawk/protocol/openid-connect/token
   {
     grant_type: "authorization_code",
     code: AUTH_CODE,
     redirect_uri: "https://admin.hawk-pos.com/auth/callback",
     client_id: "hawk-management-web",
     code_verifier: ORIGINAL_VERIFIER
   }
8. Keycloak returns:
   {
     access_token: "eyJ...",    // JWT, TTL: 15 min
     refresh_token: "eyJ...",   // TTL: 8 hours (shorter than POS)
     id_token: "eyJ...",        // OIDC identity token
     expires_in: 900,
     scope: "openid management",
     token_type: "Bearer"
   }
9. Access token stored in memory only (never localStorage)
10. Refresh token stored in memory (or httpOnly cookie via BFF pattern)
```

### Token Refresh Strategy

**No hidden iframe.** The hidden iframe approach (from the implicit flow era) is deprecated and unreliable with third-party cookie restrictions in modern browsers.

Instead, the SPA uses **refresh token rotation**:

```
When access_token is about to expire (60 seconds before exp):
  1. SPA calls Keycloak token endpoint with refresh_token
  2. Keycloak returns new access_token + new refresh_token (rotated)
  3. Old refresh token is invalidated
  4. Store new tokens in memory

If refresh fails (refresh token expired, revoked, or rotated out):
  1. Redirect to Keycloak login page (full re-auth)
  2. User re-enters credentials
```

**Session lifetime:** Refresh token TTL is 8 hours for management clients (not 72h like POS). Management users should re-authenticate at least once per workday. Configurable idle timeout of 30 minutes also triggers re-auth.

### JWT Claims for Management Users

```json
{
  "sub": "staff-789",
  "iss": "https://auth.hawk-pos.com/realms/hawk",
  "aud": "hawk-management-web",
  "azp": "hawk-management-web",
  "tenant_id": "org-001",
  "branch_id": "branch-007",
  "realm_access": {
    "roles": ["BRANCH_MANAGER", "ADMIN"]
  },
  "scope": "openid management",
  "name": "Carlos Martinez",
  "email": "carlos@example.com",
  "iat": 1748563200,
  "exp": 1748564100
}
```

**Key differences from POS tokens:**

| Claim | POS Token | Management Token |
|-------|-----------|------------------|
| `aud` / `azp` | `hawk-pos-android` | `hawk-management-web` |
| `scope` | `openid pos offline_access` | `openid management` |
| Refresh token TTL | 72 hours | 8 hours |
| `offline_access` scope | Yes (needed for extended offline) | No |

The Gateway validates `aud` to prevent a POS token from being used against management endpoints and vice versa.

### Role-Based Access

| Role | Scope | Capabilities |
|------|-------|-------------|
| `ADMIN` | Organization-wide | All operations, platform configuration |
| `REGIONAL_MANAGER` | Multiple branches | Cross-branch reports, staff management for assigned branches |
| `BRANCH_MANAGER` | Single branch | Branch config, staff management, daily operations review |
| `FINANCE_OFFICER` | Organization-wide | Read-only financial data, reports, audit trail |
| `CATALOG_MANAGER` | Organization-wide | Product catalog management |

---

## API Integration

### Base URL and Routing

All API calls go through the Gateway:

```
Base URL: https://api.hawk-pos.com

Routes:
  /api/v1/organizations/**     → Identity & Platform Service
  /api/v1/branches/**          → Identity & Platform Service
  /api/v1/staff/**             → Identity & Platform Service
  /api/v1/devices/**           → Identity & Platform Service
  /api/v1/products/**          → Commerce Service
  /api/v1/sales/**             → Commerce Service
  /api/v1/finance/**           → Finance Service
  /api/v1/bfd/**               → Finance Service
  /api/v1/money/**             → Finance Service
  /api/v1/approvals/**         → Finance Service
  /api/v1/snapshots/**         → Finance Service
  /api/v1/fulfillment/**       → Fulfillment Service
  /api/v1/analytics/**         → Analytics Service
```

### HTTP Client Pattern

```
API calls follow standard REST patterns:
  - GET for reads (list, detail, search)
  - POST for creation
  - PUT for full update
  - PATCH for partial update
  - DELETE for soft-delete (deactivation)
  
Response format:
  200 — Success with body
  201 — Created with body + Location header
  204 — Success, no body (delete/update)
  400 — Bad request (validation errors)
  401 — Unauthorized (redirect to login)
  403 — Forbidden (insufficient permissions)
  404 — Not found
  409 — Conflict (e.g., duplicate entity)
  422 — Business rule violation
```

### Pagination

All list endpoints support cursor-based or offset pagination:

```
GET /api/v1/staff?branch_id=branch-007&page=0&size=20&sort=displayName,asc

Response:
{
  "content": [ ... ],
  "page": {
    "number": 0,
    "size": 20,
    "totalElements": 45,
    "totalPages": 3
  }
}
```

---

## Real-Time Updates

The management client uses **Server-Sent Events (SSE)** or **WebSocket** for real-time updates:

```
WebSocket: ws://api.hawk-pos.com/ws/management

Events received:
  - BFD state changes (opened, closed) across branches
  - Approval requests awaiting action
  - Sync completion notifications
  - Device status changes (online/offline)
  - Discrepancy alerts
```

---

## Frontend Navigation Structure

```
/                               → Dashboard (overview)
/branches                       → Branch list
/branches/:id                   → Branch detail + config (+ schedule & policies tabs, v2.1)
/branches/:id/staff             → Staff list for branch
/branches/:id/devices           → Device list for branch
/branches/:id/bfd               → BFD history for branch
/branches/:id/bfd/:bfdId        → Daily snapshot detail
/staff                          → All staff (admin view)
/staff/:id                      → Staff detail
/products                       → Product catalog
/products/:id                   → Product detail
/inventory                      → Stock movement journal (v2.1)
/inventory/new                  → Manual movement ADJUST/WASTE (v2.1)
/customers                      → Customer directory — CRM (v2.1)
/customers/:id                  → Customer 360: overview, activity, orders, consent, data (v2.1)
/customers/duplicates           → Duplicate suspects / merge (v2.1)
/fulfillment                    → Orders board — OMS (v2.1)
/fulfillment/orders/:id         → Order detail: timeline, payments, delivery (v2.1)
/fulfillment/manufacturing      → Production queue (v2.1)
/fulfillment/deliveries         → Delivery planning (v2.1)
/finance/exceptions             → BFD exception queue (v2.1)
/notifications                  → Delivery log (v2.1)
/notifications/templates        → Template management (v2.1)
/notifications/channels         → Channel configuration (v2.1)
/approvals                      → Pending approvals
/reports                        → Reports hub (launch tier + locked post-launch tier)
/reports/daily/:branchId        → Daily financial report
/reports/sales                  → Sales analytics (post-launch — Analytics service)
/reports/discrepancies          → Discrepancy report
/devices                        → All devices (admin view)
/devices/:id                    → Device detail
/audit                          → Audit trail
/settings                       → Organization settings
```

---

## Error Handling

| Error | UI Behavior |
|-------|-------------|
| 401 Unauthorized | Redirect to Keycloak login |
| 403 Forbidden | Show "Access Denied" with required role info |
| 404 Not Found | Show "Resource not found" with back navigation |
| 409 Conflict | Show conflict details with resolution options |
| 422 Validation | Show field-level validation errors |
| 5xx Server Error | Show "Service unavailable" with retry button |
| Network offline | Show banner "No internet connection" (management requires connectivity) |

---

## Security Considerations

| Concern | Mitigation |
|---------|-----------|
| XSS | Framework-provided output encoding, Content-Security-Policy headers |
| CSRF | SameSite cookies, CORS policy on Gateway, OAuth2 `state` parameter |
| Token storage | Access token in memory only (never localStorage/sessionStorage). Refresh token in memory or httpOnly cookie. |
| Token reuse across clients | `aud` (audience) claim validated at Gateway. Management tokens rejected on POS routes. |
| Refresh token theft | Refresh token rotation enabled — each use issues a new token, invalidating the previous one |
| Session timeout | Configurable idle timeout (default 30 min), forced re-auth after 8h (refresh token TTL) |
| Implicit flow / hidden iframe | Not used. Auth Code + PKCE with refresh token rotation only. |
| Audit logging | All management actions logged with staff_id, timestamp, IP. Login events published as `identity.auth.login_success`. |
| Scope isolation | Management tokens carry `scope: management`, POS tokens carry `scope: pos`. Gateway enforces scope-to-route mapping. |
