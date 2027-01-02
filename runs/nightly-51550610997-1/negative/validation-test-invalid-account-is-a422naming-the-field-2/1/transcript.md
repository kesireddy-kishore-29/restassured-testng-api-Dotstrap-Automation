# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-766de8555f85, displayName=   , password=pw-f37e5fda-acae-4c9e-bd4b-0b629d0f8d06, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 22 | `qa-9480afb0-626c-41a1-8186-b7e6709803e7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9480afb0-626c-41a1-8186-b7e6709803e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9480afb0-626c-41a1-8186-b7e6709803e7
Content-Type: application/json

--- request body ---
{"handle":"qa-766de8555f85","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9480afb0-626c-41a1-8186-b7e6709803e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-9480afb0-626c-41a1-8186-b7e6709803e7","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
