# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-ec7c02a22bd4, displayName=Name, password=pw-599e640f-f982-4109-bbda-63930bad9573, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 25 | `qa-b64b0273-b585-4d8a-a77b-bd758e690f58` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b64b0273-b585-4d8a-a77b-bd758e690f58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b64b0273-b585-4d8a-a77b-bd758e690f58
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7c02a22bd4","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b64b0273-b585-4d8a-a77b-bd758e690f58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-b64b0273-b585-4d8a-a77b-bd758e690f58","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
