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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 42 | `qa-ebd0817f-ee61-46dd-b039-192a157d5af4` |
| 2 | `GET /health` | 200 | 10 | `qa-1fd50dc7-6ec3-413d-b32a-9cd04789322e` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-ebd0817f-ee61-46dd-b039-192a157d5af4

--- request headers ---
Accept: application/json
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
Access-Control-Request-Method: GET
X-Correlation-Id: qa-ebd0817f-ee61-46dd-b039-192a157d5af4
Content-Type: application/json

--- response: 403 in 42 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ebd0817f-ee61-46dd-b039-192a157d5af4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-ebd0817f-ee61-46dd-b039-192a157d5af4"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-1fd50dc7-6ec3-413d-b32a-9cd04789322e

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-1fd50dc7-6ec3-413d-b32a-9cd04789322e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fd50dc7-6ec3-413d-b32a-9cd04789322e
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
