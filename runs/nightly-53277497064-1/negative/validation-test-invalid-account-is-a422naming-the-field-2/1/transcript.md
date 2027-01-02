# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-50e53a6a1056, displayName=   , password=pw-af2185ac-0dd2-484a-a3b4-5406065697c1, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 415 | `qa-8f64a4d6-f2ae-4a79-91f0-86eccfa505f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8f64a4d6-f2ae-4a79-91f0-86eccfa505f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f64a4d6-f2ae-4a79-91f0-86eccfa505f6
Content-Type: application/json

--- request body ---
{"handle":"qa-50e53a6a1056","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 415 ms ---
Date: Sat, 02 Jan 2027 09:19:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f64a4d6-f2ae-4a79-91f0-86eccfa505f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-8f64a4d6-f2ae-4a79-91f0-86eccfa505f6","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
