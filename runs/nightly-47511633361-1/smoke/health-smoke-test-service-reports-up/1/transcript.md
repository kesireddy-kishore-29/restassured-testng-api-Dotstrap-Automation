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
| 1 | `GET /health` | 200 | 323 | `qa-539b0829-1976-48ff-b11f-e85d5c9a168d` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-539b0829-1976-48ff-b11f-e85d5c9a168d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-539b0829-1976-48ff-b11f-e85d5c9a168d
Content-Type: application/json

--- response: 200 in 323 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-539b0829-1976-48ff-b11f-e85d5c9a168d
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
