# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-bec7817f132b, displayName=   , password=pw-fe4d342c-1246-4362-8e04-da7d0f7c3360, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 391 | `qa-52679a83-97a6-424f-9485-4a6862db53e2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-52679a83-97a6-424f-9485-4a6862db53e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52679a83-97a6-424f-9485-4a6862db53e2
Content-Type: application/json

--- request body ---
{"handle":"qa-bec7817f132b","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 391 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52679a83-97a6-424f-9485-4a6862db53e2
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-52679a83-97a6-424f-9485-4a6862db53e2","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
