# Transcript: Requests are served by the home region, whichever edge they arrive at [EU, us]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[1]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 496 | `qa-68bf0ee3-f6b2-42e7-ab41-b0447cbcce5e` |
| 2 | `POST /v1/auth/token` | 200 | 63 | `qa-49b6a779-e422-4272-805e-1bfb8c723ac4` |
| 3 | `GET /v1/accounts/me` | 200 | 100 | `qa-2f140b9c-04ca-4168-9da9-1abdf830e614` |
| 4 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-14f6b55d-ba36-467d-b80d-91e260524aec` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-172b9def-7499-478f-8853-76c23e2ebed2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-68bf0ee3-f6b2-42e7-ab41-b0447cbcce5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68bf0ee3-f6b2-42e7-ab41-b0447cbcce5e
Content-Type: application/json

--- request body ---
{"handle":"qa-832a0096abd4","displayName":"QA 832a0096abd4","password":"****","region":"eu"}

--- response: 201 in 496 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-68bf0ee3-f6b2-42e7-ab41-b0447cbcce5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-832a0096abd4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4310a1f8-3d72-4448-acb8-24548d06a130","handle":"qa-832a0096abd4","displayName":"QA 832a0096abd4","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.517724966Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-49b6a779-e422-4272-805e-1bfb8c723ac4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49b6a779-e422-4272-805e-1bfb8c723ac4
Content-Type: application/json

--- request body ---
{"handle":"qa-832a0096abd4","password":"****"}

--- response: 200 in 63 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-49b6a779-e422-4272-805e-1bfb8c723ac4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4310a1f8-3d72-4448-acb8-24548d06a130"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f140b9c-04ca-4168-9da9-1abdf830e614

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-2f140b9c-04ca-4168-9da9-1abdf830e614
Content-Type: application/json

--- response: 200 in 100 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f140b9c-04ca-4168-9da9-1abdf830e614
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: us
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4310a1f8-3d72-4448-acb8-24548d06a130","handle":"qa-832a0096abd4","displayName":"QA 832a0096abd4","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.517724966Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-14f6b55d-ba36-467d-b80d-91e260524aec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14f6b55d-ba36-467d-b80d-91e260524aec
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-14f6b55d-ba36-467d-b80d-91e260524aec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-172b9def-7499-478f-8853-76c23e2ebed2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-172b9def-7499-478f-8853-76c23e2ebed2
Content-Type: application/json

--- request body ---
{"handle":"qa-832a0096abd4","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-172b9def-7499-478f-8853-76c23e2ebed2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-172b9def-7499-478f-8853-76c23e2ebed2"}
```
