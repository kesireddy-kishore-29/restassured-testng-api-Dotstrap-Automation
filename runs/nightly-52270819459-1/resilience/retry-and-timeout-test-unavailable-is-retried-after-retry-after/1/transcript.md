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
| 1 | `POST /v1/accounts` | 201 | 333 | `qa-0fb1ed00-8d58-4b00-97ca-b4ae3121f627` |
| 2 | `POST /v1/auth/token` | 200 | 55 | `qa-cec9efd6-7df7-4c81-9fd3-5fa1143fb032` |
| 3 | `GET /v1/accounts/me` | 503 | 85 | `qa-195ce694-ba5e-4f25-8bea-d30a6cf3fd3b` |
| 4 | `GET /v1/accounts/me` | 200 | 4 | `qa-9294b55b-c1d0-439d-a51c-c3bb7dd8324d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-0593728d-d15e-4a40-aeb6-ea3824d2f208` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-c2e14d33-599d-4fbf-a4c0-5784b1033bb5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0fb1ed00-8d58-4b00-97ca-b4ae3121f627

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fb1ed00-8d58-4b00-97ca-b4ae3121f627
Content-Type: application/json

--- request body ---
{"handle":"qa-046e579e6460","displayName":"QA 046e579e6460","password":"****","region":"eu"}

--- response: 201 in 333 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fb1ed00-8d58-4b00-97ca-b4ae3121f627
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-046e579e6460
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf5ddaa7-b5d5-4906-bd9e-0974839afb55","handle":"qa-046e579e6460","displayName":"QA 046e579e6460","region":"eu","role":"user","createdAt":"2026-12-28T09:57:29.069348948Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-cec9efd6-7df7-4c81-9fd3-5fa1143fb032

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cec9efd6-7df7-4c81-9fd3-5fa1143fb032
Content-Type: application/json

--- request body ---
{"handle":"qa-046e579e6460","password":"****"}

--- response: 200 in 55 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-cec9efd6-7df7-4c81-9fd3-5fa1143fb032
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf5ddaa7-b5d5-4906-bd9e-0974839afb55"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-195ce694-ba5e-4f25-8bea-d30a6cf3fd3b

--- request headers ---
Accept: application/json
X-Fault-Key: de53f73a-66ed-4095-99f9-80c938e6e8d3
X-Fault: unavailable-once
X-Correlation-Id: qa-195ce694-ba5e-4f25-8bea-d30a6cf3fd3b
Content-Type: application/json

--- response: 503 in 85 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-195ce694-ba5e-4f25-8bea-d30a6cf3fd3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-195ce694-ba5e-4f25-8bea-d30a6cf3fd3b"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-9294b55b-c1d0-439d-a51c-c3bb7dd8324d

--- request headers ---
Accept: application/json
X-Fault-Key: de53f73a-66ed-4095-99f9-80c938e6e8d3
X-Fault: unavailable-once
X-Correlation-Id: qa-9294b55b-c1d0-439d-a51c-c3bb7dd8324d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-9294b55b-c1d0-439d-a51c-c3bb7dd8324d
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

{"id":"acc_cf5ddaa7-b5d5-4906-bd9e-0974839afb55","handle":"qa-046e579e6460","displayName":"QA 046e579e6460","region":"eu","role":"user","createdAt":"2026-12-28T09:57:29.069348948Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0593728d-d15e-4a40-aeb6-ea3824d2f208

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0593728d-d15e-4a40-aeb6-ea3824d2f208
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0593728d-d15e-4a40-aeb6-ea3824d2f208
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
correlation: qa-c2e14d33-599d-4fbf-a4c0-5784b1033bb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2e14d33-599d-4fbf-a4c0-5784b1033bb5
Content-Type: application/json

--- request body ---
{"handle":"qa-046e579e6460","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2e14d33-599d-4fbf-a4c0-5784b1033bb5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c2e14d33-599d-4fbf-a4c0-5784b1033bb5"}
```
