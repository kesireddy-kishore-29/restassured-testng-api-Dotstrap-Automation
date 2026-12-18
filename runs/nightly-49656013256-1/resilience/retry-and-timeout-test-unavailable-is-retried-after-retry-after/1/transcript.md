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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-e068612c-efd3-453f-8281-9ed8c340f951` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-a69a70f8-3288-47c4-a93e-8aef5d5526cb` |
| 3 | `GET /v1/accounts/me` | 503 | 15 | `qa-3ef3e45c-8da7-44cd-a6b0-8d5ed1f6dc75` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-7c4567d5-10ac-416d-b001-93ea7a8c024d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-4b8edad8-2c95-4258-8022-4e592c6a5d42` |
| 6 | `POST /v1/auth/token` | 401 | 15 | `qa-da4bf33d-90f7-49a8-b682-e4256d974ece` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e068612c-efd3-453f-8281-9ed8c340f951

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e068612c-efd3-453f-8281-9ed8c340f951
Content-Type: application/json

--- request body ---
{"handle":"qa-dc2920d2e22c","displayName":"QA dc2920d2e22c","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e068612c-efd3-453f-8281-9ed8c340f951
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
Location: /v1/accounts/qa-dc2920d2e22c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b667d33-9356-4e5e-bf09-57f9b43f6efd","handle":"qa-dc2920d2e22c","displayName":"QA dc2920d2e22c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.970119743Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a69a70f8-3288-47c4-a93e-8aef5d5526cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a69a70f8-3288-47c4-a93e-8aef5d5526cb
Content-Type: application/json

--- request body ---
{"handle":"qa-dc2920d2e22c","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a69a70f8-3288-47c4-a93e-8aef5d5526cb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b667d33-9356-4e5e-bf09-57f9b43f6efd"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ef3e45c-8da7-44cd-a6b0-8d5ed1f6dc75

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 3a40fa4e-5f38-44b8-9a4c-60354c679cfa
X-Correlation-Id: qa-3ef3e45c-8da7-44cd-a6b0-8d5ed1f6dc75
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ef3e45c-8da7-44cd-a6b0-8d5ed1f6dc75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-3ef3e45c-8da7-44cd-a6b0-8d5ed1f6dc75"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c4567d5-10ac-416d-b001-93ea7a8c024d

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 3a40fa4e-5f38-44b8-9a4c-60354c679cfa
X-Correlation-Id: qa-7c4567d5-10ac-416d-b001-93ea7a8c024d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c4567d5-10ac-416d-b001-93ea7a8c024d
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

{"id":"acc_5b667d33-9356-4e5e-bf09-57f9b43f6efd","handle":"qa-dc2920d2e22c","displayName":"QA dc2920d2e22c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.970119743Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b8edad8-2c95-4258-8022-4e592c6a5d42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b8edad8-2c95-4258-8022-4e592c6a5d42
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b8edad8-2c95-4258-8022-4e592c6a5d42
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
correlation: qa-da4bf33d-90f7-49a8-b682-e4256d974ece

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da4bf33d-90f7-49a8-b682-e4256d974ece
Content-Type: application/json

--- request body ---
{"handle":"qa-dc2920d2e22c","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da4bf33d-90f7-49a8-b682-e4256d974ece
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-da4bf33d-90f7-49a8-b682-e4256d974ece"}
```
