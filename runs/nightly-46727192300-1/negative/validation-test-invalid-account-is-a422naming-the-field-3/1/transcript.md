# Transcript: An invalid account request is a 422 naming the field [password too short, NewAccount[handle=qa-6b959444ce0a, displayName=Name, password=short, region=eu], password]

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#invalidAccountIsA422NamingTheField[3]` |
| Features | FEAT-ACCT-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 343 | `qa-4c0fdb07-618c-4877-b586-ab04e980b7b3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4c0fdb07-618c-4877-b586-ab04e980b7b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c0fdb07-618c-4877-b586-ab04e980b7b3
Content-Type: application/json

--- request body ---
{"handle":"qa-6b959444ce0a","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 343 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c0fdb07-618c-4877-b586-ab04e980b7b3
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
Content-Length: 299

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-4c0fdb07-618c-4877-b586-ab04e980b7b3","errors":[{"field":"password","message":"8-72 characters"}]}
```
