# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-81273f0c1778, displayName=Name, password=pw-bd779340-c4d8-4179-8751-9bd52103e144, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 7 | `qa-fe7dd349-8c31-419e-a777-2082046401f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fe7dd349-8c31-419e-a777-2082046401f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe7dd349-8c31-419e-a777-2082046401f7
Content-Type: application/json

--- request body ---
{"handle":"qa-81273f0c1778","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe7dd349-8c31-419e-a777-2082046401f7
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
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-fe7dd349-8c31-419e-a777-2082046401f7","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
