# Management Web — Product Catalog Management

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Overview

The product catalog is managed centrally and pushed to POS devices via bootstrap sync and delta updates. The Commerce service owns the catalog. Changes made through the management UI are propagated to all POS devices in affected branches.

---

## Product Lifecycle

```
DRAFT → ACTIVE → DEACTIVATED
              → ACTIVE (reactivate)
```

| Status | Description | POS Impact |
|--------|-------------|------------|
| `DRAFT` | Not yet published | Not visible on POS |
| `ACTIVE` | Available for sale | Visible in product grid |
| `DEACTIVATED` | Removed from sale | Hidden from grid, retained 7 days on device for receipt lookup |

---

## Create Product

```
POST /api/v1/products
Authorization: Bearer {jwt} (CATALOG_MANAGER or ADMIN)

{
  "organization_id": "org-001",
  "sku": "WDG-001",
  "name": "Widget A",
  "description": "Standard widget, blue variant",
  "category": "Widgets",
  "price": 25.00,
  "cost": 12.00,
  "tax_rate": 0.19,
  "unit_of_measure": "UNIT",
  "barcode": "7701234567890",
  "status": "ACTIVE",
  "branch_availability": ["branch-007", "branch-012"],
  "attributes": {
    "color": "Blue",
    "weight_kg": 0.5
  }
}

Response (201):
{
  "id": "prod-100",
  "sku": "WDG-001",
  "name": "Widget A",
  "category": "Widgets",
  "price": 25.00,
  "tax_rate": 0.19,
  "status": "ACTIVE",
  "created_at": "2026-05-20T08:00:00Z"
}
```

---

## Update Product

### Price Change

```
PATCH /api/v1/products/{productId}
{
  "price": 27.50,
  "effective_immediately": true
}
```

When price changes:
1. Commerce service updates product record
2. Catalog ETag is regenerated
3. Event published: `commerce.product.price_changed` (Kafka)
4. POS devices with WebSocket receive `PRICE_CHANGED` event → update cached price
5. Devices offline will get the updated price on next sync pull
6. Sales already in DRAFT state on POS keep the old price for items already added
7. New additions of this product use the new price

### Bulk Price Update

```
PATCH /api/v1/products/bulk-update
{
  "updates": [
    { "product_id": "prod-100", "price": 27.50 },
    { "product_id": "prod-200", "price": 110.00 },
    { "product_id": "prod-300", "price": 16.00 }
  ],
  "reason": "Q2 pricing adjustment"
}

Response (200):
{
  "updated": 3,
  "failed": 0,
  "results": [
    { "product_id": "prod-100", "status": "UPDATED" },
    { "product_id": "prod-200", "status": "UPDATED" },
    { "product_id": "prod-300", "status": "UPDATED" }
  ]
}
```

---

## Product List View

```
┌─────────────────────────────────────────────────────────────┐
│  Product Catalog                                             │
│                                                              │
│  [+ Add Product]  Search: [____________]  Category: [All ▼] │
│  Status: [Active ▼]  Branch: [All branches ▼]               │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ SKU      │ Name     │ Category │ Price  │ Tax  │ Sta │   │
│  ├──────────┼──────────┼──────────┼────────┼──────┼─────┤   │
│  │ WDG-001  │ Widget A │ Widgets  │ $25.00 │ 19%  │ ✅  │   │
│  │ WDG-002  │ Widget B │ Widgets  │$100.00 │ 19%  │ ✅  │   │
│  │ WDG-003  │ Widget C │ Widgets  │ $15.00 │ 19%  │ ✅  │   │
│  │ ACC-001  │ Case XL  │ Access.  │ $50.00 │ 19%  │ ✅  │   │
│  │ SVC-001  │ Install  │ Services │ $30.00 │  0%  │ ⬛  │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Page 1 of 3  │  Showing 5 of 42 products                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Category Management

Categories organize products in the POS product grid:

```
POST /api/v1/products/categories
{
  "name": "Widgets",
  "display_order": 1,
  "icon": "widget_icon",
  "organization_id": "org-001"
}

GET /api/v1/products/categories?organization_id=org-001

Response:
{
  "categories": [
    { "id": "cat-1", "name": "Widgets", "product_count": 12, "display_order": 1 },
    { "id": "cat-2", "name": "Accessories", "product_count": 8, "display_order": 2 },
    { "id": "cat-3", "name": "Services", "product_count": 5, "display_order": 3 }
  ]
}
```

---

## Branch Availability

Products can be scoped to specific branches:

```
PATCH /api/v1/products/{productId}/availability
{
  "branch_ids": ["branch-007", "branch-012"],
  "mode": "SPECIFIC_BRANCHES"
}
```

| Mode | Description |
|------|-------------|
| `ALL_BRANCHES` | Available everywhere (default) |
| `SPECIFIC_BRANCHES` | Only available at listed branches |
| `EXCLUDE_BRANCHES` | Available everywhere except listed branches |

When availability changes, the affected POS devices receive a catalog invalidation event and refresh on next sync.

---

## Catalog Sync to POS Devices

### Full Catalog Snapshot

POS devices fetch the full catalog during bootstrap:

```
GET /api/v1/products/catalog-snapshot?branch_id=branch-007
If-None-Match: "etag-abc123"

Response (200 — catalog changed):
ETag: "etag-def456"
{
  "products": [
    {
      "id": "prod-100",
      "sku": "WDG-001",
      "name": "Widget A",
      "category": "Widgets",
      "price": 25.00,
      "tax_rate": 0.19,
      "is_active": true
    },
    ...
  ],
  "generated_at": "2026-05-20T08:00:00Z"
}

Response (304 — unchanged):
(empty body — use cached catalog)
```

### Delta Updates (Sync Pull)

When POS devices sync, they receive only changes since their last sequence:

```
GET /api/v1/sync/pull?since_sequence=42&categories=products

Response includes:
{
  "updates": [
    {
      "sequence": 43,
      "type": "PRODUCT_PRICE_CHANGED",
      "entity_id": "prod-100",
      "data": { "new_price": 27.50, "old_price": 25.00 }
    },
    {
      "sequence": 44,
      "type": "PRODUCT_DEACTIVATED",
      "entity_id": "prod-500"
    }
  ]
}
```

---

## Import/Export

### CSV Import

```
POST /api/v1/products/import
Content-Type: multipart/form-data

file: products.csv
organization_id: org-001
mode: CREATE_OR_UPDATE  (or CREATE_ONLY, UPDATE_ONLY)

Response (202):
{
  "import_id": "import-001",
  "status": "PROCESSING",
  "rows_received": 150
}

GET /api/v1/products/import/{importId}/status
{
  "import_id": "import-001",
  "status": "COMPLETED",
  "rows_processed": 150,
  "created": 120,
  "updated": 25,
  "failed": 5,
  "errors": [
    { "row": 42, "sku": "ERR-001", "error": "Duplicate SKU" },
    ...
  ]
}
```

### CSV Export

```
GET /api/v1/products/export?organization_id=org-001&format=csv&status=ACTIVE

Response: CSV file download with all active products
```
