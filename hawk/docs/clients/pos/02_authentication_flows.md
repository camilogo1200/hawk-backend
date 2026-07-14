# POS Android — Authentication Flows

> **Version:** 3.0 (Refined — Login Review)
> **Date:** 2026-06-09

---

## Authentication Methods

| Method | When Used | Mechanism |
|--------|-----------|-----------|
| **Online (Keycloak)** | First sign-in, re-authentication after credential expiry | OAuth2/OIDC Authorization Code + PKCE → JWT |
| **Offline (Local PIN)** | No internet, credential age within policy | PIN verified against server-synced bcrypt hash |

---

## Keycloak Realm & Client Topology

Keycloak is the **single identity provider** for all Hawk clients. The topology is designed so each client type gets a dedicated Keycloak client with appropriate settings.

### Realm

```
Realm: hawk
  Purpose: Single realm per Hawk deployment (multi-tenant via custom claims)
  Realm roles: ADMIN, REGIONAL_MANAGER, BRANCH_MANAGER, CASHIER, 
               FINANCE_OFFICER, CATALOG_MANAGER
```

### Keycloak Clients

| Keycloak Client ID | Client Type | Grant Type | Target App | Notes |
|--------------------|-------------|------------|------------|-------|
| `hawk-pos-android` | Public | Authorization Code + PKCE | POS Android App | No client secret (native app). Custom scopes: `pos`, `offline_access`. |
| `hawk-management-web` | Public | Authorization Code + PKCE | Management Web SPA | No client secret (browser app). Custom scopes: `management`. |
| `hawk-backoffice-web` | Public | Authorization Code + PKCE | Back-Office Web SPA | No client secret (browser app). Custom scopes: `backoffice`. |
| `hawk-service-account` | Confidential | Client Credentials | Service-to-service (future) | Not needed in Phase 1. Reserved for internal service calls if needed. |

### Why Authorization Code + PKCE Everywhere

**ROPC (Resource Owner Password Credentials) is NOT used.** It is deprecated in OAuth 2.1 (RFC 9700) and Keycloak itself discourages it. Reasons:

- ROPC exposes raw credentials to the client application
- Breaks multi-factor authentication flows
- Cannot support SSO, consent screens, or future federated identity
- Keycloak may deprecate ROPC in future versions

**For the POS Android App:**
- Android Custom Tabs (Chrome Custom Tab) handles the browser redirect
- The POS app receives the authorization code via a deep link / redirect URI
- PKCE prevents authorization code interception on the device

```
POS App → Custom Tab → Keycloak Login Page → User authenticates
  → Keycloak redirects to: hawk-pos://auth/callback?code=xxx
  → POS App exchanges code + code_verifier for tokens
```

---

## Flow 1: Online Authentication (Full Sequence)

The POS login involves **two principals**: the **user (staff)** and the **device**. Both must be authenticated and bound together.

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  POS App │────→│  Keycloak    │     │  Gateway     │     │  Identity    │
│          │     │  (OIDC)      │     │  (JWT+PoP)   │     │  Service     │
└──────────┘     └──────────────┘     └──────────────┘     └──────────────┘

Phase 1 — User Authentication (Keycloak OIDC):
  Step 1: Staff taps "Sign In"
  Step 2: POS opens Android Custom Tab → Keycloak login page
          Redirect URI: hawk-pos://auth/callback
          PKCE: code_challenge + code_challenge_method=S256
          Scope: openid pos offline_access
  Step 3: Staff enters username + password (on Keycloak page, NOT in POS app)
  Step 4: Keycloak validates credentials
  Step 5: Keycloak redirects to hawk-pos://auth/callback?code=AUTH_CODE
  Step 6: POS App exchanges code + code_verifier at Keycloak token endpoint:
          POST /realms/hawk/protocol/openid-connect/token
          {
            grant_type: "authorization_code",
            code: AUTH_CODE,
            redirect_uri: "hawk-pos://auth/callback",
            client_id: "hawk-pos-android",
            code_verifier: ORIGINAL_VERIFIER
          }
  Step 7: Keycloak returns tokens:
          {
            access_token: "eyJ...",    // JWT, TTL: 15 min
            refresh_token: "eyJ...",   // TTL: 72 hours
            id_token: "eyJ...",        // OIDC identity token
            expires_in: 900,
            scope: "openid pos offline_access",
            token_type: "Bearer"
          }

