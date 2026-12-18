# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007c0e2c43e8b8@4f30e74d]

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
| 1 | `GET /v1/accounts/me` | 401 | 297 | `qa-7112969c-624e-4f72-8bce-f2ab03ccc1cc` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-7112969c-624e-4f72-8bce-f2ab03ccc1cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7112969c-624e-4f72-8bce-f2ab03ccc1cc
Content-Type: application/json

--- response: 401 in 297 ms ---
Date: Thu, 17 Dec 2026 08:35:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7112969c-624e-4f72-8bce-f2ab03ccc1cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-7112969c-624e-4f72-8bce-f2ab03ccc1cc"}
```
