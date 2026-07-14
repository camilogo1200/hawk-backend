# 6. Customer Service

> **Version:** 2.1
> **Date:** 2026-07-01
> **Artifact:** `hawk-customer`
> **Stack:** **Go** (chi/echo + pgx + `hawk-eda-go`)
> **Database:** `hawk_customer_db` (PostgreSQL, **Row-Level Security for tenancy**)
> **Status:** New in v2.1

---

## Purpose and Scope Boundary

Dedicated system of record for customers: **registration, identity resolution, sale linkage, and consent** — deliberately lean. This is **not a CRM**: no campaigns, no loyalty engine, no marketing automation at launch. Its job is to capture the maximum amount of *clean, consented* customer data so future processing (segmentation, retention, advice) has a trustworthy foundation.

The growth features come later and will be built **on top of** the event stream (sales linked to customers) — not inside this service.

### Why its own deployment unit

- The product treats the customer as a first-class concern with a dedicated client surface ("customer site")
- **PII isolation:** all personally identifiable data lives in exactly one database, making habeas-data / GDPR-style deletion and anonymization tractable
- Small, CRUD-shaped, no sagas or multi-aggregate transactions → suitable for Go

### Why Go (conditions attached)

Chosen as a platform-fit + team-skill decision. Conditions that keep it safe:

1. `hawk-eda-go` provides the **transactional outbox** (pgx: business write + outbox row in one transaction) — same table schema and envelope as the Java starter
2. Tenancy enforced via **Postgres RLS** (language-agnostic; no reliance on ORM filters)
3. The domain stays lean. If this service ever needs sagas or complex workflow state machines, that is a signal the scope has drifted — stop and reassess

---

## Domain Model

```sql
CREATE TABLE customers (
    id               UUID PRIMARY KEY,
    tenant_id        UUID NOT NULL,            -- RLS partition key
    type             VARCHAR(10) NOT NULL,     -- PERSON | BUSINESS
    display_name     VARCHAR(200) NOT NULL,
    created_via      VARCHAR(20) NOT NULL,     -- POS_QUICK_ENROLL | MANAGEMENT | CUSTOMER_SITE | IMPORT
    status           VARCHAR(20) NOT NULL,     -- ACTIVE | MERGED | ANONYMIZED
    merged_into      UUID,                     -- when status = MERGED
    created_at       TIMESTAMPTZ NOT NULL,
    updated_at       TIMESTAMPTZ NOT NULL
);

CREATE TABLE customer_identity_keys (          -- identity resolution / dedup
    customer_id      UUID NOT NULL REFERENCES customers(id),
    tenant_id        UUID NOT NULL,
    key_type         VARCHAR(20) NOT NULL,     -- PHONE | EMAIL | DOCUMENT
    key_value_hash   VARCHAR(128) NOT NULL,    -- normalized + hashed for lookup
    key_value        TEXT NOT NULL,            -- encrypted at rest
    verified         BOOLEAN NOT NULL DEFAULT false,
    UNIQUE (tenant_id, key_type, key_value_hash)
);

CREATE TABLE customer_consents (               -- habeas data / GDPR-style
    customer_id      UUID NOT NULL REFERENCES customers(id),
    tenant_id        UUID NOT NULL,
    purpose          VARCHAR(50) NOT NULL,     -- TRANSACTIONAL | MARKETING | ANALYTICS
    granted          BOOLEAN NOT NULL,
    granted_at       TIMESTAMPTZ NOT NULL,
    channel          VARCHAR(20),              -- how consent was captured
    PRIMARY KEY (customer_id, purpose)
);

CREATE TABLE customer_interactions (           -- v2.1.1: manual CRM activities (web admin)
    id               UUID PRIMARY KEY,
    customer_id      UUID NOT NULL REFERENCES customers(id),
    tenant_id        UUID NOT NULL,
    branch_id        UUID,
    kind             VARCHAR(20) NOT NULL,     -- CALL | EMAIL | VISIT | NOTE | COMPLAINT
    direction        VARCHAR(10),              -- INBOUND | OUTBOUND (calls/emails)
    summary          VARCHAR(500) NOT NULL,
    detail           TEXT,
    performed_by     UUID NOT NULL,            -- staff_id
    occurred_at      TIMESTAMPTZ NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

> **Interactions scope note:** manual activity registration (calls, emails, visits, notes) is staff-facing CRM data captured in the **Management Web** only. Purchases/deliveries are NOT duplicated here — the customer timeline merges this table with sale/order events at read time. Emits `customer.interaction_recorded` (IDs + kind only, no content in the event).

Purchase history is **not stored here** — it lives in Commerce/the event stream, linked by `customer_id`. This service answers "who is this customer", not "what did they buy".

---

## Key APIs

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/customers` | POST | Full registration (management / customer site) |
| `/api/v1/customers/quick-enroll` | POST | **POS fast path:** name + phone in ~10 seconds at the register; dedups by phone; returns existing customer if matched |
| `/api/v1/customers/{id}` | GET/PUT | Profile read/update |
| `/api/v1/customers/lookup?phone=&email=&document=` | GET | Identity resolution (POS attach-customer step) |
| `/api/v1/customers/{id}/consents` | GET/PUT | Consent management |
| `/api/v1/customers/{id}/interactions` | GET/POST | CRM activity log (calls, emails, visits, notes — web admin only) |
| `/api/v1/customers/{id}/merge` | POST | Merge duplicate into target (audited) |
| `/api/v1/customers/{id}/anonymize` | POST | Right-to-erasure: PII replaced, ID and linkage preserved for financial integrity |
| `/api/v1/customers/directory-snapshot?branch_id=` | GET | Minimal directory (id, display_name, phone hash) for POS bootstrap / offline attach |

## Events Published (Kafka — IDs only, never PII)

See the [Event Contracts Matrix](../guidelines/event_contracts_matrix.md): `customer.created`, `customer.updated`, `customer.merged`, `customer.anonymized`, and `customer.contact_channels_changed` (restricted-ACL topic, consumed only by Notifications).

## Offline Behavior

The POS carries a synced **customer directory** (from `directory-snapshot` + `customer.*` deltas via the Sync Gateway). Offline attach uses the local directory; offline quick-enroll queues as a sync operation with a provisional customer ID, reconciled (and deduped) on sync — same pattern as provisional BFD/session IDs.
