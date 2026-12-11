# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-d4ac1f648e96, displayName=Name, password=pw-3a265fef-e7e7-495b-93c0-64696bed129f, region=mars], region]

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#invalidAccountIsA422NamingTheField[4]` |
| Features | FEAT-ACCT-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 24 | `qa-9be2abaf-093e-4f62-945c-a4775bde3565` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9be2abaf-093e-4f62-945c-a4775bde3565

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be2abaf-093e-4f62-945c-a4775bde3565
Content-Type: application/json

--- request body ---
{"handle":"qa-d4ac1f648e96","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9be2abaf-093e-4f62-945c-a4775bde3565
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-9be2abaf-093e-4f62-945c-a4775bde3565","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
