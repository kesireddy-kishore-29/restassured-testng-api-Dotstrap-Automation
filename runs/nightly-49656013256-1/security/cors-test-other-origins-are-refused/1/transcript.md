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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 308 | `qa-d03d8c93-88fd-4a63-91ad-c98435f59f5d` |
| 2 | `GET /health` | 200 | 8 | `qa-8d165887-48f2-4031-8af2-51d033712156` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-d03d8c93-88fd-4a63-91ad-c98435f59f5d

--- request headers ---
Accept: application/json
Origin: https://evil.example
Access-Control-Request-Method: GET
Access-Control-Request-Headers: Authorization
X-Correlation-Id: qa-d03d8c93-88fd-4a63-91ad-c98435f59f5d
Content-Type: application/json

--- response: 403 in 308 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d03d8c93-88fd-4a63-91ad-c98435f59f5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-d03d8c93-88fd-4a63-91ad-c98435f59f5d"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-8d165887-48f2-4031-8af2-51d033712156

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-8d165887-48f2-4031-8af2-51d033712156
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d165887-48f2-4031-8af2-51d033712156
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
