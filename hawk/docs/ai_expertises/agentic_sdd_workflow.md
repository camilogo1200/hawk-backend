# Hawk Agentic SDD Workflow

> **Version:** 1.0
> **Date:** 2026-07-14
> **Audience:** AI agents and humans collaborating on Hawk features, fixes, refactors, reviews, and production incidents.
> **Purpose:** define the mandatory evidence-driven workflow that turns a feature specification into safe, maintainable production code. This document governs the work process; authoritative domain, architecture, client, and contract documents govern product behavior.

---

## Session Operating Contract (AI + human)

This file is usable by itself in a developer session. The current feature specification or SDD defines the requested outcome, but it never replaces repository and architecture analysis.

- **AI responsibility:** gather evidence, expose assumptions and conflicts, propose options, implement only approved/in-scope decisions, verify the result, and report residual risk honestly.
- **Human responsibility:** decide product intent, architecture exceptions, risk acceptance, rollout policy, and any unresolved choice that materially changes behavior.
- **Shared rule:** do not start implementation until the analysis gate in this document is satisfied. Do not treat generated code, a passing happy-path test, or a confident explanation as evidence of production readiness.
- **Stop condition:** pause before implementation when authoritative documents conflict, a system-of-record or invariant is unclear, an API/event contract is missing, or a high/critical security uncertainty has no safe design.

## 1. Required Profile Loading

For a normal feature session, load the smallest complete set:

1. This workflow.
2. [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) for Hawk context.
3. A domain profile when business behavior is involved. Load [oms_domain_expertise.md](oms_domain_expertise.md) for orders, deposits, production, delivery, order projections, or order-related offline sync.
4. The technology profile for every implementation stack touched.
5. The matching security review companion twice: during design and after implementation.
6. [platform_devops_expertise.md](platform_devops_expertise.md) when the change affects deployment, dependencies, topics, schemas, capacity, observability, SLOs, or failure modes.

If only one expertise file is available, its embedded **Session Operating Contract** remains mandatory and links back here for the full workflow.

## 2. Authority and Conflict Resolution

Use this precedence order:

1. Explicit human decision recorded for the current feature.
2. Accepted feature SDD and acceptance criteria.
3. Authoritative documents under `hawk/docs/refined_architecture/` and `hawk/docs/clients/`, including published API/event schemas.
4. This folder's project, domain, technology, platform, and security guidance.
5. Existing implementation and tests as evidence of current behavior, not automatic proof of intended behavior.

When sources disagree, record the exact conflict and its impact. Do not silently choose the most convenient interpretation. Update the SDD or authoritative documentation before implementing behavior that depends on the resolution.

## 3. Mandatory Workflow

### Stage 1 — Frame the specification

Produce a compact specification brief before exploring a solution:

- user/business outcome and measurable acceptance criteria;
- scope, non-goals, affected personas, and permission model;
- inputs, outputs, state transitions, invariants, and failure behavior;
- compatibility, migration, rollout, observability, and rollback expectations;
- assumptions and unresolved questions.

For a defect, add reproduction evidence, expected versus actual behavior, and the last known good boundary when known.

### Stage 2 — Inspect documentation and the repository

Read the authoritative documents cited by the loaded profiles. Then inspect the real implementation path, including adjacent components:

- entry points, use cases, domain model, ports/adapters, persistence, events, APIs, clients, jobs, configuration, and tests;
- ownership of every changed datum and invariant;
- current call/event flow and transaction boundaries;
- working-tree changes that must be preserved;
- existing conventions and reusable components.

If a component has not been implemented, state **greenfield** explicitly. Derive the design from approved contracts and architecture; do not invent compatibility with nonexistent code.

### Stage 3 — Build the solution and domain map

Before proposing edits, identify:

- bounded contexts and systems of record;
- aggregate boundaries and consistency rules;
- synchronous dependencies and asynchronous producers/consumers;
- trust boundaries, principals, tenant/branch scope, and sensitive data;
- critical path, throughput path, and operational dependencies.

Prefer domain-centered vertical slices. Domain rules belong in the domain/application core, while frameworks, transports, databases, and vendors remain replaceable adapters. Do not create cross-service shared domain models.

### Stage 4 — Produce an impact matrix

Cover direct and indirect impact:

| Area | Required analysis |
|---|---|
| Domain | invariants, state transitions, authorization, idempotency, ordering |
| Contracts | endpoints, schemas, events, compatibility, consumers, generated clients |
| Data | schema/index/migration, ownership, retention, PII, reconciliation |
| Runtime | dependencies, retries/timeouts, backpressure, failure and recovery |
| Clients | UI states, offline behavior, conflict display, accessibility |
| Operations | SLOs, telemetry, alerting, rollout, rollback, support runbook |
| Tests | changed behavior, negative paths, concurrency, integration, performance |

Name affected files/components when they exist. Separate confirmed facts from inferences.

### Stage 5 — Security, privacy, and abuse analysis

Run a design-time security preflight before coding:

