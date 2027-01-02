# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-b8e32b7130ca, displayName=   , password=pw-1560b2e2-8f9f-4c31-9571-7ab87f375acd, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 31 | `qa-53195c8c-803f-46c4-a9da-4d7cf85c999d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-53195c8c-803f-46c4-a9da-4d7cf85c999d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53195c8c-803f-46c4-a9da-4d7cf85c999d
Content-Type: application/json

--- request body ---
{"handle":"qa-b8e32b7130ca","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53195c8c-803f-46c4-a9da-4d7cf85c999d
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
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-53195c8c-803f-46c4-a9da-4d7cf85c999d","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
