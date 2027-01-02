# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007fe63443bb60@4c8607b]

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
| 1 | `GET /health` | 200 | 379 | `qa-4be772a2-96d3-4d51-a6e0-8855a711cf93` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-4be772a2-96d3-4d51-a6e0-8855a711cf93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4be772a2-96d3-4d51-a6e0-8855a711cf93
Content-Type: application/json

--- response: 200 in 379 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-4be772a2-96d3-4d51-a6e0-8855a711cf93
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
