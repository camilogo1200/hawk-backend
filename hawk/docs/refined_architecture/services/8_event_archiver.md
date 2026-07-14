# 8. Event Archiver

> **Version:** 2.1
> **Date:** 2026-07-01
> **Artifact:** `hawk-event-archiver`
> **Stack:** **Go** (+ `hawk-eda-go`, consume-only)
> **Storage:** Object storage — MinIO (local) / S3-compatible (prod)
> **Status:** New in v2.1

---

## Purpose

Implements the product decision *"analytics is not the main goal right now, but register the data to process later."* The Archiver subscribes to **every** domain topic and writes each event **verbatim** (full envelope + payload, no transformation) to cheap, durable object storage. It is the platform's permanent raw record and the reason deferring the Analytics service loses nothing.

It also serves as the first, lowest-risk Go service: it derisks the Go/Kafka toolchain (`hawk-eda-go`, consumer groups, OTel, CI) on a component with zero domain logic before Customer and Notifications go live.

## Design

- **Consume-only:** one consumer group (`event-archiver.all`), subscribed by topic pattern to all `commerce.*`, `finance.*`, `identity.*`, `fulfillment.*`, `customer.*`, `sync.*` topics
- **Layout:** `hawk-events/{topic}/date={YYYY-MM-DD}/part-{n}.jsonl.gz` (JSONL at launch; Parquet compaction job later)
- **Batched writes:** buffer by topic, flush on size (e.g., 5 MB) or age (e.g., 60 s); offset committed only after a successful flush → at-least-once, dedupable downstream by `event_id`
- **No schema coupling:** events are stored as raw bytes + envelope metadata; schema evolution never breaks the archive
- **Retention:** infinite by default (object storage lifecycle rules can tier to cold storage)

## What It Enables Later

- Bootstrap the future Analytics service (Reporting + Insights) by replaying the archive from day one of operations
- Ad-hoc analysis with DuckDB/Spark directly over the files; ClickHouse ingestion if/when needed
- Debug/audit: reconstruct any flow beyond Kafka's topic retention windows
- Reprocessing with future models (RFM, cohorts, churn, product affinity) over the *complete* history

## Explicitly Out of Scope

No queries, no APIs, no transformations, no projections. If a feature needs to *read* archived data, that feature belongs to the (future) Analytics service or an ad-hoc tool — the Archiver only writes.
