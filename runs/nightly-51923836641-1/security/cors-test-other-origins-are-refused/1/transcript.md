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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 61 | `qa-6139c3b6-6cf1-475d-9faa-eb23b2cb69a6` |
| 2 | `GET /health` | 200 | 10 | `qa-137d0a6a-aa5d-4c01-a745-9d6c23a72a0d` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-6139c3b6-6cf1-475d-9faa-eb23b2cb69a6

--- request headers ---
Accept: application/json
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
Access-Control-Request-Method: GET
X-Correlation-Id: qa-6139c3b6-6cf1-475d-9faa-eb23b2cb69a6
Content-Type: application/json

--- response: 403 in 61 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6139c3b6-6cf1-475d-9faa-eb23b2cb69a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-6139c3b6-6cf1-475d-9faa-eb23b2cb69a6"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-137d0a6a-aa5d-4c01-a745-9d6c23a72a0d

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-137d0a6a-aa5d-4c01-a745-9d6c23a72a0d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-137d0a6a-aa5d-4c01-a745-9d6c23a72a0d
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
