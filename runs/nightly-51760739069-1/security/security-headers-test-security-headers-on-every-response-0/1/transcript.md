# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007f9c5843a9b0@3dd4f061]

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
| 1 | `GET /health` | 200 | 401 | `qa-395a19ed-6f93-4330-8b30-28aa1f184a2d` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-395a19ed-6f93-4330-8b30-28aa1f184a2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-395a19ed-6f93-4330-8b30-28aa1f184a2d
Content-Type: application/json

--- response: 200 in 401 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-395a19ed-6f93-4330-8b30-28aa1f184a2d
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
