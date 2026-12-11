# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007ac7fc6769e8@c8a82b6]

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
| 1 | `GET /health` | 200 | 8 | `qa-28d0cc12-1f01-47a7-a111-54464dafe9eb` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-28d0cc12-1f01-47a7-a111-54464dafe9eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28d0cc12-1f01-47a7-a111-54464dafe9eb
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-28d0cc12-1f01-47a7-a111-54464dafe9eb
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
