# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x0000763af043f0d0@1eea89a8]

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
| 1 | `GET /health` | 200 | 331 | `qa-54c75c3f-d6df-48ff-8389-40f5c7db7436` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-54c75c3f-d6df-48ff-8389-40f5c7db7436

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54c75c3f-d6df-48ff-8389-40f5c7db7436
Content-Type: application/json

--- response: 200 in 331 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-54c75c3f-d6df-48ff-8389-40f5c7db7436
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
