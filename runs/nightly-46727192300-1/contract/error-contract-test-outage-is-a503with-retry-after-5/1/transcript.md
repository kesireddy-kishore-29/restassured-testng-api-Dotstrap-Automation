# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-e604e29e-91b8-4cc3-8edc-781df08c9f8c` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-5151f771-ef72-487a-8923-281cab1500ce` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-5af9bf2f-51b3-452b-9e80-4a6d332ee022` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-5d2b56b7-a01f-4c1b-b8d8-6a8eb38ad217` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 33 | `qa-10587ac9-7abd-451b-b996-a9d1c9a31d0c` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-68b6a847-46c7-42f3-b493-d1ee1604cc61` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-3a50dcd3-8bd8-4833-8b1c-62536e242308` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-df959070-e27b-4191-9e81-8d9ead54ca02` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-5d141839-704b-40a7-adeb-3f6f851669c2` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-0f9bdfa9-dfb4-4c8e-9461-823f26a34ad2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e604e29e-91b8-4cc3-8edc-781df08c9f8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e604e29e-91b8-4cc3-8edc-781df08c9f8c
Content-Type: application/json

--- request body ---
{"handle":"qa-7851e8909851","displayName":"QA 7851e8909851","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e604e29e-91b8-4cc3-8edc-781df08c9f8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 7
Location: /v1/accounts/qa-7851e8909851
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce1c1dcf-bc9a-4a28-bcb9-270c44b3aa1c","handle":"qa-7851e8909851","displayName":"QA 7851e8909851","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.812382527Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5151f771-ef72-487a-8923-281cab1500ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5151f771-ef72-487a-8923-281cab1500ce
Content-Type: application/json

--- request body ---
{"handle":"qa-023c0a5ee396","displayName":"QA 023c0a5ee396","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5151f771-ef72-487a-8923-281cab1500ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 7
Location: /v1/accounts/qa-023c0a5ee396
X-Served-Region: eu
Content-Length: 181

{"id":"acc_495ef033-4df3-4880-8182-f6515f641974","handle":"qa-023c0a5ee396","displayName":"QA 023c0a5ee396","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.879839785Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5af9bf2f-51b3-452b-9e80-4a6d332ee022

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5af9bf2f-51b3-452b-9e80-4a6d332ee022
Content-Type: application/json

--- request body ---
{"handle":"qa-7851e8909851","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5af9bf2f-51b3-452b-9e80-4a6d332ee022
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce1c1dcf-bc9a-4a28-bcb9-270c44b3aa1c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5d2b56b7-a01f-4c1b-b8d8-6a8eb38ad217

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d2b56b7-a01f-4c1b-b8d8-6a8eb38ad217
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-023c0a5ee396","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d2b56b7-a01f-4c1b-b8d8-6a8eb38ad217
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
Location: /v1/conversations/cnv_a69dd1cf-c114-4771-8cc7-699ee20c7077
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a69dd1cf-c114-4771-8cc7-699ee20c7077","subject":"Error contract","status":"open","region":"eu","participants":["qa-7851e8909851","qa-023c0a5ee396"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.016056110Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-7851e8909851
correlation: qa-10587ac9-7abd-451b-b996-a9d1c9a31d0c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 90c2db3b-c057-4481-8e47-050ccd14aa96
X-Correlation-Id: qa-10587ac9-7abd-451b-b996-a9d1c9a31d0c
Content-Type: application/json

--- response: 503 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10587ac9-7abd-451b-b996-a9d1c9a31d0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-7851e8909851","correlationId":"qa-10587ac9-7abd-451b-b996-a9d1c9a31d0c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-68b6a847-46c7-42f3-b493-d1ee1604cc61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68b6a847-46c7-42f3-b493-d1ee1604cc61
Content-Type: application/json

--- request body ---
{"handle":"qa-023c0a5ee396","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-68b6a847-46c7-42f3-b493-d1ee1604cc61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_495ef033-4df3-4880-8182-f6515f641974"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a50dcd3-8bd8-4833-8b1c-62536e242308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a50dcd3-8bd8-4833-8b1c-62536e242308
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a50dcd3-8bd8-4833-8b1c-62536e242308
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
correlation: qa-df959070-e27b-4191-9e81-8d9ead54ca02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df959070-e27b-4191-9e81-8d9ead54ca02
Content-Type: application/json

--- request body ---
{"handle":"qa-023c0a5ee396","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df959070-e27b-4191-9e81-8d9ead54ca02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df959070-e27b-4191-9e81-8d9ead54ca02"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5d141839-704b-40a7-adeb-3f6f851669c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d141839-704b-40a7-adeb-3f6f851669c2
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5d141839-704b-40a7-adeb-3f6f851669c2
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
correlation: qa-0f9bdfa9-dfb4-4c8e-9461-823f26a34ad2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f9bdfa9-dfb4-4c8e-9461-823f26a34ad2
Content-Type: application/json

--- request body ---
{"handle":"qa-7851e8909851","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f9bdfa9-dfb4-4c8e-9461-823f26a34ad2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f9bdfa9-dfb4-4c8e-9461-823f26a34ad2"}
```
