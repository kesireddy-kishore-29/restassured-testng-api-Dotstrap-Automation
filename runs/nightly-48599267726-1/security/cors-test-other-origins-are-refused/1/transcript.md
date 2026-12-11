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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 59 | `qa-95b02829-efb3-4a13-8f1a-bd02d699cacc` |
| 2 | `GET /health` | 200 | 9 | `qa-2c424897-0c9c-454a-b7e5-c86abfa9c8dc` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-95b02829-efb3-4a13-8f1a-bd02d699cacc

--- request headers ---
Accept: application/json
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
Access-Control-Request-Method: GET
X-Correlation-Id: qa-95b02829-efb3-4a13-8f1a-bd02d699cacc
Content-Type: application/json

--- response: 403 in 59 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95b02829-efb3-4a13-8f1a-bd02d699cacc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-95b02829-efb3-4a13-8f1a-bd02d699cacc"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-2c424897-0c9c-454a-b7e5-c86abfa9c8dc

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-2c424897-0c9c-454a-b7e5-c86abfa9c8dc
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c424897-0c9c-454a-b7e5-c86abfa9c8dc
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
