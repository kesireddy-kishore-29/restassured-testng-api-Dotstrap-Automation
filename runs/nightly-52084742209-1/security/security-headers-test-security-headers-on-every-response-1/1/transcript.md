# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007fa02843c218@6d37346b]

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
| 1 | `GET /v1/accounts/me` | 401 | 371 | `qa-b584ac3d-07fb-4bc0-bcd9-347c9f7a67b5` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-b584ac3d-07fb-4bc0-bcd9-347c9f7a67b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b584ac3d-07fb-4bc0-bcd9-347c9f7a67b5
Content-Type: application/json

--- response: 401 in 371 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b584ac3d-07fb-4bc0-bcd9-347c9f7a67b5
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

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-b584ac3d-07fb-4bc0-bcd9-347c9f7a67b5"}
```
