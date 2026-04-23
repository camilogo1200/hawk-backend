# 14. Assets / Attachments Service
- main objective:
    - Provide a secure, auditable mechanism to upload and reference binary assets (images/documents) without embedding blobs in domain services.
    - Enable “evidence” attachments (e.g., refund proofs) through short-lived upload authorization tokens.
    - Keep file upload flows efficient while maintaining strong request integrity for all signed JSON operations.

- main responsibilities:
    - Upload authorization:
        - issue short-lived upload_token for a specific purpose (scope)
        - validate constraints (size, content type, ownership scope)
        - enforce single-use semantics where possible
    - File ingestion:
        - accept the file upload (or later generate pre-signed object-storage URLs)
        - store or forward to storage backend (local/dev first; object storage later)
    - Asset metadata registry:
        - create asset_id and store metadata (content_type, size, checksum, created_at, actor/device attribution)
    - Access control:
        - ensure only authorized parties can create or reference assets within a company/branch context

- specifications:
    1) Separation of concerns:
       1.1 Domain services store only asset references (asset_id), never raw blobs.
       1.2 Assets service is the single owner of file upload lifecycle and storage.
    2) Upload flow (explicit agreed approach):
       2.1 Step 1: client calls `authorize upload` with a signed JSON request:
       - includes purpose (e.g., refund_evidence), expected content_type, expected max_size, optional references (sale_id/refund_id/order_id)
       2.2 Step 2: service returns:
       - upload_token (short TTL, scoped, single-use preferred)
       - upload endpoint or upload URL
       2.3 Step 3: client uploads the file using upload_token (no need to sign full multipart body).
       2.4 Step 4: service returns asset_id.
       2.5 Step 5: client references asset_id in subsequent signed JSON domain calls (e.g., Payments refund request).
    3) Token constraints (security):
       3.1 upload_token is:
       - short-lived (e.g., minutes)
       - scoped to company_id + branch_id (if branch-specific) and purpose
       - limited by size and content_type allowlist
       - single-use where possible
       3.2 upload_token must be revocable (optional in v1; recommended later).
    4) Storage backend strategy:
       4.1 v1 (local dev): store files on local filesystem volume or a simple object store container.
       4.2 future: switch to object storage (S3-compatible) with:
       - pre-signed URLs
       - server-side encryption
       - lifecycle policies (retention)
       4.3 Design must keep client contract stable while changing backend implementation.
    5) Integrity and verification:
       5.1 Record checksum (hash) on ingestion to detect corruption and support dedup later.
       5.2 Store metadata:
       - filename (optional), content_type, size_bytes, checksum, created_at
       - actor keycloak_user_id, device_id, request_id/correlation_id
    6) Org/Staff/Device enforcement (async always):
       6.1 Maintain local Org projection (company/branch ACTIVE checks).
       6.2 Maintain local Staff projection for role checks:
       - who can upload evidence (cashier) vs admin docs (admin)
       6.3 Strict branch binding:
       - device branch must match branch context for uploads where branch-specific evidence is required.
    7) Idempotency:
       7.1 Authorize upload is idempotent per (client_request_id, purpose, scope).
       7.2 Upload ingestion must handle retries safely:
       - if the same token is reused, either reject (single-use) or return same asset_id (idempotent mode), but pick one consistent policy.

- events generated on this domain:
    - assets.upload_authorized
        - specific functionality for the event:
            - Indicates an upload token was issued (metadata only, no token value).
            - related services / domains :
                - Observability, Audit/reporting, Notifications (optional).
    - assets.asset_created
        - specific functionality for the event:
            - Announces a new asset exists with asset_id and metadata.
            - related services / domains :
                - Payments (evidence references), Sales (optional), Orders (optional), Analytics/ETL.
    - assets.asset_deleted_or_expired (future)
        - specific functionality for the event:
            - Signals retention/lifecycle cleanup occurred.
            - related services / domains :
                - Compliance/audit, Domain services (to handle missing optional evidence gracefully).

- agreements on architecture:
    - Assets/Attachments is a dedicated microservice to keep blobs out of OLTP domain services.
    - Signed-request strategy is preserved:
        - JSON requests are signed end-to-end (body hash included).
        - File uploads use a separate upload token (scoped, short TTL) to avoid signing large multipart bodies.
    - Evidence handling:
        - Payments refund requests include evidence as asset_id references (explicit direction).
    - Async always:
        - Assets service consumes Org and Staff events for authorization and status checks.
    - Backend flexibility:
        - v1 can use local storage; the contract supports later object storage without changing domain services.
