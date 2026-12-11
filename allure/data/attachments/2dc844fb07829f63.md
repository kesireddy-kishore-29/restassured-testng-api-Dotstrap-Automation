# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x0000763af043f768@77fca9f1]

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
| 1 | `GET /v1/accounts/me` | 401 | 328 | `qa-2cbc436a-7907-4692-a397-60a96e324d41` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-2cbc436a-7907-4692-a397-60a96e324d41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cbc436a-7907-4692-a397-60a96e324d41
Content-Type: application/json

--- response: 401 in 328 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cbc436a-7907-4692-a397-60a96e324d41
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

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-2cbc436a-7907-4692-a397-60a96e324d41"}
```
