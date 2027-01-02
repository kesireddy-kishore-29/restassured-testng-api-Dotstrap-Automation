# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-494994181734, displayName=Name, password=pw-2ec57fa9-a507-4996-8d14-2a72061ecdb6, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 12 | `qa-9f6379a9-6b7f-4cb8-800c-61bb3b72ef56` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9f6379a9-6b7f-4cb8-800c-61bb3b72ef56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f6379a9-6b7f-4cb8-800c-61bb3b72ef56
Content-Type: application/json

--- request body ---
{"handle":"qa-494994181734","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f6379a9-6b7f-4cb8-800c-61bb3b72ef56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-9f6379a9-6b7f-4cb8-800c-61bb3b72ef56","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
