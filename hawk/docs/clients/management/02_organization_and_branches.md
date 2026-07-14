# Management Web — Organization & Branch Management

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Organization Management

Organizations are the root tenant entity. Only `ADMIN` role users can manage organizations.

### Create Organization

```
POST /api/v1/organizations
Authorization: Bearer {jwt} (ADMIN role)

{
  "name": "Hawk Manufacturing Co.",
  "legal_name": "Hawk Manufacturing Co. S.A.",
  "tax_id": "800123456-7",
  "country": "CO",
  "default_currency": "COP",
  "default_timezone": "America/Bogota"
}

Response (201):
{
  "id": "org-001",
  "name": "Hawk Manufacturing Co.",
  "status": "ACTIVE",
  "created_at": "2026-05-20T08:00:00Z"
}
```

### Update Organization

```
PUT /api/v1/organizations/{orgId}

{
  "name": "Hawk Manufacturing Co.",
  "legal_name": "Hawk Manufacturing Co. S.A.S.",
  "tax_id": "800123456-7"
}
```

### Organization Settings

| Setting | Description | Default |
|---------|-------------|---------|
| `default_currency` | ISO 4217 currency code | USD |
| `default_timezone` | IANA timezone | America/New_York |
| `max_offline_age` | Maximum credential age for offline POS auth | 48h |
| `max_offline_days` | Maximum consecutive offline days | 3 |
| `require_manager_for_offline` | Manager must open offline BFD | true |
| `discrepancy_threshold` | Cash discrepancy alert threshold | $50.00 |
| `approval_timeout_minutes` | Default approval request timeout | 10 |

---

## Branch Management

Branches are physical locations within an organization. Each branch has its own BFD cycle, staff, devices, and configuration.

### Create Branch

```
POST /api/v1/branches
Authorization: Bearer {jwt} (ADMIN role)

{
  "organization_id": "org-001",
  "name": "Downtown Store",
  "code": "BRF007",
  "currency": "USD",
  "timezone": "America/New_York",
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "postal_code": "10001",
    "country": "US"
  }
}

Response (201):
{
  "id": "branch-007",
  "organization_id": "org-001",
  "name": "Downtown Store",
  "code": "BRF007",
  "status": "ACTIVE",
  "created_at": "2026-05-20T08:00:00Z"
}
```

### List Branches

```
GET /api/v1/branches?organization_id=org-001&status=ACTIVE&page=0&size=20

Response (200):
{
  "content": [
    {
      "id": "branch-007",
      "name": "Downtown Store",
      "code": "BRF007",
      "status": "ACTIVE",
      "device_count": 3,
      "staff_count": 8,
      "bfd_status": "OPEN",
      "current_bfd_id": "bfd-2026-05-20-branch-007"
    }
  ],
  "page": { "number": 0, "size": 20, "totalElements": 5 }
}
```

### Branch Detail View

The branch detail page shows all key information at a glance:

```
┌─────────────────────────────────────────────────────┐
│  Branch: Downtown Store (BRF007)                     │
│  Status: ● ACTIVE                                    │
│                                                      │
│  ┌─────────┐ ┌──────────┐ ┌────────┐ ┌────────────┐│
│  │ Staff: 8│ │Devices: 3│ │BFD:OPEN│ │Cash:$2,500 ││
│  └─────────┘ └──────────┘ └────────┘ └────────────┘│
│                                                      │
│  [Staff] [Devices] [Configuration] [BFD History]     │
│  [Reports] [Audit]                                   │
└─────────────────────────────────────────────────────┘
```

---

## Branch Configuration

### Update Branch Configuration

