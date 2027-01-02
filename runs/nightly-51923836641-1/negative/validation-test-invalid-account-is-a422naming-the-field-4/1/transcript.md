# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-ca73d21837f9, displayName=Name, password=pw-25639318-123a-4b10-818e-7c302c39b5c1, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 15 | `qa-96c0aa6f-33bf-4fdd-b564-907dd129f404` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-96c0aa6f-33bf-4fdd-b564-907dd129f404

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c0aa6f-33bf-4fdd-b564-907dd129f404
Content-Type: application/json

--- request body ---
{"handle":"qa-ca73d21837f9","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96c0aa6f-33bf-4fdd-b564-907dd129f404
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-96c0aa6f-33bf-4fdd-b564-907dd129f404","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
