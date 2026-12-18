# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x0000744c1443df20@548b923f]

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
| 1 | `GET /v1/accounts/me` | 401 | 348 | `qa-62c37e11-25eb-408e-8a21-7e141e79e6a0` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-62c37e11-25eb-408e-8a21-7e141e79e6a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62c37e11-25eb-408e-8a21-7e141e79e6a0
Content-Type: application/json

--- response: 401 in 348 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62c37e11-25eb-408e-8a21-7e141e79e6a0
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
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-62c37e11-25eb-408e-8a21-7e141e79e6a0"}
```
