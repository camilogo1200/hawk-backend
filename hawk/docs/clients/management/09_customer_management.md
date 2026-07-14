# Management Web — Customer Management (CRM)

> **Version:** 2.1 (Refined)
> **Date:** 2026-07-01
> **Backend:** Customer Service (Go) + Commerce (purchase history queries) + Fulfillment (orders)
> **Intent fit:** **CRM core** — the "customer dedicated" surface. The POS captures customers at the register; this module is where the organization manages them: profiles, privacy, data quality, and manual activity registration (calls, emails, visits, notes). Staff-facing only at launch (no customer-facing portal).

---

## Goal

One place where the organization sees **everything about a customer** — identity, consent, purchases, orders, and every contact point (store sales from POS *and* manually registered activities) — with the data-quality tools (merge, anonymize) that keep the future growth analysis trustworthy.

**Deliberate non-goals at launch:** campaigns, segments, loyalty. The UI reserves a locked "Insights" placeholder so the roadmap is visible without half-built features.

---

## Navigation

```
/customers                → Directory (list, search, filters, import/export)
/customers/:id            → Customer 360 (tabs: Overview · Activity · Orders · Consent · Data)
/customers/duplicates     → Duplicate suspects review
```

---

## 1. Directory (`/customers`)

**Components:** search bar (name / phone / email / document), filter panel, results table, bulk actions bar.

| Column | Source |
|--------|--------|
| Name, phone, email | Customer service |
| Created via | `POS_QUICK_ENROLL` / `MANAGEMENT` / `IMPORT` |
| First / last purchase | Commerce (by `customer_id`) |
| Purchases / open orders | Commerce / Fulfillment counters |
| Consent badges | 📧 transactional · 📣 marketing |

**Filters:** branch of first purchase, created-via, has-open-orders, consent status, created date range, "no purchase in N days" (simple recency filter — the seed of future RFM, computed by query, not a service).

**Features:**
- **CSV import** (name, phone, email, document, consent flags) — dedups by phone/email on import, produces an import report (created / matched-existing / rejected rows)
- **CSV export** (respects a `MARKETING_EXPORT` permission; export is audited — PII leaves the system)
- Create customer (full form: identity keys, address, birthday optional, consent capture with channel = `MANAGEMENT`)

---

## 2. Customer 360 (`/customers/:id`)

Header: name, identity keys, consent badges, lifetime counters (purchases, total spent, open orders, last contact).

### Tab: Overview
- Profile fields + identity keys (phone/email/document, verified flags)
- Key metrics strip: total purchases, total spent, avg ticket, first/last purchase, open balance across orders
- Recent timeline preview (last 5 entries, from the Activity tab)

### Tab: Activity — **the CRM heart (v2.1 decision)**

A single merged, chronological timeline of every contact point:

| Entry type | Source | Created by |
|-----------|--------|------------|
| 🛒 Purchase | `commerce.sale.completed {customer_id}` | POS (automatic) |
| 📦 Order events (created / ready / delivered) | Fulfillment status history | System (automatic) |
| 🧾 Receipt / notification sent | Notifications delivery log | System (automatic) |
| 📞 Call (in/outbound) | **Manual registration** | Staff (this module) |
| ✉️ Email | **Manual registration** | Staff |
| 🏬 Visit (non-purchase) | **Manual registration** | Staff |
| 📝 Note | **Manual registration** | Staff |
| ⚠️ Complaint | **Manual registration** | Staff |

**Register Activity form** (modal): kind*, direction (calls/emails), date/time* (defaults now), summary* (≤500 chars), detail (free text), optional link to an order. Persists via `POST /api/v1/customers/{id}/interactions`; emits `customer.interaction_recorded` (IDs + kind only — content never leaves the Customer DB).

Filters: by kind, by branch, by staff, date range. Every manual entry shows its author and is immutable (corrections = new note referencing the old one — append-only, consistent with the platform's audit philosophy).

### Tab: Orders
- All orders for this customer across branches: status, promised vs actual dates, balance
- Row click → `/fulfillment/orders/:id`

### Tab: Consent
- Per-purpose toggles (TRANSACTIONAL / MARKETING / ANALYTICS) with full capture history (when, channel, by whom) — the habeas-data audit view
- Revocation takes effect immediately (Notifications projection updates via `customer.contact_channels_changed`)

### Tab: Data (privacy & quality)
- **Merge into…** → duplicate wizard (below)
- **Anonymize** → irreversible-warning modal (type customer name to confirm): PII replaced, `customer_id` and financial linkage preserved, POS directories purged via `customer.anonymized`. Audited.
- Data footprint summary: what systems reference this customer (sales count, orders count, notifications sent)

---

## 3. Duplicates Review (`/customers/duplicates`)

- Suspect pairs list (same phone hash / same email / same document, different IDs — typically from offline enrollments at different devices before sync dedup existed, or imports)
- **Merge wizard:** side-by-side compare → pick survivor → field-level pick for conflicts → confirm. Emits `customer.merged`; Commerce/Fulfillment re-point references; POS directories update on next delta.
- Merge is audited and reversible only by support tooling (state that explicitly in the UI copy).

---

## Permissions

| Action | Permission | Default roles |
|--------|-----------|---------------|
| View directory / 360 | `CUSTOMER_VIEW` | Manager, Admin, Back-office |
| Create / edit profiles | `CUSTOMER_EDIT` | Manager, Admin |
| Register activities | `CUSTOMER_ACTIVITY` | Manager, Admin, Back-office |
| Merge | `CUSTOMER_MERGE` | Admin |
| Anonymize | `CUSTOMER_ANONYMIZE` | Admin |
| Export CSV | `MARKETING_EXPORT` | Admin (audited) |

---

## Future (visible but locked in the UI)

- **Insights**: RFM segments, churn-risk lists, top-customer rankings (post-launch Analytics service)
- **Campaigns**: audience from segments → Notifications delivery → conversion tracking
- **Customer-facing portal**: order status lookup + digital receipts (post-release decision)
