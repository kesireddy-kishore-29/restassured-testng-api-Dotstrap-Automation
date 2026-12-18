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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 346 | `qa-4cc0dea1-6108-43ef-ae10-dfdb9c04f982` |
| 2 | `GET /health` | 200 | 14 | `qa-f21b05b2-6b4b-47ed-9f66-f68435d9487a` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-4cc0dea1-6108-43ef-ae10-dfdb9c04f982

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Access-Control-Request-Headers: Authorization
Origin: https://evil.example
X-Correlation-Id: qa-4cc0dea1-6108-43ef-ae10-dfdb9c04f982
Content-Type: application/json

--- response: 403 in 346 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4cc0dea1-6108-43ef-ae10-dfdb9c04f982
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-4cc0dea1-6108-43ef-ae10-dfdb9c04f982"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-f21b05b2-6b4b-47ed-9f66-f68435d9487a

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-f21b05b2-6b4b-47ed-9f66-f68435d9487a
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-f21b05b2-6b4b-47ed-9f66-f68435d9487a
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
