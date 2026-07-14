# Shared EDA Library: hawk-eda-spring-boot-starter

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20
> **Artifact:** `hawk-eda-spring-boot-starter`
> **Purpose:** Eliminate boilerplate — every service gets outbox, inbox, projections, and event handling for free

---

## Overview

The `hawk-eda-spring-boot-starter` is a shared Spring Boot auto-configuration library that provides all EDA infrastructure patterns. Without it, every service would hand-roll outbox tables, inbox deduplication, event publishing, correlation propagation, and projection versioning — leading to boilerplate-induced paralysis.

---

## Components Provided

| Component | Purpose |
|-----------|---------|
| **Outbox Publisher** | Writes events to outbox table in the same transaction as business logic |
| **Outbox Poller** | Background job that reads outbox and publishes to Kafka |
| **Inbox Filter** | Deduplicates incoming events by `event_id` |
| **Event Envelope** | Standard serialization/deserialization for all events |
| **Correlation Propagator** | Propagates `correlation_id`, `causation_id` through MDC and Kafka headers |
| **Versioned Projection Updater** | Buffer-and-reorder for out-of-order event consumption |
| **Projection Staleness Health** | Custom health indicator reporting max projection age |
| **Idempotency Key Filter** | HTTP-level idempotency for API endpoints |

---

## 1. Outbox Publisher

### Auto-Configured Table

```sql
-- Created by Flyway migration in hawk-eda-starter
CREATE TABLE outbox (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type  VARCHAR(100) NOT NULL,
    aggregate_id    VARCHAR(100) NOT NULL,
    event_type      VARCHAR(200) NOT NULL,
    partition_key   VARCHAR(100) NOT NULL,
    payload         JSONB NOT NULL,
    metadata        JSONB,          -- correlation_id, causation_id, staff_id, etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ     -- NULL until published
);

CREATE INDEX idx_outbox_unpublished ON outbox(created_at) WHERE published_at IS NULL;
```

### Usage in Service Code

```java
@Service
public class SaleService {

    private final OutboxPublisher outboxPublisher;
    private final SaleRepository saleRepository;

    @Transactional
    public Sale completeSale(CompleteSaleCommand cmd) {
        Sale sale = saleRepository.findById(cmd.saleId()).orElseThrow();
        sale.complete();
        saleRepository.save(sale);

        // Event written to outbox in SAME transaction as sale update
        outboxPublisher.publish(
            DomainEvent.builder()
                .eventType("commerce.sale.completed")
                .aggregateType("Sale")
                .aggregateId(sale.id().toString())
                .partitionKey(sale.id().toString())
                .payload(SaleCompletedPayload.from(sale))
                .build()
        );

        return sale;
    }
}
```

### Outbox Poller (Background)

```java
@Component
@ConditionalOnProperty(name = "hawk.eda.outbox.enabled", havingValue = "true", matchIfMissing = true)
public class OutboxPoller {

    private final OutboxRepository outboxRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    @Scheduled(fixedDelayString = "${hawk.eda.outbox.poll-interval:100}")  // 100ms default
    @Transactional
    public void pollAndPublish() {
        List<OutboxEntry> unpublished = outboxRepository
            .findUnpublished(PageRequest.of(0, ${hawk.eda.outbox.batch-size:50}));

        for (OutboxEntry entry : unpublished) {
            EventEnvelope envelope = EventEnvelope.from(entry);

            kafkaTemplate.send(
                topicFor(entry.eventType()),
                entry.partitionKey(),
                objectMapper.writeValueAsString(envelope)
            ).whenComplete((result, ex) -> {
                if (ex == null) {
                    entry.markPublished();
                    outboxRepository.save(entry);
                }
                // If publish fails, entry stays unpublished → retried next poll
            });
        }
    }
}
```

---

## 2. Inbox Filter (Idempotent Consumer)

### Auto-Configured Table

```sql
CREATE TABLE inbox (
    event_id        UUID PRIMARY KEY,
    event_type      VARCHAR(200) NOT NULL,
    source_service  VARCHAR(100) NOT NULL,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at    TIMESTAMPTZ
);

-- Cleanup: delete processed entries older than 7 days
-- (scheduled job)
```

### Usage

```java
@Component
public class PaymentSucceededHandler {

    private final InboxFilter inboxFilter;

    @KafkaListener(topics = "commerce.payments.succeeded")
    public void handle(EventEnvelope envelope) {
        // Inbox filter: skip if already processed
        if (!inboxFilter.tryAcquire(envelope.eventId())) {
            log.debug("Duplicate event {}, skipping", envelope.eventId());
            return;
        }

        try {
            // Process the event
            moneyManagementService.recordPaymentReceipt(envelope.payload());
            inboxFilter.markProcessed(envelope.eventId());
        } catch (Exception e) {
            inboxFilter.release(envelope.eventId());  // Allow retry
            throw e;
        }
    }
}
```

---

## 3. Event Envelope

```java
public record EventEnvelope(
    UUID eventId,
    String eventType,
    String aggregateId,
    String aggregateType,
    UUID causationId,
    UUID correlationId,
    int schemaVersion,
    Instant timestamp,
    String sourceService,
    String tenantId,
    String branchId,
    String performedBy,
    JsonNode payload
) {
    public static EventEnvelope from(OutboxEntry entry) {
        return new EventEnvelope(
            entry.id(),
            entry.eventType(),
            entry.aggregateId(),
            entry.aggregateType(),
            CorrelationContext.currentCausationId(),
            CorrelationContext.currentCorrelationId(),
            1,  // default schema version
            entry.createdAt().toInstant(),
            ServiceIdentity.name(),
            CorrelationContext.currentTenantId(),
            CorrelationContext.currentBranchId(),
            CorrelationContext.currentStaffId(),
            entry.payload()
        );
    }
}
```