Phase 2 — Device Binding (DST Acquisition):
  Step 8: POS calls Identity Service to bind session to device:
          POST /api/v1/devices/{deviceId}/session
          Authorization: Bearer {access_token}
          X-Device-Id: device-42
          X-Pop-Signature: {signature of request body with device private key}
          {
            "staff_id": "staff-456",
            "branch_id": "branch-007"
          }
  Step 9: Identity Service validates:
          - JWT is valid and contains staff identity
          - Device exists and is ACTIVE in registry
          - PoP signature matches device's registered public key
          - Staff is authorized for this branch
  Step 10: Identity Service returns Device Session Token (DST):
           {
             "dst": "dst-eyJ...",
             "dst_expires_at": "2026-06-09T09:00:00Z",
             "device_id": "device-42",
             "bound_staff_id": "staff-456",
             "bound_branch_id": "branch-007"
           }

Phase 3 — Credential Caching:
  Step 11: POS App fetches full staff profile from server:
           GET /api/v1/staff/{staffId}/profile
           Authorization: Bearer {access_token}
           
           Response includes:
           {
             "staff_id": "staff-456",
             "display_name": "Ana Rodriguez",
             "role": "CASHIER",
             "branch_id": "branch-007",
             "permissions": ["SALE_CREATE", "SALE_VOID_REQUEST", ...],
             "pin_hash": "$2a$12$...",
             "status": "ACTIVE",
             "email": "ana@example.com",
             "max_offline_age_hours": 48
           }
           
  Step 12: POS App stores locally:
           - JWT tokens → Android Keystore (hardware-backed encryption)
           - DST → Android Keystore
           - Staff profile (including role, permissions, PIN hash) 
             → Room cached_credentials table
           - Device binding → Room device_session table
           
           Note: Permissions are cached here and used during bootstrap.
           The bootstrap does NOT make a separate permissions call.

Phase 4 — Bootstrap:
  Step 13: POS App proceeds to parallel data fetch (see 03_bootstrap_and_session.md)
           All API requests include: Authorization: Bearer {jwt} + X-Device-Session-Token: {dst}
           Bootstrap fetches: BFD state, catalog, money position, pending sales, sync pull
           Permissions are already available from Step 11 (local cache)
```

### JWT Claims (POS Tokens)

```json
{
  "sub": "staff-456",
  "iss": "https://auth.hawk-pos.com/realms/hawk",
  "aud": "hawk-pos-android",
  "tenant_id": "org-001",
  "branch_id": "branch-007",
  "realm_access": {
    "roles": ["CASHIER"]
  },
  "scope": "openid pos offline_access",
  "azp": "hawk-pos-android",
  "name": "Ana Rodriguez",
  "email": "ana@example.com",
  "iat": 1748563200,
  "exp": 1748564100
}
```

**Key claims for downstream validation:**

| Claim | Purpose | Validated By |
|-------|---------|-------------|
| `sub` | Staff identity | All services (via Gateway header injection) |
| `aud` | Target audience — prevents token reuse across clients | Gateway (Spring Security) |
| `azp` | Authorized party — which Keycloak client issued the token | Gateway (Spring Security) |
| `tenant_id` | Multi-tenant isolation | TenantContextFilter (Gateway) |
| `branch_id` | Branch scope for operations | TenantContextFilter (Gateway) |
| `scope` | Token capabilities (`pos` vs `management` vs `backoffice`) | Gateway route-level authorization |
| `realm_access.roles` | Role-based access | Service-level authorization |

### Audience Validation

The Gateway enforces audience restriction so tokens from one client cannot be used on another:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          audiences: hawk-pos-android,hawk-management-web,hawk-backoffice-web
```

Additionally, routes can be restricted by scope:

```
POS routes (/api/v1/sync/**, /ws/pos): require scope "pos"
Management routes (/api/v1/organizations/**, etc.): require scope "management"  
Shared routes (/api/v1/products/**, etc.): accept any valid scope
```

---

## Token Refresh (Silent)

