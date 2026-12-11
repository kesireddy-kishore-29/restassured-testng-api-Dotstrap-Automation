# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-bd671fc8e8ef, displayName=Name, password=pw-9f3ce722-4eb0-4ad2-8148-b6c3b8e9934d, region=mars], region]

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#invalidAccountIsA422NamingTheField[4]` |
| Features | FEAT-ACCT-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 22 | `qa-5cdce8c0-b529-4e26-8357-011f71a01ae3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5cdce8c0-b529-4e26-8357-011f71a01ae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cdce8c0-b529-4e26-8357-011f71a01ae3
Content-Type: application/json

--- request body ---
{"handle":"qa-bd671fc8e8ef","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5cdce8c0-b529-4e26-8357-011f71a01ae3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-5cdce8c0-b529-4e26-8357-011f71a01ae3","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
