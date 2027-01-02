# Transcript: An invalid account request is a 422 naming the field [unknown region, NewAccount[handle=qa-50e53a6a1056, displayName=Name, password=pw-af2185ac-0dd2-484a-a3b4-5406065697c1, region=mars], region]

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
| 1 | `POST /v1/accounts` | 422 | 13 | `qa-9d6f35b5-5d13-4d73-9bf5-0d5f50dd7b53` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9d6f35b5-5d13-4d73-9bf5-0d5f50dd7b53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d6f35b5-5d13-4d73-9bf5-0d5f50dd7b53
Content-Type: application/json

--- request body ---
{"handle":"qa-50e53a6a1056","displayName":"Name","password":"****","region":"mars"}

--- response: 422 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d6f35b5-5d13-4d73-9bf5-0d5f50dd7b53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-9d6f35b5-5d13-4d73-9bf5-0d5f50dd7b53","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
