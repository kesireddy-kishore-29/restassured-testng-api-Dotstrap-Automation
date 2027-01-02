# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-81273f0c1778, displayName=   , password=pw-bd779340-c4d8-4179-8751-9bd52103e144, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 391 | `qa-9d418259-c1c9-4bde-bc34-7d3591dec7de` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9d418259-c1c9-4bde-bc34-7d3591dec7de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d418259-c1c9-4bde-bc34-7d3591dec7de
Content-Type: application/json

--- request body ---
{"handle":"qa-81273f0c1778","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 391 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d418259-c1c9-4bde-bc34-7d3591dec7de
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-9d418259-c1c9-4bde-bc34-7d3591dec7de","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
