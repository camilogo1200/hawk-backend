# Event Contracts Matrix — Authoritative Producer-Consumer Reference

> **Version:** 2.1 (Refined — Customer domain, BFD closing, order-payments, stock movements, Kafka-only)
> **Date:** 2026-07-01
> **Status:** Single source of truth for all event contracts
>
> **Implicit consumer:** the **Event Archiver** consumes **every** Kafka topic listed here (verbatim archive to object storage). It is not repeated per row.

---

## Purpose

This document is the **authoritative reference** for all events in the Hawk platform. Every event has exactly one producer and one or more consumers. No service may publish or consume an event not listed here.

Changes to this matrix require review and must be reflected in CI contract tests.

---

## Kafka Events (Audit-Critical, Ordered)

### Commerce Domain

| Event Type | Producer | Partition Key | Consumers | Schema Version |
|------------|----------|--------------|-----------|---------------|
| `commerce.sale.created` | Commerce (Sales) | `sale_id` | Analytics | 1 |
| `commerce.sale.completed` | Commerce (Checkout) | `sale_id` | Finance (ledger + money), Fulfillment (order creation), Analytics | 1 |
| `commerce.sale.voided` | Commerce (Sales) | `sale_id` | Finance (reverse ledger + money), Analytics | 1 |
| `commerce.payment.succeeded` | Commerce (Payments) | `sale_id` | Finance (record payment receipt), Analytics | 1 |
| `commerce.payment.failed` | Commerce (Payments) | `sale_id` | Analytics | 1 |
| `commerce.refund.executed` | Commerce (Payments) | `sale_id` | Finance (reverse ledger, adjust money), Analytics | 1 |
| `commerce.catalog.product_created` | Commerce (Catalog) | `product_id` | Sync Gateway (push to POS devices), Analytics | 1 |
| `commerce.catalog.product_updated` | Commerce (Catalog) | `product_id` | Sync Gateway (push to POS devices), Analytics | 1 |
| `commerce.catalog.product_deactivated` | Commerce (Catalog) | `product_id` | Sync Gateway (push to POS devices), Analytics | 1 |
| `commerce.stock.movement_recorded` | Commerce (Inventory-light) | `product_id` | (Archiver; future Analytics/insights) | 1 |

> **v2.1 payload changes:** `commerce.sale.*` payloads include `customer_id: UUID | null` + `customer_attached_via: PHONE_LOOKUP | QR | MANUAL | NONE`. `commerce.payment.succeeded` and `commerce.refund.executed` payloads include `order_id: UUID | null` (consumed by Fulfillment for the per-order payment balance).

### Finance Domain

| Event Type | Producer | Partition Key | Consumers | Schema Version |
|------------|----------|--------------|-----------|---------------|
| `finance.bfd.opened` | Finance (Governance) | `branch_id` | Commerce (BFD projection), Analytics | 1 |
| `finance.bfd.closing` | Finance (Governance) | `branch_id` | Commerce (BFD projection — block new sessions/ops, allow checkout within open sessions), Notifications | 1 |
| `finance.bfd.closed` | Finance (Governance) | `branch_id` | Commerce (BFD projection), Analytics | 1 |
| `finance.money.session_force_closed` | Finance (Money Mgmt) | `branch_id` | Commerce (session projection), Notifications (alert session owner + manager) | 1 |
| `finance.money.position_updated` | Finance (Money Mgmt) | `branch_id` | Analytics | 1 |
| `finance.money.cash_in_recorded` | Finance (Money Mgmt) | `branch_id` | Finance (Ledger — journal entry), Analytics | 1 |
| `finance.money.cash_out_recorded` | Finance (Money Mgmt) | `branch_id` | Finance (Ledger — journal entry), Analytics | 1 |
| `finance.money.session_opened` | Finance (Money Mgmt) | `branch_id` | Analytics | 1 |
| `finance.money.session_closed` | Finance (Money Mgmt) | `branch_id` | Analytics | 1 |
| `finance.ledger.entry_posted` | Finance (Ledger) | `branch_id` | Analytics | 1 |
| `finance.approval.requested` | Finance (Governance) | `branch_id` | Notifications service (push to manager) | 1 |
| `finance.approval.decided` | Finance (Governance) | `branch_id` | Commerce (resume pending operation), Analytics | 1 |
| `finance.snapshot.created` | Finance (Governance) | `branch_id` | Sync Gateway (cache for POS pull), Analytics | 1 |

### Identity Domain

| Event Type | Producer | Partition Key | Consumers | Schema Version |
|------------|----------|--------------|-----------|---------------|
| `identity.staff.created` | Identity (Staff) | `staff_id` | Commerce (staff projection), Finance (staff projection) | 1 |
| `identity.staff.updated` | Identity (Staff) | `staff_id` | Commerce (staff projection), Finance (staff projection) | 1 |
| `identity.staff.deactivated` | Identity (Staff) | `staff_id` | Commerce, Finance, Sync Gateway (push to POS) | 1 |
| `identity.staff.permissions_changed` | Identity (Staff) | `staff_id` | Commerce, Finance | 1 |
| `identity.branch.configured` | Identity (Org) | `branch_id` | Commerce, Finance, Fulfillment | 1 |
| `identity.branch.created` | Identity (Org) | `branch_id` | Commerce, Finance, Fulfillment, Analytics | 1 |
| `identity.device.enrolled` | Identity (Device) | `device_id` | Gateway (device registry cache) | 1 |
| `identity.device.revoked` | Identity (Device) | `device_id` | Gateway (device registry cache) | 1 |

### Fulfillment Domain

