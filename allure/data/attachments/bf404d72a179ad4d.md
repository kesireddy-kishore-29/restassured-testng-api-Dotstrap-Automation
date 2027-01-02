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
| 1 | `GET /health` | 200 | 9 | `qa-a15fe6c4-7538-445b-a6f0-ed64ca9a4953` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-a15fe6c4-7538-445b-a6f0-ed64ca9a4953

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a15fe6c4-7538-445b-a6f0-ed64ca9a4953
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-a15fe6c4-7538-445b-a6f0-ed64ca9a4953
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
