# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007f203443cdc8@11363589]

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
| 1 | `GET /v1/accounts/me` | 401 | 408 | `qa-e1d7686b-bcdc-42d4-a269-7ad620d26802` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-e1d7686b-bcdc-42d4-a269-7ad620d26802

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1d7686b-bcdc-42d4-a269-7ad620d26802
Content-Type: application/json

--- response: 401 in 408 ms ---
Date: Wed, 30 Dec 2026 09:31:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1d7686b-bcdc-42d4-a269-7ad620d26802
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-e1d7686b-bcdc-42d4-a269-7ad620d26802"}
```
