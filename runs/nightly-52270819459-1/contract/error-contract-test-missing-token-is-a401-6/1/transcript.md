# Transcript: Every protected operation answers a missing token with a 401 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#missingTokenIsA401[6]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /v1/conversations/{id}` | 401 | 31 | `qa-afde0fe7-2e9a-4d7f-a033-c89b1f45db4c` |

## 1. GET /v1/conversations/{id}

```text
#1 GET http://localhost:7070/v1/conversations/cnv_any
correlation: qa-afde0fe7-2e9a-4d7f-a033-c89b1f45db4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afde0fe7-2e9a-4d7f-a033-c89b1f45db4c
Content-Type: application/json

--- response: 401 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afde0fe7-2e9a-4d7f-a033-c89b1f45db4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
WWW-Authenticate: Bearer
Content-Length: 260

{"type":"https://reference-service.example/problems/unauthenticated","title":"Authentication required","status":401,"detail":"Send Authorization: Bearer <token>.","instance":"/v1/conversations/cnv_any","correlationId":"qa-afde0fe7-2e9a-4d7f-a033-c89b1f45db4c"}
```
