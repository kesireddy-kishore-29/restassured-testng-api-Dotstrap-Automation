# Transcript: Every protected operation answers a missing token with a 401 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[8]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/conversations/{id}/messages` | 401 | 32 | `qa-80b4ad43-1791-4d97-90ab-a4f78ebb1de7` |

## 1. POST /v1/conversations/{id}/messages

```text
#1 POST http://localhost:7070/v1/conversations/cnv_any/messages
correlation: qa-80b4ad43-1791-4d97-90ab-a4f78ebb1de7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80b4ad43-1791-4d97-90ab-a4f78ebb1de7
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 401 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80b4ad43-1791-4d97-90ab-a4f78ebb1de7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
WWW-Authenticate: Bearer
Content-Length: 269

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/conversations/cnv_any/messages","correlationId":"qa-80b4ad43-1791-4d97-90ab-a4f78ebb1de7"}
```
