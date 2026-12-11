# Failure: A partial update changes only the named fields

| | |
|---|---|
| Category | **PRODUCT_BUG** (rules, rule `behaviour-assertion`, confidence 0.75) |
| Next action | Never auto-fix. File an issue with the evidence bundle attached. |
| Healable | no |
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Run | `nightly-47005164071-1` |

## Why

A business assertion failed on a valid response: Expected PATCH /booking/{id} -> 403 to answer 200 but it answered 403.

## Failing call

| | |
|---|---|
| method | `PATCH` |
| operation | `/booking/{id}` |
| url | `https://restful-booker.herokuapp.com/booking/77` |
| status | `403` |
| correlationId | `qa-5ccb36c0-d047-4764-89ab-a491221eb3e9` |

## Error

```text
Expected PATCH /booking/{id} -> 403 to answer 200 but it answered 403.
Body: Forbidden
```

## Evidence

- attemptDir: `booker/booking-crud-test-partial-update-changes-only-named-fields/3`
- transcript: `booker/booking-crud-test-partial-update-changes-only-named-fields/3/transcript.md`
- timeline: `booker/booking-crud-test-partial-update-changes-only-named-fields/3/timeline.html`
- bundle: `failure-bundles/booking-crud-test-partial-update-changes-only-named-fields/`
- bundleZip: `failure-bundles/booking-crud-test-partial-update-changes-only-named-fields.zip`

AI step: skipped (ANTHROPIC_API_KEY not set)