```
When access_token expires (every 15 min):
  1. POS interceptor proactively checks exp claim before each request
     (refresh 60 seconds before expiry to avoid race conditions)
  2. Call Keycloak token endpoint with refresh_token:
     POST /realms/hawk/protocol/openid-connect/token
     {
       grant_type: "refresh_token",
       refresh_token: "...",
       client_id: "hawk-pos-android"
     }
  3. Keycloak returns new access_token + rotated refresh_token
  4. Store in Android Keystore
  5. Continue (or retry) the original request with new token

If refresh_token is also expired (after 72h):
  1. Show login screen
  2. Staff must re-authenticate via Keycloak (full login flow)
  3. This resets the credential age for offline purposes
  4. New DST is acquired (device re-binding)
```

**Refresh token rotation:** Keycloak is configured with refresh token rotation enabled. Each refresh request issues a **new** refresh token and invalidates the previous one. This limits the window of exposure if a refresh token is compromised.

---

## Flow 2: Offline Authentication (Local PIN)

```
┌──────────┐     ┌──────────────┐
│  POS App │────→│  Local Room  │
│  (no     │     │  Database    │
│  internet)│     │  (cached     │
│          │     │  credentials)│
└──────────┘     └──────────────┘

Step 1: POS App detects no server connectivity
Step 2: Show login screen with "OFFLINE MODE" indicator
Step 3: Staff enters PIN (not username/password)
Step 4: Check lockout state:
        If failed_attempts ≥ 5 AND lockout_until > now() → DENY
           Show: "Too many failed attempts. Try again in X minutes."
Step 5: POS App looks up staff in cached_credentials:
        SELECT * FROM cached_credentials 
        WHERE branch_id = :current_device_branch
        AND status = 'ACTIVE'
Step 6: For each cached staff, verify PIN:
        BCrypt.verify(entered_pin, staff.pin_hash)
Step 7: If PIN matches:
        a. Check credential age:
           credential_age = now() - staff.cached_at
           If credential_age > staff.max_offline_age → DENY
              Show: "Offline credentials expired. Internet required."
           If credential_age ≤ staff.max_offline_age → ALLOW
        b. Reset failed attempt counter
        c. Create local offline session:
           {
             staff_id: staff.staff_id,
             display_name: staff.display_name,
             role: staff.role,
             permissions: staff.permissions,
             authenticated_via: "LOCAL_PIN",
             session_started_at: now(),
             credential_age: credential_age
           }
        d. Record login event locally:
           {
             type: "OFFLINE_LOGIN",
             staff_id: staff.staff_id,
             device_id: current_device,
             local_timestamp: now(),
             credential_age: credential_age
           }
Step 8: If no match:
        a. Increment failed_attempts counter
        b. If failed_attempts >= 5: set lockout_until = now() + 30 min
        c. Return AuthResult.InvalidPin
Step 9: Proceed to offline bootstrap (local data only)
```

### PIN Lookup Strategy

Since the PIN is entered without a username, the app must identify which staff member the PIN belongs to:

```kotlin
suspend fun authenticateByPin(pin: String): AuthResult {
    // Check lockout state
    val lockoutState = lockoutDao.getState(currentDeviceId)
    if (lockoutState != null && lockoutState.isLocked()) {
        val remaining = Duration.between(Instant.now(), lockoutState.lockoutUntil)
        return AuthResult.LockedOut(remaining)
    }
    
    val cachedStaff = credentialDao.getActiveForBranch(currentBranchId)
    
    for (staff in cachedStaff) {
        if (BCrypt.verify(pin, staff.pinHash)) {
            // Check credential age
            val age = Duration.between(staff.cachedAt, Instant.now())
            if (age > staff.maxOfflineAge) {
                return AuthResult.CredentialExpired(staff.displayName)
            }
            
            // Reset failed attempts on successful login
            lockoutDao.reset(currentDeviceId)
            
            // Record offline login event for audit
            auditDao.recordLogin(
                staffId = staff.staffId,
                deviceId = currentDeviceId,
                method = "LOCAL_PIN",
                credentialAge = age,
                timestamp = Instant.now()
            )
            
            return AuthResult.Success(staff.toOfflineSession())
        }
    }
    
    // Record failed attempt
    val attempts = lockoutDao.incrementFailedAttempts(currentDeviceId)
    if (attempts >= MAX_FAILED_ATTEMPTS) {
        lockoutDao.setLockout(currentDeviceId, Duration.ofMinutes(30))
        return AuthResult.LockedOut(Duration.ofMinutes(30))
    }
    
    return AuthResult.InvalidPin(remainingAttempts = MAX_FAILED_ATTEMPTS - attempts)
}
```

