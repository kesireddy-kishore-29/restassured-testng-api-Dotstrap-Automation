# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x000070b01843f1e0@1ccce13c]

| | |
|---|---|
| Test | `com.qaautomation.tests.security.SecurityHeadersTest#securityHeadersOnEveryResponse[0]` |
| Features | FEAT-SEC-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /health` | 200 | 335 | `qa-aa757e09-d66b-43b9-98c8-44908079aada` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-aa757e09-d66b-43b9-98c8-44908079aada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa757e09-d66b-43b9-98c8-44908079aada
Content-Type: application/json

--- response: 200 in 335 ms ---
Date: Fri, 18 Dec 2026 08:27:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa757e09-d66b-43b9-98c8-44908079aada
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
