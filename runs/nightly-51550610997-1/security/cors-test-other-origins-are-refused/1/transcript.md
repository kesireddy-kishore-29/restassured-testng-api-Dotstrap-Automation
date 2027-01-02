# Transcript: Any other origin is refused

| | |
|---|---|
| Test | `com.qaautomation.tests.security.CorsTest#otherOriginsAreRefused` |
| Features | FEAT-CORS-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 2 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `OPTIONS /v1/accounts/me` | 403 | 31 | `qa-09148450-6b86-4e78-a693-5b375e0e5310` |
| 2 | `GET /health` | 200 | 9 | `qa-4c2f642c-05ff-4323-a140-39419cfdf8d3` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-09148450-6b86-4e78-a693-5b375e0e5310

--- request headers ---
Accept: application/json
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
Access-Control-Request-Method: GET
X-Correlation-Id: qa-09148450-6b86-4e78-a693-5b375e0e5310
Content-Type: application/json

--- response: 403 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09148450-6b86-4e78-a693-5b375e0e5310
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-09148450-6b86-4e78-a693-5b375e0e5310"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-4c2f642c-05ff-4323-a140-39419cfdf8d3

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-4c2f642c-05ff-4323-a140-39419cfdf8d3
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c2f642c-05ff-4323-a140-39419cfdf8d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```
