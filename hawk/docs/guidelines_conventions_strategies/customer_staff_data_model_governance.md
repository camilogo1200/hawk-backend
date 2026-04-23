# Customer/Staff Data Model Governance (PII fields, anonymization rules, and access scopes)
- main objective:
  - Define how Customer and Staff personal data (PII) is stored, accessed, and minimized across the platform.
  - Ensure security and privacy by scoping data to company/branch rules, preventing cross-tenant leakage, and avoiding PII propagation through events/logs.
  - Support operational needs (POS workflows, refunds, receipts, contact) while preserving audit/ledger integrity through identifiers.

- main responsibilities:
  - Establish the authoritative source of truth:
    - Customer Service owns customer PII
    - Staff Service owns employee/role/assignment PII (and links to Keycloak user_id)
  - Define what PII is stored vs derived:
    - avoid duplicating PII in other services
    - use immutable identifiers (customer_id, keycloak_user_id) across the platform
  - Define anonymization and retention behavior aligned with audit requirements.
  - Define access scopes for cashier/manager/owner/super-admin.

- specifications:
  1) Data ownership and propagation:
     1.1 Customer Service:
         - owns customer PII fields and customer lifecycle.
         - emits events containing customer_id and minimal metadata only (no email/phone/address).
     1.2 Staff Service:
         - owns employee profile and branch assignments.
         - links to Keycloak as identity provider via keycloak_user_id.
         - emits events containing keycloak_user_id and role/assignment facts (no sensitive personal data).
     1.3 Other services:
         - store references only:
           - customer_id, keycloak_user_id
           - optionally display-safe “label” fields when needed (see 4.2)
  2) PII field policy (what is allowed to store):
     2.1 Customer (examples; refine later):
         - full_name (restricted)
         - phone (restricted)
         - email (restricted)
         - document_id / tax_id (restricted, optional)
         - address (restricted, optional)
         - notes (restricted; must avoid sensitive categories)
     2.2 Staff (examples; refine later):
         - full_name (restricted)
         - phone/email (restricted, optional depending on ops needs)
         - role assignments (internal)
         - branch assignments (internal)
     2.3 Sensitive/Secret data explicitly prohibited in domain DBs:
         - plaintext passwords (Keycloak owns auth credentials)
         - tokens (JWTs, pairing tokens, upload tokens)
  3) Normalization and search:
     3.1 If searching customers by phone/email is required:
         - store normalized values in Customer Service only
         - use normalized indexes internally
         - never emit these values via events
     3.2 If cross-service “search” is needed:
         - route queries to Customer Service via Gateway (admin/pos endpoints)
         - or build an internal projection/search index later (with strict controls)
  4) Display-safe data and caching:
     4.1 Other services may store:
         - customer_id and optionally a display_name_snapshot (non-authoritative) only if necessary for receipts/UI.
     4.2 If display snapshots are stored:
         - treat them as convenience copies
         - refresh only via customer.updated events that include non-sensitive display fields if truly required
         - prefer not to store phone/email outside Customer Service
  5) Access scopes and enforcement:
     5.1 Customers are scoped within one company (explicit decision).
     5.2 Enforce access:
         - cashier: read/create customers within their branch/company scope as allowed
         - manager: full customer access within company and governance operations
         - owner: company-wide access across branches
         - super admin: platform-level access for support (tight controls)
     5.3 Staff access:
         - cashier: minimal access (self profile, operational permissions)
         - manager: branch staff management
         - owner: company-wide staff management
  6) Anonymization rules (for deletion/privacy requests):
     6.1 Preserve immutable identifiers and financial/audit references:
         - customer_id remains for referential integrity
         - audit records and ledger entries retain customer_id but should not require PII
     6.2 Anonymize PII fields in Customer Service:
         - replace name/phone/email/address with null or masked placeholders per policy
         - retain created_at and non-PII operational metadata
     6.3 Staff anonymization:
         - employee records may be deactivated
         - PII fields may be anonymized while keeping keycloak_user_id for audit linkage
     6.4 Provide “tombstone” state:
         - customer_status = ANONYMIZED (or DEACTIVATED) to prevent reuse
  7) Event and log constraints (mandatory):
     7.1 No raw PII in events:
         - events include customer_id / keycloak_user_id only
     7.2 Logs:
         - do not log phone/email/document numbers
         - log only IDs and correlation identifiers
  8) Audit linkage:
     8.1 Audit tables record:
         - actor keycloak_user_id
         - customer_id when the action targets a customer
     8.2 Audit records must not embed full PII payloads:
         - store action, entity_id, timestamps, reason codes, and IDs only
  9) Multi-branch and device constraints:
     9.1 Device is strictly bound to branch:
         - POS operations must respect device.branch_id
     9.2 Customer scope is company-wide:
         - customer can be used across branches in the same company (if business rules allow)
         - enforce branch-level visibility rules if needed later.

- agreements on architecture:
  - Customer Service is the sole owner of customer PII; Staff Service is the sole owner of staff PII/profile.
  - Customers are scoped within one company (explicit).
  - Events never carry PII; they carry identifiers and minimal metadata only.
  - Other services store customer_id/keycloak_user_id references only; optional display snapshots are allowed only if strictly needed.
  - Anonymization (not hard deletion) is the default for privacy requests due to ledger/audit integrity.
  - Access scopes follow roles (cashier/manager/owner/super-admin) and branch/company boundaries with strict enforcement.
