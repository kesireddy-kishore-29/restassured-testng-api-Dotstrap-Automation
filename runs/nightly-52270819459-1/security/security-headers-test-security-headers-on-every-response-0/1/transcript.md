# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007f498443df98@3ff4f9c3]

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
| 1 | `GET /health` | 200 | 373 | `qa-7d1bb940-c6ee-4f8f-b59f-5a220a0dcd70` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-7d1bb940-c6ee-4f8f-b59f-5a220a0dcd70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d1bb940-c6ee-4f8f-b59f-5a220a0dcd70
Content-Type: application/json

--- response: 200 in 373 ms ---
Date: Mon, 28 Dec 2026 09:57:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d1bb940-c6ee-4f8f-b59f-5a220a0dcd70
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
