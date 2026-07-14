# Service: Identity & Platform

> **Artifact:** `hawk-identity-platform`
> **Database:** `hawk_identity_db`
> **Version:** 2.1 (Refined — Notifications extracted to its own Go service)

---

## Bounded Contexts

### 1. Organization Module

**Responsibility:** Tenant and branch lifecycle.

**Domain Model:**
- `Organization` — root tenant entity
- `Branch` — physical location within an organization
- `BranchConfiguration` — settings per branch (currency, timezone, offline policy, receipt template, branch policies: `require_settled_balance_before_handover`, `allow_unverified_cash_sales`)
- `BranchSchedule` — operating hours per weekday (**advisory only** — drives reminders, "open past schedule" alerts, and adherence analytics; never gates sales or BFD transitions)

**Hexagonal Structure:**
```
organization/
├── domain/
│   ├── model/
│   │   ├── Organization.java
│   │   ├── Branch.java
│   │   └── BranchConfiguration.java
│   └── event/
│       └── BranchConfigured.java
├── application/
│   ├── port/inbound/
│   │   ├── OrganizationManagementUseCase.java
│   │   └── BranchManagementUseCase.java
│   ├── port/outbound/
│   │   ├── OrganizationRepository.java
│   │   └── BranchEventPort.java
│   └── service/
│       ├── OrganizationService.java
│       └── BranchService.java
└── adapter/
    ├── inbound/rest/
    │   ├── OrganizationController.java
    │   └── BranchController.java
    └── outbound/
        ├── persistence/OrganizationJpaAdapter.java
        └── messaging/BranchEventKafkaAdapter.java
```

### 2. Staff Module

**Responsibility:** Workforce identity, roles, permissions, PIN management.

**Domain Model:**
- `Staff` — employee entity with role, permissions, PIN hash
- `Role` — predefined roles (ADMIN, BRANCH_MANAGER, CASHIER, etc.)
- `Permission` — granular permission set per role

**Key Operations:**
- Create/update/deactivate staff
- Assign roles and permissions
- Manage PINs (for offline auth and approvals)
- Cache staff credentials on POS devices during online auth

### 3. Device Registry Module

**Responsibility:** POS device enrollment, DST lifecycle, PoP keys.

**Domain Model:**
- `Device` — registered POS device with key pair
- `DeviceSessionToken` — short-lived session token for device auth
- `DeviceKeyPair` — public/private key pair for PoP signatures

**Key Operations:**
- Enroll new device (generates key pair)
- Issue DST (short-lived, rotated)
- Verify PoP signature (called by Gateway filter)
- Revoke device (lost/stolen)

> **v2.1:** the former **Notifications module was extracted** to its own Go service — see [7_notifications_service.md](7_notifications_service.md). It consumes trigger events directly from Kafka (no RabbitMQ). Identity's only remaining involvement is publishing `identity.staff.*` events that feed the Notifications contact projection.

---

## Database Schema Highlights

```sql
-- Organizations
CREATE TABLE organizations (
    id          UUID PRIMARY KEY,
    name        VARCHAR(200) NOT NULL,
    status      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Branches
CREATE TABLE branches (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(200) NOT NULL,
    code            VARCHAR(20) NOT NULL UNIQUE,  -- e.g., "BRF001"
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    timezone        VARCHAR(50) NOT NULL DEFAULT 'America/New_York',
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    configuration   JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Staff
CREATE TABLE staff (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL REFERENCES organizations(id),
    branch_id       UUID REFERENCES branches(id),
    display_name    VARCHAR(200) NOT NULL,
    email           VARCHAR(300),
    role            VARCHAR(50) NOT NULL,
    permissions     JSONB NOT NULL DEFAULT '[]',
    pin_hash        VARCHAR(200),           -- bcrypt hash for offline auth
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    keycloak_user_id VARCHAR(200) UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Devices
CREATE TABLE devices (
    id              UUID PRIMARY KEY,
    branch_id       UUID NOT NULL REFERENCES branches(id),
    device_name     VARCHAR(200),
    device_type     VARCHAR(50) NOT NULL DEFAULT 'POS_ANDROID',
    public_key      TEXT NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ
);
```
