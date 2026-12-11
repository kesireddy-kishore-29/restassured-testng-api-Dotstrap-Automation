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
| 1 | `GET /v1/accounts/me` | 401 | 29 | `qa-09dd0a5f-bd50-49fe-93e3-a0e4b1176a9c` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-09dd0a5f-bd50-49fe-93e3-a0e4b1176a9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09dd0a5f-bd50-49fe-93e3-a0e4b1176a9c
Content-Type: application/json

--- response: 401 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09dd0a5f-bd50-49fe-93e3-a0e4b1176a9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
WWW-Authenticate: Bearer
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-09dd0a5f-bd50-49fe-93e3-a0e4b1176a9c"}
```
