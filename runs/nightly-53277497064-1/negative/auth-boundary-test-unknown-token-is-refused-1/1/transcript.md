# Transcript: A token the service never issued is refused [eyJhbGciOiJub25lIn0.eyJzdWIiOiJhZG1pbiJ9., invalid-token]

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#unknownTokenIsRefused[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /v1/accounts/me` | 401 | 14 | `qa-b73c1aea-18a2-4d8e-a13f-f6211a68b2d6` |

## 1. GET /v1/accounts/me

```text
#1 GET http://localhost:7070/v1/accounts/me
correlation: qa-b73c1aea-18a2-4d8e-a13f-f6211a68b2d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b73c1aea-18a2-4d8e-a13f-f6211a68b2d6
Content-Type: application/json

--- response: 401 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b73c1aea-18a2-4d8e-a13f-f6211a68b2d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 231

{"type":"https://reference-service.example/problems/invalid-token","title":"Invalid token","status":401,"detail":"The token is not recognised.","instance":"/v1/accounts/me","correlationId":"qa-b73c1aea-18a2-4d8e-a13f-f6211a68b2d6"}
```
