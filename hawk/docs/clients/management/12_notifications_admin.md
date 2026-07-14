# Management Web — Notifications Administration

> **Version:** 2.1 (Refined)
> **Date:** 2026-07-01
> **Backend:** Notifications Service (Go)
> **Intent fit:** the operational face of the extracted Notifications service — templates, delivery visibility, and channel configuration. This is where "the notifications" of the critical path become manageable instead of magical.

---

## Goal

Let admins control **what messages go out, on which channels, looking how** — and give support staff a delivery log to answer "did the customer get their receipt?".

---

## Navigation

```
/notifications                → Delivery log (default)
/notifications/templates      → Template management
/notifications/channels       → Channel configuration (per branch)
```

---

## 1. Delivery Log (`/notifications`)

| Column | Notes |
|--------|-------|
| Timestamp | dispatch time |
| Trigger | source event (`commerce.sale.completed`, `finance.approval.requested`, `fulfillment.order.status_changed`, ...) |
| Template | which template rendered |
| Channel | 📧 email / 📱 push / 💬 WhatsApp |
| Recipient | staff name or customer (masked contact: `300•••4567`) |
| Status | `QUEUED → SENT → DELIVERED / FAILED / RETRYING` |
| Attempts | retry count |

**Filters:** channel, status, trigger type, branch, date range, recipient search.
**Row detail:** rendered message preview, provider response, retry history.
**Actions:** `[Retry]` on FAILED (permission-gated), `[Copy trace]` (correlation_id for support).

**Failure surfacing:** a persistent badge on the nav item when the DLQ / failure rate exceeds a threshold — notification failures should be seen, not discovered.

## 2. Templates (`/notifications/templates`)

Per-tenant template CRUD. Each template:

- **Key** (system-defined, not free-form): `digital_receipt`, `order_ready`, `order_delivered`, `approval_request`, `approval_decided`, `session_force_closed`, `bfd_discrepancy_alert`, `sync_flagged_operation`, `manager_daily_summary`
- **Channel variants:** email (subject + HTML/text), push (title + body), WhatsApp (BSP-approved template reference + variable mapping — WhatsApp templates must be pre-approved by the provider; the UI shows approval status)
- **Variables palette:** documented placeholders per key (`{{customer_name}}`, `{{order_number}}`, `{{promised_date}}`, `{{branch_name}}`, `{{amount}}` ...), with live preview using sample data
- **Localization:** per-language variants (es default, en optional)
- Versioned: editing creates a new version; the log records which version rendered each message

## 3. Channels (`/notifications/channels`)

Per branch:

| Setting | Description |
|---------|-------------|
| Email sender | from-address / display name (verified domains only) |
| WhatsApp | BSP account link, enabled triggers |
| Push | enabled triggers for staff devices |
| Quiet hours | customer-facing messages held until morning (per branch timezone) |
| Trigger toggles | enable/disable per template key per channel (e.g., branch may disable order-status WhatsApp but keep receipts) |

**Consent is enforced by the service, not configurable here:** customer-facing messages require the matching consent purpose; this page cannot override it (state that in the UI copy).

---

## Permissions

| Action | Permission | Default roles |
|--------|-----------|---------------|
| View delivery log | `NOTIFICATIONS_VIEW` | Manager, Admin, Back-office |
| Retry failed | `NOTIFICATIONS_RETRY` | Admin |
| Manage templates | `NOTIFICATIONS_TEMPLATES` | Admin |
| Channel configuration | `NOTIFICATIONS_CONFIG` | Admin |
