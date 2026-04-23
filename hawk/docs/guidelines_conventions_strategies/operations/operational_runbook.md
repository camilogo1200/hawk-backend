# Operational Runbooks & Day-2 Operations
(Architecture Explainer with Practical Standards)

## Main objective
- Provide clear, repeatable procedures for operating the platform under real conditions:
    - queue backlogs, DLQ growth, partial outages, mixed-version deployments
    - payment/refund safety incidents
    - device/session revocation and security anomalies
- Enable fast investigations using a consistent correlation model:
    - request_id, correlation_id, causation_id, event_id
- Define “safe reprocessing” rules so replaying events does not corrupt state.

## Operational principles (guiding rules)
- **Prefer containment over heroics**:
    - stop the bleeding (rate limit, circuit break, pause consumers) before deep debugging
- **Always preserve evidence**:
    - do not delete DLQ messages or logs until root cause is understood
- **Replay is a tool, not a default**:
    - replay only when idempotency and invariants guarantee safety
- **Fail-closed for finance/security**:
    - when in doubt, block execution paths that move money or bypass device proof

---

# 1) Core operational signals (what to watch first)

## 1.1 Platform “golden signals” (MUST dashboards)
- Gateway:
    - request rate, error rate, latency p95/p99
    - rate-limit hits, circuit breaker opens
    - auth failures (JWT/DST/signature/nonce replay)
- RabbitMQ:
    - queue depth and lag per service queue
    - consumer throughput (msgs/s)
    - DLQ depth and rate of DLQ growth
- Databases (per service):
    - connection pool saturation
    - slow query counts
    - CPU / IO utilization
- Keycloak (auth boundary):
    - login/refresh error rates (not hot path, but user impact)
- Finance-critical:
    - payments failures/spikes
    - refunds pending approvals backlog
    - ledger posting failures backlog

## 1.2 Alert routing (SHOULD)
- “Customer-facing” alerts (POS degraded):
    - gateway p99 latency high, gateway 5xx spike
- “Integrity-risk” alerts:
    - payments success but ledger missing, or repeated ledger failures
    - finance governance inconsistency (transactions without business_day_id)
- “Operational-debt” alerts:
    - DLQ growth, backlog rising for sustained window

---

# 2) DLQ Handling Runbook (triage → fix → replay)

## 2.1 What DLQ means in this architecture
A message reached DLQ because:
- the consumer failed after bounded retries, or
- the message is poison (bad data, incompatible schema), or
- a dependency outage persisted beyond retry budget

DLQ is expected to exist. The goal is to keep it small and actionable.

## 2.2 DLQ triage checklist (MUST)
For a DLQ message:
1) Identify:
    - event_type, schema_version
    - event_id
    - correlation_id and causation_id
    - producer_service and produced_at
2) Classify the failure:
    - transient dependency failure (DB/RabbitMQ/outage)
    - code bug (panic, validation failure)
    - data/invariant violation (unexpected state)
    - schema mismatch (consumer not compatible)
3) Determine safety:
    - Is the handler idempotent for this event_type?
    - Would reprocessing violate invariants (e.g., double-post ledger)?
4) Decide action:
    - replay after fix
    - park (manual resolution)
    - compensate (emit corrective event / manual admin action)
    - drop (only if proven safe and recorded)

## 2.3 Common DLQ root causes and responses
- Consumer deployed behind producer schema_version:
    - deploy consumer fix first (N/N-1 compatibility), then replay
- Projection table unique constraint errors:
    - fix dedupe logic; ensure event_id uniqueness is enforced
- State machine violation:
    - verify ordering/version rules; add version checks; possibly emit compensating events
- External provider down (notifications, Keycloak refresh):
    - keep DLQ small; increase retry budget only if safe; replay once provider stable

## 2.4 Replay procedure (MUST steps)
1) Freeze changes:
    - if necessary, pause the consumer for that queue to stop DLQ growth
2) Fix root cause:
    - code fix, migration, config change, or dependency recovery
3) Verify idempotency:
    - ensure event_id dedupe works
    - ensure any side effects are upserts, not inserts-only
4) Replay with bounds:
    - replay a small batch first (canary replay)
    - monitor error rate and side effects
5) Full replay:
    - continue in batches; watch DB load and queue lag
6) Close out:
    - record incident notes and permanent prevention action

## 2.5 “When NOT to replay” (MUST caution cases)
- Events that trigger irreversible external actions without idempotency protections:
    - payment execution
- Events that represent “one-time approvals” unless approval state is checked idempotently
  In these cases:
- prefer manual intervention + compensating actions

---

# 3) Backlog / Lag Runbook (queue depth rising)

## 3.1 Triage steps (MUST)
1) Identify affected queue(s):
    - which service consumer is lagging
2) Check consumer health:
    - are pods/instances healthy?
    - are they crash-looping?
3) Check downstream dependencies:
    - DB saturation? connection pool exhaustion?
    - slow queries?
4) Check message characteristics:
    - large payloads?
    - a specific event_type dominating backlog?
