# 15. Notifications Service
- main objective:
    - Centralize outbound communication (email, WhatsApp, and future channels) in a single, event-driven service.
    - Decouple domain services from third-party messaging providers and delivery concerns (retries, templates, throttling).
    - Provide auditable delivery records for operational and compliance needs.

- main responsibilities:
    - Channel delivery:
        - send emails (owner onboarding, alerts, approvals)
        - send WhatsApp messages (future)
        - support SMS/push later if needed
    - Template and content management:
        - maintain message templates per notification type (localized later)
        - handle variable substitution safely
    - Delivery lifecycle:
        - queue, send, retry with backoff, mark delivered/failed
        - provider abstraction (SMTP, email API, WhatsApp provider)
    - Audit and compliance:
        - log what was sent, to whom, when, and delivery status
        - avoid storing sensitive content when not required (store metadata + template id + variables hash)

- specifications:
    1) Invocation style:
       1.1 Preferred: event-driven (consume domain events and trigger notifications).
       1.2 Optional: command API for “send now” administrative actions (admin-only).
    2) Core notification scenarios (v1 + near-future):
       2.1 Company owner onboarding:
       - send owner onboarding guidance using a secure link or required-action flow.
       - local development may use temporary credentials for testing, but that is not the preferred long-term pattern.
       2.2 Security/admin alerts:
       - branch setup token generated (optional alert)
       - suspicious device activity (optional)
       2.3 Operational alerts:
       - refund requested (notify manager)
       - refund approved (notify cashier)
       - business day closing blocked (notify manager)
       2.4 Future:
       - order ready for delivery
       - partial/full delivery updates (if desired)
    3) Data minimization and security:
       3.1 Do not store long-lived secrets in events or logs.
       3.2 For sensitive onboarding:
       - prefer short-lived required-action or secure-link flows and forced password change
       - avoid emailing plaintext passwords outside tightly controlled local development scenarios
       3.3 Avoid leaking PII across tenants; enforce company scoping by identifiers.
    4) Idempotency and retries:
       4.1 Notifications must be idempotent per (notification_type, entity_id, recipient, version).
       4.2 Retries with exponential backoff; cap attempts; dead-letter after max retries.
       4.3 Provider outages should not block domain operations (async decoupling).
    5) Governance and access control:
       5.1 Only system/internal actors can trigger certain notification types (e.g., owner onboarding).
       5.2 Admin UI-triggered notifications require manager/admin roles.
    6) Event consumption:
       6.1 Notifications has durable queues bound to:
       - org.* events (owner onboarding, branch events)
       - payments.* events (refund workflow notifications)
       - finance.* events (closing blocked/open/close alerts)
       - device.* events (security alerts) (optional)
    7) Observability:
       7.1 Provide delivery metrics:
       - sent, delivered, failed, retry counts by channel/template
       7.2 Structured logs with correlation_id to trace originating business action.

- events generated on this domain:
    - notifications.message_requested
        - specific functionality for the event:
            - Internal record that a notification intent was created (before provider send).
            - related services / domains :
                - Audit/reporting, Observability.
    - notifications.message_sent
        - specific functionality for the event:
            - Indicates provider accepted message for delivery; includes provider_message_id.
            - related services / domains :
                - Observability, Admin reporting.
    - notifications.message_delivered (if provider supports callbacks; otherwise omit)
        - specific functionality for the event:
            - Confirms delivery success.
            - related services / domains :
                - Observability, Admin reporting.
    - notifications.message_failed
        - specific functionality for the event:
            - Indicates permanent failure after retries; includes reason codes.
            - related services / domains :
                - Admin UI alerts, Observability.

- agreements on architecture:
    - Notifications is a separate microservice to isolate third-party messaging complexity and keep domain services clean.
    - Triggering model is event-driven by default (async), so domain services do not wait on external providers.
    - Owner onboarding:
        - preferred delivery is a secure-link or required-action email flow, with forced password change on first login.
        - temporary credentials are acceptable for local development and manual testing, but should not become the default production-oriented pattern.
    - Secrets are never published on the event bus:
        - branch setup token values are not emitted in events (metadata only).
        - passwords or sensitive token values should not be in events/logs.
    - Supports future WhatsApp and additional channels without changing domain services.
