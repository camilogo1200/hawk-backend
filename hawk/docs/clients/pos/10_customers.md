# POS Android — Customers Module

> **Version:** 2.1 (Refined)
> **Date:** 2026-07-01
> **Backend:** Customer Service (Go) + Sync Gateway (directory deltas)
> **Intent fit:** **CRM data-capture edge** — every customer attached at the register is future growth signal. The POS is where the CRM data is born; the Management Web is where it is managed.

---

## Goal

Let a cashier **identify or register a customer in under 10 seconds** without slowing the queue, and link that customer to the sale. Nothing more. All heavier CRM work (profile editing, consent management, merge, activities) lives in the Management Web.

## Module Boundaries

| In scope (POS) | Out of scope (Management Web) |
|----------------|------------------------------|
| Lookup by phone (offline-capable) | Full profile editing |
| Quick-enroll (name + phone + consent checkbox) | Consent management beyond enrollment |
| Attach/detach customer on a draft sale | Merge / anonymize |
| Customer mini-profile (read-only) | Activity registration (calls, emails, notes) |
| "Open orders for this customer" shortcut | Import/export, duplicates review |

---

## Screens & Components

### 1. Attach Customer (entry point on the Sale screen)

A persistent chip in the sale header:

```
┌─────────────────────────────────────────────┐
│  Sale #DRAFT-0042            [+ Customer]   │   ← no customer attached
│  Sale #DRAFT-0042    [👤 Ana Ruiz  ×]       │   ← attached (× detaches)
└─────────────────────────────────────────────┘
```

- Tapping opens the **Customer Search sheet**
- Always skippable — anonymous sales remain the norm
- Attach is allowed at any point while the sale is `DRAFT` (before checkout completes)

### 2. Customer Search Sheet

```
┌─────────────────────────────────────────────┐
│  Find customer                              │
│  [ 📞 300 123 45__          ]  (numeric pad) │
│                                             │
│  Results (local directory):                 │
│   👤 Ana Ruiz         300 123 4567          │
│   👤 Andrés Gómez     300 123 4599          │
│                                             │
│  Not found?  [ + Quick Enroll ]             │
└─────────────────────────────────────────────┘
```

**Lookup strategy (ordered):**
1. Local `cached_customers` directory (Room) — prefix match on normalized phone; instant, works offline
2. If online and no local hit: `GET /api/v1/customers/lookup?phone=` (server may know a customer enrolled at another branch/device)
3. Offline and no hit → offer Quick Enroll

### 3. Quick Enroll (one screen, ≤10 seconds)

```
┌─────────────────────────────────────────────┐
│  New customer                               │
│  Name*  [___________________]               │
│  Phone* [___________________]               │
│  ☑ Accepts receipts & order updates         │   ← TRANSACTIONAL consent
│  ☐ Accepts promotions                       │   ← MARKETING consent (optional)
│         [ Save & Attach ]                   │
└─────────────────────────────────────────────┘
```

- **Online:** `POST /api/v1/customers/quick-enroll` — server dedups by phone; if the phone already exists, the existing customer is returned and attached (cashier sees "Customer already registered — attached")
- **Offline:** creates a local record with a **provisional customer ID** (`BRF007-{UUID_v7}-cust`), stores a `CUSTOMER_QUICK_ENROLL` operation in `pending_operations`, attaches provisional ID to the sale. On sync the server dedups and returns the real ID; the mapping table re-points local references (same pattern as provisional BFD/session IDs — see `06_sync_engine.md`)
- Consent checkboxes write `customer_consents` capture (channel: `POS_QUICK_ENROLL`)

### 4. Customer Mini-Profile (read-only)

Opened from the attached-customer chip:

```
┌─────────────────────────────────────────────┐
│  👤 Ana Ruiz                                │
│  📞 300 123 4567                            │
│  Purchases here: 12 · Last: 3 days ago      │
│  Open orders: 1  →  [View orders]           │
└─────────────────────────────────────────────┘
```

- Data source: local directory row + cached counters (from directory snapshot); refreshed opportunistically when online
- **No PII beyond name/phone is shown or stored on the device.** No addresses, no documents, no purchase amounts of other branches. The POS directory is the *minimum* needed for lookup and greeting.

---

## Local Storage

```sql
-- Room table (synced from Customer service via directory snapshot + deltas)
CREATE TABLE cached_customers (
    customer_id     TEXT PRIMARY KEY,      -- UUID (or provisional id until sync)
    display_name    TEXT NOT NULL,
    phone_normalized TEXT NOT NULL,        -- digits only, for prefix search
    open_orders     INTEGER DEFAULT 0,     -- cached counter (best effort)
    purchase_count  INTEGER DEFAULT 0,     -- cached counter (best effort)
    last_purchase_at TEXT,
    is_provisional  INTEGER DEFAULT 0,
    updated_at      TEXT NOT NULL
);
CREATE INDEX idx_cached_customers_phone ON cached_customers(phone_normalized);

-- Provisional ID mapping (filled by sync reconciliation)
CREATE TABLE provisional_customer_mappings (
    provisional_id  TEXT PRIMARY KEY,
    real_customer_id TEXT,
    reconciled_at   TEXT
);
```

**Directory sync:**
- Bootstrap: `GET /api/v1/customers/directory-snapshot?branch_id=` (paged) — part of the parallel bootstrap fetch (see `03_bootstrap_and_session.md`)
- Deltas: `customer.*` events flow through the Sync Gateway pull categories (`customers`)
- `customer.anonymized` / `customer.merged` deltas **purge/re-point** local rows

---

## Sale Linkage

On checkout, the sale operation carries:

```json
{
  "customer_id": "uuid-or-provisional-or-null",
  "customer_attached_via": "PHONE_LOOKUP | QR | MANUAL | NONE"
}
```

- `QR` reserved for a future customer-presented code; `MANUAL` = cashier picked from a list without phone search
- If a **consented** customer is attached, the receipt screen shows a "Send digital receipt" toggle (default ON for TRANSACTIONAL consent). Dispatch happens server-side (Notifications service) — the POS only flags intent.

---

## Offline Behavior Summary

| Operation | Offline? | Notes |
|-----------|----------|-------|
| Lookup (local directory) | ✅ | Primary path even online |
| Lookup (server fallback) | ❌ | Skipped silently |
| Quick enroll | ✅ | Provisional ID + `CUSTOMER_QUICK_ENROLL` sync op |
| Attach/detach on draft sale | ✅ | Local operation |
| Mini-profile counters | ✅ (stale) | Best-effort cached values, marked as "as of last sync" |

**Conflict on sync:** two devices quick-enroll the same phone offline → server dedups on first-processed, second gets `applied_as_existing` with the winner's `customer_id`; both sales end up linked to the same customer. Cashier is not interrupted; the reconciliation is silent (see `06_sync_engine.md`).

---

## Permissions

| Action | Permission |
|--------|-----------|
| Lookup / attach | `CUSTOMER_LOOKUP` (default for CASHIER) |
| Quick enroll | `CUSTOMER_ENROLL` (default for CASHIER) |
| View mini-profile | `CUSTOMER_LOOKUP` |

No POS role can edit, merge, or anonymize customers.
