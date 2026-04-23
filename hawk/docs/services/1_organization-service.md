
# 1. Organization Service
- main objective:
    - Own the tenant boundary (Company) and operational units (Branch) as first-class lifecycle entities.
    - Provide auditable governance over branch lifecycle changes and bootstrap operations.
    - Enable secure bootstrapping of the first device per branch (without creating “device-less admin loopholes”).
    - Define the organization bootstrap exception in which the very first machine enrolled for a newly created organization becomes the initial trusted device.

- specifications:
    1) Owns Company:
       1.1 Company creation is initiated by Super Admin (platform-level capability).
       1.2 Company Owner onboarding: owner account is provisioned in IAM with a temporary credential or required action and forced password change on first login. Prefer a secure link or required-action flow over emailing plaintext passwords when feasible.
       1.3 Company status model: at least ACTIVE/SUSPENDED (exact states can be refined), and must be emitted to other services.
    2) Owns Branch:
       2.1 Branch belongs to exactly one Company.
       2.2 Branch status model: at least ACTIVE/SUSPENDED, and must be emitted to other services.
       2.3 Branch audit is append-only (who/when/from which device/request).
    3) Branch bootstrap token:
       3.1 BranchSetupToken is generated ONLY when the Company Owner clicks “Generate first device setup token” in Admin UI (on-demand).
       3.2 TTL ~15 minutes; single-use; revocable.
       3.3 Scope is minimal: used only to enroll the first approved device for a branch that does not already have an approved device (via Device Registry).
       3.4 Future iteration: delivery via email is allowed later, but v1 uses the HQ/Super Admin console and owner UI flow.
       3.5 Secret handling: token value is never published on the event bus; only metadata events are allowed.
       3.6 Bootstrap trust rule:
       - the very first machine enrolled for a newly created organization is auto-granted trusted-device status during bootstrap.
       - this rule exists only to break the initial device-registration deadlock.
       - this company-level exception is consumed once and only once.
       - after the first trusted bootstrap machine exists, the first device for any later new branch may still use BranchSetupToken, but it is not auto-trusted by the one-time company bootstrap exception.
       - after a branch already has an approved device, all additional devices for that branch follow the normal pairing governance flow.
    4) No hot-path dependency:
       4.1 Other services MUST NOT call Org synchronously for every request.
       4.2 Other services keep a local Org projection (company/branch status) fed by Org events.
    5) Audit requirements:
       5.1 Every mutating Org command must capture: company_id, branch_id (if applicable), keycloak_user_id, device_id, request_id/correlation_id.
       5.2 Audit log must be queryable for compliance and operational investigation.

- events generated on this domain:
    - org.company.created
        - specific functionality for the event:
            - Announces the canonical tenant exists; consumers create local projections.
            - related services / domains:
                - Staff, Customer, Device Registry, Sales, Payments, Cash Mgmt, Ledger, Orders, Delivery, Manufacturing, Gateway (routing/policy awareness only if needed).
    - org.company.status_changed
        - specific functionality for the event:
            - Communicates ACTIVE/SUSPENDED transitions; consumers enforce fail-closed where appropriate.
            - related services / domains:
                - All domain services (authorization gate), especially finance-related services.
    - org.branch.created
        - specific functionality for the event:
            - Announces a new operational unit exists; enables branch projections and branch-level configuration.
            - related services / domains:
                - Staff (assignments), Device Registry (device↔branch binding), Finance services (business-day gating), Orders/Delivery/Manufacturing.
    - org.branch.status_changed
        - specific functionality for the event:
            - Communicates ACTIVE/SUSPENDED transitions; consumers deny operations for inactive branches.
            - related services / domains:
                - All domain services; strongest enforcement in Payments/Cash/Ledger and device operations.
    - org.branch.setup_token_issued (metadata only)
        - specific functionality for the event:
            - Indicates a bootstrap token exists (without revealing it) for audit/monitoring.
            - related services / domains:
                - Device Registry (optional awareness), Notifications (future), Audit/reporting.
    - org.branch.setup_token_revoked (metadata only)
        - specific functionality for the event:
            - Indicates the bootstrap token is no longer valid; prevents late enrollments.
            - related services / domains:
                - Device Registry, Audit/reporting.

- agreements on architecture:
    - Organization is a separate microservice (explicit decision) due to onboarding flows, bootstrap tokens, and branch audit needs.
    - The Gateway does NOT own Org state; all domain services enforce Org ACTIVE checks via async projections (event-driven, “async always”).
    - BranchSetupToken:
        - Owner-only, on-demand generation.
        - TTL ~15 minutes; single-use; revocable.
        - Used only for first-device enrollment (bootstrap boundary).
    - Trusted bootstrap device rule:
        - The first machine ever enrolled for the organization is granted trusted-device status automatically.
        - This is a one-time bootstrap exception, not the general enrollment policy.
    - Company owner onboarding:
        - Owner receives a temporary credential or required-action flow and must change the password on first login.
        - Notifications can deliver onboarding email or secure-link guidance; v1 can keep delivery minimal or local-dev oriented.
    - Strong audit is required for branch/company lifecycle changes, including device_id attribution.