---

## 4. Correlation Propagator

Automatically propagates correlation context through:
- **HTTP requests**: Via headers (`X-Correlation-Id`, `X-Causation-Id`)
- **Kafka messages**: Via Kafka headers
- **Logging**: Via SLF4J MDC

```java
@Component
public class CorrelationFilter implements WebFilter {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
        String correlationId = Optional.ofNullable(
            exchange.getRequest().getHeaders().getFirst("X-Correlation-Id")
        ).orElse(UUID.randomUUID().toString());

        MDC.put("correlation_id", correlationId);
        MDC.put("tenant_id", exchange.getRequest().getHeaders().getFirst("X-Tenant-Id"));
        MDC.put("staff_id", exchange.getRequest().getHeaders().getFirst("X-Staff-Id"));
        MDC.put("branch_id", exchange.getRequest().getHeaders().getFirst("X-Staff-Branch-Id"));

        CorrelationContext.set(correlationId);

        return chain.filter(exchange)
            .doFinally(signal -> {
                MDC.clear();
                CorrelationContext.clear();
            });
    }
}
```

---

## 5. Versioned Projection Updater (Buffer-and-Reorder)

Handles out-of-order event delivery for local projections:

```java
@Component
public class VersionedProjectionUpdater {

    private final ProjectionStore store;
    private final ConcurrentMap<String, PriorityQueue<DomainEvent>> buffer = new ConcurrentHashMap<>();
    private static final Duration GAP_ALERT_TIMEOUT = Duration.ofSeconds(30);
    private static final int MAX_BUFFER_SIZE = 100;

    public void apply(DomainEvent event) {
        long currentVersion = store.getCurrentVersion(event.aggregateId());
        long eventVersion = event.version();

        if (eventVersion == currentVersion + 1) {
            // Happy path: next expected version
            store.applyAndBumpVersion(event);
            drainBuffer(event.aggregateId(), eventVersion + 1);

        } else if (eventVersion <= currentVersion) {
            // Duplicate — skip
            log.debug("Duplicate event v{} for {}, current v{}",
                eventVersion, event.aggregateId(), currentVersion);

        } else {
            // Gap detected — buffer
            bufferEvent(event);
            log.warn("Gap: expected v{} for {}, got v{}. Buffered.",
                currentVersion + 1, event.aggregateId(), eventVersion);
            scheduleGapAlert(event.aggregateId(), currentVersion + 1);
        }
    }

    private void drainBuffer(String aggregateId, long nextExpected) {
        PriorityQueue<DomainEvent> queue = buffer.get(aggregateId);
        if (queue == null) return;

        while (!queue.isEmpty() && queue.peek().version() == nextExpected) {
            DomainEvent buffered = queue.poll();
            store.applyAndBumpVersion(buffered);
            nextExpected++;
        }

        if (queue.isEmpty()) {
            buffer.remove(aggregateId);
        }
    }

    private void bufferEvent(DomainEvent event) {
        buffer.computeIfAbsent(event.aggregateId(),
            k -> new PriorityQueue<>(Comparator.comparingLong(DomainEvent::version)))
            .add(event);

        // Safety: prevent unbounded buffering
        PriorityQueue<DomainEvent> queue = buffer.get(event.aggregateId());
        if (queue.size() > MAX_BUFFER_SIZE) {
            log.error("Buffer overflow for aggregate {}. Forcing drain.", event.aggregateId());
            queue.clear();
            buffer.remove(event.aggregateId());
        }
    }
}
```

---

## 6. Projection Staleness Health Indicator

```java
@Component
public class ProjectionStalenessHealthIndicator implements HealthIndicator {

    private final ProjectionStore projectionStore;

    @Override
    public Health health() {
        Duration maxStaleness = projectionStore.getMaxStaleness();

        if (maxStaleness.compareTo(Duration.ofSeconds(30)) > 0) {
            return Health.down()
                .withDetail("max_staleness_seconds", maxStaleness.getSeconds())
                .withDetail("threshold_seconds", 30)
                .build();
        }

        return Health.up()
            .withDetail("max_staleness_seconds", maxStaleness.getSeconds())
            .build();
    }
}
```

---

## 7. Configuration Properties

```yaml
hawk:
  eda:
    outbox:
      enabled: true
      poll-interval: 100           # ms between outbox polls
      batch-size: 50               # events per poll batch
    inbox:
      enabled: true
      cleanup-after-days: 7        # delete processed inbox entries
    projection:
      staleness-threshold: 30s     # max acceptable projection age
      buffer-max-size: 100         # max buffered out-of-order events per aggregate
      gap-alert-timeout: 30s       # alert if gap not filled within this time
    correlation:
      header-name: X-Correlation-Id
      causation-header-name: X-Causation-Id
```

---

## Dependencies

```xml
<!-- In service pom.xml / build.gradle -->
<dependency>
    <groupId>com.hawk</groupId>
    <artifactId>hawk-eda-spring-boot-starter</artifactId>
    <version>${hawk.version}</version>
</dependency>

<!-- Brings in: -->
<!-- spring-kafka -->
<!-- spring-data-jpa (for outbox/inbox tables) -->
<!-- micrometer (for metrics) -->
<!-- jackson (for event serialization) -->
```
