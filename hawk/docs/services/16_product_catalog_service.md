# 16. Product Catalog Service
- main objective:
    - Provide a catalog of manufacturable product templates (e.g., cap, jacket) used for selection and order specification.
    - Support product types and dynamic attribute schemas per product (predefined attribute definitions), enabling structured data capture without hardcoding columns for every product variation.
    - Enable operational reporting and monthly insights by product type and attribute values (while keeping OLTP clean and planning ETL for analytics).

- main responsibilities:
    - Product template management:
        - create/update product templates (e.g., “Cap”, “Jacket”)
        - define product types/subtypes (e.g., “Trucker cap”)
    - Attribute schema definition:
        - define per-product attribute definitions (name, type, constraints, required/optional)
        - examples: thread count, size (w/h), stitch count, logo reference requirements
    - Order specification support:
        - provide validated “attribute sets” that POS/Admin captures when creating an order
        - keep a canonical representation of the chosen product type + attribute values for the order
    - Reporting enablement:
        - support queries by product type and attributes for monthly summaries (under current scale assumptions)
        - prepare for ETL/data warehouse pipeline later

- specifications:
    1) Scope and boundaries:
       1.1 Product catalog is used for selection/specification; it is not inventory management in v1.
       1.2 Product template defines what attributes exist; an order carries the attribute values selected for that order.
       1.3 Product catalog changes do not rewrite historical orders; orders keep a snapshot of chosen attribute values.
    2) Product structure:
       2.1 ProductTemplate:
       - product_template_id, company_id (company-scoped catalog; default)
       - name (Cap, Jacket)
       2.2 ProductType (subtype):
       - product_type_id, product_template_id
       - name (Trucker cap, etc.)
       - status (ACTIVE/INACTIVE)
    3) Dynamic attributes (schema + values):
       3.1 AttributeDefinition:
       - attribute_id, product_type_id
       - key (stable identifier), label
       - data_type (string/int/decimal/bool/enum/object)
       - constraints (min/max, regex, enum options)
       - required flag
       3.2 AttributeValueSet (stored with the order spec):
       - product_type_id
       - values: key → typed value
       - optional: validation_version to match schema evolution
       3.3 Validation:
       - when capturing an order, validate submitted values against the current schema for that product_type_id.
    4) Persistence strategy (objective, industry-aligned for your constraints):
       4.1 v1 default: PostgreSQL with JSONB for attribute values (explicitly discussed preference).
       4.2 Reasoning:
       - avoids heavy EAV join explosion while preserving flexible schemas
       - JSONB enables indexing and querying on keys/paths when needed
       4.3 JSON vs JSONB:
       - choose JSONB for efficient indexing/querying and normalization of JSON representation.
       - JSON (text) is primarily for preserving exact formatting, not needed here.
       4.4 Query needs (current):
       - monthly queries by product type and properties for insights
       - under current expected scale (under ~50 attribute definitions), JSONB with selective indexes is sufficient.
       4.5 If attribute querying becomes complex or scale grows:
       - build ETL to analytical store (explicit plan) rather than over-optimizing OLTP.
       - optionally introduce a read-optimized projection schema (materialized views or dedicated read model).
    5) CQRS clarification (your decision framing):
       5.1 Your current intent is “replication / read scaling” more than full CQRS with divergent models.
       5.2 Implement as:
       - primary writer DB + one/more read replicas (or a read store kept in sync by events)
       5.3 If you later introduce a materially different read model, then it becomes “true CQRS”.
    6) Org/Staff enforcement (async always):
       6.1 Product catalog is company-scoped; enforce company ACTIVE via Org projection.
       6.2 Role governance:
       - managers/admins can create/modify product templates and attribute schemas.
       - POS/cashiers primarily read product definitions to create orders.
    7) Audit requirements:
       7.1 Record changes to product schemas (attribute definitions) with:
       - actor keycloak_user_id, device_id, request_id
       - schema versioning details and reasons
       7.2 Keep schema evolution traceable because it impacts order validation semantics.

- events generated on this domain:
    - catalog.product_template_created
        - specific functionality for the event:
            - Announces a new product template exists.
            - related services / domains :
                - Orders (order creation UI/options), Analytics/ETL.
    - catalog.product_type_created
        - specific functionality for the event:
            - Announces a new product type exists under a template.
            - related services / domains :
                - Orders, Admin UI, Analytics/ETL.
    - catalog.attribute_schema_updated
        - specific functionality for the event:
            - Announces attribute definitions changed (schema version bump).
            - related services / domains :
                - Orders (validation rules), POS/Admin UI (form rendering), Analytics/ETL.
    - catalog.product_type_deactivated
        - specific functionality for the event:
            - Announces product type is no longer selectable.
            - related services / domains :
                - Orders UI (prevent selection), Admin UI.

- agreements on architecture:
    - Product Catalog is a separate microservice because it is a distinct domain (product definitions + dynamic schemas) used by multiple workflows.
    - “Dynamic attributes” are modeled as:
        - structured AttributeDefinitions per product type
        - attribute values stored as JSONB (PostgreSQL) for flexible yet queryable storage.
    - Heavy EAV is avoided in OLTP; JSONB + selective indexes plus ETL for analytics is preferred.
    - Monthly insights will be produced via ETL/data processing rather than forcing OLTP into analytics workloads (explicit intent).
    - CQRS terminology:
        - v1 can implement writer DB + read replicas / read stores as a replication/read-scaling mechanism.
        - If later you introduce distinct read models, then you adopt full CQRS patterns.
    - Async always:
        - Catalog consumes Org events for company status checks.
        - Orders/POS/Admin consume catalog.* events for UI/schema updates (local caches/projections).
