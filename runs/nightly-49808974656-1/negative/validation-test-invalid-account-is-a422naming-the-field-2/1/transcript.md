# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-cfa5d4aff9ff, displayName=   , password=pw-31e9d454-b642-4f69-b485-c291261f8b99, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 377 | `qa-a08b131f-8fb1-4ffa-8cf0-948f7d9258d7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a08b131f-8fb1-4ffa-8cf0-948f7d9258d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a08b131f-8fb1-4ffa-8cf0-948f7d9258d7
Content-Type: application/json

--- request body ---
{"handle":"qa-cfa5d4aff9ff","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 377 ms ---
Date: Wed, 16 Dec 2026 13:34:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a08b131f-8fb1-4ffa-8cf0-948f7d9258d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-a08b131f-8fb1-4ffa-8cf0-948f7d9258d7","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
