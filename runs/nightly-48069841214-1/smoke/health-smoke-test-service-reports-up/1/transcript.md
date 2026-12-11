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
| 1 | `GET /health` | 200 | 446 | `qa-30108c6f-26bf-4331-8c95-b7a5e9bc7d06` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-30108c6f-26bf-4331-8c95-b7a5e9bc7d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30108c6f-26bf-4331-8c95-b7a5e9bc7d06
Content-Type: application/json

--- response: 200 in 446 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-30108c6f-26bf-4331-8c95-b7a5e9bc7d06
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
