# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-65ca5fe4855d, displayName=   , password=pw-f214a79e-8eb6-4a2d-a371-160cebcaa44a, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 292 | `qa-119f0910-06cb-436e-94a1-d98f8cf977b4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-119f0910-06cb-436e-94a1-d98f8cf977b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-119f0910-06cb-436e-94a1-d98f8cf977b4
Content-Type: application/json

--- request body ---
{"handle":"qa-65ca5fe4855d","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 292 ms ---
Date: Mon, 07 Dec 2026 11:44:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-119f0910-06cb-436e-94a1-d98f8cf977b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-119f0910-06cb-436e-94a1-d98f8cf977b4","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
