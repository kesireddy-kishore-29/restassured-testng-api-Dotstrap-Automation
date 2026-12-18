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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 324 | `qa-6ea9a7fb-60d7-4959-91e9-3062fa87110d` |
| 2 | `GET /health` | 200 | 6 | `qa-961381aa-a9b7-4669-825f-aa6d2915e566` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-6ea9a7fb-60d7-4959-91e9-3062fa87110d

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
X-Correlation-Id: qa-6ea9a7fb-60d7-4959-91e9-3062fa87110d
Content-Type: application/json

--- response: 403 in 324 ms ---
Date: Sat, 12 Dec 2026 17:00:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ea9a7fb-60d7-4959-91e9-3062fa87110d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-6ea9a7fb-60d7-4959-91e9-3062fa87110d"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-961381aa-a9b7-4669-825f-aa6d2915e566

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-961381aa-a9b7-4669-825f-aa6d2915e566
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-961381aa-a9b7-4669-825f-aa6d2915e566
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
