# Customer Response Contracts

## Objective

Define the JSON contracts for retrieving customer information through the Gateway.

This document focuses on read responses only:

- customer detail retrieval
- customer search/list retrieval

For create/write contracts, see:

- `customer_create_contracts.md`

It follows the current platform rules:

- Customer Service is the sole owner of customer PII
- customers are company-scoped, not branch-owned
- APIs are exposed through `/api/v1/pos/*` and `/api/v1/admin/*`
- events and logs must not contain raw customer PII

## Example Files for This Contract

This contract is accompanied by example JSON files:

- `example_customer-service_customer-detail-request.json`
- `example_customer-service_customer-detail-response.json`
- `example_customer-service_customer-business-detail-response.json`
- `example_customer-service_customer-admin-expanded-list-request.json`
- `example_customer-service_customer-admin-expanded-list-response.json`
- `example_customer-service_customer-list-request.json`
- `example_customer-service_customer-list-response.json`
- `example_customer-service_customer-search-request.json`

These retrieval endpoints do not use an HTTP JSON request body.

To keep the repository contract convention consistent:

- request example files represent the request inputs in structured JSON form
- response example files mirror the recommended payloads with concrete values

Request examples represent:

- path parameters
- query parameters
- relevant headers

## Design Rules

### 1. Ownership

The response should contain only Customer-owned data by default:

- identity and contact data
- billing profile
- addresses
- operational customer metadata
- business customer data
- governance and lifecycle metadata
- preferences
- lifecycle status

Do not make Customer Service implicitly own:

- sales history
- payment history
- refund history
- branch-specific operational totals
- inventory or product relationships

If those are needed later, expose them from a read-model/composition boundary or mark them as optional derived views.

### 2. Scope

Customer is scoped to exactly one `companyId`.

Therefore:

- `companyId` is always present
- `branchId` is not a canonical owner field on the customer aggregate
- any branch in the same company may reference the same customer

### 3. Profile Type

Support both people and business customers with one contract:

- `customerType = PERSON`
- `customerType = BUSINESS`

Exactly one of these should be populated:

- `personProfile`
- `businessProfile`

### 4. Admin vs POS

Keep one canonical response shape, but allow the Admin surface to request more detail.

Recommended rule:

- POS list reads default to the lean list shape
- POS detail reads default to the lean detail shape
- Admin list reads may request expanded sections when richer browsing is needed
- Admin detail reads may include optional sections such as `auditSummary`, `consents`, and internal notes

### 5. Status

Keep operational status separate from privacy lifecycle:

- `status`: `ACTIVE | INACTIVE`
- `anonymizationStatus`: `NOT_ANONYMIZED | ANONYMIZED`

This avoids overloading one field with two different meanings.

## Recommended Endpoints

- `GET /api/v1/pos/customers/{customerId}`
- `GET /api/v1/admin/customers/{customerId}`
- `GET /api/v1/pos/customers?limit=20&cursor=...`
- `GET /api/v1/admin/customers?limit=20&cursor=...`
- `GET /api/v1/pos/customers?query=...`
- `GET /api/v1/admin/customers?query=...`

Optional expansion pattern for Admin:

- `GET /api/v1/admin/customers/{customerId}?include=addresses,billing,operational,business,governance,audit,consents,notes`
- `GET /api/v1/admin/customers?limit=20&cursor=...&include=phones,emails,addresses,businessContacts`

## Canonical Customer Detail Response

This is the recommended detailed response for retrieving one customer.

