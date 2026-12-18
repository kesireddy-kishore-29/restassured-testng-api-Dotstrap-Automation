# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-2364d22b6c3b, displayName=   , password=pw-1d9335dc-30ef-485a-a2d0-4b951257ae1a, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 16 | `qa-ff220710-b4d4-4824-8701-513aca1ebce2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ff220710-b4d4-4824-8701-513aca1ebce2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff220710-b4d4-4824-8701-513aca1ebce2
Content-Type: application/json

--- request body ---
{"handle":"qa-2364d22b6c3b","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff220710-b4d4-4824-8701-513aca1ebce2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-ff220710-b4d4-4824-8701-513aca1ebce2","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
