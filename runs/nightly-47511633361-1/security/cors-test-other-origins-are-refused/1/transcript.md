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
| 1 | `OPTIONS /v1/accounts/me` | 403 | 431 | `qa-a284c24e-96b5-42cf-9806-52b45fef1048` |
| 2 | `GET /health` | 200 | 7 | `qa-1c1d1a24-249d-46ee-9485-073361450945` |

## 1. OPTIONS /v1/accounts/me

```text
#1 OPTIONS http://localhost:7070/v1/accounts/me
correlation: qa-a284c24e-96b5-42cf-9806-52b45fef1048

--- request headers ---
Accept: application/json
Access-Control-Request-Method: GET
Origin: https://evil.example
Access-Control-Request-Headers: Authorization
X-Correlation-Id: qa-a284c24e-96b5-42cf-9806-52b45fef1048
Content-Type: application/json

--- response: 403 in 431 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a284c24e-96b5-42cf-9806-52b45fef1048
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 258

{"type":"https://reference-service.example/problems/cors-origin-denied","title":"Origin not allowed","status":403,"detail":"Origin 'https://evil.example' is not allowed.","instance":"/v1/accounts/me","correlationId":"qa-a284c24e-96b5-42cf-9806-52b45fef1048"}
```

## 2. GET /health

```text
#2 GET http://localhost:7070/health
correlation: qa-1c1d1a24-249d-46ee-9485-073361450945

--- request headers ---
Accept: application/json
Origin: https://evil.example
X-Correlation-Id: qa-1c1d1a24-249d-46ee-9485-073361450945
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c1d1a24-249d-46ee-9485-073361450945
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
