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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 60 | `qa-79edea33-4466-4b56-a527-715805be02fd` |
| 2 | `GET /health` | 200 | 11 | `qa-38826dc1-ac5b-457c-86b2-cd51d9debe54` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-79edea33-4466-4b56-a527-715805be02fd

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
X-Correlation-Id: qa-79edea33-4466-4b56-a527-715805be02fd
Content-Type: application/json

--- response: 403 in 60 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79edea33-4466-4b56-a527-715805be02fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-79edea33-4466-4b56-a527-715805be02fd"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-38826dc1-ac5b-457c-86b2-cd51d9debe54

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-38826dc1-ac5b-457c-86b2-cd51d9debe54
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-38826dc1-ac5b-457c-86b2-cd51d9debe54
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
