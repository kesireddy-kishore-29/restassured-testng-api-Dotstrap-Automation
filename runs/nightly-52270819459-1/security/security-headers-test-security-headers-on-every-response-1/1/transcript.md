# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007f498443e650@f3c01ed]

| | |
|---|---|
| Test | `com.qaautomation.tests.security.SecurityHeadersTest#securityHeadersOnEveryResponse[1]` |
| Features | FEAT-SEC-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /v1/accounts/me` | 401 | 374 | `qa-77408d59-b342-4f5f-bc0b-98546e8a4ed2` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-77408d59-b342-4f5f-bc0b-98546e8a4ed2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77408d59-b342-4f5f-bc0b-98546e8a4ed2
Content-Type: application/json

--- response: 401 in 374 ms ---
Date: Mon, 28 Dec 2026 09:57:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77408d59-b342-4f5f-bc0b-98546e8a4ed2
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
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-77408d59-b342-4f5f-bc0b-98546e8a4ed2"}
```