```json
{
  "requestContext": {
    "requestId": "req-8c31a8f0",
    "correlationId": "corr-onboarding-001",
    "servedAt": "2026-04-22T20:15:30Z"
  },
  "customer": {
    "customerId": "cust-0001",
    "customerCode": "CUST-0001",
    "companyId": "company-hawk-001",
    "customerType": "PERSON",
    "status": "ACTIVE",
    "anonymizationStatus": "NOT_ANONYMIZED",
    "displayName": "Ana Maria Torres",
    "preferredName": "Ana",
    "source": "POS",
    "createdFromChannel": "POS",
    "personProfile": {
      "firstName": "Ana Maria",
      "middleName": null,
      "lastName": "Torres",
      "secondLastName": "Gomez",
      "dateOfBirth": null,
      "gender": null
    },
    "businessProfile": null,
    "contact": {
      "primaryPhoneId": "phone-001",
      "primaryEmailId": "email-001",
      "phones": [
        {
          "phoneId": "phone-001",
          "type": "MOBILE",
          "number": "+57 320 555 0101",
          "isPrimary": true,
          "isWhatsAppEnabled": true
        },
        {
          "phoneId": "phone-002",
          "type": "WORK",
          "number": "+57 601 555 0101",
          "isPrimary": false,
          "isWhatsAppEnabled": false
        }
      ],
      "emails": [
        {
          "emailId": "email-001",
          "type": "PERSONAL",
          "address": "ana.torres@example.com",
          "isPrimary": true
        }
      ],
      "preferredContactChannel": "WHATSAPP",
      "preferredLanguage": "es-CO"
    },
    "documents": [
      {
        "documentId": "doc-001",
        "type": "CC",
        "number": "1020304050",
        "country": "CO",
        "isPrimary": true
      }
    ],
    "billingProfile": {
      "documentType": "CC",
      "invoiceRequired": true,
      "legalName": "Ana Maria Torres",
      "taxId": "1020304050",
      "taxRegime": "SIMPLIFIED",
      "billingEmail": "ana.torres@example.com",
      "electronicInvoiceEmail": "ana.facturacion@example.com"
    },
    "addresses": [
      {
        "addressId": "addr-001",
        "label": "Home",
        "type": "HOME",
        "usage": [
          "HOME",
          "BILLING"
        ],
        "line1": "Calle 100 #10-20",
        "line2": "Apto 402",
        "city": "Bogota",
        "state": "Cundinamarca",
        "country": "CO",
        "postalCode": "110111",
        "instructions": "Porteria, apartamento 402.",
        "isPrimary": true,
        "isBillingDefault": true
      }
    ],
    "operational": {
      "isTaxProfileComplete": true,
      "isContactable": true
    },
    "classification": {
      "tags": [
        "vip",
        "retail"
      ],
      "customerGroup": "RETAIL",
      "creditStatus": "NOT_APPLICABLE"
    },
    "preferences": {
      "invoiceDeliveryMethod": "EMAIL",
      "receiptDeliveryMethod": "WHATSAPP",
      "marketingOptIn": false,
      "allowWhatsAppNotifications": true,
      "doNotCall": false,
      "doNotEmail": false,
      "doNotWhatsApp": false,
      "preferredContactTimeWindow": {
        "start": "14:00",
        "end": "18:00",
        "timeZone": "America/Bogota"
      }
    },
    "consents": {
      "privacyAcceptedAt": "2026-04-10T14:20:00Z",
      "marketingOptInAt": null,
      "marketingOptOutAt": "2026-04-10T14:20:00Z"
    },
    "notes": {
      "internalNote": "Prefers afternoon contact windows."
    },
    "governance": {
      "statusReason": "CUSTOMER_ACTIVE_STANDARD",
      "anonymizationReason": null,
      "duplicateOfCustomerId": null,
      "mergedIntoCustomerId": null,
      "version": 7,
      "lastReviewedAt": "2026-04-20T09:15:00Z",
      "createdByUserId": "user-001",
      "lastUpdatedByUserId": "user-014"
    },
    "lifecycle": {
      "createdAt": "2026-04-10T14:20:00Z",
      "updatedAt": "2026-04-20T09:10:00Z",
      "deactivatedAt": null,
      "anonymizedAt": null
    },
    "auditSummary": {
      "createdByUserId": "user-001",
      "updatedByUserId": "user-014",
      "lastUpdatedFromDeviceId": "device-admin-web-001"
    }
  }
}
```

## Field-by-Field Refinement

### Operational fields to add

- `customerCode`
- `source`
- `createdFromChannel`
- `contact.primaryPhoneId`
- `contact.primaryEmailId`
- `addresses[].usage`
- `addresses[].instructions`
- `billingProfile.documentType`
- `billingProfile.invoiceRequired`
- `billingProfile.electronicInvoiceEmail`
- `classification.customerGroup`
- `preferences.doNotCall`
- `preferences.doNotEmail`
- `preferences.doNotWhatsApp`
- `preferences.preferredContactTimeWindow`

### Business fields to add

- `businessProfile.legalName`
- `businessProfile.tradeName`
- `businessProfile.taxId`
- `businessProfile.industry`
- `businessProfile.contactPersons[]`

### Governance fields to add

- `governance.statusReason`
- `governance.anonymizationReason`
- `governance.duplicateOfCustomerId`
- `governance.mergedIntoCustomerId`
- `governance.version`
- `governance.lastReviewedAt`
- `governance.createdByUserId`
- `governance.lastUpdatedByUserId`

### Keep

- `customerId`: immutable platform identifier
- `customerCode`: human-friendly support and invoice identifier
- `companyId`: required because customer scope is company-wide
- `displayName`: always present for UI rendering and search results
- `status`: operational availability
- `anonymizationStatus`: privacy lifecycle
- `contact`, `billingProfile`, `addresses`: operationally useful and clearly Customer-owned
- `operational`: useful derived flags still owned by Customer Service
- `governance`: internal lifecycle and review metadata owned by Customer Service
- `lifecycle`: created and updated timestamps belong naturally to the aggregate

