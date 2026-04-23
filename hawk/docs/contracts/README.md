# Contract Conventions

## Folder Structure

All contract documents must live under:

`docs/contracts/<service-name>/<filename>.md`

Recommended naming:

- use kebab-case for `<service-name>`
- keep related contract docs grouped inside the service folder

Example:

- `docs/contracts/customer-service/customer_response_contracts.md`

## Example JSON Files

Every time a contract is created or refined, add one or more example JSON files beside the contract document.

Prefer adding both when useful:

- request example files
- response example files

Naming convention:

`example_<service-name>_<use-of-the-json>.json`

Examples:

- `example_customer-service_customer-detail-request.json`
- `example_customer-service_customer-detail-response.json`
- `example_customer-service_customer-search-request.json`
- `example_customer-service_customer-create-person-request.json`
- `example_customer-service_customer-create-business-response.json`
- `example_customer-service_customer-create-batch-request.json`
- `example_customer-service_customer-create-batch-response.json`

## Important Note for GET Endpoints

Some retrieval contracts do not use an HTTP JSON body.

For those cases, the example JSON file should still exist and represent the request inputs in a structured way, for example:

- path parameters
- query parameters
- relevant headers

That keeps the contract examples consistent across the repository even when the transport is a GET request.
