# Transcript: An invalid account request is a 422 naming the field [password too short, NewAccount[handle=qa-ab3cfa1e1424, displayName=Name, password=short, region=eu], password]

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
| 1 | `POST /v1/accounts` | 422 | 500 | `qa-a90ef711-6d2d-4fb1-9efa-4d1b18a558dd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a90ef711-6d2d-4fb1-9efa-4d1b18a558dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90ef711-6d2d-4fb1-9efa-4d1b18a558dd
Content-Type: application/json

--- request body ---
{"handle":"qa-ab3cfa1e1424","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 500 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a90ef711-6d2d-4fb1-9efa-4d1b18a558dd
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-a90ef711-6d2d-4fb1-9efa-4d1b18a558dd","errors":[{"field":"password","message":"8-72 characters"}]}
```
