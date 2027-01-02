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
| 1 | `GET /health` | 200 | 35 | `qa-5391e356-6a86-47b9-ba2d-d156f25d36d4` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-5391e356-6a86-47b9-ba2d-d156f25d36d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5391e356-6a86-47b9-ba2d-d156f25d36d4
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5391e356-6a86-47b9-ba2d-d156f25d36d4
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
