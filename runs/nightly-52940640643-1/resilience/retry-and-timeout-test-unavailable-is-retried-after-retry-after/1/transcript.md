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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-49991f3a-43aa-4bde-9469-4e6339e25697` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-5c7342c2-5690-4c50-96bf-76700c0708ba` |
| 3 | `GET /v1/accounts/me` | 503 | 5 | `qa-c47e6631-7184-402e-badd-dd661528557f` |
| 4 | `GET /v1/accounts/me` | 200 | 7 | `qa-6fcf7348-b83d-421e-a2f7-d77536f3f63f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-6600092d-d427-46f1-85ed-989272c06cbc` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-d2a0ea74-d971-4dee-833c-a68f107ac52f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-49991f3a-43aa-4bde-9469-4e6339e25697

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49991f3a-43aa-4bde-9469-4e6339e25697
Content-Type: application/json

--- request body ---
{"handle":"qa-0f572fefaea8","displayName":"QA 0f572fefaea8","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-49991f3a-43aa-4bde-9469-4e6339e25697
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
Location: /v1/accounts/qa-0f572fefaea8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3af0602c-3b2e-465b-a099-5d58d9badeb7","handle":"qa-0f572fefaea8","displayName":"QA 0f572fefaea8","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.932749892Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5c7342c2-5690-4c50-96bf-76700c0708ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c7342c2-5690-4c50-96bf-76700c0708ba
Content-Type: application/json

--- request body ---
{"handle":"qa-0f572fefaea8","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c7342c2-5690-4c50-96bf-76700c0708ba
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3af0602c-3b2e-465b-a099-5d58d9badeb7"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-c47e6631-7184-402e-badd-dd661528557f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4b949413-550d-43ec-ba41-edb5ec198e56
X-Correlation-Id: qa-c47e6631-7184-402e-badd-dd661528557f
Content-Type: application/json

--- response: 503 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c47e6631-7184-402e-badd-dd661528557f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-c47e6631-7184-402e-badd-dd661528557f"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6fcf7348-b83d-421e-a2f7-d77536f3f63f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4b949413-550d-43ec-ba41-edb5ec198e56
X-Correlation-Id: qa-6fcf7348-b83d-421e-a2f7-d77536f3f63f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fcf7348-b83d-421e-a2f7-d77536f3f63f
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

{"id":"acc_3af0602c-3b2e-465b-a099-5d58d9badeb7","handle":"qa-0f572fefaea8","displayName":"QA 0f572fefaea8","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.932749892Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6600092d-d427-46f1-85ed-989272c06cbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6600092d-d427-46f1-85ed-989272c06cbc
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6600092d-d427-46f1-85ed-989272c06cbc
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
correlation: qa-d2a0ea74-d971-4dee-833c-a68f107ac52f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2a0ea74-d971-4dee-833c-a68f107ac52f
Content-Type: application/json

--- request body ---
{"handle":"qa-0f572fefaea8","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2a0ea74-d971-4dee-833c-a68f107ac52f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d2a0ea74-d971-4dee-833c-a68f107ac52f"}
```
