# AI Expertise Profiles

> **Purpose:** session-ready, project-bound guidance for AI agents and humans developing Hawk. Each document can be loaded independently; together they combine Spec-Driven Development, domain-centered/Clean Architecture, technology best practices, security, performance, verification, and human judgment.

## Session Operating Contract (AI + human)

When this index is the only loaded document, use the load order below before changing code. Analyze the accepted SDD, authoritative documentation, current implementation, component/domain ownership, change impact, security/privacy, production performance/failure behavior, tests, rollout, and rollback. The AI provides evidence and options; humans decide unresolved product, architecture, risk, and rollout choices. Do not implement through conflicting sources, missing contracts, unclear invariants, or unresolved high/critical security uncertainty.

## Mandatory session load order

1. Load [agentic_sdd_workflow.md](agentic_sdd_workflow.md) — the evidence-driven analysis, implementation, verification, and handoff process.
2. Load [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) — business context, ownership, invariants, and end-to-end flows.
3. Load the relevant domain profile. [oms_domain_expertise.md](oms_domain_expertise.md) is mandatory for orders, deposits/installments, production, delivery, order projections, and order-related offline sync.
4. Load the technology profile for every stack being changed.
5. Load the matching security companion **during design** and run it again **after implementation**.
6. Add the platform profile when the change affects contracts, events, data, deployment, dependencies, capacity, reliability, observability, or rollout.

When a developer session can load only one document, use that file's **Session Operating Contract (AI + human)**. It requires documentation/repository analysis before editing and links back to the full workflow. Expertise guidance complements but never overrides the feature SDD or authoritative `hawk/docs/refined_architecture/*`, `hawk/docs/clients/*`, and published contracts.

## Human judgment and AI responsibility

- The AI gathers evidence, distinguishes facts from assumptions, exposes conflicts and risks, proposes options, implements the approved/in-scope design, and reports verification honestly.
- Humans decide unresolved product behavior, architecture exceptions, compliance/risk acceptance, rollout policy, and trade-offs that materially change the solution.
- Implementation stops when authoritative sources conflict, ownership/invariants are unclear, required API/event contracts are missing, or a high/critical security uncertainty is unresolved.
- A feature is not done because code exists. The SDD acceptance criteria, architecture, security, performance, operations, and verification evidence are cumulative merge gates.

## Workflow and domain profiles

| File | Role | Covers |
|---|---|---|
| [agentic_sdd_workflow.md](agentic_sdd_workflow.md) | AI–human delivery workflow | SDD framing, solution analysis, impact/security/performance gates, implementation, verification, evidence handoff |
| [project_overview_rules_and_workflow.md](project_overview_rules_and_workflow.md) | Hawk context | Business/domain overview, service ownership, workflows, invariants, authoritative source index |
| [oms_domain_expertise.md](oms_domain_expertise.md) | OMS domain engineer | Order lifecycle, identity protocol, payment balance, production, delivery, events/projections, offline conflicts, reconciliation |

## Technology profiles

| File | Role | Covers |
|---|---|---|
| [golang_backend_expertise.md](golang_backend_expertise.md) | Go backend engineer | Customer, Notifications, Event Archiver, sync transport; pgx/RLS, Kafka, object storage, performance |
| [java_backend_expertise.md](java_backend_expertise.md) | Java/Spring backend engineer | Identity, Commerce, Finance, Fulfillment; DDD/hexagonal, persistence, sagas, virtual threads, high throughput |
| [react_frontend_expertise.md](react_frontend_expertise.md) | React frontend engineer — recommended web default | React/TypeScript, TanStack stack, feature architecture, OMS/CRM/finance UI, performance and testing |
| [angular_frontend_expertise.md](angular_frontend_expertise.md) | Angular frontend engineer — evaluated alternative | Angular standalone/signals architecture for the same web scope |
| [android_pos_expertise.md](android_pos_expertise.md) | Android POS engineer | Offline-first Compose/Room, durable operation queue, provisional IDs, device trust, money flows, chaos testing |
| [platform_devops_expertise.md](platform_devops_expertise.md) | Platform & DevOps engineer | CI/CD, Kubernetes/Compose, Kafka/Postgres/Keycloak, SLOs, capacity, observability, supply chain, DR |
| [security_expertise.md](security_expertise.md) | Security engineer | Threat modeling, identity/device trust, tenancy, PII/privacy, secure SDLC, current OWASP verification baselines |

> **Web stack rule:** React and Angular are mutually exclusive alternatives for both web applications. Select and record one; do not mix them by application or feature.
>
> **Layering rule:** domain, stack, security, and platform Definition-of-Done items are cumulative.

## Security review companions

Companions have two required modes:

1. **Design-time preflight:** identify abuse cases, unsafe assumptions, required controls/tests, and blocking uncertainty before code is written.
2. **Post-implementation audit:** inspect the diff and runtime path, run verification, and report evidence with `SEVERITY | file:line | class | risk | fix`.

| Companion | Reviews |
|---|---|
| [golang_backend_security_review.md](golang_backend_security_review.md) | Go: auth/RLS, SQLi/SSRF/path traversal, PII, Kafka/object storage, dependency risk |
| [java_backend_security_review.md](java_backend_security_review.md) | Java/Spring: money/authz, BOLA, deserialization, mass assignment, actuator and persistence risk |
| [react_frontend_security_review.md](react_frontend_security_review.md) | React: XSS/Trusted Types/CSP, browser auth, CSV, dependencies, privileged OMS/CRM flows |
| [angular_frontend_security_review.md](angular_frontend_security_review.md) | Angular: sanitizer/DOM escape hatches, browser auth, CSP, CSV, dependencies |
| [android_pos_security_review.md](android_pos_security_review.md) | POS: MASVS/MASTG, storage/Keystore, device trust, offline operation integrity, exported components |
| [platform_devops_security_review.md](platform_devops_security_review.md) | Platform: management planes, secrets, workload/K8s hardening, IAM/DB/Kafka ACLs, supply chain |

CRITICAL/HIGH findings block release. A secret finding also requires rotation and history/exposure analysis. Exceptions require an owner, justification, compensating control, expiry, and an entry in the owning component's `SECURITY_EXCEPTIONS.md`; suppressions are never silent.
