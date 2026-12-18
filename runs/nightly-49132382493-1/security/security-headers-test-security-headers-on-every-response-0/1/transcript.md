# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007f00f843b488@26b87615]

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
| 1 | `GET /health` | 200 | 374 | `qa-3c3cf650-ece6-42fd-b64e-490657ed5f8f` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-3c3cf650-ece6-42fd-b64e-490657ed5f8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c3cf650-ece6-42fd-b64e-490657ed5f8f
Content-Type: application/json

--- response: 200 in 374 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c3cf650-ece6-42fd-b64e-490657ed5f8f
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
