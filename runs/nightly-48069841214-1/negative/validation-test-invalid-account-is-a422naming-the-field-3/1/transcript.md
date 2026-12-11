# Transcript: An invalid account request is a 422 naming the field [password too short, NewAccount[handle=qa-d4ac1f648e96, displayName=Name, password=short, region=eu], password]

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
| 1 | `POST /v1/accounts` | 422 | 481 | `qa-5d965ede-605a-4598-8b1d-f4a9717026f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5d965ede-605a-4598-8b1d-f4a9717026f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d965ede-605a-4598-8b1d-f4a9717026f9
Content-Type: application/json

--- request body ---
{"handle":"qa-d4ac1f648e96","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 481 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d965ede-605a-4598-8b1d-f4a9717026f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Content-Length: 299

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-5d965ede-605a-4598-8b1d-f4a9717026f9","errors":[{"field":"password","message":"8-72 characters"}]}
```