```
PATCH /api/v1/branches/{branchId}/configuration
Authorization: Bearer {jwt} (ADMIN or BRANCH_MANAGER)

{
  "currency": "USD",
  "timezone": "America/New_York",
  "offline_policy": {
    "max_credential_age_hours": 48,
    "max_catalog_age_hours": 72,
    "max_offline_days": 3,
    "allowed_offline_operations": [
      "CASH_SALE", "CARD_SALE_TERMINAL", "CASH_IN", "CASH_OUT",
      "VOID_SALE", "CASH_REFUND", "BFD_OPEN", "BFD_CLOSE",
      "SESSION_OPEN", "SESSION_CLOSE"
    ],
    "require_manager_for_offline": true
  },
  "receipt_template": {
    "header": "Downtown Store\n123 Main St\nNew York, NY 10001",
    "footer": "Thank you for your purchase!",
    "show_tax_breakdown": true,
    "show_cashier_name": true
  },
  "discrepancy_threshold": 50.00,
  "approval_timeout_minutes": 10,
  "cash_out_approval_threshold": 100.00
}
```

### Configuration UI

```
┌─────────────────────────────────────────────────────┐
│  Branch Configuration: Downtown Store (BRF007)       │
│                                                      │
│  General                                             │
│  ├─ Currency: [USD ▼]                               │
│  ├─ Timezone: [America/New_York ▼]                  │
│  └─ Status: [ACTIVE ▼]                              │
│                                                      │
│  Offline Policy                                      │
│  ├─ Max credential age: [48] hours                  │
│  ├─ Max catalog age: [72] hours                     │
│  ├─ Max offline days: [3]                           │
│  ├─ Require manager for offline BFD: [✓]            │
│  └─ Allowed offline operations:                      │
│     [✓] Cash sale    [✓] Cash-in    [✓] Void sale   │
│     [✓] Card (term.) [✓] Cash-out   [✓] Refund      │
│                                                      │
│  Financial Thresholds                                │
│  ├─ Discrepancy alert threshold: [$50.00]           │
│  ├─ Cash-out approval threshold: [$100.00]          │
│  └─ Approval timeout: [10] minutes                  │
│                                                      │
│  Operating Schedule (v2.1 — advisory only)           │
│  ├─ Mon–Fri: [08:00] – [18:00]                      │
│  ├─ Sat:     [09:00] – [14:00]    Sun: [closed]     │
│  └─ ℹ Drives reminders & alerts ("day not opened",   │
│     "still open past schedule") and analytics.       │
│     NEVER blocks sales or day open/close.            │
│                                                      │
│  Order & Delivery Policies (v2.1)                    │
│  ├─ Require settled balance before handover: [✓]     │
│  ├─ Order minimum deposit: [30] %                    │
│  └─ Waste approval threshold: [10] units / [$100]    │
│                                                      │
│  Degraded-Mode Policy (v2.1)                         │
│  └─ Allow unverified cash sales (BFD state unknown   │
│     ≤ 30 min): [ ] (default OFF)                     │
│                                                      │
│  Receipt Template                                    │
│  ├─ Header: [Downtown Store...]                     │
│  ├─ Footer: [Thank you for...]                      │
│  ├─ Show tax breakdown: [✓]                         │
│  └─ Show cashier name: [✓]                          │
│                                                      │
│  [Save Changes]  [Reset]                             │
└─────────────────────────────────────────────────────┘
```

### Configuration Events

When branch configuration is updated, the server publishes:

```
Event: identity.branch.configured
Topic: identity.branch-events
Partition key: branch_id

Consumers:
  - POS devices (via WebSocket): receive config update, refresh local cache
  - Commerce: update local config projection
```

---

## Branch Status Management

| Status | Description | Transition |
|--------|-------------|------------|
| `ACTIVE` | Normal operation | Default on creation |
| `SUSPENDED` | Temporarily disabled (no operations) | ACTIVE → SUSPENDED (admin action) |
| `CLOSED` | Permanently closed | ACTIVE → CLOSED (admin action) |

```
PATCH /api/v1/branches/{branchId}/status
{
  "status": "SUSPENDED",
  "reason": "Renovation"
}
```

When a branch is **SUSPENDED**:
- No new BFD can be opened
- No new staff can be assigned
- Existing devices continue to report status but cannot operate
- POS devices show: "Branch suspended — operations disabled"

When a branch is **CLOSED**:
- All associated devices are deactivated
- Staff branch assignments are removed
- Historical data is retained for auditing
- No further operations of any kind
