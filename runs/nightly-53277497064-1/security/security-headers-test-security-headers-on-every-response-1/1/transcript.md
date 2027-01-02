# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007fe63443bd88@46c65c5b]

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
| 1 | `GET /v1/accounts/me` | 401 | 381 | `qa-4c37d3f3-5d5f-49b0-ab29-d87f28774e4e` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-4c37d3f3-5d5f-49b0-ab29-d87f28774e4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c37d3f3-5d5f-49b0-ab29-d87f28774e4e
Content-Type: application/json

--- response: 401 in 381 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c37d3f3-5d5f-49b0-ab29-d87f28774e4e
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

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-4c37d3f3-5d5f-49b0-ab29-d87f28774e4e"}
```
