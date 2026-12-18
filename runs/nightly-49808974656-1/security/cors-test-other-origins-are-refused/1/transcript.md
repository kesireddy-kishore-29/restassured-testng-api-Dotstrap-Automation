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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 360 | `qa-338d7060-e503-4e08-9265-b7b0747bcaae` |
| 2 | `GET /health` | 200 | 6 | `qa-2c958cd5-c5c5-4cb1-a723-aefe962268b4` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-338d7060-e503-4e08-9265-b7b0747bcaae

--- request headers ---
Accept: application/json
Origin: https://evil.example
Access-Control-Request-Method: GET
Access-Control-Request-Headers: Authorization
X-Correlation-Id: qa-338d7060-e503-4e08-9265-b7b0747bcaae
Content-Type: application/json

--- response: 403 in 360 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-338d7060-e503-4e08-9265-b7b0747bcaae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-338d7060-e503-4e08-9265-b7b0747bcaae"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-2c958cd5-c5c5-4cb1-a723-aefe962268b4

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-2c958cd5-c5c5-4cb1-a723-aefe962268b4
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c958cd5-c5c5-4cb1-a723-aefe962268b4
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
