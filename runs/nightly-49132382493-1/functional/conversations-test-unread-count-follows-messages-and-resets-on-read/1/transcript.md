# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 421 | `qa-e3a2cecd-f1be-46c7-ab13-bf4e005c419e` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-6474d204-cd35-47ed-973b-34bb6c685e61` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-c93601e1-4e88-4dd8-a617-2dd2822c9bd7` |
| 4 | `POST /v1/conversations` | 201 | 48 | `qa-7af829cb-cc38-4639-82f8-e59de8f6cbf5` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 54 | `qa-23d35c7e-c498-4ff2-8c69-c5a5f1b8ec97` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-e31d4234-d5e0-479c-a859-ab2e7564dbae` |
| 7 | `GET /v1/conversations/{id}` | 200 | 19 | `qa-5bc9ef49-cc42-43b4-91c5-e36f1b984a82` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 21 | `qa-de8bde14-795d-4255-9524-0c2d51557f8f` |
| 9 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-034ab5bf-6dd0-486f-9bcb-6a29acd33dbd` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-4211f262-7246-4e73-a0f9-919d3b197b7b` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-2e59086f-f6f9-4e2d-93d3-19f2778380f7` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e61f78b8-6f41-479f-9998-0fa62099ab0c` |
| 13 | `POST /v1/auth/token` | 401 | 9 | `qa-3514a698-ce45-4011-aa45-65fb4da4a283` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e3a2cecd-f1be-46c7-ab13-bf4e005c419e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3a2cecd-f1be-46c7-ab13-bf4e005c419e
Content-Type: application/json

--- request body ---
{"handle":"qa-5cb006f0a070","displayName":"QA 5cb006f0a070","password":"****","region":"eu"}

--- response: 201 in 421 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3a2cecd-f1be-46c7-ab13-bf4e005c419e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-5cb006f0a070
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0db1affe-0881-4acf-911c-97cdcb3a95bf","handle":"qa-5cb006f0a070","displayName":"QA 5cb006f0a070","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.224979323Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6474d204-cd35-47ed-973b-34bb6c685e61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6474d204-cd35-47ed-973b-34bb6c685e61
Content-Type: application/json

--- request body ---
{"handle":"qa-9d16cfdddee2","displayName":"QA 9d16cfdddee2","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-6474d204-cd35-47ed-973b-34bb6c685e61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-9d16cfdddee2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_113b00d1-03c7-4879-885a-f31cb5730faf","handle":"qa-9d16cfdddee2","displayName":"QA 9d16cfdddee2","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.578313940Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c93601e1-4e88-4dd8-a617-2dd2822c9bd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c93601e1-4e88-4dd8-a617-2dd2822c9bd7
Content-Type: application/json

--- request body ---
{"handle":"qa-5cb006f0a070","password":"****"}

--- response: 200 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-c93601e1-4e88-4dd8-a617-2dd2822c9bd7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0db1affe-0881-4acf-911c-97cdcb3a95bf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7af829cb-cc38-4639-82f8-e59de8f6cbf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7af829cb-cc38-4639-82f8-e59de8f6cbf5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9d16cfdddee2","subject":"Updates","message":"First"}

--- response: 201 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-7af829cb-cc38-4639-82f8-e59de8f6cbf5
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
Location: /v1/conversations/cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250","subject":"Updates","status":"open","region":"eu","participants":["qa-5cb006f0a070","qa-9d16cfdddee2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:34.703704517Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250/messages
correlation: qa-23d35c7e-c498-4ff2-8c69-c5a5f1b8ec97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23d35c7e-c498-4ff2-8c69-c5a5f1b8ec97
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 54 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-23d35c7e-c498-4ff2-8c69-c5a5f1b8ec97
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
Content-Length: 197

{"id":"msg_a74401ff-c26f-4cfa-b5a7-b7a8c65d8fc2","conversationId":"cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250","sender":"qa-5cb006f0a070","body":"Second","createdAt":"2026-12-13T16:11:34.845659002Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e31d4234-d5e0-479c-a859-ab2e7564dbae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e31d4234-d5e0-479c-a859-ab2e7564dbae
Content-Type: application/json

--- request body ---
{"handle":"qa-9d16cfdddee2","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-e31d4234-d5e0-479c-a859-ab2e7564dbae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_113b00d1-03c7-4879-885a-f31cb5730faf"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250
correlation: qa-5bc9ef49-cc42-43b4-91c5-e36f1b984a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bc9ef49-cc42-43b4-91c5-e36f1b984a82
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bc9ef49-cc42-43b4-91c5-e36f1b984a82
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250","subject":"Updates","status":"open","region":"eu","participants":["qa-5cb006f0a070","qa-9d16cfdddee2"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-13T16:11:34.703704517Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250/read
correlation: qa-de8bde14-795d-4255-9524-0c2d51557f8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de8bde14-795d-4255-9524-0c2d51557f8f
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-de8bde14-795d-4255-9524-0c2d51557f8f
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
Content-Length: 77

{"conversationId":"cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250
correlation: qa-034ab5bf-6dd0-486f-9bcb-6a29acd33dbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-034ab5bf-6dd0-486f-9bcb-6a29acd33dbd
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-034ab5bf-6dd0-486f-9bcb-6a29acd33dbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_0e004a2a-959b-49e7-9b41-2d8c6a37a250","subject":"Updates","status":"open","region":"eu","participants":["qa-5cb006f0a070","qa-9d16cfdddee2"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-13T16:11:34.703704517Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4211f262-7246-4e73-a0f9-919d3b197b7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4211f262-7246-4e73-a0f9-919d3b197b7b
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4211f262-7246-4e73-a0f9-919d3b197b7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-2e59086f-f6f9-4e2d-93d3-19f2778380f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e59086f-f6f9-4e2d-93d3-19f2778380f7
Content-Type: application/json

--- request body ---
{"handle":"qa-9d16cfdddee2","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e59086f-f6f9-4e2d-93d3-19f2778380f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2e59086f-f6f9-4e2d-93d3-19f2778380f7"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e61f78b8-6f41-479f-9998-0fa62099ab0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e61f78b8-6f41-479f-9998-0fa62099ab0c
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e61f78b8-6f41-479f-9998-0fa62099ab0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-3514a698-ce45-4011-aa45-65fb4da4a283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3514a698-ce45-4011-aa45-65fb4da4a283
Content-Type: application/json

--- request body ---
{"handle":"qa-5cb006f0a070","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3514a698-ce45-4011-aa45-65fb4da4a283
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3514a698-ce45-4011-aa45-65fb4da4a283"}
```
