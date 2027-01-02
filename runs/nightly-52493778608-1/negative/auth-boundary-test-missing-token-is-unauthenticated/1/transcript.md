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
| 1 | `GET /v1/accounts/me` | 401 | 479 | `qa-12a13284-6d30-4ade-a6f9-d32c68ca175d` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-12a13284-6d30-4ade-a6f9-d32c68ca175d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12a13284-6d30-4ade-a6f9-d32c68ca175d
Content-Type: application/json

--- response: 401 in 479 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12a13284-6d30-4ade-a6f9-d32c68ca175d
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

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-12a13284-6d30-4ade-a6f9-d32c68ca175d"}
```
