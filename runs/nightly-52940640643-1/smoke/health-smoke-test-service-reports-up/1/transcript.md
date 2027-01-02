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
| 1 | `GET /health` | 200 | 11 | `qa-569668ca-62c5-439b-95c1-1628c658bcf6` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-569668ca-62c5-439b-95c1-1628c658bcf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-569668ca-62c5-439b-95c1-1628c658bcf6
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-569668ca-62c5-439b-95c1-1628c658bcf6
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
