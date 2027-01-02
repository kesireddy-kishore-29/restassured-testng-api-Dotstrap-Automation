# Transcript: An unknown home region is refused with 422

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#unknownRegionIsRefused` |
| Features | FEAT-REGION-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 61 | `qa-bd730cb6-c110-488a-b3e8-02e75d2d870c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bd730cb6-c110-488a-b3e8-02e75d2d870c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd730cb6-c110-488a-b3e8-02e75d2d870c
Content-Type: application/json

--- request body ---
{"handle":"qa-32dec8e6af1e","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 61 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd730cb6-c110-488a-b3e8-02e75d2d870c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-bd730cb6-c110-488a-b3e8-02e75d2d870c","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
