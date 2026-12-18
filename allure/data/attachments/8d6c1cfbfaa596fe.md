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
| 1 | `POST /v1/accounts` | 422 | 305 | `qa-523e9d13-2aa8-4379-ba10-7d78bb32932a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-523e9d13-2aa8-4379-ba10-7d78bb32932a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-523e9d13-2aa8-4379-ba10-7d78bb32932a
Content-Type: application/json

--- request body ---
{"handle":"qa-e61ce489d83d","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 305 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-523e9d13-2aa8-4379-ba10-7d78bb32932a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-523e9d13-2aa8-4379-ba10-7d78bb32932a","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
