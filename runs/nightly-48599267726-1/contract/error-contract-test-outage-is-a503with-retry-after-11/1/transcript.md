# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-a7e563e3-83b6-46d7-a82c-19138af25519` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-dac0afd5-5ca9-4c7e-b876-919018e2205e` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-58543be3-3199-465f-9f1b-58611f670f10` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-408b0b1f-e47b-4734-b341-ccadaaea7395` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 4 | `qa-5ecb4120-0cf0-4582-bd69-7ab51f4ab4b4` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-95b4cd3a-91f6-4d8b-b0e0-682b729b5105` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-47894bda-fad6-447d-9bc3-762d3d871ac5` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-b12ce272-9a8c-4310-b189-44e4d4b40866` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-557a7e4c-7562-4fba-8dfc-461d3eb29829` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-0bd8aca9-d436-402f-abc6-f8a5ea3d7ba9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a7e563e3-83b6-46d7-a82c-19138af25519

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7e563e3-83b6-46d7-a82c-19138af25519
Content-Type: application/json

--- request body ---
{"handle":"qa-a7de76022c85","displayName":"QA a7de76022c85","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7e563e3-83b6-46d7-a82c-19138af25519
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Location: /v1/accounts/qa-a7de76022c85
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e59249a2-f7c0-4ac9-95fc-9e88af9fab05","handle":"qa-a7de76022c85","displayName":"QA a7de76022c85","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.168631021Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dac0afd5-5ca9-4c7e-b876-919018e2205e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dac0afd5-5ca9-4c7e-b876-919018e2205e
Content-Type: application/json

--- request body ---
{"handle":"qa-52507ddd2d12","displayName":"QA 52507ddd2d12","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dac0afd5-5ca9-4c7e-b876-919018e2205e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Location: /v1/accounts/qa-52507ddd2d12
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43c68c2-91b5-4cde-8172-4ecfb687675d","handle":"qa-52507ddd2d12","displayName":"QA 52507ddd2d12","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.217073356Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-58543be3-3199-465f-9f1b-58611f670f10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58543be3-3199-465f-9f1b-58611f670f10
Content-Type: application/json

--- request body ---
{"handle":"qa-a7de76022c85","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-58543be3-3199-465f-9f1b-58611f670f10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e59249a2-f7c0-4ac9-95fc-9e88af9fab05"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-408b0b1f-e47b-4734-b341-ccadaaea7395

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-408b0b1f-e47b-4734-b341-ccadaaea7395
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-52507ddd2d12","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-408b0b1f-e47b-4734-b341-ccadaaea7395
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
Location: /v1/conversations/cnv_9ca66b6b-f056-4fc8-84bc-d710666a6bb9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9ca66b6b-f056-4fc8-84bc-d710666a6bb9","subject":"Error contract","status":"open","region":"eu","participants":["qa-a7de76022c85","qa-52507ddd2d12"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.286897326Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9ca66b6b-f056-4fc8-84bc-d710666a6bb9/read
correlation: qa-5ecb4120-0cf0-4582-bd69-7ab51f4ab4b4

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: cf76e58a-00d8-4a22-8710-a775b6a8bb4e
X-Correlation-Id: qa-5ecb4120-0cf0-4582-bd69-7ab51f4ab4b4
Content-Type: application/json

--- response: 503 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ecb4120-0cf0-4582-bd69-7ab51f4ab4b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9ca66b6b-f056-4fc8-84bc-d710666a6bb9/read","correlationId":"qa-5ecb4120-0cf0-4582-bd69-7ab51f4ab4b4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-95b4cd3a-91f6-4d8b-b0e0-682b729b5105

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95b4cd3a-91f6-4d8b-b0e0-682b729b5105
Content-Type: application/json

--- request body ---
{"handle":"qa-52507ddd2d12","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-95b4cd3a-91f6-4d8b-b0e0-682b729b5105
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f43c68c2-91b5-4cde-8172-4ecfb687675d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-47894bda-fad6-447d-9bc3-762d3d871ac5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47894bda-fad6-447d-9bc3-762d3d871ac5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-47894bda-fad6-447d-9bc3-762d3d871ac5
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
correlation: qa-b12ce272-9a8c-4310-b189-44e4d4b40866

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b12ce272-9a8c-4310-b189-44e4d4b40866
Content-Type: application/json

--- request body ---
{"handle":"qa-52507ddd2d12","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b12ce272-9a8c-4310-b189-44e4d4b40866
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b12ce272-9a8c-4310-b189-44e4d4b40866"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-557a7e4c-7562-4fba-8dfc-461d3eb29829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-557a7e4c-7562-4fba-8dfc-461d3eb29829
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-557a7e4c-7562-4fba-8dfc-461d3eb29829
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
correlation: qa-0bd8aca9-d436-402f-abc6-f8a5ea3d7ba9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bd8aca9-d436-402f-abc6-f8a5ea3d7ba9
Content-Type: application/json

--- request body ---
{"handle":"qa-a7de76022c85","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bd8aca9-d436-402f-abc6-f8a5ea3d7ba9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0bd8aca9-d436-402f-abc6-f8a5ea3d7ba9"}
```
