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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-f474dc32-cafa-4727-874a-7021751d7c23` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-270c6456-ed9a-4793-a590-31759411894c` |
| 3 | `GET /v1/accounts/me` | 503 | 16 | `qa-7b3a3273-c096-410d-a7c1-b9eb1f8f0119` |
| 4 | `GET /v1/accounts/me` | 200 | 10 | `qa-f5c59f88-1776-4047-87b4-8b96928fa91b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-84547eb0-ed5a-4a36-b209-e99048f0f259` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-c0e32d8e-9f64-4382-b8ed-29e90b2a01c8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f474dc32-cafa-4727-874a-7021751d7c23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f474dc32-cafa-4727-874a-7021751d7c23
Content-Type: application/json

--- request body ---
{"handle":"qa-44b47d56ef67","displayName":"QA 44b47d56ef67","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f474dc32-cafa-4727-874a-7021751d7c23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-44b47d56ef67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4334e07-9bc5-4079-aba5-4a02a2fafa77","handle":"qa-44b47d56ef67","displayName":"QA 44b47d56ef67","region":"eu","role":"user","createdAt":"2026-12-14T17:40:33.455216957Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-270c6456-ed9a-4793-a590-31759411894c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-270c6456-ed9a-4793-a590-31759411894c
Content-Type: application/json

--- request body ---
{"handle":"qa-44b47d56ef67","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-270c6456-ed9a-4793-a590-31759411894c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4334e07-9bc5-4079-aba5-4a02a2fafa77"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b3a3273-c096-410d-a7c1-b9eb1f8f0119

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b7655b8c-3697-46a4-8ef7-11e6003f4809
X-Correlation-Id: qa-7b3a3273-c096-410d-a7c1-b9eb1f8f0119
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b3a3273-c096-410d-a7c1-b9eb1f8f0119
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-7b3a3273-c096-410d-a7c1-b9eb1f8f0119"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5c59f88-1776-4047-87b4-8b96928fa91b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b7655b8c-3697-46a4-8ef7-11e6003f4809
X-Correlation-Id: qa-f5c59f88-1776-4047-87b4-8b96928fa91b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5c59f88-1776-4047-87b4-8b96928fa91b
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

{"id":"acc_c4334e07-9bc5-4079-aba5-4a02a2fafa77","handle":"qa-44b47d56ef67","displayName":"QA 44b47d56ef67","region":"eu","role":"user","createdAt":"2026-12-14T17:40:33.455216957Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-84547eb0-ed5a-4a36-b209-e99048f0f259

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84547eb0-ed5a-4a36-b209-e99048f0f259
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-84547eb0-ed5a-4a36-b209-e99048f0f259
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
correlation: qa-c0e32d8e-9f64-4382-b8ed-29e90b2a01c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0e32d8e-9f64-4382-b8ed-29e90b2a01c8
Content-Type: application/json

--- request body ---
{"handle":"qa-44b47d56ef67","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0e32d8e-9f64-4382-b8ed-29e90b2a01c8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0e32d8e-9f64-4382-b8ed-29e90b2a01c8"}
```
