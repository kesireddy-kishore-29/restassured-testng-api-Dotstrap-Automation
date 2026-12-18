# Transcript: Every protected operation answers a missing token with a 401 problem [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /v1/accounts/me` | 401 | 425 | `qa-17afe12d-3d8f-40fa-aa21-b2f0c0a09659` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-17afe12d-3d8f-40fa-aa21-b2f0c0a09659

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17afe12d-3d8f-40fa-aa21-b2f0c0a09659
Content-Type: application/json

--- response: 401 in 425 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17afe12d-3d8f-40fa-aa21-b2f0c0a09659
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

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-17afe12d-3d8f-40fa-aa21-b2f0c0a09659"}
```
