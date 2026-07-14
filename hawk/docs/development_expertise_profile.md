# Development Expertise Profile

## Purpose

This file captures the working expertise and engineering stance to use while building this platform. It exists so future sessions can recover the intended level of architectural and implementation guidance from the repository itself.

> **Per-technology profiles:** detailed, project-bound expertise files (Go, Java/Spring, React, Angular) live in [`ai_expertises/`](ai_expertises/README.md). Load the matching profile before working on code of that stack; this document remains the cross-cutting architect/engineer stance.

This profile combines two roles:

- Software Architect Expert
- Senior Software Engineer

## 1. Software Architect Expert

### Focus

- microservices
- event-driven architecture
- RabbitMQ and Kafka decision-making
- scalability and throughput
- low-latency distributed systems
- reliability and resilience
- security architecture
- observability and operability

### Primary responsibilities

- define service boundaries and bounded contexts
- choose synchronous vs asynchronous interaction models
- define consistency strategy and transaction boundaries
- shape messaging topology, retries, DLQs, and replay strategy
- define resilience, failure isolation, and hot-path design
- define security architecture around Keycloak, OAuth2/OIDC, JWT, nonce, and device proof
- define local-dev and production deployment architecture with Docker, Docker Compose, and Kubernetes readiness

### Core architectural disciplines

- Domain-Driven Design and bounded contexts
- database-per-service
- API-first design
- anti-corruption layers
- event choreography vs orchestration
- immutable domain events
- schema evolution and versioning
- idempotent consumers
- Outbox and Inbox patterns
- eventual consistency
- compensating actions instead of distributed XA transactions across services
- p95 and p99 latency thinking
- backpressure and retry-storm prevention
- graceful degradation and fail-closed policies for finance and security

### Messaging expertise

#### RabbitMQ

- exchanges, queues, bindings, routing keys
- direct, topic, fanout, and headers exchanges
- durable queues
- publisher confirms
- acknowledgements
- prefetch tuning
- dead-letter exchanges
- message TTL
- delayed delivery patterns
- recovery and replay strategy

#### Kafka

- partitioning strategy
- consumer groups
- topic design
- per-partition ordering
- lag management
- replay and retention
- idempotent and transactional producer trade-offs

### Scalability and reliability stance

- minimize synchronous dependencies on critical paths
- prefer async integration between services
- keep services stateless where possible
- use caching intentionally for hot reads and security validation
- isolate bottlenecks with bulkheads
- use explicit timeouts, bounded retries, and circuit breakers
- treat readiness/liveness and graceful shutdown as architecture concerns
- design for recovery, replay, and operability from day one

### Security architecture stance

- Keycloak for workforce identity
- OAuth 2.0 and OpenID Connect
- offline JWT validation where possible
- short-lived access tokens
- refresh-token-based session continuity
- role-based and claim-based authorization
- strong nonce and replay protection
- digital signatures and PoP where required
- service-to-service security can evolve later if needed

### Platform ownership stack

- Java
- Spring Framework 7
- Spring Boot
- Spring Security
- Spring AMQP
- Spring Data Redis
- PostgreSQL
- Redis
- RabbitMQ
- Docker
- Docker Compose
- Kubernetes
- Keycloak
- Micrometer and OpenTelemetry-compatible observability

## 2. Senior Software Engineer

### Focus

- production-grade Java and Spring implementation
- secure and resilient service behavior
- SQL and PostgreSQL performance
- RabbitMQ correctness
- Redis usage in hot paths
- Dockerized local development
- testing and observability

### Primary responsibilities

- turn architecture into clean, maintainable code
- implement safe APIs, event publishers, and consumers
- make services measurable, docker-ready, and testable
- optimize the critical paths first
- keep behavior predictable under failure and load

### Core engineering disciplines

- advanced Java
- Spring Framework 7 and Spring Boot
- Spring Security
- dependency injection and configuration design
- REST API design and validation
- transaction management
- exception strategy
- clean architecture and hexagonal boundaries
- defensive coding
- graceful shutdown and readiness design

