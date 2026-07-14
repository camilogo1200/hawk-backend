# Management Web Client — Architecture & Integration Guide

> **Version:** 2.1 (Refined — CRM, Fulfillment/OMS, Inventory, Notifications modules added)
> **Date:** 2026-07-01
> **Platform:** Web (SPA, React/Angular)
> **Backend integration:** Hawk Refined Architecture v2.1

---

## Overview

The Management Web App is the administrative interface for configuring the Hawk platform, managing branches, staff, products, and overseeing financial and fulfillment operations. Unlike the POS app, the management client is **online-only** — it requires constant connectivity and does not support offline mode.

It is also the **CRM workspace**: customer profiles, consent/privacy, data quality, and manual activity registration (calls, emails, visits, notes) live here — the POS captures customers, this app manages them. Customer-facing surfaces (portal) are a post-release decision; at launch everything is organization-staff-facing.

There are two management-level web applications:

| Client | Purpose | Primary Users |
|--------|---------|--------------|
| **Management Web App** | Branch management, staff admin, product catalog, daily oversight, CRM, fulfillment | Branch Managers, Regional Managers |
| **Back-Office Web App** | Finance oversight, cross-branch analytics, platform configuration | Finance Team, Admins, Executives |

This documentation covers both clients as they share the same backend APIs and differ primarily in scope and permissions.

---

## Module Map

| Module | Intent fit | Goal (one line) |
|--------|-----------|-----------------|
| **Organization & Branches** | Platform | Tenants, branches, configuration, operating schedule (advisory), order/delivery/degraded-mode policies |
| **Staff** | Platform | Workforce lifecycle, roles/permissions, PIN management |
| **Product Catalog** | POS | Products, categories, pricing, catalog sync to devices |
| **Inventory Movements** | ERP-lite seed | Append-only stock movement journal + manual ADJUST/WASTE (no levels at launch) |
| **Customers (CRM)** | CRM core | Directory, customer 360 with merged activity timeline, consent/habeas-data, merge/anonymize |
| **Fulfillment (OMS)** | OMS | Orders board, timeline + payment balances, manufacturing queue, delivery planning, overrides |
| **Financial Oversight** | Finance | BFD dashboard (incl. CLOSING), remote two-step close with force-close, snapshots, exception queue, positions |
| **Approvals & Audit** | Governance | Approval workflows, flagged operations, offline activity, audit log |
| **Notifications Admin** | Platform | Templates, delivery log, channel configuration per branch |
| **Analytics & Dashboards** | Growth (phased) | Launch tier from operational APIs; Analytics-service tier visible-but-locked until Phase 9 |
| **Devices** | Platform | Enrollment, monitoring, revocation |

## Client Responsibilities

| Responsibility | Description |
|----------------|-------------|
| **Organization management** | Create and configure organizations and branches (+ schedule, + policies) |
| **Staff management** | Create, update, deactivate staff. Assign roles and permissions. |
| **Device management** | Enroll POS devices, revoke access, monitor device status |
| **Product catalog** | Create, update, deactivate products. Manage categories and pricing. |
| **Inventory oversight** | Movement journal review, manual adjustments/waste with approval thresholds |
| **Customer management (CRM)** | Profiles, identity keys, consent, activity registration (calls/emails/visits/notes), merge, anonymize |
| **Fulfillment oversight** | Orders board, promised-vs-actual tracking, payment balances, manufacturing queue, delivery planning, balance-gate override |
| **BFD oversight** | Status across branches (incl. CLOSING), remote begin-close/close, force-close sessions, exception queue, snapshots |
| **Approval management** | Review and act on pending approvals from POS devices |
| **Financial reports** | Daily snapshots, transaction history, discrepancy reports, post-close adjustments |
| **Notifications administration** | Templates, delivery log, per-branch channels, quiet hours |
| **Analytics & dashboards** | Launch-tier operational dashboard; post-launch analytics views (locked until Phase 9) |
| **Audit trail** | Offline operations, flagged transactions, force-closes, exception resolutions, approval history |

---

## Documents in This Folder

| Document | Description |
|----------|-------------|
| [01_app_architecture.md](01_app_architecture.md) | SPA architecture, API integration, authentication, routing/navigation |
| [02_organization_and_branches.md](02_organization_and_branches.md) | Organization lifecycle, branch configuration, schedule (advisory), policies |
| [03_staff_management.md](03_staff_management.md) | Staff CRUD, roles, permissions, PIN management |
| [04_product_catalog.md](04_product_catalog.md) | Product management, categories, pricing, catalog sync |
| [05_device_management.md](05_device_management.md) | Device enrollment, status monitoring, revocation |
| [06_financial_oversight.md](06_financial_oversight.md) | BFD monitoring + remote close (409/force-close), snapshots, exception queue, positions |
| [07_approvals_and_audit.md](07_approvals_and_audit.md) | Approval workflows, audit trail, flagged operations |
| [08_analytics_and_dashboards.md](08_analytics_and_dashboards.md) | Launch-tier dashboard + post-launch analytics specification |
| [09_customer_management.md](09_customer_management.md) | **v2.1** — CRM: directory, customer 360, activities, consent, merge/anonymize |
| [10_fulfillment_oversight.md](10_fulfillment_oversight.md) | **v2.1** — OMS: orders board, order detail, manufacturing, deliveries |
| [11_inventory_movements.md](11_inventory_movements.md) | **v2.1** — Stock movement journal + manual movements |
| [12_notifications_admin.md](12_notifications_admin.md) | **v2.1** — Templates, delivery log, channel configuration |
