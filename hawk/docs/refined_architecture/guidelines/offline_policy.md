# Offline Policy and Device Configuration

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Overview

The offline policy defines the rules and boundaries for POS device operation without server connectivity. These policies are configurable per branch and are cached on the device during online operation.

---

## Policy Configuration

```java
public record OfflinePolicy(
    Duration maxCredentialAge,            // Max time since last online auth (default: 48h)
    Duration maxCatalogAge,               // Max catalog staleness before warning (default: 72h)
    int maxOfflineDays,                   // Max consecutive offline days (default: 3)
    Set<String> allowedOfflineOperations, // Which operations are permitted offline
    boolean requireManagerForOfflineDay,  // Manager PIN required to open offline day (default: true)
    Duration syncJitterMax,               // Max random delay before sync on reconnect (default: 45s)
    int localRetentionDays,               // How long to keep SYNCED operations locally (default: 30, max: 30)
    Money maxOfflineCashOutAmount,        // Max single cash-out without online approval
    Money maxOfflineRefundAmount          // Max single refund without online approval
) {}
```

---

## Default Allowed Offline Operations

```json
{
  "allowedOfflineOperations": [
    "CASH_SALE",
    "CARD_SALE_TERMINAL_OFFLINE",
    "CASH_IN",
    "CASH_OUT",
    "CASH_REFUND",
    "VOID_SALE",
    "BFD_PROVISIONAL_OPEN",
    "BFD_PROVISIONAL_CLOSE",
    "CASHIER_SESSION_OPEN",
    "CASHIER_SESSION_CLOSE",
    "PRODUCT_LOOKUP"
  ]
}
```

---

## Credential Age Timeline

```
Hour 0:   Staff signs in online → credentials cached
Hour 1-47: Offline operations ALLOWED
Hour 48:  maxCredentialAge reached → offline auth DENIED
          POS shows: "Offline credentials expired. Internet connection required."
```

---

## Device Storage Retention

| Data Type | Retention | Cleanup |
|-----------|-----------|---------|
| SYNCED operations | Configurable, max 30 days | Background job deletes older entries |
| PENDING_SYNC operations | Until synced (never auto-deleted) | Persists until confirmed by server |
| REJECTED operations | 7 days after rejection | Auto-deleted after manager review window |
| Cached credentials | Until `maxCredentialAge` | Cleared on expiry or sign-out |
| Product catalog | Until refreshed by sync/pull | Overwritten on delta sync |
| Daily snapshots (local) | Same as `localRetentionDays` | Background cleanup |

---

## API for Policy Configuration

```
GET /api/v1/organizations/{orgId}/branches/{branchId}/offline-policy

Response:
{
  "branch_id": "branch-007",
  "max_credential_age_hours": 48,
  "max_catalog_age_hours": 72,
  "max_offline_days": 3,
  "require_manager_for_offline_day": true,
  "sync_jitter_max_seconds": 45,
  "local_retention_days": 30,
  "max_offline_cash_out": 500.00,
  "max_offline_refund": 200.00,
  "allowed_offline_operations": [
    "CASH_SALE", "CARD_SALE_TERMINAL_OFFLINE", "CASH_IN",
    "CASH_OUT", "CASH_REFUND", "VOID_SALE",
    "BFD_PROVISIONAL_OPEN", "BFD_PROVISIONAL_CLOSE",
    "CASHIER_SESSION_OPEN", "CASHIER_SESSION_CLOSE"
  ]
}
```

The POS caches this policy as part of branch configuration during online bootstrap.
