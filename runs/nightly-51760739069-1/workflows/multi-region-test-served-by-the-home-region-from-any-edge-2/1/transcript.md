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
| 1 | `POST /v1/accounts` | 201 | 389 | `qa-ac48f09a-fe39-4feb-aec4-b46376c856e7` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-83df9124-3b3f-4647-a443-fe5618e623f6` |
| 3 | `GET /v1/accounts/me` | 200 | 49 | `qa-f514253a-7783-46ef-8a01-b9b5e8f0c341` |
| 4 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-b4e798e7-0ae5-463e-8545-cc9f8a77e303` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-5d83d765-bf10-434a-89b9-c31d86c6e5fc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ac48f09a-fe39-4feb-aec4-b46376c856e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac48f09a-fe39-4feb-aec4-b46376c856e7
Content-Type: application/json

--- request body ---
{"handle":"qa-396ad89e07d2","displayName":"QA 396ad89e07d2","password":"****","region":"us"}

--- response: 201 in 389 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac48f09a-fe39-4feb-aec4-b46376c856e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-396ad89e07d2
X-Served-Region: us
Content-Length: 181

{"id":"acc_7b473f97-e126-42c8-83d4-274a7dec1112","handle":"qa-396ad89e07d2","displayName":"QA 396ad89e07d2","region":"us","role":"user","createdAt":"2026-12-25T09:11:24.300489060Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-83df9124-3b3f-4647-a443-fe5618e623f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83df9124-3b3f-4647-a443-fe5618e623f6
Content-Type: application/json

--- request body ---
{"handle":"qa-396ad89e07d2","password":"****"}

--- response: 200 in 42 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-83df9124-3b3f-4647-a443-fe5618e623f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b473f97-e126-42c8-83d4-274a7dec1112"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f514253a-7783-46ef-8a01-b9b5e8f0c341

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-f514253a-7783-46ef-8a01-b9b5e8f0c341
Content-Type: application/json

--- response: 200 in 49 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f514253a-7783-46ef-8a01-b9b5e8f0c341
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

{"id":"acc_7b473f97-e126-42c8-83d4-274a7dec1112","handle":"qa-396ad89e07d2","displayName":"QA 396ad89e07d2","region":"us","role":"user","createdAt":"2026-12-25T09:11:24.300489060Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4e798e7-0ae5-463e-8545-cc9f8a77e303

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4e798e7-0ae5-463e-8545-cc9f8a77e303
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4e798e7-0ae5-463e-8545-cc9f8a77e303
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
correlation: qa-5d83d765-bf10-434a-89b9-c31d86c6e5fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d83d765-bf10-434a-89b9-c31d86c6e5fc
Content-Type: application/json

--- request body ---
{"handle":"qa-396ad89e07d2","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d83d765-bf10-434a-89b9-c31d86c6e5fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5d83d765-bf10-434a-89b9-c31d86c6e5fc"}
```
