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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 440 | `qa-f78a322d-3ce7-4d39-8f2c-c9938949a768` |
| 2 | `GET /health` | 200 | 17 | `qa-f6532d66-4349-4998-9477-28be32f6aef3` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-f78a322d-3ce7-4d39-8f2c-c9938949a768

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
X-Correlation-Id: qa-f78a322d-3ce7-4d39-8f2c-c9938949a768
Content-Type: application/json

--- response: 403 in 440 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f78a322d-3ce7-4d39-8f2c-c9938949a768
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-f78a322d-3ce7-4d39-8f2c-c9938949a768"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-f6532d66-4349-4998-9477-28be32f6aef3

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-f6532d66-4349-4998-9477-28be32f6aef3
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6532d66-4349-4998-9477-28be32f6aef3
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
