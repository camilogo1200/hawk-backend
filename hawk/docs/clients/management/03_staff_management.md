# Management Web — Staff Management

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Overview

Staff management is handled through the Identity & Platform service. Management users can create, update, deactivate staff members, assign roles, manage permissions, and handle PIN management for offline POS authentication.

---

## Staff Lifecycle

```
CREATED → ACTIVE → SUSPENDED → ACTIVE (reinstate)
                 → DEACTIVATED (permanent)
```

---

## Create Staff

```
POST /api/v1/staff
Authorization: Bearer {jwt} (ADMIN or BRANCH_MANAGER)

{
  "organization_id": "org-001",
  "branch_id": "branch-007",
  "display_name": "Ana Rodriguez",
  "email": "ana@example.com",
  "role": "CASHIER",
  "permissions": [
    "SALE_CREATE", "SALE_VIEW", "CASH_SESSION_OPEN",
    "CASH_SESSION_CLOSE", "PRODUCT_VIEW"
  ]
}

Response (201):
{
  "id": "staff-456",
  "organization_id": "org-001",
  "branch_id": "branch-007",
  "display_name": "Ana Rodriguez",
  "email": "ana@example.com",
  "role": "CASHIER",
  "status": "ACTIVE",
  "keycloak_user_id": "kc-user-456",
  "has_pin": false,
  "created_at": "2026-05-20T08:00:00Z"
}
```

Server-side actions on creation:
1. Create staff record in Identity database
2. Create Keycloak user account (generates initial password)
3. Assign Keycloak realm role matching staff role
4. Publish `identity.staff.created` event
5. Return staff details (initial password sent via email)

---

## Roles and Permissions

### Predefined Roles

| Role | Description | Typical Permissions |
|------|-------------|---------------------|
| `ADMIN` | Platform administrator | All permissions |
| `REGIONAL_MANAGER` | Multi-branch oversight | Branch config, staff mgmt, reports (multiple branches) |
| `BRANCH_MANAGER` | Single branch manager | BFD open/close, approvals, staff mgmt, reports |
| `CASHIER` | POS operator | Sales, payments, session open/close |
| `FINANCE_OFFICER` | Financial oversight | Read-only financial data, reports |
| `CATALOG_MANAGER` | Product management | Product CRUD, pricing |

### Permission Set

```
Sale Operations:
  SALE_CREATE, SALE_VIEW, SALE_VOID, SALE_REFUND

Payment Operations:
  PAYMENT_PROCESS, PAYMENT_REFUND

Money Operations:
  CASH_SESSION_OPEN, CASH_SESSION_CLOSE,
  CASH_IN, CASH_OUT,
  MONEY_POSITION_VIEW

BFD Operations:
  BFD_OPEN, BFD_CLOSE, BFD_VIEW

Approval Operations:
  APPROVAL_REQUEST, APPROVAL_DECIDE

Product Operations:
  PRODUCT_VIEW, PRODUCT_CREATE, PRODUCT_UPDATE, PRODUCT_DEACTIVATE

Staff Operations:
  STAFF_VIEW, STAFF_CREATE, STAFF_UPDATE, STAFF_DEACTIVATE

Device Operations:
  DEVICE_VIEW, DEVICE_ENROLL, DEVICE_REVOKE

Report Operations:
  REPORT_DAILY, REPORT_ANALYTICS, REPORT_AUDIT

Branch Operations:
  BRANCH_VIEW, BRANCH_CONFIGURE
```

### Update Staff Role/Permissions

```
PATCH /api/v1/staff/{staffId}
Authorization: Bearer {jwt} (ADMIN or BRANCH_MANAGER)

{
  "role": "BRANCH_MANAGER",
  "permissions": [
    "SALE_CREATE", "SALE_VIEW", "SALE_VOID", "SALE_REFUND",
    "PAYMENT_PROCESS", "PAYMENT_REFUND",
    "CASH_SESSION_OPEN", "CASH_SESSION_CLOSE",
    "CASH_IN", "CASH_OUT", "MONEY_POSITION_VIEW",
    "BFD_OPEN", "BFD_CLOSE", "BFD_VIEW",
    "APPROVAL_REQUEST", "APPROVAL_DECIDE",
    "STAFF_VIEW", "STAFF_CREATE", "STAFF_UPDATE",
    "REPORT_DAILY", "REPORT_ANALYTICS"
  ]
}
```

