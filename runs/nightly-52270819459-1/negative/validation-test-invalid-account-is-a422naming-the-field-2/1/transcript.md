# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-079cdb4c2387, displayName=   , password=pw-6d741a98-257a-4ec0-a19d-a2fd537da1f2, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 351 | `qa-968440d9-038d-4d43-8891-8cda65d798e7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-968440d9-038d-4d43-8891-8cda65d798e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-968440d9-038d-4d43-8891-8cda65d798e7
Content-Type: application/json

--- request body ---
{"handle":"qa-079cdb4c2387","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 351 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-968440d9-038d-4d43-8891-8cda65d798e7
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-968440d9-038d-4d43-8891-8cda65d798e7","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
