# Data Governance & Retention (audit retention, analytics retention, PII minimization)
- main objective:
    - Define how data is classified, stored, accessed, retained, and deleted across the platform—without compromising performance, security, or auditability.
    - Minimize PII exposure while preserving required business traceability for financial and operational workflows.
    - Ensure retention policies are explicit, consistent, and enforceable across OLTP services, audit logs, analytics, and attachments.

- main responsibilities:
    - Data classification and handling rules (PII vs non-PII, sensitive vs operational).
    - Retention and deletion policies for:
        - per-service audit tables
        - centralized logs/traces/metrics
        - analytics datasets
        - attachments/evidence
        - message replays/DLQs
    - Access control and least privilege:
        - who can query what (admin vs manager vs cashier vs platform)
    - Data minimization in events/logs:
        - prevent leakage of secrets and unnecessary personal data

- specifications:
    1) Data classification (platform-wide, mandatory tagging):
       1.1 Public:
       - non-sensitive documentation, public product names (if any)
       1.2 Internal:
       - operational identifiers (order_id, payment_id), non-PII metadata
       1.3 Restricted (PII/Sensitive):
       - customer identifiers that map to people (name, phone, email, address)
       - employee personal data
       - financial account identifiers (bank/wallet references where applicable)
       - security artifacts (device keys metadata, session identifiers)
       1.4 Secret:
       - tokens, passwords, pairing codes, setup tokens, JWTs, upload tokens, private keys
    2) PII minimization rules (hard constraints):
       2.1 Events (RabbitMQ):
       - do NOT publish PII or secrets.
       - publish only identifiers and required metadata (e.g., customer_id not customer email).
       2.2 Logs/Traces:
       - never log secrets (tokens/signatures/pairing/setup codes).
       - avoid raw PII; prefer IDs.
       - if a UI requires searching by phone/email, store normalized values in the owning service only and never emit them in events.
       2.3 Audit records:
       - store actor/user_id + device_id + entity_id + action + timestamps.
       - store minimal contextual details; avoid embedding sensitive payloads.
    3) Retention policies (baseline; configurable per environment):
       3.1 Per-service audit tables (source of truth):
       - retain long-term (e.g., 1–7 years depending on business policy).
       - append-only; never mutate historical records (use compensating audit entries if needed).
       3.2 OLTP transactional data:
       - retain as required for operations; archive older records if needed (future).
       3.3 Centralized logs/traces/metrics (Datadog/LGTM/ELK):
       - shorter retention by default to control cost (e.g., 7–30 days logs, shorter traces).
       - use sampling for high-volume traces.
       - ensure logs include correlation_id and request_id so investigations can pivot to audit tables when logs expire.
       3.4 Analytics datasets:
       - retain longer than logs for trend analysis (e.g., 12–36+ months).
       - store aggregated facts and dimension IDs; minimize raw PII.
       - keep data science/ML datasets derived from analytics, not from OLTP.
       3.5 Attachments/Evidence:
       - retain according to policy (e.g., 6–24 months or aligned with audit needs).
       - record metadata and link (asset_id) in domain services; store blobs in Assets service only.
       - enforce lifecycle policies (expiry/archival) and preserve referential integrity (asset may be deleted only if policy allows).
       3.6 Dead-letter queues (DLQ):
       - retain for short operational window (e.g., 7–30 days).
       - provide procedures to replay after fixes.
    4) Deletion and “right to remove” handling:
       4.1 Prefer “deactivate/anonymize” over hard delete for records tied to financial/audit trails:
       - keep immutable audit and financial records
       - anonymize customer PII fields while preserving customer_id for referential integrity (policy-controlled)
       4.2 If hard deletion is required for specific entities:
       - ensure it does not break audit/ledger integrity; use tombstones where needed.
    5) Access control and least privilege:
       5.1 Service-level access:
       - each service has its own DB credentials (no shared superuser).
       5.2 Query access:
       - cashier: only operational scope for their branch
       - manager: branch-wide governance views
       - owner: company-wide views
       - platform admin (super admin): platform-level oversight (strictly controlled)
       5.3 Analytics access:
       - prefer analytics APIs with role-based filters; avoid direct DB access in v1.
    6) Encryption and backups (governance baseline):
       6.1 Encrypt data in transit everywhere (TLS).
       6.2 Encrypt at rest where feasible:
       - DB storage encryption (platform/infrastructure level)
       - attachments storage encryption (future object storage)
       6.3 Backups:
       - define RPO/RTO targets later; ensure backups follow retention and access policies.
    7) Compliance and auditability alignment:
       7.1 Audit retention must outlive log retention:
       - logs are for investigations; audit tables are for proof.
       7.2 Cross-service traceability:
       - correlation_id/request_id present in logs and stored in audit records for pivoting after log expiry.

- agreements on architecture:
    - Per-service append-only audit tables are the long-term system of record for governance.
    - Centralized logs/traces/metrics are for short-to-mid-term investigations and performance monitoring.
    - Events never carry secrets or raw PII; they carry IDs and minimal metadata only.
    - Analytics retains longer-term aggregated insights and minimizes raw PII.
    - Attachments/evidence are isolated in the Assets service with explicit lifecycle and retention policies.
    - Deletion uses anonymization/tombstones when financial/audit integrity must be preserved.
