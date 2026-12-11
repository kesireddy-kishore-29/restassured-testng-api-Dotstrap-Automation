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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 334 | `qa-06b81826-b092-46cd-bbc7-f77dab909c08` |
| 2 | `GET /health` | 200 | 7 | `qa-b5ac8181-e94b-43d9-ab89-ebbe332de5c7` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-06b81826-b092-46cd-bbc7-f77dab909c08

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
X-Correlation-Id: qa-06b81826-b092-46cd-bbc7-f77dab909c08
Content-Type: application/json

--- response: 403 in 334 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06b81826-b092-46cd-bbc7-f77dab909c08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-06b81826-b092-46cd-bbc7-f77dab909c08"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-b5ac8181-e94b-43d9-ab89-ebbe332de5c7

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-b5ac8181-e94b-43d9-ab89-ebbe332de5c7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5ac8181-e94b-43d9-ab89-ebbe332de5c7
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
