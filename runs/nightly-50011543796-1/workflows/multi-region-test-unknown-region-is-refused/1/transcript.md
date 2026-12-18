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
| 1 | `POST /v1/accounts` | 422 | 430 | `qa-2a383287-a061-4c30-8da3-b3831b167b75` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2a383287-a061-4c30-8da3-b3831b167b75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a383287-a061-4c30-8da3-b3831b167b75
Content-Type: application/json

--- request body ---
{"handle":"qa-76ba65ac0a22","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 430 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a383287-a061-4c30-8da3-b3831b167b75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-2a383287-a061-4c30-8da3-b3831b167b75","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
