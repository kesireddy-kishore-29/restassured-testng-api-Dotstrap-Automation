# Transcript: An unknown home region is refused with 422

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#unknownRegionIsRefused` |
| Features | FEAT-REGION-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 422 | 373 | `qa-fda3dca8-281c-416c-9670-c1de86e523ae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fda3dca8-281c-416c-9670-c1de86e523ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fda3dca8-281c-416c-9670-c1de86e523ae
Content-Type: application/json

--- request body ---
{"handle":"qa-e7b600e86149","displayName":"Mars","password":"****","region":"mars"}

--- response: 422 in 373 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fda3dca8-281c-416c-9670-c1de86e523ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Content-Length: 300

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-fda3dca8-281c-416c-9670-c1de86e523ae","errors":[{"field":"region","message":"one of: in, eu, us"}]}
```
