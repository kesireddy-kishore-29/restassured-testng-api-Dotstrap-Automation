# Failure: A deleted booking is gone (404 on read)

| | |
|---|---|
| Category | **TEST_DATA** (rules, rule `test-data`, confidence 0.85) |
| Next action | Fix the data fixture: unique data, verified cleanup, no shared state. |
| Healable | yes |
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Run | `nightly-47005164071-1` |

## Why

Test data collided or was not cleaned up.

## Failing call

| | |
|---|---|
| method | `POST` |
| operation | `/booking` |
| url | `https://restful-booker.herokuapp.com/booking` |
| status | `200` |
| correlationId | `qa-df0ee56d-d457-4672-abaf-9fc2a72679d5` |

## Error

```text
DELETE /booking/34 answered 403
```

## Evidence

- attemptDir: `booker/booking-crud-test-deleted-booking-is-gone/3`
- transcript: `booker/booking-crud-test-deleted-booking-is-gone/3/transcript.md`
- timeline: `booker/booking-crud-test-deleted-booking-is-gone/3/timeline.html`
- bundle: `failure-bundles/booking-crud-test-deleted-booking-is-gone/`
- bundleZip: `failure-bundles/booking-crud-test-deleted-booking-is-gone.zip`

AI step: skipped (ANTHROPIC_API_KEY not set)
