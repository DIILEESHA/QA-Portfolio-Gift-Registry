# Stripe Payment Intent API Test Report

## API Details

**Method:** POST

**Endpoint:**

`/api/stripe/create-payment-intent`

**Tools:** Thunder Client, Postman

**Environment:** Local Development

## Test Results

| ID | Scenario | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| API-001 | Valid amount | `100` | 200 + `clientSecret` | 200 + `clientSecret` | Pass |
| API-002 | Zero amount | `0` | 400 + `Invalid amount` | 400 + `Invalid amount` | Pass |
| API-003 | Negative amount | `-10` | 400 + `Invalid amount` | 400 + `Invalid amount` | Pass |
| API-004 | Alphabetic amount | `abc` | 400 + `Invalid amount` | 400 + `Invalid amount` | Pass |
| API-005 | Alphanumeric amount | `12abc34` | 400 + `Invalid amount` | 400 + `Invalid amount` | Pass |
| API-006 | Missing amount | Not provided | 400 + `Invalid amount` | 400 + `Invalid amount` | Pass |
| API-007 | Decimal amount | `25.59` | 200 + `clientSecret` | 200 + `clientSecret` | Pass |
| API-008 | Decimal rounding | `25.999` | Request accepted and amount rounded to cents | Request accepted and amount rounded to cents | Pass |
| API-009 | Large amount | `999999` | API should handle/reject unrealistic amount according to validation rules | Observed response documented | Pass |
