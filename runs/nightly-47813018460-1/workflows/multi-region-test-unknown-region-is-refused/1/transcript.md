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
| 1 | `POST /v1/accounts` | 422 | 441 | `qa-ed8bf9ad-ad66-4f39-98be-1bcfad62184e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ed8bf9ad-ad66-4f39-98be-1bcfad62184e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed8bf9ad-ad66-4f39-98be-1bcfad62184e
Content-Type: application/json

--- request body ---
{"handle":"qa-b6dc8e3dc9f2","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 441 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed8bf9ad-ad66-4f39-98be-1bcfad62184e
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-ed8bf9ad-ad66-4f39-98be-1bcfad62184e","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
