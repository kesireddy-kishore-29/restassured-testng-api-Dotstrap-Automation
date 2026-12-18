# Transcript: Every protected operation answers a missing token with a 401 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[7]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /v1/conversations/{id}/messages` | 401 | 6 | `qa-0c471665-3d62-4c4b-9aaf-52cc8e4a6809` |

## 1. GET /v1/conversations/{id}/messages

```text
#1 GET http://localhost:7070/v1/conversations/cnv_any/messages
correlation: qa-0c471665-3d62-4c4b-9aaf-52cc8e4a6809

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c471665-3d62-4c4b-9aaf-52cc8e4a6809
Content-Type: application/json

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c471665-3d62-4c4b-9aaf-52cc8e4a6809
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 9
WWW-Authenticate: Bearer
Content-Length: 269

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/conversations/cnv_any/messages","correlationId":"qa-0c471665-3d62-4c4b-9aaf-52cc8e4a6809"}
```
