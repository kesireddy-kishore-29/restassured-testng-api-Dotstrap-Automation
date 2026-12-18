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
| 1 | `POST /v1/accounts` | 201 | 417 | `qa-63fe9a1c-eb09-418c-93b5-49cda7ae440b` |
| 2 | `POST /v1/auth/token` | 200 | 45 | `qa-8ff8ed19-fc04-4604-a91b-a41154d919ea` |
| 3 | `GET /v1/accounts/me` | 200 | 42 | `qa-a4de2d5f-ccb9-4857-8576-1992bbe02563` |
| 4 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-4236a1ab-46a5-4e5e-b23a-605d34126e5a` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-c19fcf4c-07e5-4185-a2fe-ee0d753cd84a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63fe9a1c-eb09-418c-93b5-49cda7ae440b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63fe9a1c-eb09-418c-93b5-49cda7ae440b
Content-Type: application/json

--- request body ---
{"handle":"qa-ccfb4e5136eb","displayName":"QA ccfb4e5136eb","password":"****","region":"eu"}

--- response: 201 in 417 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-63fe9a1c-eb09-418c-93b5-49cda7ae440b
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
Location: /v1/accounts/qa-ccfb4e5136eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_917fd2c6-fafe-4c95-a39b-3080bb194790","handle":"qa-ccfb4e5136eb","displayName":"QA ccfb4e5136eb","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.020952103Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8ff8ed19-fc04-4604-a91b-a41154d919ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ff8ed19-fc04-4604-a91b-a41154d919ea
Content-Type: application/json

--- request body ---
{"handle":"qa-ccfb4e5136eb","password":"****"}

--- response: 200 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ff8ed19-fc04-4604-a91b-a41154d919ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_917fd2c6-fafe-4c95-a39b-3080bb194790"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-a4de2d5f-ccb9-4857-8576-1992bbe02563

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-a4de2d5f-ccb9-4857-8576-1992bbe02563
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4de2d5f-ccb9-4857-8576-1992bbe02563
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

{"id":"acc_917fd2c6-fafe-4c95-a39b-3080bb194790","handle":"qa-ccfb4e5136eb","displayName":"QA ccfb4e5136eb","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.020952103Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4236a1ab-46a5-4e5e-b23a-605d34126e5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4236a1ab-46a5-4e5e-b23a-605d34126e5a
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4236a1ab-46a5-4e5e-b23a-605d34126e5a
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
correlation: qa-c19fcf4c-07e5-4185-a2fe-ee0d753cd84a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c19fcf4c-07e5-4185-a2fe-ee0d753cd84a
Content-Type: application/json

--- request body ---
{"handle":"qa-ccfb4e5136eb","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c19fcf4c-07e5-4185-a2fe-ee0d753cd84a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c19fcf4c-07e5-4185-a2fe-ee0d753cd84a"}
```
