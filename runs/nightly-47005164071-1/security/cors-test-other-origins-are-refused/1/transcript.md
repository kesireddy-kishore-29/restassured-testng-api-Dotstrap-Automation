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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 378 | `qa-2068b7ed-7894-4b2c-94c6-48512c6ccd9c` |
| 2 | `GET /health` | 200 | 10 | `qa-245bcb45-e985-4ebd-bd39-c38c7c447236` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-2068b7ed-7894-4b2c-94c6-48512c6ccd9c

--- request headers ---
Accept: application/json
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
Access-Control-Request-Method: GET
X-Correlation-Id: qa-2068b7ed-7894-4b2c-94c6-48512c6ccd9c
Content-Type: application/json

--- response: 403 in 378 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2068b7ed-7894-4b2c-94c6-48512c6ccd9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-2068b7ed-7894-4b2c-94c6-48512c6ccd9c"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-245bcb45-e985-4ebd-bd39-c38c7c447236

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-245bcb45-e985-4ebd-bd39-c38c7c447236
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-245bcb45-e985-4ebd-bd39-c38c7c447236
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
