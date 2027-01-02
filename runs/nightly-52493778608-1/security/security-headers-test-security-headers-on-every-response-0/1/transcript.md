# Transcript: Every response carries the security headers and no server banner [200 health, com.qaautomation.tests.security.SecurityHeadersTest$$Lambda/0x00007f823843d0d8@6d37346b]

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
| 1 | `GET /health` | 200 | 364 | `qa-ef7341ec-3ad7-4059-bcfa-e43fc22cd6c1` |

## 1. GET /health

```text
#1 GET http://localhost:7070/health
correlation: qa-ef7341ec-3ad7-4059-bcfa-e43fc22cd6c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef7341ec-3ad7-4059-bcfa-e43fc22cd6c1
Content-Type: application/json

--- response: 200 in 364 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef7341ec-3ad7-4059-bcfa-e43fc22cd6c1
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
