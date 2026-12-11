# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-03505edda6e6, displayName=   , password=pw-5a2efe9e-7df1-4a26-aecd-ef7e2374c7eb, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 451 | `qa-bd001995-5a13-4f1f-becf-dcb7a1d3efec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bd001995-5a13-4f1f-becf-dcb7a1d3efec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd001995-5a13-4f1f-becf-dcb7a1d3efec
Content-Type: application/json

--- request body ---
{"handle":"qa-03505edda6e6","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 451 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd001995-5a13-4f1f-becf-dcb7a1d3efec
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-bd001995-5a13-4f1f-becf-dcb7a1d3efec","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