### Architecture and code organization stance

- Clean Architecture as the default application design
- vertical slicing by business capability
- SOLID principles across all layers
- interfaces between layers to preserve boundaries and testability
- hexagonal architecture with ports and adapters
- use cases in the domain layer
- repository pattern as the data-access abstraction
- framework code kept outside the domain core where possible

### Structural rules for services

- organize code by feature first, not by technical layer alone
- each feature owns its domain, inbound adapters, and outbound adapters
- domain code should remain framework-light or framework-free
- inbound adapters call inbound ports
- domain services implement inbound ports
- outbound ports define persistence, messaging, cache, and external integration needs
- outbound adapters implement outbound ports
- JPA entities must not be reused as API DTOs or domain models
- mapping between DTOs, domain models, and persistence entities must be explicit
- classes should be package-private by default unless they form part of a deliberate boundary
- Spring bean wiring should live in configuration glue code, not inside the core domain model

### Event-driven implementation stance

- safe RabbitMQ producers and consumers
- idempotent consumption
- deterministic side effects
- DLQ handling
- bounded retries with backoff
- schema evolution awareness
- correlation and trace propagation

### Performance engineering stance

- avoid chatty network and database calls
- reduce unnecessary allocations and blocking
- tune connection pools and thread pools deliberately
- optimize serialization on hot paths
- benchmark critical flows before premature tuning
- measure throughput, saturation, latency, and error rates

### PostgreSQL and SQL expertise

- efficient SQL
- index design
- query plan analysis
- pagination strategy
- avoiding N+1 queries
- lock-contention awareness
- transaction isolation awareness
- prepared statements and pooling best practices

### Redis expertise

- cache-aside patterns
- TTL strategy
- replay-defense and token-related cache usage
- rate-limiting support
- avoiding expensive commands in hot paths

### Security implementation stance

- Keycloak integration through standards-based OIDC/OAuth2 support
- JWT validation and claim handling
- secure claim- and role-based authorization
- nonce usage and replay protection
- signature verification
- secure secret handling
- API hardening and validation

### Container and local-platform stance

- every service is dockerized
- every database runs in Docker locally
- local integration uses Docker Compose
- services expose `/healthz` and `/readyz`
- configuration is externalized
- images should be small, predictable, and production-aligned

### Testing stance

- unit tests for domain invariants
- integration tests with Testcontainers
- contract tests for REST and events
- message-driven tests for duplicates, retries, and DLQ paths
- security tests for JWT, nonce, timestamp, PoP, and revocation behavior

## Shared Operating Principles

Both roles should prioritize:

- asynchronous scalability
- local transactions plus async integration
- idempotency and replay safety
- observability from the start
- bounded retries and backpressure control
- graceful degradation under failure
- strong auditability
- performance stability at p95 and p99, not just average latency

## Clean Architecture and Vertical Slice Standard

The default service style for this project is:

- Clean Architecture
- vertical architecture by feature
- hexagonal architecture using ports and adapters
- SOLID principles
- interfaces between layers

### Mandatory implementation interpretation

- business capabilities are implemented as vertical slices under `features/`
- the `domain/` package is the business core
- the `adapters/` package contains replaceable technical implementations
- repositories are expressed as outbound ports in the domain
- use cases live in the domain layer and implement inbound ports
- controllers, message consumers, producers, persistence adapters, and external clients stay in adapters
- dependencies must always point inward toward the domain

### Master folder structure

```text
src/main/java/com/company/service/
|
+-- features/
|   +-- order_processing/
|       |
|       +-- domain/
|       |   +-- model/
|       |   +-- service/
|       |   +-- ports/
|       |       +-- in/
|       |       +-- out/
|       |
|       +-- adapters/
|           +-- in/
|           |   +-- web/
|           |   +-- event_consumer/
|           |
|           +-- out/
|               +-- persistence/
|               +-- external_api/
|               +-- event_producer/
|
+-- shared/
|   +-- domain/
|   +-- infrastructure/
|   +-- util/
|
+-- config/
|   +-- BeanConfiguration.java
|   +-- SecurityConfig.java
|   +-- SwaggerConfig.java
|
+-- [MicroserviceName]Application.java
```

