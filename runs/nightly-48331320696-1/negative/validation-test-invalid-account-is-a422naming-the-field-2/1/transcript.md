# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-ec7c02a22bd4, displayName=   , password=pw-599e640f-f982-4109-bbda-63930bad9573, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 495 | `qa-fc254cc6-78a7-4c1c-95c1-7163d7889c4c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fc254cc6-78a7-4c1c-95c1-7163d7889c4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc254cc6-78a7-4c1c-95c1-7163d7889c4c
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7c02a22bd4","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 495 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc254cc6-78a7-4c1c-95c1-7163d7889c4c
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-fc254cc6-78a7-4c1c-95c1-7163d7889c4c","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
