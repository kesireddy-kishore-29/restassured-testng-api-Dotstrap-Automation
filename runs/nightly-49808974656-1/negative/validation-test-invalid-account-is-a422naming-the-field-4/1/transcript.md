# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-cfa5d4aff9ff, displayName=Name, password=pw-31e9d454-b642-4f69-b485-c291261f8b99, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 32 | `qa-2948b317-ad3b-44c2-9608-3065d2ec88b3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2948b317-ad3b-44c2-9608-3065d2ec88b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2948b317-ad3b-44c2-9608-3065d2ec88b3
Content-Type: application/json

--- request body ---
{"handle":"qa-cfa5d4aff9ff","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 32 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2948b317-ad3b-44c2-9608-3065d2ec88b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-2948b317-ad3b-44c2-9608-3065d2ec88b3","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
