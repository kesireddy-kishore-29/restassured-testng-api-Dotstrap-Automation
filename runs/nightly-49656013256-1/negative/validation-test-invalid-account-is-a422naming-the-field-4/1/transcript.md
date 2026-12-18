# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-bec7817f132b, displayName=Name, password=pw-fe4d342c-1246-4362-8e04-da7d0f7c3360, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 21 | `qa-f5d6534a-2d41-48ec-b3fa-17d1d7c20152` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f5d6534a-2d41-48ec-b3fa-17d1d7c20152

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5d6534a-2d41-48ec-b3fa-17d1d7c20152
Content-Type: application/json

--- request body ---
{"handle":"qa-bec7817f132b","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5d6534a-2d41-48ec-b3fa-17d1d7c20152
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-f5d6534a-2d41-48ec-b3fa-17d1d7c20152","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
