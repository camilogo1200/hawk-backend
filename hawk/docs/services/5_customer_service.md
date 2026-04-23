# 5. Customer Service
- main objective:
    - Own customer identities for a company (end-clients), independent from staff/employee identities.
    - Provide a consistent, searchable customer registry usable by both POS and Admin surfaces.
    - Keep customer data scoped strictly within a single company (tenant-safe), shared across branches.

- main responsibilities:
    - Customer lifecycle:
        - create/update/deactivate customers (company-scoped)
    - Customer lookup:
        - fast search by name/phone/email/document_id (as applicable)
    - Data governance:
        - ensure customer data never crosses company boundaries
    - Provide references:
        - Sales and Payments can reference customer_id for receipts and refunds
    - Audit:
        - record who created/updated customer records (user_id + device_id attribution)

- specifications:
    1) Tenancy and scope:
       1.1 Customer is scoped to exactly one company_id (explicit decision).
       1.2 Customer is not owned by a branch; any branch in the company may reference the same customer_id.
       1.3 All APIs require company context and must enforce company_id match.
    2) Minimal customer schema (v1):
       2.1 Support anonymous sales: customer_id is optional in Sales.
       2.2 Fields are minimal and pragmatic:
       - name (optional but recommended)
       - phone/email (optional)
       - document_id/billing fields (optional; add only if needed)
       - status: ACTIVE/INACTIVE
       2.3 Store customer data needed for operations; avoid unnecessary PII.
    3) Integration points:
       3.1 Sales service references customer_id on sale receipts.
       3.2 Payments service references customer_id for refund requests (optional but supported).
       3.3 Orders service may optionally reference customer_id if manufacturing orders require customer association.
    4) Search and performance:
       4.1 Provide search endpoints optimized for POS (low-latency, prefix search).
       4.2 Provide admin endpoints for richer queries and dedup workflows (future).
       4.3 If search requirements grow significantly, consider:
       - dedicated search index (e.g., Elasticsearch) as an optional future iteration.
    5) Org status enforcement:
       5.1 Customer service consumes Org events and maintains local projection of company status.
       5.2 If company is suspended, writes are denied; reads may be denied or restricted based on policy (default: deny sensitive operations).
    6) Staff/authorization enforcement:
       6.1 Customer mutations require appropriate staff role (e.g., cashier/admin).
       6.2 Enforcement should rely on local Staff projection (async) rather than synchronous Staff calls.
    7) Audit requirements:
       7.1 Record for every mutation: company_id, customer_id, actor keycloak_user_id, device_id, request_id.

- events generated on this domain:
    - customer.created
        - specific functionality for the event:
            - Announces customer exists; downstream services may build read models for reporting.
            - related services / domains :
                - Sales (optional caching), Analytics/ETL, Admin dashboards.
    - customer.updated
        - specific functionality for the event:
            - Announces changes (e.g., contact info); consumers update projections if they keep local copies.
            - related services / domains :
                - Sales (optional), Analytics/ETL.
    - customer.deactivated
        - specific functionality for the event:
            - Signals customer is no longer active; prevents selection for new sales if policy requires.
            - related services / domains :
                - Sales, Payments (refund workflows may still reference historical customer).
    - customer.audit_recorded (optional)
        - specific functionality for the event:
            - External audit signal if centralized compliance reporting is desired.
            - related services / domains :
                - Audit/reporting, Observability.

- agreements on architecture:
    - Customer is a separate microservice (explicit), decoupled from Staff and Sales.
    - Customer is company-scoped (explicit decision) and shared across branches inside the company.
    - Anonymous sales are supported (customer_id optional).
    - Async always:
        - Customer service consumes Org events for local company status projection.
        - Customer service can consume Staff events for authorization decisions without synchronous calls.
    - Search strategy:
        - Start with PostgreSQL-backed search.
        - Introduce Elasticsearch only if justified by scale/search complexity (explicit “only if scenario” approach).
    - Strong audit trail is required, attributed to user_id and device_id (consistent with platform-wide auditing).
