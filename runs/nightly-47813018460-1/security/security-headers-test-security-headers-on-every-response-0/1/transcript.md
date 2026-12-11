# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x000071552c43bba0@57cf865f]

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
| 1 | `GET /health` | 200 | 379 | `qa-c8c712d3-7885-4109-8764-796289ad409a` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-c8c712d3-7885-4109-8764-796289ad409a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8c712d3-7885-4109-8764-796289ad409a
Content-Type: application/json

--- response: 200 in 379 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8c712d3-7885-4109-8764-796289ad409a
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
