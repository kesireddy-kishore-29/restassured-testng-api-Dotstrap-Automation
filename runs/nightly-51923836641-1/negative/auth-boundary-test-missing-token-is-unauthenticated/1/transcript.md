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
| 1 | `GET /v1/accounts/me` | 401 | 13 | `qa-79ed7bfa-acfb-4b41-99d7-a001e85ccab5` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-79ed7bfa-acfb-4b41-99d7-a001e85ccab5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79ed7bfa-acfb-4b41-99d7-a001e85ccab5
Content-Type: application/json

--- response: 401 in 13 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79ed7bfa-acfb-4b41-99d7-a001e85ccab5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-79ed7bfa-acfb-4b41-99d7-a001e85ccab5"}
```
