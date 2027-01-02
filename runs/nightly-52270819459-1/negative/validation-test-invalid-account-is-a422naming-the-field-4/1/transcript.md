# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-079cdb4c2387, displayName=Name, password=pw-6d741a98-257a-4ec0-a19d-a2fd537da1f2, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 18 | `qa-248f2807-8ea1-4bc7-80ea-0f6f621f074b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-248f2807-8ea1-4bc7-80ea-0f6f621f074b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-248f2807-8ea1-4bc7-80ea-0f6f621f074b
Content-Type: application/json

--- request body ---
{"handle":"qa-079cdb4c2387","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-248f2807-8ea1-4bc7-80ea-0f6f621f074b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-248f2807-8ea1-4bc7-80ea-0f6f621f074b","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
