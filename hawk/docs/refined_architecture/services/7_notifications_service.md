# 7. Notifications Service

> **Version:** 2.1
> **Date:** 2026-07-01
> **Artifact:** `hawk-notifications`
> **Stack:** **Go** (+ `hawk-eda-go`)
> **Database:** `hawk_notifications_db` (PostgreSQL JSONB — templates, delivery log)
> **Status:** Extracted from Identity & Platform in v2.1

---

## Why Extracted

In v2.0 Notifications lived inside Identity & Platform purely as a consolidation convenience (recipient resolution uses staff contact data). It is delivery **infrastructure**, not identity: everyone publishes *to* it, it calls no one synchronously. That one-directional coupling makes extraction clean — and it is the ideal Go service: stateless consumers, template rendering, provider fan-out, retries. No domain invariants, no distributed transactions.

Its extraction also removes RabbitMQ's last job (`notifications.fanout`): triggers are consumed **directly from Kafka**.

---

## Responsibilities

- Consume trigger events and produce outbound messages (push/FCM, email/SMTP, WhatsApp BSP — WhatsApp is a first-class channel for owner digests in the target market)
- Recipient resolution via **event-fed contact projections** (staff contacts from `identity.staff.*`; customer contact channels from `customer.contact_channels_changed` — the single sanctioned PII-bearing topic, restricted ACL)
- Template store + rendering (per-tenant overrides)
- Retry with backoff, DLQ, delivery-status tracking, idempotent dispatch (inbox dedup by `event_id`)

## Trigger Events Consumed (Kafka)

| Event | Notification |
|-------|-------------|
| `finance.approval.requested` | Push to branch manager (approval pending) |
| `finance.approval.decided` | Push to requesting cashier |
| `finance.money.session_force_closed` | Alert session owner + manager |
| `finance.bfd.closing` / `finance.bfd.closed` | Branch status notices; discrepancy alert if threshold exceeded |
| `fulfillment.order.status_changed` | Customer order-status message (if consented) / staff alerts |
| `fulfillment.delivery.completed` | Delivery confirmation to customer (if consented) |
| `commerce.sale.completed` | Digital receipt dispatch (when customer attached + consented) |
| `sync.flagged.operation` | Manager alert for flagged offline operations |
| `identity.auth.lockout_triggered` | Security alert to manager |

## Key APIs

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/templates` | CRUD | Template management (per tenant) |
| `/api/v1/notifications` | GET | Delivery log / status query |
| `/api/v1/notifications/{id}/retry` | POST | Manual redelivery (admin) |

## Storage Note

PostgreSQL JSONB keeps the operational stack uniform. MongoDB was evaluated and is *acceptable* here (document-shaped payloads, TTL expiry, fully isolated service) but not required — revisit only if the delivery log's volume/shape ever demands it.
