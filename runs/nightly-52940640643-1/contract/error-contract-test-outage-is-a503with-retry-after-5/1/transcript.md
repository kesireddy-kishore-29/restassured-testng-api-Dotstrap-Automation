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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-1be7aaf9-87b2-46f1-93d8-2f50fd0b62d5` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-f5ffcd3f-a8d3-497a-aa54-21a70f5fbd4a` |
| 3 | `POST /v1/auth/token` | 200 | 62 | `qa-5ca94294-02b9-4a22-95c2-58085e9f22d4` |
| 4 | `POST /v1/conversations` | 201 | 69 | `qa-60b5d90f-9515-4ed4-89d1-f34d9e3bc5d6` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 24 | `qa-c77ac435-3c80-475f-8c75-436f14830743` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-423790f4-18d1-4e4f-9bb7-e66388ce2123` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-f64e98b0-d7b9-4ce4-b75f-09fe5e728619` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-9d131469-1040-4379-895e-3ec23e08ee44` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-103dd731-f056-49d3-bc28-c406454a56f4` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-697a86ad-3182-4d1c-9771-47916d9d4994` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1be7aaf9-87b2-46f1-93d8-2f50fd0b62d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1be7aaf9-87b2-46f1-93d8-2f50fd0b62d5
Content-Type: application/json

--- request body ---
{"handle":"qa-226bb1170939","displayName":"QA 226bb1170939","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1be7aaf9-87b2-46f1-93d8-2f50fd0b62d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Location: /v1/accounts/qa-226bb1170939
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cd7d91c-edf4-4f61-a164-835941102f72","handle":"qa-226bb1170939","displayName":"QA 226bb1170939","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.784665925Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f5ffcd3f-a8d3-497a-aa54-21a70f5fbd4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5ffcd3f-a8d3-497a-aa54-21a70f5fbd4a
Content-Type: application/json

--- request body ---
{"handle":"qa-c0153e967a27","displayName":"QA c0153e967a27","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5ffcd3f-a8d3-497a-aa54-21a70f5fbd4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Location: /v1/accounts/qa-c0153e967a27
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a548fd3-7d76-4af5-b476-0ec39ef26a5e","handle":"qa-c0153e967a27","displayName":"QA c0153e967a27","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.849979508Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5ca94294-02b9-4a22-95c2-58085e9f22d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca94294-02b9-4a22-95c2-58085e9f22d4
Content-Type: application/json

--- request body ---
{"handle":"qa-226bb1170939","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ca94294-02b9-4a22-95c2-58085e9f22d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9cd7d91c-edf4-4f61-a164-835941102f72"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-60b5d90f-9515-4ed4-89d1-f34d9e3bc5d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60b5d90f-9515-4ed4-89d1-f34d9e3bc5d6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c0153e967a27","subject":"Error contract","message":"Hi"}

--- response: 201 in 69 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-60b5d90f-9515-4ed4-89d1-f34d9e3bc5d6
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
Location: /v1/conversations/cnv_d674a49c-cd32-4ab0-9661-9c22a03a99f1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d674a49c-cd32-4ab0-9661-9c22a03a99f1","subject":"Error contract","status":"open","region":"eu","participants":["qa-226bb1170939","qa-c0153e967a27"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.023908766Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-226bb1170939
correlation: qa-c77ac435-3c80-475f-8c75-436f14830743

--- request headers ---
Accept: application/json
X-Fault-Key: 876ce952-67ec-4e8b-89f7-c3e5532b151c
X-Fault: unavailable-once
X-Correlation-Id: qa-c77ac435-3c80-475f-8c75-436f14830743
Content-Type: application/json

--- response: 503 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c77ac435-3c80-475f-8c75-436f14830743
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-226bb1170939","correlationId":"qa-c77ac435-3c80-475f-8c75-436f14830743"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-423790f4-18d1-4e4f-9bb7-e66388ce2123

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-423790f4-18d1-4e4f-9bb7-e66388ce2123
Content-Type: application/json

--- request body ---
{"handle":"qa-c0153e967a27","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-423790f4-18d1-4e4f-9bb7-e66388ce2123
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a548fd3-7d76-4af5-b476-0ec39ef26a5e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f64e98b0-d7b9-4ce4-b75f-09fe5e728619

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f64e98b0-d7b9-4ce4-b75f-09fe5e728619
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f64e98b0-d7b9-4ce4-b75f-09fe5e728619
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
correlation: qa-9d131469-1040-4379-895e-3ec23e08ee44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d131469-1040-4379-895e-3ec23e08ee44
Content-Type: application/json

--- request body ---
{"handle":"qa-c0153e967a27","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d131469-1040-4379-895e-3ec23e08ee44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d131469-1040-4379-895e-3ec23e08ee44"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-103dd731-f056-49d3-bc28-c406454a56f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-103dd731-f056-49d3-bc28-c406454a56f4
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-103dd731-f056-49d3-bc28-c406454a56f4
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
correlation: qa-697a86ad-3182-4d1c-9771-47916d9d4994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-697a86ad-3182-4d1c-9771-47916d9d4994
Content-Type: application/json

--- request body ---
{"handle":"qa-226bb1170939","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-697a86ad-3182-4d1c-9771-47916d9d4994
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-697a86ad-3182-4d1c-9771-47916d9d4994"}
```
