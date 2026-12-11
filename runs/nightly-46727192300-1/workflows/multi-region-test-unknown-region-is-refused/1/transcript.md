# Transcript: An unknown home region is refused with 422

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#unknownRegionIsRefused` |
| Features | FEAT-REGION-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 345 | `qa-40fda282-458c-4b18-b0b6-b2ca0e93955c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-40fda282-458c-4b18-b0b6-b2ca0e93955c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40fda282-458c-4b18-b0b6-b2ca0e93955c
Content-Type: application/json

--- request body ---
{"handle":"qa-977a0211f7a5","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 345 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40fda282-458c-4b18-b0b6-b2ca0e93955c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-40fda282-458c-4b18-b0b6-b2ca0e93955c","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
