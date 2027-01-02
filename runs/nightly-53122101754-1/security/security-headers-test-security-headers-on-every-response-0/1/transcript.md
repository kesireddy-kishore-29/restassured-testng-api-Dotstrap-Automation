# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007fa9e443a268@126a0866]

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
| 1 | `GET /health` | 200 | 313 | `qa-92db5c87-3110-4b25-bbfd-521adf37dff1` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-92db5c87-3110-4b25-bbfd-521adf37dff1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92db5c87-3110-4b25-bbfd-521adf37dff1
Content-Type: application/json

--- response: 200 in 313 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-92db5c87-3110-4b25-bbfd-521adf37dff1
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
