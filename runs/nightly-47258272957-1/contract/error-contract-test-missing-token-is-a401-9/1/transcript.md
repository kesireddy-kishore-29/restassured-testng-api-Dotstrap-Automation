# Transcript: Every protected operation answers a missing token with a 401 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[9]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/conversations/{id}/read` | 401 | 44 | `qa-2beba6a4-20b1-4ac0-8733-333f6fca86b0` |

## 1. POST /v1/conversations/{id}/read

```text
#1 POST http://localhost:7070/v1/conversations/cnv_any/read
correlation: qa-2beba6a4-20b1-4ac0-8733-333f6fca86b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2beba6a4-20b1-4ac0-8733-333f6fca86b0
Content-Type: application/json

--- response: 401 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2beba6a4-20b1-4ac0-8733-333f6fca86b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 7
WWW-Authenticate: Bearer
Content-Length: 265

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/conversations/cnv_any/read","correlationId":"qa-2beba6a4-20b1-4ac0-8733-333f6fca86b0"}
```