1. Identify assets, actors, entry points, trust boundaries, and attacker goals.
2. Test the design against OWASP Top 10:2025, OWASP API Security Top 10:2023 for APIs, ASVS 5.0.0 controls for web/API verification, and MASVS/MASTG for Android.
3. Cover authentication, object/function/property-level authorization, tenant/branch isolation, input/output validation, injection, SSRF, unsafe deserialization, file/CSV handling, secrets, cryptography, logging, supply chain, and exceptional-condition handling.
4. For money/order flows, add fraud, replay, duplicate, reordering, stale projection, approval bypass, refund/override abuse, and offline fabrication cases.
5. For PII, record purpose, consent/legal basis, minimization, retention, export, anonymization, and log/event exposure.

Maintain a **security uncertainty register**: uncertainty, plausible exploit/failure, severity, evidence needed, owner, and disposition. High/critical unknowns block implementation or release; absence of evidence is not a security conclusion.

### Stage 6 — Define the performance and reliability envelope

For any production path, define relevant targets before optimizing:

- expected and peak requests/events/operations per second;
- payload and dataset sizes, concurrency, and branch/tenant skew;
- p50/p95/p99 latency or UI responsiveness target;
- memory/CPU/connection/thread/goroutine budgets;
- ordering, retry, timeout, backpressure, overload, and recovery behavior;
- offline reconnect burst and projection-lag tolerance where applicable.

Use measurement, representative data, and profiling. Reject unbounded concurrency, unbounded reads, retry storms, N+1 access, synchronous fan-out on critical paths, and caches without correctness/invalidations defined.

### Stage 7 — Pass the analysis/readiness gate

Implementation may begin only when the session records:

- specification brief and acceptance criteria;
- relevant documents and inspected components;
- proposed design and alternatives considered;
- impact matrix;
- security/privacy analysis and resolved blocking uncertainties;
- performance/reliability envelope;
- test strategy, migration/rollout/rollback plan, and human decisions required.

The human must explicitly decide any material unresolved product, architecture, compliance, or risk trade-off. Routine implementation details within an approved design do not require repeated approval.

### Stage 8 — Implement a coherent vertical slice

- Keep changes minimal but complete across domain, contracts, adapters, tests, telemetry, and documentation.
- Preserve dependency direction and make invalid states difficult or impossible to construct.
- Validate at trust boundaries; enforce authorization and tenancy at the service/data boundary, not only in UI/gateway code.
- Make commands and event consumers idempotent; make retries safe; protect invariants with the correct transaction/concurrency mechanism.
- Use clear names, small cohesive units, explicit errors, immutable value objects where useful, and comments only for non-obvious intent.
- Avoid speculative abstractions, duplicated business rules, framework leakage into the domain, hidden global state, and broad unrelated cleanup.

### Stage 9 — Verify in layers

Verification is proportional to risk and includes applicable evidence:

1. formatting, static analysis, architecture/dependency rules;
2. unit and property tests for domain invariants;
3. integration/contract tests with real infrastructure boundaries;
4. negative security, authorization, tenancy, replay, and malformed-input tests;
5. concurrency, ordering, duplicate, and failure-recovery tests;
6. end-to-end or client journey tests;
7. performance/load/soak evidence for hot or high-throughput paths;
8. migration, compatibility, observability, rollout, and rollback checks;
9. post-implementation pass with the matching security companion.

Never claim a check passed when it was not run. Report the exact blocker and the remaining validation required.

### Stage 10 — Hand off evidence

Return a concise implementation record:

- outcome and behavior changed;
- files/components and contracts changed;
- decisions and assumptions;
- tests/checks run with results;
- security and performance evidence;
- migration/deployment/rollback notes;
- residual risks, deferred work, and documentation drift found.

## 4. Review and Incident Variants

- **Review-only session:** perform Stages 1–7 and 9 against the proposed/current change; produce severity-ranked findings with exact evidence. Do not modify code unless requested.
- **Incident session:** stabilize safely first, preserve evidence, state temporary mitigations, then run the same analysis for the permanent fix. Emergency pressure does not authorize bypassing tenancy, money, audit, or authentication invariants.
- **Refactor session:** prove observable behavior and contracts remain stable; define the architecture or performance debt being removed and the characterization tests protecting the change.

## 5. Universal Definition of Done

- [ ] Accepted behavior is traceable from SDD criteria to implementation and tests.
- [ ] Domain ownership, invariants, and Clean Architecture dependency direction remain explicit.
- [ ] APIs/events/data migrations are compatible, documented, and tested with consumers.
- [ ] Security companion completed at design time and after implementation; blocking findings resolved.
- [ ] Performance and failure behavior meet the declared envelope with evidence appropriate to risk.
- [ ] Production telemetry distinguishes success, expected business rejection, dependency failure, and security-relevant rejection.
- [ ] Rollout, rollback, and reconciliation paths exist for stateful changes.
- [ ] Verification results and anything not verified are reported accurately.

