# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x0000744c1443dab0@261d6321]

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
| 1 | `GET /health` | 200 | 348 | `qa-f3554832-5d42-42be-8273-8a64003b6e08` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-f3554832-5d42-42be-8273-8a64003b6e08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3554832-5d42-42be-8273-8a64003b6e08
Content-Type: application/json

--- response: 200 in 348 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3554832-5d42-42be-8273-8a64003b6e08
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
