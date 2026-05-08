# API Automation Testing - DummyJSON E-Commerce API

This project is an API automation testing practice using Postman Collection and Newman.

The automation validates authentication, product data, cart data, response status codes, response body structure, negative API scenarios, and public API rate limit handling using DummyJSON REST API.

## Scenario Covered

- Auth login with valid credentials
- Get all products
- Get single product by ID
- Search product by keyword
- Get all carts
- Add product to cart
- Negative test: invalid product ID
- Negative test: invalid login credentials
- Handle public API rate limit response: `429 Too Many Requests`

## Tools Used

- Postman
- Newman
- JavaScript Assertions
- Node.js
- DummyJSON REST API

## Test Validations

This collection validates:

- HTTP status codes
- Access token response
- Product list response
- Product required fields
- Product search response
- Cart list response
- Add to cart response
- Error response for invalid product ID
- Error response for invalid login credentials
- Rate limit response handling for public API usage

## How to Run

Install dependencies:

```bash
npm install
```

Run the API test collection:

```bash
npx newman run DummyJSON-API-Testing.postman_collection.json --delay-request 2000
```

The `--delay-request 2000` option is used to reduce the risk of receiving `429 Too Many Requests` from the public API.

## Test Result

The automation successfully runs:

- 8 API requests
- 8 test scripts
- 22 assertions
- 0 failures

## Notes

This project uses DummyJSON, a public dummy REST API for learning and QA automation portfolio purposes.

Because DummyJSON is a public API, some requests may occasionally return `429 Too Many Requests`. This collection includes rate limit handling to keep the test stable and to demonstrate API error handling awareness.

This project does not test any production or private API.