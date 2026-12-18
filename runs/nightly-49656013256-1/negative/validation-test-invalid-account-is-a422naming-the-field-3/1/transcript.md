# Transcript: An invalid account request is a 422 naming the field [password too short, NewAccount[handle=qa-bec7817f132b, displayName=Name, password=short, region=eu], password]

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#invalidAccountIsA422NamingTheField[3]` |
| Features | FEAT-ACCT-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 401 | `qa-c975e331-79c0-43f8-8ca4-af7239ae802b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c975e331-79c0-43f8-8ca4-af7239ae802b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c975e331-79c0-43f8-8ca4-af7239ae802b
Content-Type: application/json

--- request body ---
{"handle":"qa-bec7817f132b","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 401 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c975e331-79c0-43f8-8ca4-af7239ae802b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Content-Length: 299

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-c975e331-79c0-43f8-8ca4-af7239ae802b","errors":[{"field":"password","message":"8-72 characters"}]}
```
