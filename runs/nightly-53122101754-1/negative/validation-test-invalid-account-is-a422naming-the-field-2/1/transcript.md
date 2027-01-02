# Transcript: An invalid account request is a 422 naming the field [blank display name, NewAccount[handle=qa-494994181734, displayName=   , password=pw-2ec57fa9-a507-4996-8d14-2a72061ecdb6, region=eu], displayName]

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
| 1 | `POST /v1/accounts` | 422 | 399 | `qa-df4793d0-7ee1-4415-ab19-1d1adc641a9c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-df4793d0-7ee1-4415-ab19-1d1adc641a9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df4793d0-7ee1-4415-ab19-1d1adc641a9c
Content-Type: application/json

--- request body ---
{"handle":"qa-494994181734","displayName":"   ","password":"****","region":"eu"}

--- response: 422 in 399 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df4793d0-7ee1-4415-ab19-1d1adc641a9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 313

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-df4793d0-7ee1-4415-ab19-1d1adc641a9c","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```
