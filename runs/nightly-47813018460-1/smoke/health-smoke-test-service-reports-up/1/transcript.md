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
| 1 | `GET /health` | 200 | 374 | `qa-77f019cd-9f5e-4c76-ba2d-048b4f9beefb` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-77f019cd-9f5e-4c76-ba2d-048b4f9beefb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77f019cd-9f5e-4c76-ba2d-048b4f9beefb
Content-Type: application/json

--- response: 200 in 374 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-77f019cd-9f5e-4c76-ba2d-048b4f9beefb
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
