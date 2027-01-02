# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-b8e32b7130ca, displayName=Name, password=pw-1560b2e2-8f9f-4c31-9571-7ab87f375acd, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 13 | `qa-4bc3be43-40b6-439e-9a17-e00abba1cb8b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4bc3be43-40b6-439e-9a17-e00abba1cb8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bc3be43-40b6-439e-9a17-e00abba1cb8b
Content-Type: application/json

--- request body ---
{"handle":"qa-b8e32b7130ca","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4bc3be43-40b6-439e-9a17-e00abba1cb8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-4bc3be43-40b6-439e-9a17-e00abba1cb8b","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
