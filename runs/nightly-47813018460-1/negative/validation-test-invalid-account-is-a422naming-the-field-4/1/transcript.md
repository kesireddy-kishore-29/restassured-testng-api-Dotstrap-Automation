# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-65ca5fe4855d, displayName=Name, password=pw-f214a79e-8eb6-4a2d-a371-160cebcaa44a, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 10 | `qa-43c462f9-d085-4f42-96d7-77dc739f852b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-43c462f9-d085-4f42-96d7-77dc739f852b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43c462f9-d085-4f42-96d7-77dc739f852b
Content-Type: application/json

--- request body ---
{"handle":"qa-65ca5fe4855d","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43c462f9-d085-4f42-96d7-77dc739f852b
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-43c462f9-d085-4f42-96d7-77dc739f852b","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
