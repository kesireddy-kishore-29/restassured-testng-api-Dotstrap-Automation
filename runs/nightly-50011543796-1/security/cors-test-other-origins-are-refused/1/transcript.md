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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 433 | `qa-0349f8c4-a1e4-441e-a006-7aba3ea7dfc2` |
| 2 | `GET /health` | 200 | 11 | `qa-e051af9d-8fc0-472e-91cb-f57596d8aa50` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-0349f8c4-a1e4-441e-a006-7aba3ea7dfc2

--- request headers ---
Accept: application/json
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
Access-Control-Request-Method: GET
X-Correlation-Id: qa-0349f8c4-a1e4-441e-a006-7aba3ea7dfc2
Content-Type: application/json

--- response: 403 in 433 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0349f8c4-a1e4-441e-a006-7aba3ea7dfc2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-0349f8c4-a1e4-441e-a006-7aba3ea7dfc2"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-e051af9d-8fc0-472e-91cb-f57596d8aa50

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-e051af9d-8fc0-472e-91cb-f57596d8aa50
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e051af9d-8fc0-472e-91cb-f57596d8aa50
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
