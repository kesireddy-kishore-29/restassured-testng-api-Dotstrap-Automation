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
| 1 | `POST /v1/accounts` | 400 | 20 | `qa-cd54a375-4217-4a21-957f-1cd15888f281` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd54a375-4217-4a21-957f-1cd15888f281

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd54a375-4217-4a21-957f-1cd15888f281
Content-Type: application/json

--- request body ---
{"handle": 

--- response: 400 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd54a375-4217-4a21-957f-1cd15888f281
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-cd54a375-4217-4a21-957f-1cd15888f281"}
```
