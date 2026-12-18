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
| 1 | `POST /v1/accounts` | 201 | 351 | `qa-250b2b72-dc71-4f67-8150-369f4ac2e3bc` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-d7e79e54-c4bc-48f9-b47d-5c8ff78cfd98` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-ca996405-1535-4be4-bd6b-4ed37d0facdd` |
| 4 | `POST /v1/conversations` | 201 | 46 | `qa-98b5246f-82ff-4355-b39d-8d9ea0a93a3f` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-18591b7a-26cf-425d-88a4-4d020f4ae775` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-097839da-6fa9-4cda-ad64-f4cf97a12a86` |
| 7 | `GET /v1/conversations/{id}` | 200 | 14 | `qa-87c7b123-3151-46ee-ac44-e0b4d6ab24b5` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 12 | `qa-a696c73f-e567-4900-add4-e2b9b24f6a01` |
| 9 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-dc6fc646-e7e2-4df8-8784-477b166e6d84` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-880aa281-ec4d-4f56-9f02-f5db670ac9e0` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-5ca40370-3e41-427a-9dcb-e04be2858f6a` |
| 12 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a7991422-3477-4d54-99a2-f2a2c5c8740f` |
| 13 | `POST /v1/auth/token` | 401 | 12 | `qa-b8e2e622-2d7b-4da5-af4c-1485d015d249` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-250b2b72-dc71-4f67-8150-369f4ac2e3bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-250b2b72-dc71-4f67-8150-369f4ac2e3bc
Content-Type: application/json

--- request body ---
{"handle":"qa-7d241594f48a","displayName":"QA 7d241594f48a","password":"****","region":"eu"}

--- response: 201 in 351 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-250b2b72-dc71-4f67-8150-369f4ac2e3bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-7d241594f48a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1f7b33f-4293-4446-8d71-278f962d9f62","handle":"qa-7d241594f48a","displayName":"QA 7d241594f48a","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.596216877Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d7e79e54-c4bc-48f9-b47d-5c8ff78cfd98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7e79e54-c4bc-48f9-b47d-5c8ff78cfd98
Content-Type: application/json

--- request body ---
{"handle":"qa-434d48000ed2","displayName":"QA 434d48000ed2","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7e79e54-c4bc-48f9-b47d-5c8ff78cfd98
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
Location: /v1/accounts/qa-434d48000ed2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_82a84966-e34d-44ee-9cda-41b3263d9fb7","handle":"qa-434d48000ed2","displayName":"QA 434d48000ed2","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.893243043Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ca996405-1535-4be4-bd6b-4ed37d0facdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca996405-1535-4be4-bd6b-4ed37d0facdd
Content-Type: application/json

--- request body ---
{"handle":"qa-7d241594f48a","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca996405-1535-4be4-bd6b-4ed37d0facdd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1f7b33f-4293-4446-8d71-278f962d9f62"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-98b5246f-82ff-4355-b39d-8d9ea0a93a3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98b5246f-82ff-4355-b39d-8d9ea0a93a3f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-434d48000ed2","subject":"Updates","message":"First"}

--- response: 201 in 46 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-98b5246f-82ff-4355-b39d-8d9ea0a93a3f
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
Location: /v1/conversations/cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247","subject":"Updates","status":"open","region":"eu","participants":["qa-7d241594f48a","qa-434d48000ed2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:46.022184608Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247/messages
correlation: qa-18591b7a-26cf-425d-88a4-4d020f4ae775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18591b7a-26cf-425d-88a4-4d020f4ae775
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-18591b7a-26cf-425d-88a4-4d020f4ae775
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

{"id":"msg_b3309715-f339-48d2-9633-f37ff8dde692","conversationId":"cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247","sender":"qa-7d241594f48a","body":"Second","createdAt":"2026-12-17T08:35:46.130790516Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-097839da-6fa9-4cda-ad64-f4cf97a12a86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-097839da-6fa9-4cda-ad64-f4cf97a12a86
Content-Type: application/json

--- request body ---
{"handle":"qa-434d48000ed2","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-097839da-6fa9-4cda-ad64-f4cf97a12a86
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82a84966-e34d-44ee-9cda-41b3263d9fb7"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247
correlation: qa-87c7b123-3151-46ee-ac44-e0b4d6ab24b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87c7b123-3151-46ee-ac44-e0b4d6ab24b5
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-87c7b123-3151-46ee-ac44-e0b4d6ab24b5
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

{"id":"cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247","subject":"Updates","status":"open","region":"eu","participants":["qa-7d241594f48a","qa-434d48000ed2"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-17T08:35:46.022184608Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247/read
correlation: qa-a696c73f-e567-4900-add4-e2b9b24f6a01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a696c73f-e567-4900-add4-e2b9b24f6a01
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-a696c73f-e567-4900-add4-e2b9b24f6a01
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

{"conversationId":"cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247
correlation: qa-dc6fc646-e7e2-4df8-8784-477b166e6d84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc6fc646-e7e2-4df8-8784-477b166e6d84
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc6fc646-e7e2-4df8-8784-477b166e6d84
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

{"id":"cnv_f6899b8e-4b98-4a6b-9579-fef5f2a3f247","subject":"Updates","status":"open","region":"eu","participants":["qa-7d241594f48a","qa-434d48000ed2"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-17T08:35:46.022184608Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-880aa281-ec4d-4f56-9f02-f5db670ac9e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-880aa281-ec4d-4f56-9f02-f5db670ac9e0
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-880aa281-ec4d-4f56-9f02-f5db670ac9e0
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
correlation: qa-5ca40370-3e41-427a-9dcb-e04be2858f6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca40370-3e41-427a-9dcb-e04be2858f6a
Content-Type: application/json

--- request body ---
{"handle":"qa-434d48000ed2","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ca40370-3e41-427a-9dcb-e04be2858f6a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5ca40370-3e41-427a-9dcb-e04be2858f6a"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a7991422-3477-4d54-99a2-f2a2c5c8740f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7991422-3477-4d54-99a2-f2a2c5c8740f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a7991422-3477-4d54-99a2-f2a2c5c8740f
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
correlation: qa-b8e2e622-2d7b-4da5-af4c-1485d015d249

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8e2e622-2d7b-4da5-af4c-1485d015d249
Content-Type: application/json

--- request body ---
{"handle":"qa-7d241594f48a","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8e2e622-2d7b-4da5-af4c-1485d015d249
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8e2e622-2d7b-4da5-af4c-1485d015d249"}
```
