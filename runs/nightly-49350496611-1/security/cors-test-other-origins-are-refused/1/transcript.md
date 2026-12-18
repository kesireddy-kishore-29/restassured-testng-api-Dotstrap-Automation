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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 362 | `qa-8b5d254f-1024-4551-8809-897ad8f3aca8` |
| 2 | `GET /health` | 200 | 11 | `qa-8fc30281-d2e9-4d8b-8926-96d8eb0657fd` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-8b5d254f-1024-4551-8809-897ad8f3aca8

--- request headers ---
Accept: application/json
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
Access-Control-Request-Method: GET
X-Correlation-Id: qa-8b5d254f-1024-4551-8809-897ad8f3aca8
Content-Type: application/json

--- response: 403 in 362 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b5d254f-1024-4551-8809-897ad8f3aca8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-8b5d254f-1024-4551-8809-897ad8f3aca8"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-8fc30281-d2e9-4d8b-8926-96d8eb0657fd

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-8fc30281-d2e9-4d8b-8926-96d8eb0657fd
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fc30281-d2e9-4d8b-8926-96d8eb0657fd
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
