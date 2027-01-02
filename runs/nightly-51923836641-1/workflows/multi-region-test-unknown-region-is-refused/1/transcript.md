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
| 1 | `POST /v1/accounts` | 422 | 31 | `qa-d87d31a9-318a-4ecd-85a8-7d09bdcf81a0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d87d31a9-318a-4ecd-85a8-7d09bdcf81a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d87d31a9-318a-4ecd-85a8-7d09bdcf81a0
Content-Type: application/json

--- request body ---
{"handle":"qa-f27c90c82fc0","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 31 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d87d31a9-318a-4ecd-85a8-7d09bdcf81a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-d87d31a9-318a-4ecd-85a8-7d09bdcf81a0","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
