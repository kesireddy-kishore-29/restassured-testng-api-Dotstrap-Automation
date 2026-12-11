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
| 1 | `POST /v1/accounts` | 201 | 404 | `qa-bee29950-2313-41ab-9bea-23408eecd640` |
| 2 | `POST /v1/auth/token` | 200 | 82 | `qa-9fd062fe-1306-49e3-8189-e9ac34cb0fbf` |
| 3 | `GET /v1/accounts/me` | 200 | 49 | `qa-332ad955-5b1e-4592-9cb2-44361d7bc66e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-38d1a0df-8f9a-43d2-b810-3c012a3eaf1c` |
| 5 | `POST /v1/auth/token` | 401 | 32 | `qa-a418679c-cf8e-41df-9160-6826abe48884` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bee29950-2313-41ab-9bea-23408eecd640

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bee29950-2313-41ab-9bea-23408eecd640
Content-Type: application/json

--- request body ---
{"handle":"qa-d9718b70ab43","displayName":"QA d9718b70ab43","password":"****","region":"us"}

--- response: 201 in 404 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bee29950-2313-41ab-9bea-23408eecd640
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
Location: /v1/accounts/qa-d9718b70ab43
X-Served-Region: us
Content-Length: 181

{"id":"acc_f174ecc0-a83d-4d6b-a323-e4239e124299","handle":"qa-d9718b70ab43","displayName":"QA d9718b70ab43","region":"us","role":"user","createdAt":"2026-12-09T15:03:24.306553931Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9fd062fe-1306-49e3-8189-e9ac34cb0fbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fd062fe-1306-49e3-8189-e9ac34cb0fbf
Content-Type: application/json

--- request body ---
{"handle":"qa-d9718b70ab43","password":"****"}

--- response: 200 in 82 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fd062fe-1306-49e3-8189-e9ac34cb0fbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f174ecc0-a83d-4d6b-a323-e4239e124299"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-332ad955-5b1e-4592-9cb2-44361d7bc66e

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-332ad955-5b1e-4592-9cb2-44361d7bc66e
Content-Type: application/json

--- response: 200 in 49 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-332ad955-5b1e-4592-9cb2-44361d7bc66e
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

{"id":"acc_f174ecc0-a83d-4d6b-a323-e4239e124299","handle":"qa-d9718b70ab43","displayName":"QA d9718b70ab43","region":"us","role":"user","createdAt":"2026-12-09T15:03:24.306553931Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38d1a0df-8f9a-43d2-b810-3c012a3eaf1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38d1a0df-8f9a-43d2-b810-3c012a3eaf1c
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38d1a0df-8f9a-43d2-b810-3c012a3eaf1c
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
correlation: qa-a418679c-cf8e-41df-9160-6826abe48884

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a418679c-cf8e-41df-9160-6826abe48884
Content-Type: application/json

--- request body ---
{"handle":"qa-d9718b70ab43","password":"****"}

--- response: 401 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a418679c-cf8e-41df-9160-6826abe48884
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a418679c-cf8e-41df-9160-6826abe48884"}
```
