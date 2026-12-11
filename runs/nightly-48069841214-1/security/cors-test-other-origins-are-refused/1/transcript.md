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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 438 | `qa-e81e9077-2f49-49cb-94ef-ce339b876780` |
| 2 | `GET /health` | 200 | 16 | `qa-e7a09695-b9d4-496e-80dd-ae29662b0afc` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-e81e9077-2f49-49cb-94ef-ce339b876780

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
X-Correlation-Id: qa-e81e9077-2f49-49cb-94ef-ce339b876780
Content-Type: application/json

--- response: 403 in 438 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e81e9077-2f49-49cb-94ef-ce339b876780
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-e81e9077-2f49-49cb-94ef-ce339b876780"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-e7a09695-b9d4-496e-80dd-ae29662b0afc

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-e7a09695-b9d4-496e-80dd-ae29662b0afc
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7a09695-b9d4-496e-80dd-ae29662b0afc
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
