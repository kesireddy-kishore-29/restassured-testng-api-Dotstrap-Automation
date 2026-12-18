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
| 1 | `POST /v1/credits/purchases` | 401 | 40 | `qa-3cbc05ab-ce92-4754-8f3f-a6cabcbe069a` |

## 1. POST /v1/credits/purchases

```text
#1 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3cbc05ab-ce92-4754-8f3f-a6cabcbe069a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f31e66721a8046b98f3ebd2acb8d4782
X-Correlation-Id: qa-3cbc05ab-ce92-4754-8f3f-a6cabcbe069a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 401 in 40 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3cbc05ab-ce92-4754-8f3f-a6cabcbe069a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 9
WWW-Authenticate: Bearer
Content-Length: 256

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/credits/purchases","correlationId":"qa-3cbc05ab-ce92-4754-8f3f-a6cabcbe069a"}
```
