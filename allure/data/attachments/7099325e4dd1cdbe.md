# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-c2d3ab42784a, displayName=   , password=pw-e9c31055-85a9-4b28-8147-328bf3301858, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 389 | `qa-cd466604-87e6-4881-a554-92901c0c9a59` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd466604-87e6-4881-a554-92901c0c9a59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd466604-87e6-4881-a554-92901c0c9a59
Content-Type: application/json

--- request body ---
{"handle":"qa-c2d3ab42784a","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 389 ms ---
Date: Fri, 11 Dec 2026 18:22:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd466604-87e6-4881-a554-92901c0c9a59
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-cd466604-87e6-4881-a554-92901c0c9a59","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
