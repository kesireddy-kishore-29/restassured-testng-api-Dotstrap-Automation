# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-959a96fef210, displayName=Name, password=pw-d5ad0743-b1b3-4e1e-9a30-f12f4c16b2cf, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 7 | `qa-886894bb-05e2-4600-a180-9000c36494dc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-886894bb-05e2-4600-a180-9000c36494dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-886894bb-05e2-4600-a180-9000c36494dc
Content-Type: application/json

--- request body ---
{"handle":"qa-959a96fef210","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-886894bb-05e2-4600-a180-9000c36494dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-886894bb-05e2-4600-a180-9000c36494dc","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
