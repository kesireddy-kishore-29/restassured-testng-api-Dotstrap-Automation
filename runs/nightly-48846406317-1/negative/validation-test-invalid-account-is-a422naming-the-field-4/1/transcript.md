# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-c2d3ab42784a, displayName=Name, password=pw-e9c31055-85a9-4b28-8147-328bf3301858, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 23 | `qa-8cae8f17-021e-4aba-9d0b-db130d487f5a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8cae8f17-021e-4aba-9d0b-db130d487f5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cae8f17-021e-4aba-9d0b-db130d487f5a
Content-Type: application/json

--- request body ---
{"handle":"qa-c2d3ab42784a","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8cae8f17-021e-4aba-9d0b-db130d487f5a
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-8cae8f17-021e-4aba-9d0b-db130d487f5a","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
