# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-c4d02fb0ca58, displayName=   , password=pw-60fdc298-5b6f-4232-91af-00e0447c5337, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 23 | `qa-cfb9978f-1e35-4940-b30d-74f565edde64` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cfb9978f-1e35-4940-b30d-74f565edde64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb9978f-1e35-4940-b30d-74f565edde64
Content-Type: application/json

--- request body ---
{"handle":"qa-c4d02fb0ca58","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfb9978f-1e35-4940-b30d-74f565edde64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-cfb9978f-1e35-4940-b30d-74f565edde64","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
