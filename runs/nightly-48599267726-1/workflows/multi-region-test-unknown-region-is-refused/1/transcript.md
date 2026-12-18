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
| 1 | `POST /v1/accounts` | 422 | 41 | `qa-ba655c1a-616f-4384-b4d6-6c218be2c8d3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ba655c1a-616f-4384-b4d6-6c218be2c8d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba655c1a-616f-4384-b4d6-6c218be2c8d3
Content-Type: application/json

--- request body ---
{"handle":"qa-94beb2a1d8c2","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 41 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba655c1a-616f-4384-b4d6-6c218be2c8d3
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-ba655c1a-616f-4384-b4d6-6c218be2c8d3","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
