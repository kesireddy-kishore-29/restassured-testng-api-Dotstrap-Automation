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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-fdb39077-5aeb-4d59-b5f2-e8929445cf5e` |
| 2 | `POST /v1/auth/token` | 200 | 30 | `qa-f388fc2b-bd9d-44f8-a13b-6eb3f1c6f756` |
| 3 | `GET /v1/accounts/me` | 503 | 12 | `qa-c6a68b76-6c0c-45e1-9f25-1011c7904588` |
| 4 | `GET /v1/accounts/me` | 200 | 8 | `qa-31cc1892-24d2-4c4f-add3-d0e4697fdbc1` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-bbb8e404-d9f5-4b73-aac2-19e70dac27e5` |
| 6 | `POST /v1/auth/token` | 401 | 9 | `qa-fbc2f84a-d620-4ba5-b20d-1caabef33a5e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fdb39077-5aeb-4d59-b5f2-e8929445cf5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdb39077-5aeb-4d59-b5f2-e8929445cf5e
Content-Type: application/json

--- request body ---
{"handle":"qa-30c3ca8b3218","displayName":"QA 30c3ca8b3218","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdb39077-5aeb-4d59-b5f2-e8929445cf5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-30c3ca8b3218
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5298a0ec-6781-4608-9e8c-553300f29b05","handle":"qa-30c3ca8b3218","displayName":"QA 30c3ca8b3218","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.640447987Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f388fc2b-bd9d-44f8-a13b-6eb3f1c6f756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f388fc2b-bd9d-44f8-a13b-6eb3f1c6f756
Content-Type: application/json

--- request body ---
{"handle":"qa-30c3ca8b3218","password":"****"}

--- response: 200 in 30 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-f388fc2b-bd9d-44f8-a13b-6eb3f1c6f756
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5298a0ec-6781-4608-9e8c-553300f29b05"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6a68b76-6c0c-45e1-9f25-1011c7904588

--- request headers ---
Accept: application/json
X-Fault-Key: 05ad6783-43b2-4ed6-9df6-05e660198288
X-Fault: unavailable-once
X-Correlation-Id: qa-c6a68b76-6c0c-45e1-9f25-1011c7904588
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6a68b76-6c0c-45e1-9f25-1011c7904588
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-c6a68b76-6c0c-45e1-9f25-1011c7904588"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-31cc1892-24d2-4c4f-add3-d0e4697fdbc1

--- request headers ---
Accept: application/json
X-Fault-Key: 05ad6783-43b2-4ed6-9df6-05e660198288
X-Fault: unavailable-once
X-Correlation-Id: qa-31cc1892-24d2-4c4f-add3-d0e4697fdbc1
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-31cc1892-24d2-4c4f-add3-d0e4697fdbc1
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

{"id":"acc_5298a0ec-6781-4608-9e8c-553300f29b05","handle":"qa-30c3ca8b3218","displayName":"QA 30c3ca8b3218","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.640447987Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bbb8e404-d9f5-4b73-aac2-19e70dac27e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbb8e404-d9f5-4b73-aac2-19e70dac27e5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bbb8e404-d9f5-4b73-aac2-19e70dac27e5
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
correlation: qa-fbc2f84a-d620-4ba5-b20d-1caabef33a5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbc2f84a-d620-4ba5-b20d-1caabef33a5e
Content-Type: application/json

--- request body ---
{"handle":"qa-30c3ca8b3218","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbc2f84a-d620-4ba5-b20d-1caabef33a5e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbc2f84a-d620-4ba5-b20d-1caabef33a5e"}
```
