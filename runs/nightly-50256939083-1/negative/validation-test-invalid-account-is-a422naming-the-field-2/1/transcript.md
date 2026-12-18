# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-16a70d90a1ab, displayName=   , password=pw-9b6bcfba-49a3-4333-83f0-a32b5484958a, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 24 | `qa-2b4886f2-995d-4666-b745-e62f7b0d3ada` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2b4886f2-995d-4666-b745-e62f7b0d3ada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b4886f2-995d-4666-b745-e62f7b0d3ada
Content-Type: application/json

--- request body ---
{"handle":"qa-16a70d90a1ab","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b4886f2-995d-4666-b745-e62f7b0d3ada
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-2b4886f2-995d-4666-b745-e62f7b0d3ada","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
