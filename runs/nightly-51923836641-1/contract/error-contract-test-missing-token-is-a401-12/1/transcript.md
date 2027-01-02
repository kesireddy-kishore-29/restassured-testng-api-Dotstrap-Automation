# Transcript: Every protected operation answers a missing token with a 401 problem [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[12]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /v1/credits/ledger` | 401 | 23 | `qa-c4589dbd-48e7-4f77-9eff-57ef73ad61ac` |

## 1. GET /v1/credits/ledger

```text
#1 GET http://localhost:7070/v1/credits/ledger
correlation: qa-c4589dbd-48e7-4f77-9eff-57ef73ad61ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4589dbd-48e7-4f77-9eff-57ef73ad61ac
Content-Type: application/json

--- response: 401 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4589dbd-48e7-4f77-9eff-57ef73ad61ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
WWW-Authenticate: Bearer
Content-Length: 253

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/credits/ledger","correlationId":"qa-c4589dbd-48e7-4f77-9eff-57ef73ad61ac"}
```
