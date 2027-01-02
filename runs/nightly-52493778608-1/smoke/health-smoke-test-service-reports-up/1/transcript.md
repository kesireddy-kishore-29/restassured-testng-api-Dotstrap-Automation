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
| 1 | `GET /health` | 200 | 20 | `qa-c85e726b-2a8f-433a-b39b-245926f187d5` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-c85e726b-2a8f-433a-b39b-245926f187d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c85e726b-2a8f-433a-b39b-245926f187d5
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c85e726b-2a8f-433a-b39b-245926f187d5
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
