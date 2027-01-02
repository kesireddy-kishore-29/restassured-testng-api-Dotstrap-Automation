# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 370 | `qa-08797ee6-be03-4e02-85c9-1e914125844f` |
| 2 | `POST /v1/auth/token` | 200 | 36 | `qa-5fdf5459-2dbb-4a58-8449-d553afca51fe` |
| 3 | `GET /v1/accounts/me` | error | 813 | `qa-f4082a00-8e45-4e35-8605-a1fa61fa295a` |
| 4 | `GET /v1/accounts/me` | error | 808 | `qa-821c42da-a890-449b-8608-5ad0cf1f28b5` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-3efdcdf2-df2a-47c4-8c7c-f6dd2e058c6e` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-86bf6349-7f29-4458-89a1-506c7c3e77a8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-08797ee6-be03-4e02-85c9-1e914125844f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08797ee6-be03-4e02-85c9-1e914125844f
Content-Type: application/json

--- request body ---
{"handle":"qa-8bc0e36afcda","displayName":"QA 8bc0e36afcda","password":"****","region":"eu"}

--- response: 201 in 370 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-08797ee6-be03-4e02-85c9-1e914125844f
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
Location: /v1/accounts/qa-8bc0e36afcda
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f7384e7-535c-4cc1-8301-04379a5768ca","handle":"qa-8bc0e36afcda","displayName":"QA 8bc0e36afcda","region":"eu","role":"user","createdAt":"2026-12-30T09:31:20.736410246Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5fdf5459-2dbb-4a58-8449-d553afca51fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fdf5459-2dbb-4a58-8449-d553afca51fe
Content-Type: application/json

--- request body ---
{"handle":"qa-8bc0e36afcda","password":"****"}

--- response: 200 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fdf5459-2dbb-4a58-8449-d553afca51fe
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f7384e7-535c-4cc1-8301-04379a5768ca"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4082a00-8e45-4e35-8605-a1fa61fa295a

--- request headers ---
Accept: application/json
X-Fault-Key: 06d3f3ca-507d-4d9f-9ac4-4ab09223539e
X-Fault: latency=4000
X-Correlation-Id: qa-f4082a00-8e45-4e35-8605-a1fa61fa295a
Content-Type: application/json

--- response: none in 813 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-821c42da-a890-449b-8608-5ad0cf1f28b5

--- request headers ---
Accept: application/json
X-Fault-Key: 06d3f3ca-507d-4d9f-9ac4-4ab09223539e
X-Fault: latency=4000
X-Correlation-Id: qa-821c42da-a890-449b-8608-5ad0cf1f28b5
Content-Type: application/json

--- response: none in 808 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3efdcdf2-df2a-47c4-8c7c-f6dd2e058c6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3efdcdf2-df2a-47c4-8c7c-f6dd2e058c6e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3efdcdf2-df2a-47c4-8c7c-f6dd2e058c6e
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
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-86bf6349-7f29-4458-89a1-506c7c3e77a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86bf6349-7f29-4458-89a1-506c7c3e77a8
Content-Type: application/json

--- request body ---
{"handle":"qa-8bc0e36afcda","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86bf6349-7f29-4458-89a1-506c7c3e77a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-86bf6349-7f29-4458-89a1-506c7c3e77a8"}
```
