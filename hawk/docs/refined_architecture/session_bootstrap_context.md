# Session Bootstrap Context

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Decision: Parallel Client-Initiated Requests

The POS Android client orchestrates its own bootstrap by firing parallel HTTP requests to the services it needs. There is **no "Session Context Service"** or server-side aggregator.

### Rationale

| Concern | Session Context Service (rejected) | Parallel Client Requests (adopted) |
|---------|-----------------------------------|-------------------------------------|
| **Latency** | Bottleneck — slowest internal call determines total time | Progressive — each response renders independently |
| **Failure isolation** | One internal call failure = entire bootstrap fails | One call fails = partial data, degraded but usable |
| **Maintenance** | Extra service to build, deploy, maintain | No extra service — client code only |
| **Caching** | Single cache key, hard to tune TTL per data type | Each endpoint has its own cache TTL |
| **Offline** | Useless — service is unreachable offline | Client falls back to local cache seamlessly |

### Bootstrap Contract

See [POS Bootstrap Flow](business_flows/04_pos_bootstrap.md) for the full contract including:
- Authentication (sequential, must complete first)
- 6 parallel data requests (BFD, catalog, permissions, money position, pending sales, sync pull)
- Progressive UI rendering
- Offline fallback behavior
- Error handling per endpoint

### Key Rule

> The Android POS client is the orchestrator for **reads only**. Write operations (checkout, void, refund, BFD open/close) always go through the server's synchronous command endpoints or the offline sync protocol. The client never orchestrates writes across multiple services.
