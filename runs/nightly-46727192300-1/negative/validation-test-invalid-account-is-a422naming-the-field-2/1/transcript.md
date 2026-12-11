# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-6b959444ce0a, displayName=   , password=pw-c43a3426-6245-49fb-afe7-6663bd39b40d, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 347 | `qa-06e1f82f-aa59-407a-aba6-1cdf1ce7f75c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-06e1f82f-aa59-407a-aba6-1cdf1ce7f75c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06e1f82f-aa59-407a-aba6-1cdf1ce7f75c
Content-Type: application/json

--- request body ---
{"handle":"qa-6b959444ce0a","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 347 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06e1f82f-aa59-407a-aba6-1cdf1ce7f75c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-06e1f82f-aa59-407a-aba6-1cdf1ce7f75c","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