**Important:** PINs MUST be unique within a branch. The server enforces this during PIN setup/change. If two staff members somehow have the same PIN, offline auth cannot distinguish them — the first match wins.

---

## PIN Management (Server as Source of Truth)

PINs are managed centrally on the server and synced to devices. The server is the **authoritative source** for PIN hashes to enforce branch-uniqueness.

### PIN Setup (First Online Login)

```
After successful online authentication (first time on this device):
  1. POS fetches staff profile from server:
     GET /api/v1/staff/{staffId}/profile
  2. If staff has no PIN on server (pin_hash is null):
     → Prompt: "Set a PIN for offline access"
     → Staff enters 4-6 digit PIN
     → POS sends PIN to server for hashing and validation:
       POST /api/v1/staff/{staffId}/pin
       {
         "pin": "1234"
       }
     → Server validates:
       a. PIN is 4-6 digits
       b. PIN is unique within this branch
       c. PIN passes complexity rules (no sequential: 1234, no repeated: 1111)
     → Server hashes with bcrypt (work factor 12)
     → Server stores pin_hash in staff table
     → Server returns: { "pin_set": true }
     → POS caches the pin_hash locally (from server response or next profile fetch)
  3. If staff already has a PIN on server:
     → POS syncs pin_hash from server profile to local cache
     → No prompt needed
```

### PIN Change

```
PIN change (online only):
  1. Staff goes to Settings → Change PIN
  2. Enter current PIN
  3. POS sends verification + new PIN to server:
     PUT /api/v1/staff/{staffId}/pin
     Authorization: Bearer {jwt}
     {
       "current_pin": "1234",
       "new_pin": "5678"
     }
  4. Server validates:
     a. Current PIN matches stored hash
     b. New PIN is unique within branch
     c. New PIN passes complexity rules
  5. Server updates pin_hash
  6. Server publishes event: identity.staff.pin_changed
     (partition key: staff_id)
  7. POS updates local cached pin_hash
  8. Other devices with this staff cached will update on next online login
```

### PIN Reset (Manager Action via Management Web)

```
Manager resets staff PIN:
  POST /api/v1/staff/{staffId}/pin/reset
  Authorization: Bearer {jwt} (BRANCH_MANAGER or ADMIN)
  {
    "new_pin": "9999",
    "reason": "Staff forgot PIN"
  }

Server validates:
  - New PIN is unique within branch
  - Requester has BRANCH_MANAGER or ADMIN role
  - Target staff belongs to same branch (or requester is ADMIN)

Server publishes: identity.staff.pin_changed
Staff must re-login on POS to sync new PIN hash
```

---

## Flow 3: Re-Authentication on Reconnect

```
When internet returns after offline operation:

Step 1: ConnectivityMonitor detects server reachable
Step 2: Check JWT state:
        a. Access token valid? → use it
        b. Access token expired, refresh token valid? → silent refresh
        c. Both expired? → show login screen (mandatory re-auth via Keycloak)
Step 3: Re-acquire DST if expired:
        POST /api/v1/devices/{deviceId}/session
        (same device binding flow as initial login)
Step 4: On successful re-auth:
        a. Fetch fresh staff profile from server:
           GET /api/v1/staff/{staffId}/profile
        b. Update cached credentials with fresh data
           (permissions, pin_hash, role, status)
        c. Check if staff permissions changed while offline:
           → If permissions were REVOKED: flag all offline operations for review
           → If staff was DEACTIVATED: flag all offline operations for review
        d. Sync failed login attempts to server:
           POST /api/v1/auth/events
           { events: [ { type: FAILED_LOGIN, device_id, timestamp, count } ] }
        e. Start sync engine
```

---

## Authentication Event Audit Trail

Every authentication event (online or offline) is recorded for audit. Online events are published immediately; offline events are synced when connectivity resumes.

### Event Types