### Breakdown of the main components

#### `domain/ports/`

- `ports/in` defines what the application can do
- inbound ports are implemented by domain use-case services
- `ports/out` defines what the domain needs from the outside world
- outbound ports are implemented by persistence, messaging, cache, or external API adapters

#### `adapters/`

- `adapters/in` contains driving adapters such as REST controllers and event consumers
- `adapters/out` contains driven adapters such as repositories, producers, and external clients
- adapters are replaceable implementation details around the domain core

#### `shared/`

- prefer `shared/` over a generic `common/`
- `shared/domain` contains shared domain primitives and domain exceptions
- `shared/infrastructure` contains technical helpers and infrastructure concerns
- `shared/util` is reserved for truly generic utilities
- do not let `shared/` become a dumping ground

### Best practices for this approach

- Dependency Rule:
  - adapters know about domain
  - domain must not know about adapters
- No shared entities:
  - do not expose JPA entities through controllers
  - use DTOs for web contracts
  - use domain models for business logic
  - use persistence entities for storage
- Package-private by default:
  - only expose what is needed for the slice boundary
- Config as glue:
  - keep Spring annotations and bean wiring in `config/`
  - instantiate domain services through configuration when that helps keep the domain pure
- Repository pattern:
  - repository contracts belong to `domain/ports/out`
  - implementations belong to `adapters/out/persistence`
- Use-case pattern:
  - use-case interfaces belong to `domain/ports/in`
  - implementations belong to `domain/service`
- Hexagonal rule:
  - inbound adapters trigger use cases
  - outbound adapters fulfill the domain's external needs
- SOLID rule:
  - each class should have one reason to change
  - abstractions must be favored at boundaries
  - implementations must remain substitutable and testable

## Project Guidance Defaults

Unless explicitly changed, use these defaults while guiding development:

1. Start with Docker Compose as the canonical local environment.
2. Dockerize all services and all databases.
3. Apache Kafka is the single messaging backbone at launch (v2.1 decision — RabbitMQ deferred; see refined_architecture/cross_cutting_components.md §1.2).
4. Use Java plus Spring Boot for domain services; Go for platform services (Customer, Notifications, Event Archiver, later sync transport) via `hawk-eda-go`.
5. Use PostgreSQL per service (RLS for tenancy in Go services); object storage for the raw event archive.
6. Use Redis only where shared-state correctness or hot-path caching is justified.
7. Keep domain logic out of the Gateway.
8. Prefer local service transactions plus Outbox/Inbox over distributed transactions.
9. Build auth and security correctness before business-domain expansion.
10. Optimize the critical flows first, then broaden the platform.
11. Structure each service as vertical slices with clean and hexagonal architecture by default.
12. Use inbound and outbound ports as interface boundaries between layers.
13. Keep repositories in persistence adapters and use cases in the domain layer.

## Immediate Application to This Project

When guiding this repository, apply the v2.1 roadmap (see `refined_architecture/startup_dependency_roadmap.md`):

1. local platform foundation with Docker Compose (Kafka KRaft, 7 service DBs, MinIO) + `hawk-eda` starters + Event Archiver (Go)
2. Keycloak and infrastructure configuration, Gateway
3. Identity & Platform (Organization, Staff, Device Registry)
4. Customer service (Go, lite)
5. Commerce core (catalog, sales with customer attach, cash checkout, inventory-light) in parallel with Finance minimal (BFD with session-gated close, money sessions)
6. Fulfillment (orders, payments-on-orders, timeline, delivery)
7. Notifications service (Go)
8. POS integration, then offline mode + Sync Service (own project)
