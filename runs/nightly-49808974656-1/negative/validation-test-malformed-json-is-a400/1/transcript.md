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
| 1 | `POST /v1/accounts` | 400 | 11 | `qa-2864f52d-4df8-47cf-ac7b-4f7922c7e093` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2864f52d-4df8-47cf-ac7b-4f7922c7e093

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2864f52d-4df8-47cf-ac7b-4f7922c7e093
Content-Type: application/json

--- request body ---
{"handle": 

--- response: 400 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2864f52d-4df8-47cf-ac7b-4f7922c7e093
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-2864f52d-4df8-47cf-ac7b-4f7922c7e093"}
```
