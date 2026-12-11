# Transcript: Every protected operation answers a missing token with a 401 problem [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /v1/accounts/{handle}` | 401 | 23 | `qa-09e8e43a-f90a-44d8-a661-3ffd5dcd7be1` |

## 1. GET /v1/accounts/{handle}

```text
#1 GET http://localhost:7070/v1/accounts/qa-anyone
correlation: qa-09e8e43a-f90a-44d8-a661-3ffd5dcd7be1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09e8e43a-f90a-44d8-a661-3ffd5dcd7be1
Content-Type: application/json

--- response: 401 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09e8e43a-f90a-44d8-a661-3ffd5dcd7be1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
WWW-Authenticate: Bearer
Content-Length: 257

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/qa-anyone","correlationId":"qa-09e8e43a-f90a-44d8-a661-3ffd5dcd7be1"}
```
