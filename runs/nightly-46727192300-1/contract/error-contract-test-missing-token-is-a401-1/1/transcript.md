# Transcript: Every protected operation answers a missing token with a 401 problem [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `PATCH /v1/accounts/me` | 401 | 28 | `qa-72d6bf7a-c757-4df6-ab4d-857feb342a4a` |

## 1. PATCH /v1/accounts/me

```text
#1 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-72d6bf7a-c757-4df6-ab4d-857feb342a4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72d6bf7a-c757-4df6-ab4d-857feb342a4a
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 401 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72d6bf7a-c757-4df6-ab4d-857feb342a4a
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
Content-Length: 250

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/accounts/me","correlationId":"qa-72d6bf7a-c757-4df6-ab4d-857feb342a4a"}
```
