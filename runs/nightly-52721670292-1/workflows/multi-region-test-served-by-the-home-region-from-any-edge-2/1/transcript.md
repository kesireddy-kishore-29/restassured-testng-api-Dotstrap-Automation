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
| 1 | `POST /v1/accounts` | 201 | 398 | `qa-096a02de-ddbf-4991-ad7f-8a6c2635246f` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-76025020-6c3b-4c03-9684-c3e18e1da52c` |
| 3 | `GET /v1/accounts/me` | 200 | 72 | `qa-c782471a-3d8d-4569-9d88-73c7fb858dfe` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-c7d01fb7-6565-465b-b08f-20c092a59bc8` |
| 5 | `POST /v1/auth/token` | 401 | 26 | `qa-eb536a13-c001-4a55-8a2c-813974681c63` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-096a02de-ddbf-4991-ad7f-8a6c2635246f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-096a02de-ddbf-4991-ad7f-8a6c2635246f
Content-Type: application/json

--- request body ---
{"handle":"qa-20372326a9a5","displayName":"QA 20372326a9a5","password":"****","region":"us"}

--- response: 201 in 398 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-096a02de-ddbf-4991-ad7f-8a6c2635246f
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
Location: /v1/accounts/qa-20372326a9a5
X-Served-Region: us
Content-Length: 181

{"id":"acc_8426144b-5fd9-4a9c-8899-f24521acb01d","handle":"qa-20372326a9a5","displayName":"QA 20372326a9a5","region":"us","role":"user","createdAt":"2026-12-30T09:31:14.967459117Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-76025020-6c3b-4c03-9684-c3e18e1da52c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76025020-6c3b-4c03-9684-c3e18e1da52c
Content-Type: application/json

--- request body ---
{"handle":"qa-20372326a9a5","password":"****"}

--- response: 200 in 34 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-76025020-6c3b-4c03-9684-c3e18e1da52c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8426144b-5fd9-4a9c-8899-f24521acb01d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-c782471a-3d8d-4569-9d88-73c7fb858dfe

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-c782471a-3d8d-4569-9d88-73c7fb858dfe
Content-Type: application/json

--- response: 200 in 72 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c782471a-3d8d-4569-9d88-73c7fb858dfe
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

{"id":"acc_8426144b-5fd9-4a9c-8899-f24521acb01d","handle":"qa-20372326a9a5","displayName":"QA 20372326a9a5","region":"us","role":"user","createdAt":"2026-12-30T09:31:14.967459117Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7d01fb7-6565-465b-b08f-20c092a59bc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7d01fb7-6565-465b-b08f-20c092a59bc8
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7d01fb7-6565-465b-b08f-20c092a59bc8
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
correlation: qa-eb536a13-c001-4a55-8a2c-813974681c63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb536a13-c001-4a55-8a2c-813974681c63
Content-Type: application/json

--- request body ---
{"handle":"qa-20372326a9a5","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb536a13-c001-4a55-8a2c-813974681c63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb536a13-c001-4a55-8a2c-813974681c63"}
```
