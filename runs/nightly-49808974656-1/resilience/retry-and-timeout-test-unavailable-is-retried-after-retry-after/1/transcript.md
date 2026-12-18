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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-46f0a750-31d8-4df5-bc13-faac47e233c9` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-c2147fb1-c004-46d6-b6ad-ffa20eeafcf5` |
| 3 | `GET /v1/accounts/me` | 503 | 13 | `qa-774a2e9e-4864-4693-a39e-099e6c46e534` |
| 4 | `GET /v1/accounts/me` | 200 | 8 | `qa-4d50d070-3420-425b-a1b2-770903d308b7` |
| 5 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-5eec1fdf-5804-479c-b0c0-fea53871ac4d` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-eb97c2f9-d3e6-4190-b9a1-eb4a232ca2de` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-46f0a750-31d8-4df5-bc13-faac47e233c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46f0a750-31d8-4df5-bc13-faac47e233c9
Content-Type: application/json

--- request body ---
{"handle":"qa-2bfeb0c9c73f","displayName":"QA 2bfeb0c9c73f","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-46f0a750-31d8-4df5-bc13-faac47e233c9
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
Location: /v1/accounts/qa-2bfeb0c9c73f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35e77ee5-4e76-477a-9886-21f469400531","handle":"qa-2bfeb0c9c73f","displayName":"QA 2bfeb0c9c73f","region":"eu","role":"user","createdAt":"2026-12-16T13:34:41.632370335Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c2147fb1-c004-46d6-b6ad-ffa20eeafcf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2147fb1-c004-46d6-b6ad-ffa20eeafcf5
Content-Type: application/json

--- request body ---
{"handle":"qa-2bfeb0c9c73f","password":"****"}

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2147fb1-c004-46d6-b6ad-ffa20eeafcf5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35e77ee5-4e76-477a-9886-21f469400531"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-774a2e9e-4864-4693-a39e-099e6c46e534

--- request headers ---
Accept: application/json
X-Fault-Key: d1bbeb60-4bf7-474f-8cab-33f9622dea71
X-Fault: unavailable-once
X-Correlation-Id: qa-774a2e9e-4864-4693-a39e-099e6c46e534
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-774a2e9e-4864-4693-a39e-099e6c46e534
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-774a2e9e-4864-4693-a39e-099e6c46e534"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-4d50d070-3420-425b-a1b2-770903d308b7

--- request headers ---
Accept: application/json
X-Fault-Key: d1bbeb60-4bf7-474f-8cab-33f9622dea71
X-Fault: unavailable-once
X-Correlation-Id: qa-4d50d070-3420-425b-a1b2-770903d308b7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d50d070-3420-425b-a1b2-770903d308b7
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

{"id":"acc_35e77ee5-4e76-477a-9886-21f469400531","handle":"qa-2bfeb0c9c73f","displayName":"QA 2bfeb0c9c73f","region":"eu","role":"user","createdAt":"2026-12-16T13:34:41.632370335Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5eec1fdf-5804-479c-b0c0-fea53871ac4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eec1fdf-5804-479c-b0c0-fea53871ac4d
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5eec1fdf-5804-479c-b0c0-fea53871ac4d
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
correlation: qa-eb97c2f9-d3e6-4190-b9a1-eb4a232ca2de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb97c2f9-d3e6-4190-b9a1-eb4a232ca2de
Content-Type: application/json

--- request body ---
{"handle":"qa-2bfeb0c9c73f","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb97c2f9-d3e6-4190-b9a1-eb4a232ca2de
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb97c2f9-d3e6-4190-b9a1-eb4a232ca2de"}
```
