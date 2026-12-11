# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x0000733dd043dbf0@1eea89a8]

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
| 1 | `GET /health` | 200 | 324 | `qa-32520702-9591-4f6c-aa76-bfd79eb322ec` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-32520702-9591-4f6c-aa76-bfd79eb322ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32520702-9591-4f6c-aa76-bfd79eb322ec
Content-Type: application/json

--- response: 200 in 324 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-32520702-9591-4f6c-aa76-bfd79eb322ec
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
