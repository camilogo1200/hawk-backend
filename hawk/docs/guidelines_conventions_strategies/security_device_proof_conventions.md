# Security & Device Proof Conventions (DST + PoP, nonce/timestamp rules)
- main objective:
    - Enforce a two-principal security model for every operation:
        1) authenticated human user (Keycloak JWT) and
        2) authenticated device (Device Session Token + Proof-of-Possession signature).
    - Prevent replay and request tampering at the gateway edge without adding a Keycloak hot path.
    - Enable immediate device/session revocation and safe operation across multiple gateway replicas.

- main responsibilities:
    - Standardize the request authentication envelope (headers, tokens, signature rules) used by POS and Admin clients.
    - Define nonce/timestamp replay defense that works in a horizontally scaled gateway.
    - Define token rotation and revocation behavior (device sessions renewed proactively; device disable blocks instantly).

- specifications:
    1) Required principals for every business request:
       1.1 User principal:
       - Authorization: Bearer <user_jwt> (Keycloak-issued)
       1.2 Device principal:
       - X-Device-Session: <dst_jwt> (Device Registry-issued)
       - X-Device-Signature: <signature> (PoP signature)
       - X-Device-Nonce: <nonce> (unique per request)
       - X-Device-Timestamp: <unix_ms or iso8601> (freshness window)
       1.3 Requests missing any required element are rejected at Gateway.
    2) Device Session Token (DST) rules:
       2.1 DST is a JWT issued by Device Registry after PoP challenge/response.
       2.2 DST TTL is configurable; default target is 1 hour.
       2.3 Clients must renew proactively (45–55 minutes) to avoid mid-use expiry.
       2.4 Gateway validates DST offline using cached JWKS (no per-request Device Registry call).
       2.5 Immediate revocation:
       - Gateway blocks devices marked DISABLED via Device Registry events even if DST not expired.
       - Gateway blocks revoked session_id via Device Registry events.
    3) Proof-of-Possession signature (PoP) rules:
       3.1 Each device holds a private key; Device Registry stores corresponding public key(s).
       3.2 Gateway verifies signatures using cached public keys (updated via RabbitMQ events).
       3.3 Signature binds request to prevent tampering:
       - include HTTP method
       - include canonical path (+ query string canonicalization if used)
       - include nonce + timestamp
       - include body hash for JSON requests
       - include device session identifier (session_id from DST) to bind signature to the session
       3.4 Key rotation:
       - PoP verification supports key_id (kid) selection.
       - Device Registry emits device_key_rotated; Gateway updates cache.
    4) Canonical request representation:
       4.1 Method: uppercase (GET/POST/PUT/DELETE).
       4.2 Path: raw path, normalized (no trailing slash ambiguity).
       4.3 Query: canonical encoding and ordering (or excluded entirely by policy, but must be consistent).
       4.4 Body hash:
       - for application/json: hash of exact bytes sent on the wire (stable serialization rules).
       - for empty body: hash of empty string/bytes per convention.
       4.5 Recommended signature input string (conceptual):
       - "<method>\n<path>\n<canonical_query>\n<timestamp>\n<nonce>\n<body_hash>\n<session_id>"
    5) Nonce and timestamp replay defense:
       5.1 Nonce requirements:
       - high entropy random string (unique per request)
       - never reused within the acceptance window
       5.2 Timestamp requirements:
       - client provides X-Device-Timestamp
       - Gateway enforces acceptable clock skew window (e.g., ±60–120 seconds; configurable)
       5.3 Storage for used nonces:
       - Gateway stores nonce keys in Redis with atomic set-if-not-exists and TTL
       - TTL must be >= timestamp acceptance window (plus safety margin)
       5.4 Multi-gateway scaling:
       - Redis nonce store ensures all gateway replicas share replay state without large memory growth.
    6) Upload flow rule (agreed):
       6.1 JSON “authorize upload” request is signed with PoP and body hash.
       6.2 Actual multipart file upload uses short-lived upload_token:
       - not signed over file bytes
       - token is scoped, TTL-limited, and single-use preferred.
    7) Authorization boundaries:
       7.1 Gateway enforces:
       - token validity (user JWT + DST)
       - PoP signature verification
       - replay prevention
       - strict branch binding using device claims (device.branch_id)
       - coarse policy checks (rate limit, circuit breaker, routing)
       7.2 Domain services enforce:
       - fine-grained authorization using local Staff projections
       - company/branch ACTIVE using local Org projections
       - business-day checks via Finance Governance projections
    8) Failure handling and error taxonomy:
       8.1 Standardize error codes for:
       - missing/invalid user JWT
       - missing/invalid DST
       - invalid signature
       - nonce replay detected
       - timestamp outside window
       - device disabled/session revoked
       8.2 Log safely:
       - log metadata only (request_id, device_id, user_id)
       - never log raw tokens or signatures
    9) Session lifecycle events:
       9.1 Device Registry emits:
       - device_approved / device_disabled
       - device_key_rotated
       - device_session_revoked
       9.2 Gateway consumes these events and updates in-memory/redis caches accordingly.

- agreements on architecture:
    - Every operation requires BOTH principals:
        - Keycloak user JWT + Device Session Token + PoP signature.
    - Gateway must not call Keycloak or Device Registry on the hot path for validation:
        - offline JWT validation with cached keys
        - device public key cache warmed via RabbitMQ events.
    - Replay prevention uses nonce+timestamp with Redis shared state to support multiple gateway replicas.
    - DST TTL is configurable; proactive rotation at 45–55 minutes is required (explicit decision).
    - Uploads use a separate upload token mechanism; JSON authorization remains signed.
    - Strict branch binding is enforced at the edge and re-validated in services where needed.
