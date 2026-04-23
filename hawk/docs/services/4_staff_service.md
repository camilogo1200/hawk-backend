# 4. Staff Service
- main objective:
    - Own the business representation of staff (employees) and their operational permissions by branch.
    - Provide authoritative branch-level assignments and roles for access control decisions across the platform.
    - Complement IAM (Keycloak) by storing organization-specific identity relationships and enforcing governance rules.

- main responsibilities:
    - Employee lifecycle (business entity):
        - create/update/suspend/terminate employees for a company
        - maintain link to IAM identity (keycloak_user_id)
    - Branch assignments (many-to-many):
        - assign employees to one or multiple branches
        - define roles per branch (CASHIER, MANAGER, etc.)
        - activate/deactivate assignments
    - Authorization reference:
        - provide facts used by domain services to authorize operations (via local projections or query endpoints)
    - Governance:
        - ensure only appropriate roles can perform branch-admin operations (e.g., branch manager actions)
    - Audit:
        - append-only audit of staff changes (who changed what, from which device)

- specifications:
    1) Data ownership and scope:
       1.1 Employee is scoped to exactly one company_id.
       1.2 Employee may have active assignments to multiple branches within the same company_id.
       1.3 Staff service is the source of truth for:
       - employee status (ACTIVE/SUSPENDED/TERMINATED)
       - branch assignments and branch roles
    2) Relationship to IAM (Keycloak):
       2.1 Keycloak is the source of truth for authentication (credentials, login, tokens).
       2.2 Staff maintains linkage:
       - employee.keycloak_user_id (subject / user identifier)
       2.3 “Register employee” workflow:
       - manager creates employee record + associated IAM user
        - IAM user is created with a temporary credential or required action
       - first login requires password change (forced by IAM required action)
       2.4 Staff does not replicate password logic; it orchestrates provisioning and stores business attributes.
    3) Branch-level roles:
       3.1 Roles are defined per branch assignment.
       3.2 Branch manager role is required for:
       - opening/closing branch financial day (finance governance)
       - approving funding accounts and payment methods (finance governance)
       - generating pairing codes (post-bootstrap device enrollment)
       - approving refunds (manager approval policy)
       3.3 Cashier role is required for:
       - operating POS within the device’s branch
       - opening/closing their own cash drawer session
       - initiating refund requests and executing approved refunds
    4) Branch/company status enforcement:
       4.1 Staff service consumes Org events and maintains a local projection of company/branch status (async always).
       4.2 Staff enforces that employees/assignments cannot be activated for suspended companies/branches (fail-closed on unknown).
    5) Query and caching strategy:
       5.1 Domain services should not call Staff synchronously on every request.
       5.2 Preferred pattern:
       - Staff publishes employee/assignment events
       - each service maintains a local staff projection for enforcement (especially for write paths)
       5.3 Staff may still expose query endpoints for administrative screens and debugging.
    6) Audit requirements:
       6.1 Capture: company_id, employee_id, branch_id (if relevant), keycloak_user_id (actor), device_id, request_id.
       6.2 Append-only staff audit log is required for compliance and incident response.

- events generated on this domain:
    - staff.employee_created
        - specific functionality for the event:
            - Announces a new employee exists and is linked to a keycloak_user_id.
            - related services / domains :
                - Sales/Payments/Cash (authorizing actors), Orders/Manufacturing/Delivery (operator attribution), Gateway (optional analytics).
    - staff.employee_status_changed
        - specific functionality for the event:
            - Communicates ACTIVE/SUSPENDED/TERMINATED transitions; consumers should fail-closed for non-active.
            - related services / domains :
                - All domain services enforcing “who can do operations,” especially finance services and Device Registry (enrollment permissions).
    - staff.branch_assignment_added
        - specific functionality for the event:
            - Communicates employee assigned to branch with roles.
            - related services / domains :
                - Finance services (manager/cashier authorization), Orders domain (operators), Device Registry (pairing code governance).
    - staff.branch_assignment_updated
        - specific functionality for the event:
            - Role changes or assignment status changes.
            - related services / domains :
                - Same as above; consumers update local projections.
    - staff.branch_assignment_removed
        - specific functionality for the event:
            - Removes branch access; consumers must deny subsequent operations for that branch.
            - related services / domains :
                - All operational services; critical for strict branch authorization.
    - staff.employee_audit_recorded (optional)
        - specific functionality for the event:
            - Externalizes audit signals if needed for centralized compliance reporting.
            - related services / domains :
                - Audit/reporting, Observability.

- agreements on architecture:
    - Staff is a separate microservice owning employee business identity and branch-level roles.
    - Employees can be assigned to multiple branches (explicit decision).
    - Customers are NOT staff; they are a separate company-scoped domain (Customer service).
    - Authorization boundary:
        - Every request carries user identity (Keycloak) and device identity (Device Registry).
        - Strict branch rule: user can operate only within the device’s registered branch.
        - Staff branch assignment is still required to allow operations within that branch.
    - Async always:
        - Staff consumes Org events for local company/branch status projection.
        - Other services consume Staff events for local staff/assignment projection (avoid hot-path synchronous calls).
    - Employee onboarding:
        - Manager creates employee account; temporary credential or required-action flow; password must change on first login.
        - Notifications will later deliver onboarding messages; v1 can keep it minimal.
    - Governance alignment:
        - Branch managers approve branch admin actions (finance day open/close, funding accounts, pairing codes, refunds approval).
        - Cashiers operate drawers and execute approved refunds.
