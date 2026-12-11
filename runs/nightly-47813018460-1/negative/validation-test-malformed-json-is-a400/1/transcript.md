# Transcript: A body that is not JSON is a 400 malformed-json problem

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#malformedJsonIsA400` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 400 | 10 | `qa-337a21cf-7268-41d0-b5d1-5d115e29bd9d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-337a21cf-7268-41d0-b5d1-5d115e29bd9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-337a21cf-7268-41d0-b5d1-5d115e29bd9d
Content-Type: application/json

--- request body ---
{"handle": 

--- response: 400 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-337a21cf-7268-41d0-b5d1-5d115e29bd9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-337a21cf-7268-41d0-b5d1-5d115e29bd9d"}
```
