# Customer Create Contracts

## Objective

Define the JSON contracts for creating a new customer through the Gateway.

This document focuses on write contracts for:

- `POST /api/v1/pos/customers`
- `POST /api/v1/admin/customers`

It covers both supported creation scenarios:

- person customer creation
- business customer creation

For read contracts, see:

- `customer_response_contracts.md`

## Example Files for This Contract

This contract is accompanied by example JSON files:

- `example_customer-service_customer-create-person-request.json`
- `example_customer-service_customer-create-person-response.json`
- `example_customer-service_customer-create-business-request.json`
- `example_customer-service_customer-create-business-response.json`
- `example_customer-service_customer-create-batch-request.json`
- `example_customer-service_customer-create-batch-response.json`

## Design Rules

### 1. Scope and Ownership

Customer remains scoped to exactly one company.

Therefore:

- `companyId` must not be client-supplied in the request body
- company scope is derived from verified claims at the Gateway
- `branchId` is not a canonical owner field on the customer aggregate

### 2. One Contract, Two Customer Types

The create request supports both:

- `customerType = PERSON`
- `customerType = BUSINESS`

Exactly one profile must be populated:

- `personProfile` for `PERSON`
- `businessProfile` for `BUSINESS`

### 3. Server-Owned Fields

These fields must not be accepted from clients in the create request body:

- `customerId`
- `customerCode`
- `companyId`
- `status`
- `anonymizationStatus`
- `source`
- `createdFromChannel`
- `governance`
- `lifecycle`
- `auditSummary`
- `contact.primaryPhoneId`
- `contact.primaryEmailId`
- `documents[].documentId`
- `contact.phones[].phoneId`
- `contact.emails[].emailId`
- `addresses[].addressId`

The service assigns those fields and returns them in the response.

### 4. Primary Contact Selection

Create requests should mark primary contact values using:

- `phones[].isPrimary`
- `emails[].isPrimary`
- `addresses[].isPrimary`

The service derives:

- `contact.primaryPhoneId`
- `contact.primaryEmailId`

### 5. Minimal Practical Validation

The request should contain enough information to identify or contact the customer.

Recommended v1 rule:

- require at least one meaningful identifier among `displayName`, `documents`, `contact.phones`, or `contact.emails`

Recommended stronger rule for production:

- for `PERSON`, require at least a name or one contact method
- for `BUSINESS`, require at least `businessProfile.legalName` or `businessProfile.tradeName`

### 6. Billing Rule

If `billingProfile.invoiceRequired = true`, the request should also provide enough billing identity for fiscal workflows.

Recommended v1 requirement:

- `billingProfile.legalName`
- `billingProfile.taxId`
- `billingProfile.documentType`

## Recommended Endpoints

- `POST /api/v1/pos/customers`
- `POST /api/v1/admin/customers`

Both surfaces use the same canonical body shape.

Recommended operational difference:

- POS normally sends leaner person-oriented payloads
- Admin may create either `PERSON` or `BUSINESS` with richer billing and business-contact information

## Canonical Create Request Shape

The endpoint can accept a collection of one or more customers.

Recommended envelope:

```json
{
  "customers": [
    {
      "clientReferenceId": "client-customer-001",
      "customerType": "PERSON",
      "displayName": "Ana Maria Torres",
      "preferredName": "Ana",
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
        "phones": [
          {
            "type": "MOBILE",
            "number": "+57 320 555 0101",
            "isPrimary": true,
            "isWhatsAppEnabled": true
          }
        ],
        "emails": [
          {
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
      "classification": {
        "tags": [
          "vip",
          "retail"
        ],
        "customerGroup": "RETAIL"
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
        "privacyAccepted": true,
        "marketingOptIn": false
      },
      "notes": {
        "internalNote": "Prefers afternoon contact windows."
      }
    }
  ],
  "options": {
    "continueOnError": false,
    "validateOnly": false
  },
}
```

