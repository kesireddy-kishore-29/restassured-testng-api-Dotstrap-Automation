# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007c0e2c43e458@11954911]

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
| 1 | `GET /health` | 200 | 297 | `qa-1f6757b5-fe01-4240-b4ad-512a7ae3fd29` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-1f6757b5-fe01-4240-b4ad-512a7ae3fd29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f6757b5-fe01-4240-b4ad-512a7ae3fd29
Content-Type: application/json

--- response: 200 in 297 ms ---
Date: Thu, 17 Dec 2026 08:35:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f6757b5-fe01-4240-b4ad-512a7ae3fd29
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
