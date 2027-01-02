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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 11 | `qa-2cbe9ae8-f655-4915-8d2a-6149efb99454` |
| 2 | `GET /health` | 200 | 5 | `qa-78718b9f-0f5b-45b9-8dbe-ae32b2b0e3f2` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-2cbe9ae8-f655-4915-8d2a-6149efb99454

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
X-Correlation-Id: qa-2cbe9ae8-f655-4915-8d2a-6149efb99454
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cbe9ae8-f655-4915-8d2a-6149efb99454
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-2cbe9ae8-f655-4915-8d2a-6149efb99454"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-78718b9f-0f5b-45b9-8dbe-ae32b2b0e3f2

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-78718b9f-0f5b-45b9-8dbe-ae32b2b0e3f2
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-78718b9f-0f5b-45b9-8dbe-ae32b2b0e3f2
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
