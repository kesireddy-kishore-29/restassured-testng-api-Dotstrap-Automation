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
| 1 | `GET /health` | 200 | 10 | `qa-c6e901cb-9b15-485f-829a-ee7516f1158e` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-c6e901cb-9b15-485f-829a-ee7516f1158e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6e901cb-9b15-485f-829a-ee7516f1158e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6e901cb-9b15-485f-829a-ee7516f1158e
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
