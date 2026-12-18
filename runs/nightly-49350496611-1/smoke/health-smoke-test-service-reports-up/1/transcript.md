# Transcript: The reference service reports itself up, with its version and regions

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#serviceReportsUp` |
| Features | FEAT-HEALTH-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /health` | 200 | 302 | `qa-1306ecc8-0a80-4eb6-a13a-0bdb803fe500` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-1306ecc8-0a80-4eb6-a13a-0bdb803fe500

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1306ecc8-0a80-4eb6-a13a-0bdb803fe500
Content-Type: application/json

--- response: 200 in 302 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-1306ecc8-0a80-4eb6-a13a-0bdb803fe500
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
