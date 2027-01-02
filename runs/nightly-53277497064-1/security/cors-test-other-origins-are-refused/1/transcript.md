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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 347 | `qa-1372dc3d-5e27-4c73-9b3c-d637c357e25b` |
| 2 | `GET /health` | 200 | 13 | `qa-126363d8-0979-471c-879d-824abc31b49d` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-1372dc3d-5e27-4c73-9b3c-d637c357e25b

--- request headers ---
Accept: application/json
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
Access-Control-Request-Method: GET
X-Correlation-Id: qa-1372dc3d-5e27-4c73-9b3c-d637c357e25b
Content-Type: application/json

--- response: 403 in 347 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1372dc3d-5e27-4c73-9b3c-d637c357e25b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-1372dc3d-5e27-4c73-9b3c-d637c357e25b"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-126363d8-0979-471c-879d-824abc31b49d

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-126363d8-0979-471c-879d-824abc31b49d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-126363d8-0979-471c-879d-824abc31b49d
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
