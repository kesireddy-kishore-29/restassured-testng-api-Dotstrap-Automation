# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x000071155443b4a8@7e87acc2]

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
| 1 | `GET /v1/accounts/me` | 401 | 314 | `qa-15613cb7-55e5-4788-9bd1-22641668cc7e` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-15613cb7-55e5-4788-9bd1-22641668cc7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15613cb7-55e5-4788-9bd1-22641668cc7e
Content-Type: application/json

--- response: 401 in 314 ms ---
Date: Wed, 09 Dec 2026 15:03:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15613cb7-55e5-4788-9bd1-22641668cc7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-15613cb7-55e5-4788-9bd1-22641668cc7e"}
```
