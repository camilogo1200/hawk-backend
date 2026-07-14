# POS Android Client — Architecture & Integration Guide

> **Version:** 2.1 (Refined — Customers, Orders, Production modules added)
> **Date:** 2026-07-01
> **Platform:** Android (Kotlin, offline-first)
> **Backend integration:** Hawk Refined Architecture v2.1

---

## Overview

The POS Android client is the primary operational interface for day-to-day retail and manufacturing operations. It is designed **offline-first** — the client must operate without server connectivity for up to 48 hours (configurable) and synchronize when connectivity resumes.

It is where the platform's critical path begins and ends: **customer creation → sale → order creation → payments on orders → production progress → delivery handover** — every step of that chain has a screen in this app.

---

## Navigation (Top-Level)

```
[ Sell ]   [ Orders ]   [ Customers ]   [ Money ]   [ More ]
   │           │             │              │           ├─ Production (role-gated)
   │           │             │              │           ├─ Sync status
   │           │             │              │           ├─ Daily snapshots
   │           │             │              │           └─ Settings / Sign out
   │           │             │              └─ Session open/close, cash-in/out,
   │           │             │                 BFD open/close (manager)
   │           │             └─ Search, quick-enroll, mini-profile
   │           └─ Order list, detail, take payment, handover
   └─ Sale screen (default home), checkout, void/refund
```

For production-role staff, `Production` is promoted into the bottom bar in place of `Sell`.

---

## Module Map

| Module | Intent fit | Goal (one line) |
|--------|-----------|-----------------|
| **Sales & Checkout** | POS | Build a sale, take payment (cash/card/split), hand a receipt — with optional customer attach and the order-checkout fork for fulfillment items |
| **Customers** | CRM (capture edge) | Identify or register a customer in ≤10 s; link them to the sale; offline-capable directory |
| **Orders** | OMS | Find an order, take money against it (deposit/installments/settlement), mark delivery with the balance gate |
| **Production** | OMS / ERP-lite | Workshop queue: start/complete jobs, record defects/waste (feeds order timeline + stock movements) |
| **Money & BFD** | POS / Finance | Money sessions, cash movements, business-day open and two-step session-gated close |
| **Offline & Sync** | Platform | Local queue, provisional IDs (BFD/session/customer/order), reconciliation, conflict handling |
| **Real-time** | Platform | Notification-only WebSocket; fetch-on-signal; last-call and force-close signals |

## Client Responsibilities

| Responsibility | Description |
|----------------|-------------|
| **Cashier operations** | Sales, payments (cash/card), voids, refunds, **customer attach** |
| **Customer capture** | Phone lookup, quick-enroll (online + offline provisional), consent at enrollment |
| **Order management** | Order checkout (promised date + deposit), payments on orders, delivery handover with balance gate |
| **Production recording** | Job start/complete, defect/waste as stock movements (production role) |
| **Money management** | Cash-in, cash-out, money session open/close |
| **Business day management** | BFD open, begin-close ("last call"), close with open-sessions handling, force-close reception |
| **Offline operation** | Local storage, PIN auth, provisional BFD/customer/order IDs, sync on reconnect |
| **Bootstrap orchestration** | Parallel requests (BFD, catalog, position, pending sales, sync pull, customer directory, open orders) |
| **Real-time updates** | WebSocket notification channel — receives event signals, fetches data via HTTP |
| **Local data management** | Product catalog, customer directory, orders cache, credential cache, operation queue |

---

## Documents in This Folder

| Document | Description |
|----------|-------------|
| [01_app_architecture.md](01_app_architecture.md) | App-level architecture, layers, local database, connectivity management |
| [02_authentication_flows.md](02_authentication_flows.md) | Online Keycloak auth, offline PIN auth, credential caching, token lifecycle |
| [03_bootstrap_and_session.md](03_bootstrap_and_session.md) | Session init, parallel data fetch, progressive loading, offline fallback |
| [04_sales_and_checkout.md](04_sales_and_checkout.md) | Sale lifecycle, customer attach, order checkout fork, payment handling, receipts |
| [05_offline_operations.md](05_offline_operations.md) | Offline mode detection, allowed operations, local storage, operation queue |
| [06_sync_engine.md](06_sync_engine.md) | Sync push/pull/status, conflict handling, ID mappings, thundering herd, retry logic |
| [07_money_and_bfd.md](07_money_and_bfd.md) | Money sessions, two-step BFD close, force-close, provisional BFD, cash counts |
| [08_realtime_updates.md](08_realtime_updates.md) | WebSocket connection, notification types, cache invalidation, fallback polling |
| [09_ui_states_and_feedback.md](09_ui_states_and_feedback.md) | UI states, loading/error states, last-call banner, balance gate, offline indicators |
| [10_customers.md](10_customers.md) | **v2.1** — Customer lookup, quick-enroll, mini-profile, offline directory |
| [11_orders.md](11_orders.md) | **v2.1** — Order list/detail, payments on orders, delivery handover, balance gate |
| [12_production.md](12_production.md) | **v2.1** — Production queue, job status updates, defect/waste recording |
