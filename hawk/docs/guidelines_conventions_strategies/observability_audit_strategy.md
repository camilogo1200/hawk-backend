# Observability & Audit Strategy (Datadog primary + optional LGTM/ELK)
- main objective:
    - Provide end-to-end visibility and fast incident response across a distributed, event-driven microservices system.
    - Ensure strong, immutable auditability for sensitive operations (finance, device security, governance) without creating a centralized audit dependency in v1.
    - Standardize telemetry so cross-service investigations are reliable (same IDs, same fields, same conventions).

- main responsibilities:
    - Observability (SRE/engineering view):
        - centralized logs, metrics, and traces across Gateway and all services
        - queue/bus visibility (RabbitMQ throughput, lag, DLQs)
        - SLO-oriented dashboards (latency, errors, saturation)
    - Audit (governance/compliance view):
        - per-service append-only audit tables (source of truth)
        - consistent audit fields across services (actor/device/branch/day/event/request)
        - audit-friendly event metadata (event_id, causation_id, correlation_id)
    - Security hygiene:
        - prevent secrets from leaking into logs/events
        - redact sensitive fields and minimize PII

- specifications:
    1) Global telemetry standards (mandatory across all services):
       1.1 Correlation identifiers:
       - request_id: created at Gateway for all inbound HTTP requests; propagated to downstream services.
       - correlation_id: ties together multi-step workflows and related events.
       - causation_id: points to the triggering command/event (event causality chain).
       1.2 Identity context (always included where applicable):
       - company_id, branch_id
       - branch_financial_day_id (when relevant for finance operations)
       - keycloak_user_id (actor)
       - device_id and device_session_id (or session_id)
       1.3 Message context for event-driven flows:
       - event_id (unique)
       - event_type, schema_version
       - produced_at (event time)
       - consumer_group/service_name (for processing attribution)
    2) Logging (centralized):
       2.1 Use structured logs (JSON) everywhere.
       2.2 Required log fields:
       - level, service, environment
       - request_id/correlation_id/causation_id
       - company_id/branch_id (when known)
       - actor keycloak_user_id (when known)
       - device_id (when known)
       - error_code (standardized) and error_message (sanitized)
       2.3 Redaction policy:
       - never log secrets (tokens, pairing codes, setup tokens, passwords)
       - redact personal/sensitive values; store references/ids instead
    3) Tracing (distributed):
       3.1 Propagate trace context from Gateway to services.
       3.2 Create spans for:
       - HTTP request handling
       - DB operations (coarse-grained)
       - RabbitMQ publish/consume (with event_id tags)
       3.3 Tracing must link:
       - request_id ↔ event_id (publish) ↔ event_id (consume) to reconstruct flow.
    4) Metrics:
       4.1 Standard RED metrics per HTTP endpoint:
       - rate, errors, duration
       4.2 Queue metrics:
       - publish rate, consume rate, queue depth, consumer lag, DLQ depth
       4.3 Domain health metrics:
       - auth failures, rate-limit hits, circuit-breaker opens
       - payments success/failure rate (counts only, not sensitive payloads)
       - ledger posting failures
       - ETL pipeline lag
    5) Alerting principles:
       5.1 Alert on symptoms that impact users:
       - gateway error rate spikes
       - payment/refund execution failure spikes
       - ledger posting failure spikes
       - finance day open/close failures
       5.2 Alert on pipeline integrity:
       - queue backlog growth beyond threshold
       - DLQ non-zero sustained
       - ETL lag above threshold
    6) Audit strategy (v1 decision):
       6.1 Each domain service owns an append-only audit table:
       - immutable inserts only; no updates (except controlled “append correction” patterns)
       6.2 Audit record required for:
       - all command mutations (state changes, creations, approvals, closures)
       - security-sensitive actions (device disable/key rotate/session revoke)
       - finance governance actions (day open/close, account activation)
       - refunds approvals and executions
       6.3 Audit record minimum fields:
       - audit_id, occurred_at
       - action_type (domain-specific)
       - entity_type + entity_id
       - actor keycloak_user_id
       - device_id
       - company_id, branch_id
       - branch_financial_day_id (when applicable)
       - request_id/correlation_id/causation_id
       - reason_code/notes (when applicable)
       6.4 Centralized audit store is explicitly NOT required in v1:
       - investigations rely on centralized logs/traces/metrics + per-service audit tables.
    7) Datadog vs LGTM vs ELK positioning:
       7.1 Datadog is the preferred industry-aligned default (APM + logs + metrics + dashboards).
       7.2 LGTM is an acceptable alternative/secondary option where cost/control is preferred.
       7.3 ELK is optional and only introduced if a clear need emerges, such as:
       - long retention/search requirements beyond the chosen observability stack
       - heavy log search workflows requiring dedicated indexing
       - compliance-driven log archiving patterns
    8) Local-first development (v1):
       8.1 Docker-compose provides local observability placeholders (optional):
       - minimal log collection and basic dashboards if desired
       8.2 Production-grade stack is mounted later after more services exist (explicit plan).

- events generated on this domain:
    - (Observability/Audit is cross-cutting and generally should not emit business events.)
    - observability.alert_raised (optional internal signal)
        - specific functionality for the event:
            - signals alert conditions (queue lag, DLQ growth, etc.) if event-driven alerting is desired.
            - related services / domains :
                - Notifications (manager/admin alerts), On-call workflows.

- agreements on architecture:
    - V1 audit approach is:
        - per-service append-only audit tables (source of truth)
        - centralized logs/traces/metrics for investigations (Datadog preferred; LGTM optional)
    - No centralized audit store dependency in v1 to keep command path simple and resilient.
    - Strict redaction and “no secrets in logs/events” is mandatory:
        - setup tokens, pairing codes, JWTs, device session tokens are never logged.
    - Uniform correlation fields are mandatory to make distributed debugging and finance traceability feasible.
