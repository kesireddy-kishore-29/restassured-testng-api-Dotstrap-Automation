# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-5c55ae351e45, displayName=Name, password=pw-1e8c4112-a47f-481c-96c9-29045eb6e59b, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 11 | `qa-15b03d5e-5006-45cb-85c5-b49ff305d135` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-15b03d5e-5006-45cb-85c5-b49ff305d135

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15b03d5e-5006-45cb-85c5-b49ff305d135
Content-Type: application/json

--- request body ---
{"handle":"qa-5c55ae351e45","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15b03d5e-5006-45cb-85c5-b49ff305d135
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-15b03d5e-5006-45cb-85c5-b49ff305d135","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