When permissions change:
1. Identity service updates database
2. Keycloak realm roles updated
3. Event published: `identity.staff.permissions_changed`
4. POS devices receive update via WebSocket → update cached permissions
5. If staff is currently operating offline with revoked permissions:
   - Operations continue locally (were valid when cached)
   - On sync: operations are **FLAGGED** for audit review

---

## Staff List View

```
┌─────────────────────────────────────────────────────────┐
│  Staff — Downtown Store (BRF007)                         │
│                                                          │
│  [+ Add Staff]  Search: [____________]  Role: [All ▼]   │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │ Name            │ Role           │ Status │ PIN  │  │ │
│  ├─────────────────┼────────────────┼────────┼──────┤  │ │
│  │ Carlos Martinez │ BRANCH_MANAGER │ ACTIVE │ ✅   │  │ │
│  │ Ana Rodriguez   │ CASHIER        │ ACTIVE │ ✅   │  │ │
│  │ Pedro Gomez     │ CASHIER        │ ACTIVE │ ❌   │  │ │
│  │ Maria Silva     │ CASHIER        │ SUSP.  │ ✅   │  │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  Page 1 of 1  │  Showing 4 of 4 staff                   │
└─────────────────────────────────────────────────────────┘
```

---

## PIN Management

PINs are used for offline POS authentication and offline approval workflows. PINs are managed through the management UI or set by staff on first online login at POS.

### PIN Rules

- 4-6 digit numeric PIN
- **Unique within a branch** (server enforces — prevents ambiguity during offline PIN auth)
- Stored as bcrypt hash (work factor 12) in both server and POS device cache
- PIN change requires current PIN verification or manager override

### Set/Reset PIN (Manager Action)

```
POST /api/v1/staff/{staffId}/pin/reset
Authorization: Bearer {jwt} (ADMIN or BRANCH_MANAGER)

{
  "new_pin": "1234",
  "reason": "Staff forgot PIN"
}

Response (200):
{
  "staff_id": "staff-456",
  "pin_updated": true,
  "message": "PIN updated. Staff must re-login on POS to sync new PIN."
}
```

### PIN Uniqueness Validation

```
POST /api/v1/staff/{staffId}/pin
{
  "new_pin": "5678"
}

Response (409 — Conflict):
{
  "error": "PIN_ALREADY_IN_USE",
  "message": "This PIN is already used by another staff member in this branch."
}
```

When a PIN is changed:
1. Server updates `pin_hash` in database
2. Event published: `identity.staff.pin_changed`
3. POS devices that have this staff cached will update the PIN hash on next online login
4. Other devices won't get the new PIN until the staff logs in online on that device

---

## Staff Deactivation

```
PATCH /api/v1/staff/{staffId}/status
Authorization: Bearer {jwt} (ADMIN or BRANCH_MANAGER)

{
  "status": "DEACTIVATED",
  "reason": "Employee resigned"
}
```

When staff is deactivated:
1. Status updated in Identity database
2. Keycloak user disabled (cannot authenticate online)
3. Event published: `identity.staff.deactivated`
4. POS devices receive update via WebSocket/sync pull
5. Cached credentials marked as deactivated on devices
6. If staff was operating offline when deactivated:
   - Cannot stop ongoing operations (device is offline)
   - On sync: all operations performed after deactivation timestamp are **FLAGGED**
   - Manager must review flagged operations

---

## Staff Transfer (Between Branches)

```
POST /api/v1/staff/{staffId}/transfer
Authorization: Bearer {jwt} (ADMIN or REGIONAL_MANAGER)

{
  "from_branch_id": "branch-007",
  "to_branch_id": "branch-012",
  "effective_date": "2026-06-01",
  "transfer_reason": "Operational needs"
}

Response (200):
{
  "staff_id": "staff-456",
  "from_branch": "branch-007",
  "to_branch": "branch-012",
  "effective_date": "2026-06-01",
  "status": "SCHEDULED"
}
```

Transfer process:
1. On effective date, staff `branch_id` is updated
2. Staff must set a new PIN (PINs are unique per branch, may conflict at new branch)
3. Cached credentials at old branch devices become invalid
4. Staff must log in at new branch POS to cache credentials