| Event | Published When | Payload |
|-------|---------------|---------|
| `identity.auth.login_success` | Online login completes | staff_id, device_id, method: KEYCLOAK_OIDC, client_id, ip |
| `identity.auth.login_failed` | Online login fails | username_attempted, device_id, failure_reason, ip |
| `identity.auth.token_refreshed` | Silent token refresh | staff_id, device_id |
| `identity.auth.logout` | Staff signs out | staff_id, device_id |
| `identity.auth.offline_login` | Offline PIN auth (synced later) | staff_id, device_id, method: LOCAL_PIN, credential_age |
| `identity.auth.offline_login_failed` | Failed offline PIN (synced later) | device_id, attempt_count, lockout_applied |
| `identity.auth.lockout_triggered` | 5 failed attempts | device_id, lockout_duration |
| `identity.auth.credential_expired` | Offline auth denied due to age | staff_id, device_id, credential_age |
| `identity.auth.dst_issued` | Device session token issued | device_id, staff_id, dst_expiry |

### Offline Event Sync

```
Offline auth events stored in pending_operations:
{
  "client_operation_id": "BRF007-...",
  "type": "AUTH_EVENT",
  "data": {
    "events": [
      { "type": "OFFLINE_LOGIN", "staff_id": "staff-456", "timestamp": "...", "credential_age_hours": 15 },
      { "type": "OFFLINE_LOGIN_FAILED", "timestamp": "...", "attempt_count": 2 }
    ]
  }
}
```

On sync, the server records these events in the audit log with the `authenticated_via: LOCAL_PIN` marker and the device's local timestamp (treated as approximate).

---

## Credential Cache Lifecycle

```
┌────────────────────────────────────────────────────────────────────────┐
│                     Credential Lifecycle                                │
│                                                                        │
│  Online Login ──→ JWT + DST + Cache Credentials ──→ [time passes]      │
│                        │                                                │
│                   ┌────┴─────┐                                          │
│                   │ Online   │ ← JWT access token (15 min)              │
│                   │ Window   │ ← JWT refresh token (72h)                │
│                   │          │ ← DST (configurable, e.g. 1h, rotated)  │
│                   └────┬─────┘                                          │
│                        │                                                │
│                   ┌────┴────┐                                           │
│                   │ Offline │ ← PIN auth (up to 48h from last login)   │
│                   │ Window  │ ← Cached permissions & PIN hash          │
│                   │         │ ← No DST needed (offline, local only)    │
│                   └────┬────┘                                           │
│                        │                                                │
│                   ┌────┴────┐                                           │
│                   │ EXPIRED │ ← Must re-authenticate online             │
│                   │         │   (Keycloak + device binding)             │
│                   └─────────┘                                           │
└────────────────────────────────────────────────────────────────────────┘

Timeline:
  T+0h:    Online login → JWT + DST issued, credentials cached
  T+0-15m: Access token valid → normal online operation
  T+15m:   Access token expires → silent refresh with refresh token
  T+1h:    DST expires → re-acquire DST (transparent, via refresh)
  T+72h:   Refresh token expires → must re-enter credentials (full Keycloak flow)
  T+0-48h: Offline PIN auth allowed (credential age policy)
  T+48h:   Offline credentials expired → internet required
```

---

## Dual-Principal Request Model

Every POS API request carries **two authenticated identities** (except during initial auth):

```
HTTP Request from POS:
  Authorization: Bearer {jwt}                  ← User identity (who)
  X-Device-Session-Token: {dst}                ← Device identity (what)
  X-Device-Id: device-42                       ← Device identifier
  X-Pop-Signature: {signature}                 ← Proof device holds private key
  X-Nonce: {unique_nonce}                      ← Replay defense
  X-Branch-Id: branch-007                      ← Operational context

Gateway validates (in order):
  1. JWT signature + expiry + audience (Spring Security)
  2. DST validity + device status (DevicePopVerificationFilter)
  3. PoP signature matches device public key (DevicePopVerificationFilter)
  4. Nonce has not been seen before (NonceReplayFilter)
  5. Inject trusted headers from JWT claims (TenantContextFilter)

Downstream services receive:
  X-Tenant-Id: org-001          ← from JWT claim
  X-Staff-Id: staff-456         ← from JWT sub
  X-Staff-Branch-Id: branch-007 ← from JWT claim
  X-Verified-Device-Id: device-42 ← from DST verification
  X-Verified-Branch-Id: branch-007 ← from DST verification
  X-Correlation-Id: uuid         ← propagated or generated
```

