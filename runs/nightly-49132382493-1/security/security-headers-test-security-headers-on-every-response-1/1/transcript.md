# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007f00f843b6b0@5c23cec9]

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
| 1 | `GET /v1/accounts/me` | 401 | 372 | `qa-cebd403a-f045-4263-a3ef-29336aa633f6` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-cebd403a-f045-4263-a3ef-29336aa633f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cebd403a-f045-4263-a3ef-29336aa633f6
Content-Type: application/json

--- response: 401 in 372 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cebd403a-f045-4263-a3ef-29336aa633f6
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

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-cebd403a-f045-4263-a3ef-29336aa633f6"}
```
