# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-bd671fc8e8ef, displayName=   , password=pw-9f3ce722-4eb0-4ad2-8148-b6c3b8e9934d, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 445 | `qa-967ab99a-b314-44e9-95fd-204efad55d7a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-967ab99a-b314-44e9-95fd-204efad55d7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-967ab99a-b314-44e9-95fd-204efad55d7a
Content-Type: application/json

--- request body ---
{"handle":"qa-bd671fc8e8ef","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 445 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-967ab99a-b314-44e9-95fd-204efad55d7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-967ab99a-b314-44e9-95fd-204efad55d7a","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
