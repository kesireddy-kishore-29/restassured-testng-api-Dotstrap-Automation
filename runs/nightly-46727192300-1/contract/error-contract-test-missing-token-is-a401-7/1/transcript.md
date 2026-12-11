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
| 1 | `GET /v1/conversations/{id}/messages` | 401 | 28 | `qa-0cacf3a3-4d15-4994-8c92-0ebc07246eb7` |

## 1. GET /v1/conversations/{id}/messages

```text
#1 GET http://localhost:7070/v1/conversations/cnv_any/messages
correlation: qa-0cacf3a3-4d15-4994-8c92-0ebc07246eb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cacf3a3-4d15-4994-8c92-0ebc07246eb7
Content-Type: application/json

--- response: 401 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0cacf3a3-4d15-4994-8c92-0ebc07246eb7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
WWW-Authenticate: Bearer
Content-Length: 269

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/conversations/cnv_any/messages","correlationId":"qa-0cacf3a3-4d15-4994-8c92-0ebc07246eb7"}
```
