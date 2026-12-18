# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-c6d0e037b7c2, displayName=   , password=pw-fc4c1b89-eef6-4c02-b6d4-945b6ae0d211, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 439 | `qa-d409e795-21ed-425c-8a35-5c21b3dc8578` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d409e795-21ed-425c-8a35-5c21b3dc8578

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d409e795-21ed-425c-8a35-5c21b3dc8578
Content-Type: application/json

--- request body ---
{"handle":"qa-c6d0e037b7c2","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 439 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d409e795-21ed-425c-8a35-5c21b3dc8578
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-d409e795-21ed-425c-8a35-5c21b3dc8578","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