**Why dual-principal?** A valid JWT alone proves "who" but not "where." A stolen JWT used from an unregistered device would pass user auth but fail device auth. Similarly, a registered device with a stolen DST cannot operate without a valid user JWT.

---

## Security Considerations

| Concern | Mitigation |
|---------|-----------|
| **ROPC deprecation** | Only Authorization Code + PKCE is used. ROPC is not configured in Keycloak. |
| **Token reuse across clients** | `aud` (audience) claim enforced at Gateway. POS tokens cannot hit management endpoints. |
| **PIN brute force (local)** | Lock device after 5 failed attempts (30 min cooldown). Lockout state synced to server on reconnect. |
| **PIN brute force (cross-device)** | Server aggregates failed login events from all devices. If total exceeds threshold, staff account is suspended server-side. |
| **Stolen device** | PIN + device screen lock required. Remote device revocation via Device Registry invalidates DST. |
| **Credential staleness** | `maxCredentialAge` policy enforced. Default 48h offline. |
| **Revoked staff operating offline** | Operations accepted but FLAGGED for audit on sync |
| **Compromised refresh token** | Refresh token rotation — each use issues a new token and invalidates the old one. Stolen token becomes single-use. |
| **PIN collision** | Server enforces unique PINs within a branch. Validated on setup, change, and reset. |
| **PIN as source of truth** | Server stores authoritative pin_hash. Devices sync from server. No device-only PIN creation. |
| **Auth audit trail** | All login events (success, failure, lockout) recorded and synced. Enables cross-device brute force detection. |

---

## Data Stored per Staff Member (Local)

```kotlin
@Entity(tableName = "cached_credentials")
data class CachedCredential(
    @PrimaryKey val staffId: String,
    val displayName: String,
    val role: String,                    // BRANCH_MANAGER, CASHIER, etc.
    val branchId: String,
    val permissions: String,             // JSON array of permission strings
    val pinHash: String,                 // bcrypt hash (synced from server)
    val status: String,                  // ACTIVE, SUSPENDED, DEACTIVATED
    val cachedAt: Instant,               // when credentials were last refreshed from server
    val maxOfflineAge: Duration,          // from branch offline policy
    val keycloakUserId: String?,
    val email: String?
)

@Entity(tableName = "auth_lockout")
data class AuthLockout(
    @PrimaryKey val deviceId: String,
    val failedAttempts: Int,
    val lockoutUntil: Instant?,          // null if not locked
    val lastFailedAt: Instant?
)

@Entity(tableName = "auth_events")
data class AuthEvent(
    @PrimaryKey val id: String,           // auto-generated
    val type: String,                     // OFFLINE_LOGIN, OFFLINE_LOGIN_FAILED, LOCKOUT
    val staffId: String?,
    val deviceId: String,
    val localTimestamp: Instant,
    val details: String,                  // JSON with credential_age, attempt_count, etc.
    val syncStatus: String                // PENDING_SYNC, SYNCED
)
```

---

## Decision Record: Why Not ROPC for POS?

A native Android POS app might seem like a candidate for ROPC (direct username/password exchange), but:

| Concern | ROPC Impact | Auth Code + PKCE |
|---------|-------------|------------------|
| Credential exposure | App handles raw password | Password entered on Keycloak page only |
| MFA support | Cannot support without custom code | Built-in Keycloak MFA flows |
| Brute force at IdP | App must implement throttling | Keycloak handles rate limiting |
| SSO | Not possible | Works if needed later |
| OAuth 2.1 compliance | Removed from spec | Recommended flow |
| Keycloak upgrade path | May break | Standard, stable |
| Future federated identity | Not possible | Works (SAML, social login, etc.) |

**Trade-off:** Auth Code + PKCE requires a Custom Tab redirect (brief browser flash). This is a widely accepted UX pattern for native apps (used by Google, Microsoft, banking apps). The security benefits far outweigh the minor UX difference vs. an in-app login form.
