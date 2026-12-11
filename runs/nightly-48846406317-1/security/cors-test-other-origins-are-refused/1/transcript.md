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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 365 | `qa-e8b4cf29-a26a-4cee-819f-e301468f7665` |
| 2 | `GET /health` | 200 | 8 | `qa-2b6f1205-97ce-426e-bdb2-a48de791a760` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-e8b4cf29-a26a-4cee-819f-e301468f7665

--- request headers ---
Accept: application/json
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
Access-Control-Request-Method: GET
X-Correlation-Id: qa-e8b4cf29-a26a-4cee-819f-e301468f7665
Content-Type: application/json

--- response: 403 in 365 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8b4cf29-a26a-4cee-819f-e301468f7665
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-e8b4cf29-a26a-4cee-819f-e301468f7665"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-2b6f1205-97ce-426e-bdb2-a48de791a760

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-2b6f1205-97ce-426e-bdb2-a48de791a760
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b6f1205-97ce-426e-bdb2-a48de791a760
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
