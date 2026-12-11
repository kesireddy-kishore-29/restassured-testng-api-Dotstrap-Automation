# Failure: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Category | **TEST_DATA** (rules, rule `test-data`, confidence 0.85) |
| Next action | Fix the data fixture: unique data, verified cleanup, no shared state. |
| Healable | yes |
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Run | `nightly-47005164071-1` |

## Why

Test data collided or was not cleaned up.

## Failing call

| | |
|---|---|
| method | `GET` |
| operation | `/booking/{id}` |
| url | `https://restful-booker.herokuapp.com/booking/38` |
| status | `200` |
| correlationId | `qa-25ba05ca-9a12-4b43-99d6-c1c08deeedf4` |

## Error

```text
DELETE /booking/38 answered 403
```

## Evidence

- attemptDir: `booker/booking-negative-test-update-without-avalid-token-is-refused-1/3`
- transcript: `booker/booking-negative-test-update-without-avalid-token-is-refused-1/3/transcript.md`
- timeline: `booker/booking-negative-test-update-without-avalid-token-is-refused-1/3/timeline.html`
- bundle: `failure-bundles/booking-negative-test-update-without-avalid-token-is-refused-1/`
- bundleZip: `failure-bundles/booking-negative-test-update-without-avalid-token-is-refused-1.zip`

AI step: skipped (ANTHROPIC_API_KEY not set)
