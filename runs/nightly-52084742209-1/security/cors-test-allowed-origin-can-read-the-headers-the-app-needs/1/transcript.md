# Transcript: An allowed origin can read the headers the app needs

| | |
|---|---|
| Test | `com.qaautomation.tests.security.CorsTest#allowedOriginCanReadTheHeadersTheAppNeeds` |
| Features | FEAT-CORS-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /health` | 200 | 9 | `qa-738800ff-34ed-4f74-a2ef-82146ab4ac7b` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-738800ff-34ed-4f74-a2ef-82146ab4ac7b

--- request headers ---
Accept: application/json
Origin: https://app.example.test
X-Correlation-Id: qa-738800ff-34ed-4f74-a2ef-82146ab4ac7b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-738800ff-34ed-4f74-a2ef-82146ab4ac7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Access-Control-Allow-Origin: https://app.example.test
Access-Control-Expose-Headers: Location, Retry-After, RateLimit-Limit, RateLimit-Remaining, RateLimit-Reset, Idempotent-Replayed, X-Correlation-Id, X-Served-Region, X-Data-Region
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```
