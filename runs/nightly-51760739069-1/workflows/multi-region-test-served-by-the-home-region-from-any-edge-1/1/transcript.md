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
| 1 | `POST /v1/accounts` | 201 | 388 | `qa-c2a6b865-d57d-4acf-b1c4-4e29d349f365` |
| 2 | `POST /v1/auth/token` | 200 | 68 | `qa-108c458c-5298-4161-96d1-1d7ddf730883` |
| 3 | `GET /v1/accounts/me` | 200 | 44 | `qa-585e0b9e-9505-45d5-925b-7ea8e700ebaf` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ebb91a93-fe5d-4008-85e6-7d92be154b31` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-25c03983-7e2b-4a4d-92f6-877418ac85fa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c2a6b865-d57d-4acf-b1c4-4e29d349f365

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2a6b865-d57d-4acf-b1c4-4e29d349f365
Content-Type: application/json

--- request body ---
{"handle":"qa-7a9ea1f49ccd","displayName":"QA 7a9ea1f49ccd","password":"****","region":"eu"}

--- response: 201 in 388 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2a6b865-d57d-4acf-b1c4-4e29d349f365
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-7a9ea1f49ccd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22eea3b4-2578-4372-a3cc-6e8d8214d8d8","handle":"qa-7a9ea1f49ccd","displayName":"QA 7a9ea1f49ccd","region":"eu","role":"user","createdAt":"2026-12-25T09:11:24.354825632Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-108c458c-5298-4161-96d1-1d7ddf730883

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-108c458c-5298-4161-96d1-1d7ddf730883
Content-Type: application/json

--- request body ---
{"handle":"qa-7a9ea1f49ccd","password":"****"}

--- response: 200 in 68 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-108c458c-5298-4161-96d1-1d7ddf730883
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22eea3b4-2578-4372-a3cc-6e8d8214d8d8"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-585e0b9e-9505-45d5-925b-7ea8e700ebaf

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-585e0b9e-9505-45d5-925b-7ea8e700ebaf
Content-Type: application/json

--- response: 200 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-585e0b9e-9505-45d5-925b-7ea8e700ebaf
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

{"id":"acc_22eea3b4-2578-4372-a3cc-6e8d8214d8d8","handle":"qa-7a9ea1f49ccd","displayName":"QA 7a9ea1f49ccd","region":"eu","role":"user","createdAt":"2026-12-25T09:11:24.354825632Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ebb91a93-fe5d-4008-85e6-7d92be154b31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebb91a93-fe5d-4008-85e6-7d92be154b31
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ebb91a93-fe5d-4008-85e6-7d92be154b31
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
correlation: qa-25c03983-7e2b-4a4d-92f6-877418ac85fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25c03983-7e2b-4a4d-92f6-877418ac85fa
Content-Type: application/json

--- request body ---
{"handle":"qa-7a9ea1f49ccd","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25c03983-7e2b-4a4d-92f6-877418ac85fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25c03983-7e2b-4a4d-92f6-877418ac85fa"}
```
