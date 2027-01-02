# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-d678c8ed-f5cb-4426-95c2-02e1d9625aa2` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-3e390223-ae73-416e-a9a3-33bd0841145c` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-c92979bb-3856-48fe-85aa-317ee023ee82` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-70e07ab1-fe53-4762-b5bb-c2633c4b72a6` |
| 5 | `GET /v1/conversations/{id}` | 503 | 22 | `qa-1e913c43-9634-496e-9849-7e552d63aac3` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-0f4294f1-5de9-49fa-b8f2-cd9761b2b28e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-75805380-f05d-4943-a78a-b80ade892237` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-0d2ebb90-b681-47a6-b0bf-696680b1267d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-845346fe-f2a4-4959-9503-7a86f8ad1b21` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-c4dca52b-7dc4-48c2-9787-8977523df163` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d678c8ed-f5cb-4426-95c2-02e1d9625aa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d678c8ed-f5cb-4426-95c2-02e1d9625aa2
Content-Type: application/json

--- request body ---
{"handle":"qa-402d8d3c9af2","displayName":"QA 402d8d3c9af2","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d678c8ed-f5cb-4426-95c2-02e1d9625aa2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Location: /v1/accounts/qa-402d8d3c9af2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_45a47e59-0a83-4615-82db-680bf0b84312","handle":"qa-402d8d3c9af2","displayName":"QA 402d8d3c9af2","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.711624604Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3e390223-ae73-416e-a9a3-33bd0841145c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e390223-ae73-416e-a9a3-33bd0841145c
Content-Type: application/json

--- request body ---
{"handle":"qa-c8829a5f3505","displayName":"QA c8829a5f3505","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e390223-ae73-416e-a9a3-33bd0841145c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Location: /v1/accounts/qa-c8829a5f3505
X-Served-Region: eu
Content-Length: 181

{"id":"acc_089a069e-f72e-42ca-8920-b94d632c4d52","handle":"qa-c8829a5f3505","displayName":"QA c8829a5f3505","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.761564155Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c92979bb-3856-48fe-85aa-317ee023ee82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c92979bb-3856-48fe-85aa-317ee023ee82
Content-Type: application/json

--- request body ---
{"handle":"qa-402d8d3c9af2","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c92979bb-3856-48fe-85aa-317ee023ee82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_45a47e59-0a83-4615-82db-680bf0b84312"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-70e07ab1-fe53-4762-b5bb-c2633c4b72a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70e07ab1-fe53-4762-b5bb-c2633c4b72a6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c8829a5f3505","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-70e07ab1-fe53-4762-b5bb-c2633c4b72a6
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
Location: /v1/conversations/cnv_8e32a8d9-7442-4b3b-9e16-4f5d9bedd8ba
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8e32a8d9-7442-4b3b-9e16-4f5d9bedd8ba","subject":"Error contract","status":"open","region":"eu","participants":["qa-402d8d3c9af2","qa-c8829a5f3505"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.814539009Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_8e32a8d9-7442-4b3b-9e16-4f5d9bedd8ba
correlation: qa-1e913c43-9634-496e-9849-7e552d63aac3

--- request headers ---
Accept: application/json
X-Fault-Key: f5be4b26-2aee-4751-ba14-e7ac71057246
X-Fault: unavailable-once
X-Correlation-Id: qa-1e913c43-9634-496e-9849-7e552d63aac3
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e913c43-9634-496e-9849-7e552d63aac3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_8e32a8d9-7442-4b3b-9e16-4f5d9bedd8ba","correlationId":"qa-1e913c43-9634-496e-9849-7e552d63aac3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0f4294f1-5de9-49fa-b8f2-cd9761b2b28e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f4294f1-5de9-49fa-b8f2-cd9761b2b28e
Content-Type: application/json

--- request body ---
{"handle":"qa-c8829a5f3505","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f4294f1-5de9-49fa-b8f2-cd9761b2b28e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_089a069e-f72e-42ca-8920-b94d632c4d52"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75805380-f05d-4943-a78a-b80ade892237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75805380-f05d-4943-a78a-b80ade892237
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75805380-f05d-4943-a78a-b80ade892237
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-0d2ebb90-b681-47a6-b0bf-696680b1267d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d2ebb90-b681-47a6-b0bf-696680b1267d
Content-Type: application/json

--- request body ---
{"handle":"qa-c8829a5f3505","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d2ebb90-b681-47a6-b0bf-696680b1267d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0d2ebb90-b681-47a6-b0bf-696680b1267d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-845346fe-f2a4-4959-9503-7a86f8ad1b21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-845346fe-f2a4-4959-9503-7a86f8ad1b21
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-845346fe-f2a4-4959-9503-7a86f8ad1b21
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c4dca52b-7dc4-48c2-9787-8977523df163

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4dca52b-7dc4-48c2-9787-8977523df163
Content-Type: application/json

--- request body ---
{"handle":"qa-402d8d3c9af2","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4dca52b-7dc4-48c2-9787-8977523df163
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c4dca52b-7dc4-48c2-9787-8977523df163"}
```
