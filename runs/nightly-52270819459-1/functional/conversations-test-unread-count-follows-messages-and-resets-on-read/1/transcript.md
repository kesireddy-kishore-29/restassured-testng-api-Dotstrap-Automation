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
| 1 | `POST /v1/accounts` | 201 | 293 | `qa-5fc3915f-8138-4774-863a-0be658ec64a1` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-04b25b5a-a4b6-4f86-9f9d-fc9d975b088f` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-2a812e10-29d7-4bfe-a380-ee54fbc1f45d` |
| 4 | `POST /v1/conversations` | 201 | 43 | `qa-12e03f56-391b-4f80-8987-64be169766fd` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-0a7bae9f-db82-4305-84d9-d3a256023425` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-ac608d67-d348-4c8f-9a1c-180c50d719b2` |
| 7 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-038603cb-92c8-4614-ac6b-08327b747cc6` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 13 | `qa-cdb09bc0-39f1-47d6-9805-aa2c1747023d` |
| 9 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-0d152a45-40a9-4c51-a7a6-6a8bbb545ff9` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-be5b8e9d-5adc-4d43-889e-73c2313f4808` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-36ec8f28-f432-4c90-8c10-b28cdd1739f6` |
| 12 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-99f256ed-95fa-42a7-8f60-45348d932cbb` |
| 13 | `POST /v1/auth/token` | 401 | 14 | `qa-fc3054ef-0a38-477a-9cbc-8125c2da18bc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5fc3915f-8138-4774-863a-0be658ec64a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fc3915f-8138-4774-863a-0be658ec64a1
Content-Type: application/json

--- request body ---
{"handle":"qa-e95d0e884a1a","displayName":"QA e95d0e884a1a","password":"****","region":"eu"}

--- response: 201 in 293 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fc3915f-8138-4774-863a-0be658ec64a1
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
Location: /v1/accounts/qa-e95d0e884a1a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f60a52e5-db64-4366-ad0b-28809d132c37","handle":"qa-e95d0e884a1a","displayName":"QA e95d0e884a1a","region":"eu","role":"user","createdAt":"2026-12-28T09:57:16.095247517Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-04b25b5a-a4b6-4f86-9f9d-fc9d975b088f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04b25b5a-a4b6-4f86-9f9d-fc9d975b088f
Content-Type: application/json

--- request body ---
{"handle":"qa-a6d1a4fc7b97","displayName":"QA a6d1a4fc7b97","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-04b25b5a-a4b6-4f86-9f9d-fc9d975b088f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-a6d1a4fc7b97
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3686a2aa-daed-4148-8b27-c7c0e70370ee","handle":"qa-a6d1a4fc7b97","displayName":"QA a6d1a4fc7b97","region":"eu","role":"user","createdAt":"2026-12-28T09:57:16.384814408Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2a812e10-29d7-4bfe-a380-ee54fbc1f45d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a812e10-29d7-4bfe-a380-ee54fbc1f45d
Content-Type: application/json

--- request body ---
{"handle":"qa-e95d0e884a1a","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a812e10-29d7-4bfe-a380-ee54fbc1f45d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f60a52e5-db64-4366-ad0b-28809d132c37"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-12e03f56-391b-4f80-8987-64be169766fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12e03f56-391b-4f80-8987-64be169766fd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a6d1a4fc7b97","subject":"Updates","message":"First"}

--- response: 201 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-12e03f56-391b-4f80-8987-64be169766fd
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
Location: /v1/conversations/cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba","subject":"Updates","status":"open","region":"eu","participants":["qa-e95d0e884a1a","qa-a6d1a4fc7b97"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:16.495641809Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba/messages
correlation: qa-0a7bae9f-db82-4305-84d9-d3a256023425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a7bae9f-db82-4305-84d9-d3a256023425
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a7bae9f-db82-4305-84d9-d3a256023425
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

{"id":"msg_1965c9b6-c337-4b8d-8574-d06c416dabf0","conversationId":"cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba","sender":"qa-e95d0e884a1a","body":"Second","createdAt":"2026-12-28T09:57:16.570312141Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ac608d67-d348-4c8f-9a1c-180c50d719b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac608d67-d348-4c8f-9a1c-180c50d719b2
Content-Type: application/json

--- request body ---
{"handle":"qa-a6d1a4fc7b97","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac608d67-d348-4c8f-9a1c-180c50d719b2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3686a2aa-daed-4148-8b27-c7c0e70370ee"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba
correlation: qa-038603cb-92c8-4614-ac6b-08327b747cc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-038603cb-92c8-4614-ac6b-08327b747cc6
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-038603cb-92c8-4614-ac6b-08327b747cc6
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

{"id":"cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba","subject":"Updates","status":"open","region":"eu","participants":["qa-e95d0e884a1a","qa-a6d1a4fc7b97"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-28T09:57:16.495641809Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba/read
correlation: qa-cdb09bc0-39f1-47d6-9805-aa2c1747023d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdb09bc0-39f1-47d6-9805-aa2c1747023d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdb09bc0-39f1-47d6-9805-aa2c1747023d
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

{"conversationId":"cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba
correlation: qa-0d152a45-40a9-4c51-a7a6-6a8bbb545ff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d152a45-40a9-4c51-a7a6-6a8bbb545ff9
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d152a45-40a9-4c51-a7a6-6a8bbb545ff9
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

{"id":"cnv_c9bb1c34-2d26-44a6-b1c7-877d435a7dba","subject":"Updates","status":"open","region":"eu","participants":["qa-e95d0e884a1a","qa-a6d1a4fc7b97"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-28T09:57:16.495641809Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be5b8e9d-5adc-4d43-889e-73c2313f4808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be5b8e9d-5adc-4d43-889e-73c2313f4808
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be5b8e9d-5adc-4d43-889e-73c2313f4808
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
correlation: qa-36ec8f28-f432-4c90-8c10-b28cdd1739f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36ec8f28-f432-4c90-8c10-b28cdd1739f6
Content-Type: application/json

--- request body ---
{"handle":"qa-a6d1a4fc7b97","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36ec8f28-f432-4c90-8c10-b28cdd1739f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36ec8f28-f432-4c90-8c10-b28cdd1739f6"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-99f256ed-95fa-42a7-8f60-45348d932cbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99f256ed-95fa-42a7-8f60-45348d932cbb
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-99f256ed-95fa-42a7-8f60-45348d932cbb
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
correlation: qa-fc3054ef-0a38-477a-9cbc-8125c2da18bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc3054ef-0a38-477a-9cbc-8125c2da18bc
Content-Type: application/json

--- request body ---
{"handle":"qa-e95d0e884a1a","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc3054ef-0a38-477a-9cbc-8125c2da18bc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc3054ef-0a38-477a-9cbc-8125c2da18bc"}
```
