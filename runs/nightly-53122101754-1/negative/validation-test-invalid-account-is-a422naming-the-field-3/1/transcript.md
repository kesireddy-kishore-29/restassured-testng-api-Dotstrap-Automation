# Transcript: An invalid account request is a 422 naming the field [password too short, NewAccount[handle=qa-494994181734, displayName=Name, password=short, region=eu], password]

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#invalidAccountIsA422NamingTheField[3]` |
| Features | FEAT-ACCT-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 390 | `qa-b5bbe34b-7911-4dac-8311-c84c0e3b8961` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5bbe34b-7911-4dac-8311-c84c0e3b8961

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5bbe34b-7911-4dac-8311-c84c0e3b8961
Content-Type: application/json

--- request body ---
{"handle":"qa-494994181734","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 390 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5bbe34b-7911-4dac-8311-c84c0e3b8961
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 299

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-b5bbe34b-7911-4dac-8311-c84c0e3b8961","errors":[{"field":"password","message":"8-72 characters"}]}
```
