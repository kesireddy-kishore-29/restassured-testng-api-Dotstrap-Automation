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
| 1 | `POST /v1/accounts` | 201 | 447 | `qa-df89e5ab-520a-4b25-abf4-568c0cf221cb` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-f2b09edf-c223-408c-aa6d-d7d55fe0a991` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-246603d9-bd72-490b-83bb-f53bfafad9ef` |
| 4 | `POST /v1/conversations` | 201 | 39 | `qa-8ce59e8f-6773-4b1f-95b7-ac8ed4005ae4` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-242cd78c-56aa-4a47-be2b-5e048527640d` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-ad485c7f-c3b1-4077-bea6-1fb658f0ba0e` |
| 7 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-bf89dc33-b00d-48a0-a012-2f91f547d4b7` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 17 | `qa-385060d6-6fc1-43f2-b6c6-04f00027d9b6` |
| 9 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-1f7737c0-ea4d-48bc-95c8-794b3bd2feea` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-006d1f10-1467-4a59-a9da-11bcd4acbbf4` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-24c35241-1afd-48aa-9663-e1258a7bb8a1` |
| 12 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-1d8476a2-8018-4fa1-a511-3030ad12e611` |
| 13 | `POST /v1/auth/token` | 401 | 23 | `qa-d7f2f9cb-b016-4073-a66c-dc1f63975328` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-df89e5ab-520a-4b25-abf4-568c0cf221cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df89e5ab-520a-4b25-abf4-568c0cf221cb
Content-Type: application/json

--- request body ---
{"handle":"qa-8190141cad2d","displayName":"QA 8190141cad2d","password":"****","region":"eu"}

--- response: 201 in 447 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-df89e5ab-520a-4b25-abf4-568c0cf221cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-8190141cad2d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c78e881-bf89-4567-a8ab-42c4472bef50","handle":"qa-8190141cad2d","displayName":"QA 8190141cad2d","region":"eu","role":"user","createdAt":"2026-12-14T17:40:26.882576729Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f2b09edf-c223-408c-aa6d-d7d55fe0a991

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2b09edf-c223-408c-aa6d-d7d55fe0a991
Content-Type: application/json

--- request body ---
{"handle":"qa-45aa8e39fa27","displayName":"QA 45aa8e39fa27","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2b09edf-c223-408c-aa6d-d7d55fe0a991
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-45aa8e39fa27
X-Served-Region: eu
Content-Length: 181

{"id":"acc_67b7aa44-036b-487b-8453-bb7dc430b8de","handle":"qa-45aa8e39fa27","displayName":"QA 45aa8e39fa27","region":"eu","role":"user","createdAt":"2026-12-14T17:40:27.326131783Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-246603d9-bd72-490b-83bb-f53bfafad9ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-246603d9-bd72-490b-83bb-f53bfafad9ef
Content-Type: application/json

--- request body ---
{"handle":"qa-8190141cad2d","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-246603d9-bd72-490b-83bb-f53bfafad9ef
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c78e881-bf89-4567-a8ab-42c4472bef50"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8ce59e8f-6773-4b1f-95b7-ac8ed4005ae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ce59e8f-6773-4b1f-95b7-ac8ed4005ae4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-45aa8e39fa27","subject":"Updates","message":"First"}

--- response: 201 in 39 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ce59e8f-6773-4b1f-95b7-ac8ed4005ae4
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
Location: /v1/conversations/cnv_0313acb3-7e3c-4461-abaa-03473fedc674
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_0313acb3-7e3c-4461-abaa-03473fedc674","subject":"Updates","status":"open","region":"eu","participants":["qa-8190141cad2d","qa-45aa8e39fa27"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:27.460155794Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0313acb3-7e3c-4461-abaa-03473fedc674/messages
correlation: qa-242cd78c-56aa-4a47-be2b-5e048527640d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-242cd78c-56aa-4a47-be2b-5e048527640d
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-242cd78c-56aa-4a47-be2b-5e048527640d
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

{"id":"msg_87fbbf04-2493-46bb-868e-c11ef819a4c4","conversationId":"cnv_0313acb3-7e3c-4461-abaa-03473fedc674","sender":"qa-8190141cad2d","body":"Second","createdAt":"2026-12-14T17:40:27.571678973Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ad485c7f-c3b1-4077-bea6-1fb658f0ba0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad485c7f-c3b1-4077-bea6-1fb658f0ba0e
Content-Type: application/json

--- request body ---
{"handle":"qa-45aa8e39fa27","password":"****"}

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad485c7f-c3b1-4077-bea6-1fb658f0ba0e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67b7aa44-036b-487b-8453-bb7dc430b8de"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_0313acb3-7e3c-4461-abaa-03473fedc674
correlation: qa-bf89dc33-b00d-48a0-a012-2f91f547d4b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf89dc33-b00d-48a0-a012-2f91f547d4b7
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf89dc33-b00d-48a0-a012-2f91f547d4b7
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

{"id":"cnv_0313acb3-7e3c-4461-abaa-03473fedc674","subject":"Updates","status":"open","region":"eu","participants":["qa-8190141cad2d","qa-45aa8e39fa27"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-14T17:40:27.460155794Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_0313acb3-7e3c-4461-abaa-03473fedc674/read
correlation: qa-385060d6-6fc1-43f2-b6c6-04f00027d9b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-385060d6-6fc1-43f2-b6c6-04f00027d9b6
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-385060d6-6fc1-43f2-b6c6-04f00027d9b6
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

{"conversationId":"cnv_0313acb3-7e3c-4461-abaa-03473fedc674","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_0313acb3-7e3c-4461-abaa-03473fedc674
correlation: qa-1f7737c0-ea4d-48bc-95c8-794b3bd2feea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f7737c0-ea4d-48bc-95c8-794b3bd2feea
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f7737c0-ea4d-48bc-95c8-794b3bd2feea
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

{"id":"cnv_0313acb3-7e3c-4461-abaa-03473fedc674","subject":"Updates","status":"open","region":"eu","participants":["qa-8190141cad2d","qa-45aa8e39fa27"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-14T17:40:27.460155794Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-006d1f10-1467-4a59-a9da-11bcd4acbbf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-006d1f10-1467-4a59-a9da-11bcd4acbbf4
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-006d1f10-1467-4a59-a9da-11bcd4acbbf4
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
correlation: qa-24c35241-1afd-48aa-9663-e1258a7bb8a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24c35241-1afd-48aa-9663-e1258a7bb8a1
Content-Type: application/json

--- request body ---
{"handle":"qa-45aa8e39fa27","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24c35241-1afd-48aa-9663-e1258a7bb8a1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-24c35241-1afd-48aa-9663-e1258a7bb8a1"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1d8476a2-8018-4fa1-a511-3030ad12e611

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d8476a2-8018-4fa1-a511-3030ad12e611
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1d8476a2-8018-4fa1-a511-3030ad12e611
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
correlation: qa-d7f2f9cb-b016-4073-a66c-dc1f63975328

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7f2f9cb-b016-4073-a66c-dc1f63975328
Content-Type: application/json

--- request body ---
{"handle":"qa-8190141cad2d","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7f2f9cb-b016-4073-a66c-dc1f63975328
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7f2f9cb-b016-4073-a66c-dc1f63975328"}
```
