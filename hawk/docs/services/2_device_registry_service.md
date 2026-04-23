# 2. Device Registry Service
- main objective:
    - Own the lifecycle of all “devices” (POS Android terminals and Admin Web browser installs) as first-class security principals.
    - Provide strong device authentication via Proof-of-Possession (PoP) using per-device asymmetric keys.
    - Issue and manage Device Session Tokens (DST) used by the Gateway to authorize requests, with rapid revocation and key rotation support.
    - Enforce controlled enrollment via owner/manager-governed bootstrap and pairing flows.
    - Support a one-time bootstrap exception where the first machine of a new organization is auto-approved as a trusted device.

- specifications:
    1) Device identity:
       1.1 Every POS install and every Admin Web browser install is treated as a separate device.
       1.2 Device has stable identifiers:
       - device_id (server-issued)
       - device_uuid (client-generated stable identifier per install/profile)
       1.3 Device is bound to exactly one branch_id (strictest policy) and thereby implicitly to one company_id.
       1.4 Device status: ACTIVE | DISABLED (minimum); DISABLED must immediately block new sessions and request validation.
    2) Key management (PoP foundation):
       2.1 Each device generates an asymmetric keypair locally.
       - POS: stored in device secure storage (e.g., Android Keystore).
       - Admin Web: stored using browser crypto storage (WebCrypto-backed key).
       2.2 Device Registry stores device public key(s) and supports rotation:
       - Maintain key_id (kid) for selecting keys.
       - Allow overlap during rotation windows (old+new valid briefly) if needed.
       2.3 Private keys never leave the device; authentication relies on signature verification (PoP).
    3) Enrollment and approval:
       3.1 If a branch has no approved device yet, its first approved device requires BranchSetupToken (owner-triggered, TTL ~15 min, single-use, revocable).
       3.1.1 For a newly created organization, the very first enrolled machine across the whole company is auto-approved and marked as the trusted bootstrap device once the owner and setup-token checks succeed.
       3.1.2 The company-level trusted-bootstrap exception is consumed only once. It does not auto-approve later first devices for other branches.
       3.2 After a branch already has an approved device, new devices for that branch use PairingCode:
       - TTL ~15 min; single-use; revocable.
       - Generated and managed under branch governance (manager-owned operations).
       3.3 Enrollment requires User JWT (Keycloak) plus the bootstrap token/pairing code as applicable.
       3.4 Enrollment output is device_id + registered public key + branch assignment.
       3.5 The trusted-bootstrap exception is one-time only; after it is consumed, branch-first enrollment still uses BranchSetupToken, and all additional devices follow the normal approval rules.
    4) Device sessions (DST issuance):
       4.1 Device Registry issues Device Session Tokens (JWT) after PoP challenge-response.
       4.2 DST TTL is configuration-driven; default envisioned as 1 hour.
       4.3 Devices must rotate sessions proactively (renew at 45–55 minutes) to avoid expirations during active use.
       4.4 DST contains:
       - device_id, branch_id, device_session_id, iat, exp, key_id (optional), and issuer/audience fields appropriate for gateway validation.
    5) Revocation semantics:
       5.1 Immediate device disable must take effect before DST expiry:
       - Gateway blocks requests for DISABLED devices even if DST still valid.
       5.2 Session revocation:
       - Device Registry can revoke specific sessions (session_id) or revoke all sessions for a device.
       - Events must propagate rapidly to Gateway caches.
    6) Gateway integration (no hot path):
       6.1 Gateway validates DST offline using Device Registry JWKS (cached).
       6.2 Gateway verifies per-request PoP signatures using device public keys cached from Device Registry events.
       6.3 No per-request synchronous call from Gateway to Device Registry (performance and resilience requirement).
    7) Security and threat model notes:
       7.1 PoP prevents “token theft reuse” (stolen DST is insufficient without the private key).
       7.2 Replay is prevented via nonce + timestamp + Redis-backed nonce store at the Gateway.
       7.3 MITM is primarily mitigated via TLS; PoP reduces impact of token theft and request tampering/replay but does not fully defeat real-time relay MITM by itself.

- events generated on this domain:
    - device.registry.device_enrollment_requested
        - specific functionality for the event:
            - Optional: emitted when a device requests enrollment (for audit/manager visibility).
            - related services / domains :
                - Notifications (optional), Staff (manager workflows), Audit/reporting.
    - device.registry.device_approved
        - specific functionality for the event:
            - Announces device is ACTIVE, branch-bound, and includes current public key material (public key / JWK) + key_id.
            - Enables Gateway warm-cache to start accepting PoP verification for that device.
            - related services / domains :
                - Gateway (cache), Audit/reporting, Observability pipelines.
    - device.registry.device_disabled
        - specific functionality for the event:
            - Immediate block signal; Gateway must reject requests from this device.
            - related services / domains :
                - Gateway (cache), all services indirectly (requests never reach them), Audit/reporting.
    - device.registry.device_branch_assigned
        - specific functionality for the event:
            - Signals device has been (re)assigned to a branch (rare; tightly controlled).
            - related services / domains :
                - Gateway (cache), Org projection consumers (for cross-check), Audit/reporting.
    - device.registry.device_key_rotated
        - specific functionality for the event:
            - Publishes new public key (and optionally deprecation window for old key), with key_id.
            - related services / domains :
                - Gateway (cache), Security/audit.
    - device.registry.device_session_revoked
        - specific functionality for the event:
            - Revokes one session_id or all sessions for a device; used to force re-auth of device session layer.
            - related services / domains :
                - Gateway (cache), Security/audit.

- agreements on architecture:
    - Every business request requires BOTH:
        - User JWT (Keycloak) and
        - Device credential via Device Session Token (DST) + PoP signature.
    - Device Registry is the issuer of DST; Gateway is only a verifier/enforcer.
    - Device PoP scheme:
        - Device signs a per-request message containing device_session_id + nonce + timestamp + method + path(+query) + body_hash (JSON requests).
        - Used nonces are stored in Redis (atomic set-if-not-exists) to support multiple gateway replicas without memory growth.
    - Uploads:
        - JSON bodies are signed as part of PoP message.
        - File uploads use a separate short-lived upload token (not signed over full multipart body).
    - Event-driven cache warming:
        - Device Registry publishes device/key updates via RabbitMQ.
        - Gateway has its own durable queue bound to device-registry events (restart-safe replay).
    - Enrollment governance:
        - First organization machine: auto-approved as the trusted bootstrap device after successful owner-authenticated setup-token enrollment.
        - First approved device for a branch with no approved device: BranchSetupToken remains the controlled enrollment boundary.
        - The company-level trusted bootstrap exception does not auto-trust later branches.
        - Subsequent devices: PairingCode (TTL ~15 min, single-use, revocable), under branch manager governance.
    - Branch restriction (strictest):
        - Device is bound to a single branch; users operate only within the branch of the device they are using.
    - Session rotation:
        - DST TTL configurable (default 1 hour).
        - Proactive renewal at 45–55 minutes is required to avoid sudden expiration mid-operation.
