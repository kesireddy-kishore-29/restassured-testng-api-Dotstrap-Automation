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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-e633c2c6-d59f-4cb0-a751-a5785c802d58` |
| 2 | `POST /v1/auth/token` | 200 | 24 | `qa-1fd7438d-e3bc-44af-8b81-7ee5acbf1b39` |
| 3 | `GET /v1/accounts/me` | 503 | 9 | `qa-42a8fe3a-b1f7-4821-81c7-31a1f6f8e96b` |
| 4 | `GET /v1/accounts/me` | 200 | 7 | `qa-e6f09a92-bdc5-4602-bf97-e6c7ba049435` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f9c34f70-5188-4244-a018-519f9e2997d4` |
| 6 | `POST /v1/auth/token` | 401 | 10 | `qa-60dda388-0abe-47d5-95cd-639beddca876` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e633c2c6-d59f-4cb0-a751-a5785c802d58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e633c2c6-d59f-4cb0-a751-a5785c802d58
Content-Type: application/json

--- request body ---
{"handle":"qa-862a6ab86602","displayName":"QA 862a6ab86602","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e633c2c6-d59f-4cb0-a751-a5785c802d58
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
Location: /v1/accounts/qa-862a6ab86602
X-Served-Region: eu
Content-Length: 181

{"id":"acc_286e801d-0da0-47d1-969f-13525d39963c","handle":"qa-862a6ab86602","displayName":"QA 862a6ab86602","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.933138036Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1fd7438d-e3bc-44af-8b81-7ee5acbf1b39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fd7438d-e3bc-44af-8b81-7ee5acbf1b39
Content-Type: application/json

--- request body ---
{"handle":"qa-862a6ab86602","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fd7438d-e3bc-44af-8b81-7ee5acbf1b39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_286e801d-0da0-47d1-969f-13525d39963c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-42a8fe3a-b1f7-4821-81c7-31a1f6f8e96b

--- request headers ---
Accept: application/json
X-Fault-Key: c13bb3a1-9c18-4a5e-b013-cec67a53d7f1
X-Fault: unavailable-once
X-Correlation-Id: qa-42a8fe3a-b1f7-4821-81c7-31a1f6f8e96b
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42a8fe3a-b1f7-4821-81c7-31a1f6f8e96b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-42a8fe3a-b1f7-4821-81c7-31a1f6f8e96b"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6f09a92-bdc5-4602-bf97-e6c7ba049435

--- request headers ---
Accept: application/json
X-Fault-Key: c13bb3a1-9c18-4a5e-b013-cec67a53d7f1
X-Fault: unavailable-once
X-Correlation-Id: qa-e6f09a92-bdc5-4602-bf97-e6c7ba049435
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6f09a92-bdc5-4602-bf97-e6c7ba049435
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

{"id":"acc_286e801d-0da0-47d1-969f-13525d39963c","handle":"qa-862a6ab86602","displayName":"QA 862a6ab86602","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.933138036Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9c34f70-5188-4244-a018-519f9e2997d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9c34f70-5188-4244-a018-519f9e2997d4
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9c34f70-5188-4244-a018-519f9e2997d4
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
correlation: qa-60dda388-0abe-47d5-95cd-639beddca876

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60dda388-0abe-47d5-95cd-639beddca876
Content-Type: application/json

--- request body ---
{"handle":"qa-862a6ab86602","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60dda388-0abe-47d5-95cd-639beddca876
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-60dda388-0abe-47d5-95cd-639beddca876"}
```
