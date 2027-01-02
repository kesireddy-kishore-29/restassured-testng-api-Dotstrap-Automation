# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-ca73d21837f9, displayName=   , password=pw-25639318-123a-4b10-818e-7c302c39b5c1, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 368 | `qa-08161dad-3d21-4549-8d59-19d07788ce02` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-08161dad-3d21-4549-8d59-19d07788ce02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08161dad-3d21-4549-8d59-19d07788ce02
Content-Type: application/json

--- request body ---
{"handle":"qa-ca73d21837f9","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 368 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08161dad-3d21-4549-8d59-19d07788ce02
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-08161dad-3d21-4549-8d59-19d07788ce02","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
