# Transcript: Every response carries the security headers and no server banner [401 problem, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x000071552c43bdc8@4f30e74d]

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
| 1 | `GET /v1/accounts/me` | 401 | 381 | `qa-fdd5a556-af6a-44e5-8e60-9fb1c1adadfa` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdd5a556-af6a-44e5-8e60-9fb1c1adadfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdd5a556-af6a-44e5-8e60-9fb1c1adadfa
Content-Type: application/json

--- response: 401 in 381 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fdd5a556-af6a-44e5-8e60-9fb1c1adadfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-fdd5a556-af6a-44e5-8e60-9fb1c1adadfa"}
```
