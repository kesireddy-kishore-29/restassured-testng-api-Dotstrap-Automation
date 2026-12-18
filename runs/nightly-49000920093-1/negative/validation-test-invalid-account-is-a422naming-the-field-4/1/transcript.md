# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-c6d0e037b7c2, displayName=Name, password=pw-fc4c1b89-eef6-4c02-b6d4-945b6ae0d211, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 16 | `qa-d866ea83-c54a-43ed-ae24-1435bedcb7f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d866ea83-c54a-43ed-ae24-1435bedcb7f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d866ea83-c54a-43ed-ae24-1435bedcb7f7
Content-Type: application/json

--- request body ---
{"handle":"qa-c6d0e037b7c2","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d866ea83-c54a-43ed-ae24-1435bedcb7f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-d866ea83-c54a-43ed-ae24-1435bedcb7f7","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
