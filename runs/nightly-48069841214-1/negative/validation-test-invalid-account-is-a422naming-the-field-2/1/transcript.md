# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-d4ac1f648e96, displayName=   , password=pw-3a265fef-e7e7-495b-93c0-64696bed129f, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 486 | `qa-28c0b3cb-97ab-460e-83dd-4a2deb4b5766` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-28c0b3cb-97ab-460e-83dd-4a2deb4b5766

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28c0b3cb-97ab-460e-83dd-4a2deb4b5766
Content-Type: application/json

--- request body ---
{"handle":"qa-d4ac1f648e96","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 486 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28c0b3cb-97ab-460e-83dd-4a2deb4b5766
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-28c0b3cb-97ab-460e-83dd-4a2deb4b5766","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
