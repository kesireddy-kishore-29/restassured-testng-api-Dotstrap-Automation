# Transcript: Requests are served by the home region, whichever edge they arrive at [US, in]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[2]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 486 | `qa-fa42b0da-7e44-4bb1-a1d5-d6cc1248b84c` |
| 2 | `POST /v1/auth/token` | 200 | 94 | `qa-82e6bb68-ec4a-437d-839f-9bdbd0550ab2` |
| 3 | `GET /v1/accounts/me` | 200 | 69 | `qa-7d72288d-ad1d-4731-a853-49cfc396e5f5` |
| 4 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-ff3d66d0-88f0-442a-972c-e2f2007fead1` |
| 5 | `POST /v1/auth/token` | 401 | 42 | `qa-0dcb6ef9-7ec0-487e-9a9e-abbed217dfc0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fa42b0da-7e44-4bb1-a1d5-d6cc1248b84c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa42b0da-7e44-4bb1-a1d5-d6cc1248b84c
Content-Type: application/json

--- request body ---
{"handle":"qa-d6937a696512","displayName":"QA d6937a696512","password":"****","region":"us"}

--- response: 201 in 486 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa42b0da-7e44-4bb1-a1d5-d6cc1248b84c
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
Location: /v1/accounts/qa-d6937a696512
X-Served-Region: us
Content-Length: 181

{"id":"acc_2cf02cea-8e05-4d41-abf3-cb1c6b03979d","handle":"qa-d6937a696512","displayName":"QA d6937a696512","region":"us","role":"user","createdAt":"2026-12-10T16:58:16.570136281Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-82e6bb68-ec4a-437d-839f-9bdbd0550ab2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82e6bb68-ec4a-437d-839f-9bdbd0550ab2
Content-Type: application/json

--- request body ---
{"handle":"qa-d6937a696512","password":"****"}

--- response: 200 in 94 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-82e6bb68-ec4a-437d-839f-9bdbd0550ab2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2cf02cea-8e05-4d41-abf3-cb1c6b03979d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d72288d-ad1d-4731-a853-49cfc396e5f5

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-7d72288d-ad1d-4731-a853-49cfc396e5f5
Content-Type: application/json

--- response: 200 in 69 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d72288d-ad1d-4731-a853-49cfc396e5f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: in
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 181

{"id":"acc_2cf02cea-8e05-4d41-abf3-cb1c6b03979d","handle":"qa-d6937a696512","displayName":"QA d6937a696512","region":"us","role":"user","createdAt":"2026-12-10T16:58:16.570136281Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff3d66d0-88f0-442a-972c-e2f2007fead1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff3d66d0-88f0-442a-972c-e2f2007fead1
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff3d66d0-88f0-442a-972c-e2f2007fead1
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
X-Served-Region: us
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0dcb6ef9-7ec0-487e-9a9e-abbed217dfc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dcb6ef9-7ec0-487e-9a9e-abbed217dfc0
Content-Type: application/json

--- request body ---
{"handle":"qa-d6937a696512","password":"****"}

--- response: 401 in 42 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0dcb6ef9-7ec0-487e-9a9e-abbed217dfc0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0dcb6ef9-7ec0-487e-9a9e-abbed217dfc0"}
```
