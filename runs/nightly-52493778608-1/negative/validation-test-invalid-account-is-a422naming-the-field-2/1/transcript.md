# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-ce159934d2ce, displayName=   , password=pw-dd98a417-625e-4afc-bd60-19bf906bb521, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 19 | `qa-a56feaf7-dc9a-43c2-b7b9-d4e572e494e4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a56feaf7-dc9a-43c2-b7b9-d4e572e494e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a56feaf7-dc9a-43c2-b7b9-d4e572e494e4
Content-Type: application/json

--- request body ---
{"handle":"qa-ce159934d2ce","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a56feaf7-dc9a-43c2-b7b9-d4e572e494e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-a56feaf7-dc9a-43c2-b7b9-d4e572e494e4","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
