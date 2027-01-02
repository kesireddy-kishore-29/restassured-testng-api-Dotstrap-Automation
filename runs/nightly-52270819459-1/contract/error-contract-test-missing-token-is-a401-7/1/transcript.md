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
| 1 | `GET /v1/conversations/{id}/messages` | 401 | 20 | `qa-77d35da8-2f27-4a36-9c7f-7e924aa2dec3` |

## 1. GET /v1/conversations/{id}/messages

```text
#1 GET http://localhost:7070/v1/conversations/cnv_any/messages
correlation: qa-77d35da8-2f27-4a36-9c7f-7e924aa2dec3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77d35da8-2f27-4a36-9c7f-7e924aa2dec3
Content-Type: application/json

--- response: 401 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77d35da8-2f27-4a36-9c7f-7e924aa2dec3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
WWW-Authenticate: Bearer
Content-Length: 269

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/conversations/cnv_any/messages","correlationId":"qa-77d35da8-2f27-4a36-9c7f-7e924aa2dec3"}
```
