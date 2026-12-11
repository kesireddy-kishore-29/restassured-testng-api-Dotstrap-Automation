# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-ab3cfa1e1424, displayName=Name, password=pw-42ef3aa0-8a72-4406-a3e4-54a4800cfa37, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 12 | `qa-d51fd0fa-3336-4891-85c1-d8ff2f8e947a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d51fd0fa-3336-4891-85c1-d8ff2f8e947a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d51fd0fa-3336-4891-85c1-d8ff2f8e947a
Content-Type: application/json

--- request body ---
{"handle":"qa-ab3cfa1e1424","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d51fd0fa-3336-4891-85c1-d8ff2f8e947a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-d51fd0fa-3336-4891-85c1-d8ff2f8e947a","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