### Optional for v1

- `documents`
- `consents`
- `notes`
- `auditSummary`
- `businessProfile`
- `classification.creditStatus`
- `governance.lastReviewedAt`

These are good fields, but they can be introduced incrementally.

### Do Not Put Here by Default

- `branchId`
- `salesHistory`
- `payments`
- `refunds`
- `orderHistory`
- `lastCashierName`
- `availableCreditBalance` unless a real credit domain exists

Those belong to other services or to a composition layer.

## Recommended POS Search/List Response

Search results should be smaller than detail responses and optimized for quick lookup.

```json
{
  "requestContext": {
    "requestId": "req-a91b2201",
    "correlationId": "corr-pos-search-001",
    "servedAt": "2026-04-22T20:17:00Z"
  },
  "data": [
    {
      "customerId": "cust-0001",
      "customerCode": "CUST-0001",
      "companyId": "company-hawk-001",
      "customerType": "PERSON",
      "status": "ACTIVE",
      "displayName": "Ana Maria Torres",
      "source": "POS",
      "contactSummary": {
        "primaryPhone": "+57 320 555 0101",
        "primaryEmail": "ana.torres@example.com"
      },
      "billingSummary": {
        "invoiceRequired": true,
        "taxId": "1020304050"
      },
      "classificationSummary": {
        "customerGroup": "RETAIL"
      }
    },
    {
      "customerId": "cust-0002",
      "customerCode": "CUST-0002",
      "companyId": "company-hawk-001",
      "customerType": "BUSINESS",
      "status": "ACTIVE",
      "displayName": "Distribuciones Norte SAS",
      "source": "ADMIN",
      "contactSummary": {
        "primaryPhone": "+57 601 555 9900",
        "primaryEmail": "compras@distribucionesnorte.co"
      },
      "billingSummary": {
        "invoiceRequired": true,
        "taxId": "900123456-7"
      },
      "classificationSummary": {
        "customerGroup": "WHOLESALE"
      }
    }
  ],
  "page": {
    "limit": 20,
    "count": 2,
    "nextCursor": null
  }
}
```

This is the recommended default list shape for POS and lightweight admin browsing.

It is intentionally compact.

It does not include:

- full `phones[]`
- full `emails[]`
- full `addresses[]`
- `businessProfile.contactPersons[]`

Those fields belong in either:

- customer detail retrieval, or
- an explicit expanded admin list response

## Example Request: Retrieve All Customers Paginated on 20 Rows

Use the dedicated example file for the non-search list flow:

- `example_customer-service_customer-list-request.json`

That example represents:

- a `GET` request
- no `query` filter
- page size fixed at `20`
- cursor-based pagination
- company scope derived from verified claims at the Gateway

## Recommended Expanded Admin List Response

When admin users need to browse customers and also see richer business and contact information without opening each detail record, use an explicit expanded list variant.

Recommended request pattern:

- `GET /api/v1/admin/customers?limit=20&cursor=...&include=phones,emails,addresses,businessContacts`

Recommended behavior:

- keep the default list compact
- require explicit `include` values for richer arrays
- allow full `phones[]`, `emails[]`, `addresses[]`, and `businessProfile.contactPersons[]` in the response items

Use the dedicated example files for this flow:

- `example_customer-service_customer-admin-expanded-list-request.json`
- `example_customer-service_customer-admin-expanded-list-response.json`

## Recommended Admin Detail Variation

Admin can use the same canonical detail response, but may request additional sections with `include=...`.

Recommended admin-only expansions:

- `operational`
- `businessProfile`
- `governance`
- `auditSummary`
- `consents`
- `notes`
- future dedup metadata

Recommended POS default exclusions:

- `governance`
- `auditSummary`
- `notes`
- low-signal governance fields not needed at the register

## Validation Rules

Recommended invariants for the response model:

- `customerId` is always present
- `customerCode` is always present
- `companyId` is always present
- `displayName` is always present
- exactly one of `personProfile` or `businessProfile` is populated
- `status = INACTIVE` does not require `anonymizationStatus = ANONYMIZED`
- `anonymizationStatus = ANONYMIZED` should imply sensitive fields are null, masked, or omitted according to privacy policy
- `governance.version` increases monotonically on each update

## Suggested v1 Cut

If you want the most pragmatic first version, start with this subset:

- `customerId`
- `customerCode`
- `companyId`
- `customerType`
- `status`
- `displayName`
- `source`
- `contact.primaryPhoneId`
- `contact.primaryEmailId`
- `contact.phones`
- `contact.emails`
- `documents`
- `billingProfile`
- `classification.customerGroup`
- `governance.version`
- `addresses`
- `lifecycle.createdAt`
- `lifecycle.updatedAt`

That gives you a useful and realistic customer detail response without mixing in data from other domains.
