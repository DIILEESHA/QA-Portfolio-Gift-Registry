# Stripe Payment Intent API Test Report

## API Details

**Method:** POST

**Endpoint:**

`/api/stripe/create-payment-intent`

**Tool:** Thunder Client & POSTMAN

## Test Results

| ID | Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| API-001 | Valid amount | 200 + clientSecret | 200 + clientSecret | Pass |
| API-002 | Zero amount | 400 + Invalid amount | 400 + Invalid amount | Pass |
| API-003 | Negative amount | 400 + Invalid amount | 400 + Invalid amount | Pass |
| API-004 | Alphabetic amount | 400 + Invalid amount | 400 + Invalid amount | Pass |
| API-005 | Alphanumeric amount | 400 + Invalid amount | 400 + Invalid amount | Pass |
| API-006 | Missing amount | 400 + Invalid amount | 400 + Invalid amount | Pass |
| API-007 | Decimal amount | 200 + clientSecret | 200 + clientSecret | Pass |`
