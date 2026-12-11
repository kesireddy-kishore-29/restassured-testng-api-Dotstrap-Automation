# Failure: A full update with a token replaces the booking

| | |
|---|---|
| Category | **PRODUCT_BUG** (rules, rule `behaviour-assertion`, confidence 0.75) |
| Next action | Never auto-fix. File an issue with the evidence bundle attached. |
| Healable | no |
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Run | `nightly-47005164071-1` |

## Why

A business assertion failed on a valid response: Expected PUT /booking/{id} -> 403 to answer 200 but it answered 403.

## Failing call

| | |
|---|---|
| method | `PUT` |
| operation | `/booking/{id}` |
| url | `https://restful-booker.herokuapp.com/booking/64` |
| status | `403` |
| correlationId | `qa-be2ef99e-3b71-4d52-8204-44928b0e9818` |

## Error

```text
Expected PUT /booking/{id} -> 403 to answer 200 but it answered 403.
Body: Forbidden
```

## Evidence

- attemptDir: `booker/booking-crud-test-full-update-with-atoken-replaces-the-booking/3`
- transcript: `booker/booking-crud-test-full-update-with-atoken-replaces-the-booking/3/transcript.md`
- timeline: `booker/booking-crud-test-full-update-with-atoken-replaces-the-booking/3/timeline.html`
- bundle: `failure-bundles/booking-crud-test-full-update-with-atoken-replaces-the-booking/`
- bundleZip: `failure-bundles/booking-crud-test-full-update-with-atoken-replaces-the-booking.zip`

AI step: skipped (ANTHROPIC_API_KEY not set)
