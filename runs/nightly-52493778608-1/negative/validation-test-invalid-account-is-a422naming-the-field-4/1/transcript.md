# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-ce159934d2ce, displayName=Name, password=pw-dd98a417-625e-4afc-bd60-19bf906bb521, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 9 | `qa-e396429b-f5af-464c-a0d8-95bfebdd2f16` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e396429b-f5af-464c-a0d8-95bfebdd2f16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e396429b-f5af-464c-a0d8-95bfebdd2f16
Content-Type: application/json

--- request body ---
{"handle":"qa-ce159934d2ce","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e396429b-f5af-464c-a0d8-95bfebdd2f16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-e396429b-f5af-464c-a0d8-95bfebdd2f16","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
