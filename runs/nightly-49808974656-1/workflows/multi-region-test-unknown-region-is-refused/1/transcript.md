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
| 1 | `POST /v1/accounts` | 422 | 498 | `qa-de8bd186-00ac-4e97-a9be-54883b412967` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-de8bd186-00ac-4e97-a9be-54883b412967

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de8bd186-00ac-4e97-a9be-54883b412967
Content-Type: application/json

--- request body ---
{"handle":"qa-5a18f69c5f2b","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 498 ms ---
Date: Wed, 16 Dec 2026 13:34:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de8bd186-00ac-4e97-a9be-54883b412967
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-de8bd186-00ac-4e97-a9be-54883b412967","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
