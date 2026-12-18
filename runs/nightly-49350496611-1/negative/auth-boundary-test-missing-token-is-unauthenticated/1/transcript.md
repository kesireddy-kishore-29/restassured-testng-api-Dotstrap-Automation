# Transcript: No token: 401 unauthenticated with a Bearer challenge

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#missingTokenIsUnauthenticated` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /v1/accounts/me` | 401 | 302 | `qa-b51e192c-4c0e-4505-8fbe-13feda4752eb` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-b51e192c-4c0e-4505-8fbe-13feda4752eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b51e192c-4c0e-4505-8fbe-13feda4752eb
Content-Type: application/json

--- response: 401 in 302 ms ---
Date: Mon, 14 Dec 2026 17:40:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b51e192c-4c0e-4505-8fbe-13feda4752eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-b51e192c-4c0e-4505-8fbe-13feda4752eb"}
```
