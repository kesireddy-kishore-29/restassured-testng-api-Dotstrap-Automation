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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 474 | `qa-fa604e77-f409-40d0-8f61-1aec4187060e` |
| 2 | `GET /health` | 200 | 10 | `qa-d3aad0e4-62d4-4303-878f-b64378fd25f1` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-fa604e77-f409-40d0-8f61-1aec4187060e

--- request headers ---
Accept: application/json
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
Access-Control-Request-Method: GET
X-Correlation-Id: qa-fa604e77-f409-40d0-8f61-1aec4187060e
Content-Type: application/json

--- response: 403 in 474 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa604e77-f409-40d0-8f61-1aec4187060e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-fa604e77-f409-40d0-8f61-1aec4187060e"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-d3aad0e4-62d4-4303-878f-b64378fd25f1

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-d3aad0e4-62d4-4303-878f-b64378fd25f1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3aad0e4-62d4-4303-878f-b64378fd25f1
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
