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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 346 | `qa-178a3d57-2ff0-4b08-9788-d992d6b85b81` |
| 2 | `GET /health` | 200 | 9 | `qa-5600f83e-00d3-4393-95d6-eb8b147030cc` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-178a3d57-2ff0-4b08-9788-d992d6b85b81

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
X-Correlation-Id: qa-178a3d57-2ff0-4b08-9788-d992d6b85b81
Content-Type: application/json

--- response: 403 in 346 ms ---
Date: Tue, 01 Dec 2026 19:31:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-178a3d57-2ff0-4b08-9788-d992d6b85b81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-178a3d57-2ff0-4b08-9788-d992d6b85b81"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-5600f83e-00d3-4393-95d6-eb8b147030cc

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-5600f83e-00d3-4393-95d6-eb8b147030cc
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-5600f83e-00d3-4393-95d6-eb8b147030cc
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
