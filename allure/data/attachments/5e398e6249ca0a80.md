# Transcript: A 503 with Retry-After is retried after the wait

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#unavailableIsRetriedAfterRetryAfter` |
| Features | FEAT-RES-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-effe01fe-be9a-4768-bc00-ed49c6edf910` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-ea297cea-d726-4583-a0e4-261cb487664f` |
| 3 | `GET /v1/accounts/me` | 503 | 10 | `qa-6b1858c4-296c-4334-9b77-8af9626bc3af` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-ca59d338-e657-4f6d-be50-f15441343fb6` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-998791c6-f005-4e97-9032-8e3b8b34cd55` |
| 6 | `POST /v1/auth/token` | 401 | 14 | `qa-7034d1c2-ed11-4763-8d55-79e5f0d0a93b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-effe01fe-be9a-4768-bc00-ed49c6edf910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-effe01fe-be9a-4768-bc00-ed49c6edf910
Content-Type: application/json

--- request body ---
{"handle":"qa-5b4e9f09f7ed","displayName":"QA 5b4e9f09f7ed","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-effe01fe-be9a-4768-bc00-ed49c6edf910
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-5b4e9f09f7ed
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f90ccb74-d6f5-4e53-b7da-9bc722f5c4da","handle":"qa-5b4e9f09f7ed","displayName":"QA 5b4e9f09f7ed","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.002841136Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ea297cea-d726-4583-a0e4-261cb487664f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea297cea-d726-4583-a0e4-261cb487664f
Content-Type: application/json

--- request body ---
{"handle":"qa-5b4e9f09f7ed","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea297cea-d726-4583-a0e4-261cb487664f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f90ccb74-d6f5-4e53-b7da-9bc722f5c4da"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6b1858c4-296c-4334-9b77-8af9626bc3af

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 154ba539-530c-4bff-98f8-df09f6f4c2d6
X-Correlation-Id: qa-6b1858c4-296c-4334-9b77-8af9626bc3af
Content-Type: application/json

--- response: 503 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b1858c4-296c-4334-9b77-8af9626bc3af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-6b1858c4-296c-4334-9b77-8af9626bc3af"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca59d338-e657-4f6d-be50-f15441343fb6

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 154ba539-530c-4bff-98f8-df09f6f4c2d6
X-Correlation-Id: qa-ca59d338-e657-4f6d-be50-f15441343fb6
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca59d338-e657-4f6d-be50-f15441343fb6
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
Content-Length: 181

{"id":"acc_f90ccb74-d6f5-4e53-b7da-9bc722f5c4da","handle":"qa-5b4e9f09f7ed","displayName":"QA 5b4e9f09f7ed","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.002841136Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-998791c6-f005-4e97-9032-8e3b8b34cd55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-998791c6-f005-4e97-9032-8e3b8b34cd55
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-998791c6-f005-4e97-9032-8e3b8b34cd55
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7034d1c2-ed11-4763-8d55-79e5f0d0a93b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7034d1c2-ed11-4763-8d55-79e5f0d0a93b
Content-Type: application/json

--- request body ---
{"handle":"qa-5b4e9f09f7ed","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7034d1c2-ed11-4763-8d55-79e5f0d0a93b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7034d1c2-ed11-4763-8d55-79e5f0d0a93b"}
```