5) Apply containment:
    - reduce inflow (rate limits, breaker)
    - scale consumers carefully (avoid DB meltdown)

## 3.2 Scaling and throttling guidance
- If DB is healthy:
    - scale consumer instances horizontally
    - increase concurrency modestly
- If DB is saturated:
    - do NOT scale consumers aggressively
    - reduce concurrency; fix DB bottleneck first
- Always maintain prefetch limits to prevent memory blowups.

---

# 4) Incident Playbooks (common scenarios)

## 4.1 Gateway degradation incident
Symptoms:
- rising 5xx/429
- circuit breakers opening
- latency spikes

Actions:
1) Check if a single upstream is failing:
    - breaker metrics indicate which service
2) Contain:
    - keep breaker open; shed load with rate limiting
3) Validate auth subsystem:
    - spikes in auth failures may indicate clock skew or nonce store issues
4) Communicate:
    - POS vs Admin impact classification
5) Root cause:
    - upstream health, DB saturation, deployment regression

## 4.2 “Payments recorded but ledger missing” (integrity-risk)
Symptoms:
- payments.payment_succeeded exists
- ledger entries not posted (ledger consumer lag/DLQ)

Actions (fail-safe):
1) Freeze refund execution paths until consistency is restored (if needed)
2) Identify the correlation_id:
    - trace payment → ledger consumption
3) Inspect ledger queue/DLQ:
    - find failures by event_id
4) Fix and replay:
    - ledger consumer must be idempotent
5) Reconcile:
    - ensure each payment has exactly one journal posting

## 4.3 “Business day gating broken” (transactions without BranchFinancialDay)
Symptoms:
- transactions created with missing business_day_id
- governance rules not applied

Actions:
1) Fail-closed immediately for new commands:
    - services reject commands without a valid/open business day projection
2) Investigate projection freshness:
    - did finance.* events stop flowing?
    - did consumer fail?
3) Backfill:
    - identify affected transactions; attach business_day_id via controlled admin repair tools (later)
4) Prevent:
    - enforce service-level invariant: “no business_day_id, no commit” for gated operations

## 4.4 Security anomaly: nonce replay spike / signature failures
Symptoms:
- sudden rise in NONCE_REPLAY or SIGNATURE_INVALID

Actions:
1) Contain:
    - lock down suspicious device_id/user_id via gateway policy
2) Validate clocks:
    - check timestamp skew window and NTP/clock drift
3) Validate Redis nonce store:
    - connectivity, eviction, TTL correctness
4) Investigate:
    - find correlation_id patterns and source IPs (if logged safely)
5) Remediate:
    - rotate device keys / revoke device session via Device Registry events

---

# 5) How to debug a workflow end-to-end (correlation model)

## 5.1 The mental model
- A client request enters through Gateway:
    - gateway assigns request_id (and/or correlation_id)
- The first domain write emits an event:
    - event_id created by producer
    - correlation_id propagated into event
    - causation_id references the triggering request_id (or prior event_id)
- Downstream consumers process:
    - they log event_id + correlation_id
    - they generate new events with the same correlation_id and new causation_id

## 5.2 Practical debugging steps (MUST)
1) Start with the symptom:
    - error seen by client OR missing outcome (e.g., ledger missing)
2) Get request_id from gateway logs:
    - find the request entry and upstream route
3) Extract correlation_id:
    - usually same as request correlation for that workflow
4) Find the first domain event:
    - search logs/traces by correlation_id
    - identify event_id and event_type
5) Walk the chain:
    - for each consuming service:
        - find logs: “received event_id”
        - find audit record for the state mutation
        - find produced downstream events (new event_id) with same correlation_id
6) If chain breaks:
    - look for the event in RabbitMQ backlog or DLQ
    - confirm consumer health and schema compatibility

## 5.3 Where the “truth” lives
- Logs/traces: fast investigation (time-bounded retention)
- Audit tables: durable proof and long-term traceability
- Analytics: aggregated behavior, not transactional truth

---

# 6) Safe replay and repair strategy (when data is wrong)

## 6.1 Replay safety contract
Replay is safe if:
- consumers are idempotent by event_id
- side effects are deterministic upserts
- invariants prevent double-posting money movements
- external side effects are guarded (idempotency keys / state checks)

## 6.2 Repair tools (future, but design now)
You will eventually want admin-only “repair” capabilities:
- re-drive projections from a known snapshot
- reprocess a bounded event_id range
- reconcile ledger postings vs payments

These tools should:
- require manager/owner approval (for finance)
- be audited (append-only)
- run in controlled batches

---

## Agreements on architecture (operations view)
- DLQ exists by design; it is handled via a repeatable triage → fix → replay loop.
- Every event is traceable via event_id + correlation_id + causation_id.
- Audit tables are durable governance truth; logs/traces are investigatory tools.
- Finance and security incidents default to containment and fail-closed behavior.
- Replay is permitted only under proven idempotency and invariant safety.
