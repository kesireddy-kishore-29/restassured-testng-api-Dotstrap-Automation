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
| 1 | `POST /v1/accounts` | 422 | 501 | `qa-62152e74-8ccd-4828-86a5-5ce133943186` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-62152e74-8ccd-4828-86a5-5ce133943186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62152e74-8ccd-4828-86a5-5ce133943186
Content-Type: application/json

--- request body ---
{"handle":"qa-931de4f40a89","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 501 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62152e74-8ccd-4828-86a5-5ce133943186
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-62152e74-8ccd-4828-86a5-5ce133943186","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
