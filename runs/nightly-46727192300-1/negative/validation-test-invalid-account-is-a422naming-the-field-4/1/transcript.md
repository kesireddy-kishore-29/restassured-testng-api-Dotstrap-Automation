# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-6b959444ce0a, displayName=Name, password=pw-c43a3426-6245-49fb-afe7-6663bd39b40d, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 33 | `qa-52043e3e-9cd9-4b17-81bd-169839b65ed6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-52043e3e-9cd9-4b17-81bd-169839b65ed6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52043e3e-9cd9-4b17-81bd-169839b65ed6
Content-Type: application/json

--- request body ---
{"handle":"qa-6b959444ce0a","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52043e3e-9cd9-4b17-81bd-169839b65ed6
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-52043e3e-9cd9-4b17-81bd-169839b65ed6","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
