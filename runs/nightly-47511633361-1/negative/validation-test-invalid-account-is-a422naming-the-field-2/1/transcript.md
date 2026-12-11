# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-ab3cfa1e1424, displayName=   , password=pw-42ef3aa0-8a72-4406-a3e4-54a4800cfa37, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 500 | `qa-326196a2-5157-4dff-a3e2-04f0f943c6b4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-326196a2-5157-4dff-a3e2-04f0f943c6b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-326196a2-5157-4dff-a3e2-04f0f943c6b4
Content-Type: application/json

--- request body ---
{"handle":"qa-ab3cfa1e1424","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 500 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-326196a2-5157-4dff-a3e2-04f0f943c6b4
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-326196a2-5157-4dff-a3e2-04f0f943c6b4","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