| Event Type | Producer | Partition Key | Consumers | Schema Version |
|------------|----------|--------------|-----------|---------------|
| `fulfillment.order.created` | Fulfillment (Orders) | `order_id` | Analytics | 1 |
| `fulfillment.order.status_changed` | Fulfillment (Orders) | `order_id` | Commerce (order status projection), Notifications service, Analytics | 1 |
| `fulfillment.delivery.completed` | Fulfillment (Delivery) | `order_id` | Finance (deposit → revenue recognition), Analytics | 1 |
| `fulfillment.manufacturing.started` | Fulfillment (Manufacturing) | `order_id` | Analytics | 1 |
| `fulfillment.manufacturing.completed` | Fulfillment (Manufacturing) | `order_id` | Fulfillment (Orders — trigger delivery), Analytics | 1 |

### Customer Domain (v2.1)

| Event Type | Producer | Partition Key | Consumers | Schema Version |
|------------|----------|--------------|-----------|---------------|
| `customer.created` | Customer | `customer_id` | Commerce (POS lookup directory projection), Sync Gateway (push directory delta to devices) | 1 |
| `customer.updated` | Customer | `customer_id` | Commerce (directory projection), Sync Gateway | 1 |
| `customer.merged` | Customer | `customer_id` | Commerce (re-point directory entries), Fulfillment (re-point open orders) | 1 |
| `customer.anonymized` | Customer | `customer_id` | Commerce, Sync Gateway (purge from device directories), Notifications (purge contact projection) | 1 |
| `customer.contact_channels_changed` | Customer | `customer_id` | Notifications (contact projection for receipts/alerts) | 1 |
| `customer.interaction_recorded` | Customer | `customer_id` | (Archiver; future Analytics — engagement signals). IDs + kind only, no content | 1 |

> **PII rule:** `customer.*` events carry **IDs and non-PII flags only** — never names, phones, emails, or documents. `customer.contact_channels_changed` is the single sanctioned exception, delivered on a restricted-ACL topic consumed only by Notifications. PII lives in `hawk_customer_db` alone, making anonymization/deletion tractable.

### Sync Domain

| Event Type | Producer | Partition Key | Consumers | Schema Version |
|------------|----------|--------------|-----------|---------------|
| `sync.operations.received` | Commerce (Sync Gateway) | `branch_id` | Sync Processor (Commerce internal) | 1 |
| `sync.reconciliation.completed` | Sync Processor | `device_id` | Commerce (WebSocket push to POS) | 1 |
| `sync.flagged.operation` | Sync Processor | `branch_id` | Notifications service (alert manager) | 1 |

---

## RabbitMQ Events — REMOVED at launch (v2.1)

The platform launches **Kafka-only**:

- `notifications.fanout` → the Notifications service (Go) consumes trigger events directly from the Kafka topics above (`finance.approval.requested`, `fulfillment.order.status_changed`, `finance.money.session_force_closed`, `sync.flagged.operation`, ...)
- `cache.invalidation` → event-driven invalidation via the existing Kafka consumption (each projection consumer invalidates its own cache) + TTL fallback; lightweight signals via Redis pub/sub where needed
- The former `bfd:current` Redis cache is removed entirely — BFD state is read from the local event-fed projection (see `01_branch_business_day.md`)

RabbitMQ remains a documented future extraction if fanout volume ever justifies a dedicated broker; the envelope is broker-agnostic.

---

## Event Payload Standards

### Common Fields (All Events)

```json
{
  "event_id": "UUID v7",
  "event_type": "domain.entity.action",
  "aggregate_id": "string",
  "aggregate_type": "string",
  "causation_id": "UUID — the event/command that caused this",
  "correlation_id": "UUID — the original user request",
  "schema_version": 1,
  "timestamp": "ISO 8601 with timezone",
  "source_service": "hawk-{service-name}",
  "tenant_id": "UUID",
  "branch_id": "UUID",
  "performed_by": "UUID (staff_id)"
}
```

### Payload Examples

**commerce.sale.completed:**
```json
{
  "payload": {
    "sale_id": "UUID",
    "branch_id": "UUID",
    "bfd_id": "UUID",
    "total_amount": { "value": 150.00, "currency": "USD" },
    "payment_method": "CASH",
    "payment_id": "UUID",
    "line_items": [
      { "product_id": "UUID", "quantity": 2, "unit_price": 25.00, "line_total": 50.00 },
      { "product_id": "UUID", "quantity": 1, "unit_price": 100.00, "line_total": 100.00 }
    ],
    "staff_id": "UUID",
    "device_id": "UUID",
    "money_session_id": "UUID",
    "customer_id": "UUID | null",
    "customer_attached_via": "PHONE_LOOKUP | QR | MANUAL | NONE",
    "receipt_number": "RCP-2026-05-20-0042",
    "completed_at": "2026-05-20T10:30:00Z"
  }
}
```

**finance.bfd.opened:**
```json
{
  "payload": {
    "bfd_id": "UUID",
    "branch_id": "UUID",
    "business_date": "2026-05-20",
    "opened_by": "UUID",
    "opened_at": "2026-05-20T08:00:00Z",
    "opening_cash": { "value": 500.00, "currency": "USD" },
    "is_provisional": false
  }
}
```

---

## Schema Evolution Rules

1. **Adding fields**: ALLOWED — consumers must ignore unknown fields
2. **Removing fields**: NOT ALLOWED in same schema version — create v2
3. **Changing field types**: NOT ALLOWED — create v2
4. **Renaming fields**: NOT ALLOWED — create v2
5. **Version bumps**: Increment `schema_version` in the envelope. Consumers must handle all supported versions.

### CI Contract Tests

Every service must include contract tests verifying:
- Events it publishes match the declared schema
- Events it consumes can be deserialized from all supported schema versions
- No undeclared events are published or consumed
