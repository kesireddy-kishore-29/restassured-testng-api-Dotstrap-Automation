# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-edac39a1042d, displayName=   , password=pw-782c83e4-0ef9-4b1e-b396-b4e9965e64c6, region=eu], displayName]

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#invalidAccountIsA422NamingTheField[2]` |
| Features | FEAT-ACCT-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 322 | `qa-7da2dc3d-e910-43e6-9c5b-266dc1cf8b72` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7da2dc3d-e910-43e6-9c5b-266dc1cf8b72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7da2dc3d-e910-43e6-9c5b-266dc1cf8b72
Content-Type: application/json

--- request body ---
{"handle":"qa-edac39a1042d","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 322 ms ---
Date: Thu, 10 Dec 2026 16:58:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7da2dc3d-e910-43e6-9c5b-266dc1cf8b72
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
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-7da2dc3d-e910-43e6-9c5b-266dc1cf8b72","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
