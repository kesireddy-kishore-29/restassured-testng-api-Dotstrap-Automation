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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 68 | `qa-ff3db65f-9775-4aab-9c42-c83dc9e437a0` |
| 2 | `GET /health` | 200 | 6 | `qa-db1f8457-56ba-46e1-b99d-251e6c750520` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-ff3db65f-9775-4aab-9c42-c83dc9e437a0

--- request headers ---
Accept: application/json
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
Access-Control-Request-Method: GET
X-Correlation-Id: qa-ff3db65f-9775-4aab-9c42-c83dc9e437a0
Content-Type: application/json

--- response: 403 in 68 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff3db65f-9775-4aab-9c42-c83dc9e437a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-ff3db65f-9775-4aab-9c42-c83dc9e437a0"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-db1f8457-56ba-46e1-b99d-251e6c750520

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-db1f8457-56ba-46e1-b99d-251e6c750520
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-db1f8457-56ba-46e1-b99d-251e6c750520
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
