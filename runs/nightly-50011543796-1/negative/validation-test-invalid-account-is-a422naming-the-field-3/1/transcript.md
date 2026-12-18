# Transcript: An invalid account request is a 422 naming the field [password too short, NewAccount[handle=qa-2364d22b6c3b, displayName=Name, password=short, region=eu], password]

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
| 1 | `POST /v1/accounts` | 422 | 15 | `qa-7e61e96d-e7c1-4d94-9ae7-fb644e97c5f0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7e61e96d-e7c1-4d94-9ae7-fb644e97c5f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e61e96d-e7c1-4d94-9ae7-fb644e97c5f0
Content-Type: application/json

--- request body ---
{"handle":"qa-2364d22b6c3b","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e61e96d-e7c1-4d94-9ae7-fb644e97c5f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 299

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-7e61e96d-e7c1-4d94-9ae7-fb644e97c5f0","errors":[{"field":"password","message":"8-72 characters"}]}
```
