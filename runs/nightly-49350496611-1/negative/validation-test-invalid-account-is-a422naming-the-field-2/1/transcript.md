# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-959a96fef210, displayName=   , password=pw-d5ad0743-b1b3-4e1e-9a30-f12f4c16b2cf, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 312 | `qa-a5582b8b-d574-4c9e-a511-1aeee578fd44` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a5582b8b-d574-4c9e-a511-1aeee578fd44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5582b8b-d574-4c9e-a511-1aeee578fd44
Content-Type: application/json

--- request body ---
{"handle":"qa-959a96fef210","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 312 ms ---
Date: Mon, 14 Dec 2026 17:40:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5582b8b-d574-4c9e-a511-1aeee578fd44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-a5582b8b-d574-4c9e-a511-1aeee578fd44","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