Why this envelope is better than a raw array:

- it supports one or many customers with the same contract
- it gives each item a `clientReferenceId` for correlation
- it leaves room for request-wide options such as `continueOnError` and `validateOnly`

## Person Customer Create Example

Use:

- `example_customer-service_customer-create-person-request.json`
- `example_customer-service_customer-create-person-response.json`

Recommended scenario:

- fast creation from POS or Admin
- minimal but useful person identity and contact data
- optional billing data when invoice issuance is needed

## Business Customer Create Example

Use:

- `example_customer-service_customer-create-business-request.json`
- `example_customer-service_customer-create-business-response.json`

Recommended scenario:

- company or legal-entity customer creation from Admin
- richer billing profile
- multiple contacts, addresses, and business contact persons

## Recommended Request Envelope Example

These example files represent the transport-level request in the same repository convention used by other contracts:

- `surface`
- `method`
- `headers`
- `body`
- `notes`

Inside `body`, the canonical payload is:

- `customers[]`
- `options`

Recommended headers:

- `X-Request-Id`
- `X-Correlation-Id`
- `Idempotency-Key`

## Recommended Create Response

Return `201 Created` with the fully materialized customer records.

Recommended shape:

```json
{
  "requestContext": {
    "requestId": "req-customer-create-001",
    "correlationId": "corr-customer-create-001",
    "servedAt": "2026-04-22T22:30:00Z"
  },
  "summary": {
    "received": 1,
    "created": 1,
    "failed": 0
  },
  "results": [
    {
      "clientReferenceId": "client-customer-001",
      "status": "CREATED",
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
          "privacyAcceptedAt": "2026-04-22T22:29:58Z",
          "marketingOptInAt": null,
          "marketingOptOutAt": "2026-04-22T22:29:58Z"
        },
        "notes": {
          "internalNote": "Prefers afternoon contact windows."
        },
        "governance": {
          "statusReason": "CUSTOMER_ACTIVE_STANDARD",
          "anonymizationReason": null,
          "duplicateOfCustomerId": null,
          "mergedIntoCustomerId": null,
          "version": 1,
          "lastReviewedAt": null,
          "createdByUserId": "user-001",
          "lastUpdatedByUserId": "user-001"
        },
        "lifecycle": {
          "createdAt": "2026-04-22T22:29:58Z",
          "updatedAt": "2026-04-22T22:29:58Z",
          "deactivatedAt": null,
          "anonymizedAt": null
        },
        "auditSummary": {
          "createdByUserId": "user-001",
          "updatedByUserId": "user-001",
          "lastUpdatedFromDeviceId": "device-pos-001"
        }
      }
    }
  ]
}
```

## Validation Rules

Recommended invariants:

- exactly one of `personProfile` or `businessProfile` is populated
- `customerType = PERSON` implies `businessProfile = null`
- `customerType = BUSINESS` implies `personProfile = null`
- `customers[]` must contain at least one item
- `clientReferenceId` should be unique within the request
- request body must not include server-owned IDs or lifecycle fields
- at most one phone should have `isPrimary = true`
- at most one email should have `isPrimary = true`
- at most one address should have `isPrimary = true`
- if `billingProfile.invoiceRequired = true`, billing identity fields must be present
- `notes.internalNote` should be allowed only on trusted internal surfaces

## Suggested v1 Cut

If you want the most pragmatic first version, start with:

- `customers[].clientReferenceId`
- `customers[].customerType`
- `customers[].displayName`
- `customers[].personProfile` or `customers[].businessProfile`
- `customers[].contact.phones`
- `customers[].contact.emails`
- `customers[].documents`
- `customers[].billingProfile`
- `customers[].addresses`
- `customers[].classification.customerGroup`
- `customers[].preferences`
- `options.continueOnError`

Then return the full materialized customer response with generated IDs, lifecycle, governance, and audit metadata.
