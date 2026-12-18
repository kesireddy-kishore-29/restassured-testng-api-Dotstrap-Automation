# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-5c55ae351e45, displayName=   , password=pw-1e8c4112-a47f-481c-96c9-29045eb6e59b, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 343 | `qa-da19fe28-d648-45fb-a2d0-1112d883355b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-da19fe28-d648-45fb-a2d0-1112d883355b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da19fe28-d648-45fb-a2d0-1112d883355b
Content-Type: application/json

--- request body ---
{"handle":"qa-5c55ae351e45","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 343 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da19fe28-d648-45fb-a2d0-1112d883355b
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-da19fe28-d648-45fb-a2d0-1112d883355b","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
