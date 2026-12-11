# Transcript: Every protected operation answers a missing token with a 401 problem [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[13]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/credits/purchases` | 401 | 26 | `qa-c56dcbe2-cfaa-4a24-a2d2-2b8b3cdeae28` |

## 1. POST /v1/credits/purchases

```text
#1 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c56dcbe2-cfaa-4a24-a2d2-2b8b3cdeae28

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e14f7dec46e543c7b7e6fe0fd40298c6
X-Correlation-Id: qa-c56dcbe2-cfaa-4a24-a2d2-2b8b3cdeae28
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 401 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c56dcbe2-cfaa-4a24-a2d2-2b8b3cdeae28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 7
WWW-Authenticate: Bearer
Content-Length: 256

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/credits/purchases","correlationId":"qa-c56dcbe2-cfaa-4a24-a2d2-2b8b3cdeae28"}
```
