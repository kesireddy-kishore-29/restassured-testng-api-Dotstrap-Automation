# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x000072d40043b260@1843049]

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
| 1 | `GET /health` | 200 | 229 | `qa-f466d05a-ec9a-40b9-86a3-d21d785fe616` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-f466d05a-ec9a-40b9-86a3-d21d785fe616

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f466d05a-ec9a-40b9-86a3-d21d785fe616
Content-Type: application/json

--- response: 200 in 229 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f466d05a-ec9a-40b9-86a3-d21d785fe616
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
