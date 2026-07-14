# Management Web — Device Management

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Overview

POS Android devices must be enrolled in the Device Registry before they can operate. The management UI provides device enrollment, status monitoring, and revocation capabilities. The Device Registry is part of the Identity & Platform service.

---

## Device Lifecycle

```
UNENROLLED → ENROLLED → ACTIVE → REVOKED
                              → SUSPENDED → ACTIVE (reinstate)
```

| Status | Description | Can Operate? |
|--------|-------------|-------------|
| `ENROLLED` | Registered but not yet activated (first-time setup) | No |
| `ACTIVE` | Normal operation | Yes |
| `SUSPENDED` | Temporarily disabled | No |
| `REVOKED` | Permanently disabled (lost/stolen) | No |

---

## Device Enrollment

### Step 1: Generate Enrollment Code (Management UI)

```
POST /api/v1/devices/enrollment
Authorization: Bearer {jwt} (ADMIN or BRANCH_MANAGER)

{
  "branch_id": "branch-007",
  "device_name": "POS Register #3",
  "device_type": "POS_ANDROID"
}

Response (201):
{
  "enrollment_id": "enroll-001",
  "enrollment_code": "HAWK-7X3K-9P2M",
  "branch_id": "branch-007",
  "device_name": "POS Register #3",
  "expires_at": "2026-05-20T20:00:00Z",
  "status": "PENDING"
}
```

The enrollment code is displayed as a QR code or alphanumeric string.

### Step 2: Device Activation (On POS Device)

```
The POS device app:
  1. Staff enters enrollment code (or scans QR)
  2. Device generates key pair (RSA-2048 or EC P-256)
  3. Device sends public key to server:
  
POST /api/v1/devices/activate
{
  "enrollment_code": "HAWK-7X3K-9P2M",
  "public_key": "-----BEGIN PUBLIC KEY-----\nMIIBI...",
  "device_info": {
    "manufacturer": "Samsung",
    "model": "Galaxy Tab A9",
    "os_version": "Android 14",
    "app_version": "1.2.0"
  }
}

Response (200):
{
  "device_id": "device-42",
  "branch_id": "branch-007",
  "device_name": "POS Register #3",
  "status": "ACTIVE",
  "enrolled_at": "2026-05-20T09:00:00Z"
}
```

Server-side actions:
1. Validate enrollment code (exists, not expired, not already used)
2. Store device public key
3. Mark device as ACTIVE
4. Issue initial Device Session Token (DST)
5. Publish `identity.device.enrolled` event

---

## Device List View

```
┌─────────────────────────────────────────────────────────────┐
│  Devices — Downtown Store (BRF007)                           │
│                                                              │
│  [+ Enroll Device]                                           │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Name          │ Model          │ Status │ Last Seen  │   │
│  ├───────────────┼────────────────┼────────┼────────────┤   │
│  │ POS Register 1│ Galaxy Tab A9  │ ● Online│ Just now  │   │
│  │ POS Register 2│ Galaxy Tab A9  │ ● Online│ 2 min ago │   │
│  │ POS Register 3│ Galaxy Tab S9  │ ○ Offln │ 45 min    │   │
│  │ POS Register 4│ Galaxy Tab A8  │ ⛔ Revkd│ 3 days    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Pending enrollments:                                        │
│  • HAWK-7X3K-9P2M  "Backup POS"  Expires in 10h            │
└─────────────────────────────────────────────────────────────┘
```

---

## Device Detail View

```
┌─────────────────────────────────────────────────────────┐
│  Device: POS Register #1                                 │
│                                                          │
│  Device ID:    device-42                                 │
│  Branch:       Downtown Store (BRF007)                   │
│  Status:       ● ACTIVE                                  │
│  Enrolled:     2026-03-15 09:00                          │
│  Last seen:    Just now                                  │
│                                                          │
│  Hardware:                                               │
│  ├─ Manufacturer: Samsung                                │
│  ├─ Model: Galaxy Tab A9                                 │
│  ├─ OS: Android 14                                       │
│  └─ App Version: 1.2.0                                   │
│                                                          │
│  Current Session:                                        │
│  ├─ Staff: Ana Rodriguez (CASHIER)                       │
│  ├─ Session opened: 08:15                                │
│  └─ Transactions today: 23                               │
│                                                          │
│  Sync Status:                                            │
│  ├─ Last sync: 2 minutes ago                             │
│  ├─ Pending operations: 0                                │
│  └─ Catalog version: etag-def456                         │
│                                                          │
│  [Suspend]  [Revoke]  [View Audit Log]                   │
└─────────────────────────────────────────────────────────┘
```

---

## Device Revocation

Used when a device is lost, stolen, or permanently decommissioned:

```
PATCH /api/v1/devices/{deviceId}/status
Authorization: Bearer {jwt} (ADMIN or BRANCH_MANAGER)

{
  "status": "REVOKED",
  "reason": "Device reported stolen"
}
```

When a device is revoked:
1. Device status set to REVOKED in registry
2. All active sessions on that device are force-closed
3. Device's DST is invalidated
4. Gateway rejects all future requests from this device
5. Event published: `identity.device.revoked`
6. If device comes online, it shows: "This device has been revoked. Contact administrator."

### Remote Wipe (Future Consideration)

Remote wipe is not implemented in v1 but the architecture supports it:
- Server can push a `DEVICE_WIPE` command via WebSocket
- Device receives command and clears local database (SQLCipher)
- Device returns to enrollment screen

---

## Device Monitoring

### Real-Time Status

The management UI receives device status updates via WebSocket:

```
WebSocket events:
  - device.online: device connected, health check passed
  - device.offline: device disconnected, health check failed
  - device.sync_completed: device finished sync (pending ops count)
  - device.session_opened: staff opened a money session on device
  - device.session_closed: staff closed a money session on device
```

### Device Health Dashboard

```
GET /api/v1/devices/health?branch_id=branch-007

Response:
{
  "branch_id": "branch-007",
  "devices": [
    {
      "device_id": "device-42",
      "device_name": "POS Register #1",
      "status": "ACTIVE",
      "is_online": true,
      "last_seen_at": "2026-05-20T14:28:00Z",
      "app_version": "1.2.0",
      "pending_sync_ops": 0,
      "current_staff": "Ana Rodriguez",
      "current_session_id": "session-5001"
    },
    {
      "device_id": "device-43",
      "device_name": "POS Register #2",
      "status": "ACTIVE",
      "is_online": false,
      "last_seen_at": "2026-05-20T13:45:00Z",
      "pending_sync_ops": 12,
      "current_staff": null,
      "current_session_id": null
    }
  ]
}
```

---

## Device Key Rotation

Device keys can be rotated for security:

```
POST /api/v1/devices/{deviceId}/rotate-key
Authorization: Bearer {jwt} (ADMIN)

{
  "reason": "Scheduled key rotation"
}

Response (200):
{
  "device_id": "device-42",
  "key_rotated": true,
  "effective_at": "2026-05-20T14:30:00Z",
  "message": "Device must re-enroll on next connection"
}
```

After key rotation, the device must re-register its public key on next online connection. The device app handles this transparently by generating a new key pair and submitting it.
