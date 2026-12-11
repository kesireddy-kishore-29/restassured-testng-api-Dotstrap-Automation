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
| 1 | `POST /v1/accounts` | 201 | 369 | `qa-fb1f4c45-5acd-48af-8acf-dfe8648de3e8` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-f3576f51-27a1-440f-97ce-05f6ff5c3ed6` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-7075bb2c-a424-4623-975e-42b1ad3da2e3` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-033bbf83-b139-41c9-93e1-30e43007af7c` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 40 | `qa-bbdaa5ac-b814-4722-a4c8-00bdef3b7b47` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-bf8b0659-06e5-44a1-a301-fd9c6427974d` |
| 7 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-9aea998e-fabd-4709-a70d-9d6e88d5088a` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 9 | `qa-469299de-a74c-4cc5-bbad-83659ddf3db8` |
| 9 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-9a91af10-3ca0-47d5-a130-31ad220f46ba` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-6549124b-6858-4a5f-b5bb-647cf14ac8af` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-c41e6cd0-491a-4996-ac2f-98e62c96ffd0` |
| 12 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a65b97f3-a0b7-4395-8d51-7ef762b9c086` |
| 13 | `POST /v1/auth/token` | 401 | 6 | `qa-560b3a39-7aac-4ac6-8b5f-5337451902fe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fb1f4c45-5acd-48af-8acf-dfe8648de3e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb1f4c45-5acd-48af-8acf-dfe8648de3e8
Content-Type: application/json

--- request body ---
{"handle":"qa-fd86c7ccf7a2","displayName":"QA fd86c7ccf7a2","password":"****","region":"eu"}

--- response: 201 in 369 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb1f4c45-5acd-48af-8acf-dfe8648de3e8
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
Location: /v1/accounts/qa-fd86c7ccf7a2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_26a027fb-3de3-42a3-80d7-cd7fd8212b1c","handle":"qa-fd86c7ccf7a2","displayName":"QA fd86c7ccf7a2","region":"eu","role":"user","createdAt":"2026-12-05T10:53:43.873214505Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f3576f51-27a1-440f-97ce-05f6ff5c3ed6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3576f51-27a1-440f-97ce-05f6ff5c3ed6
Content-Type: application/json

--- request body ---
{"handle":"qa-f1e9c6204798","displayName":"QA f1e9c6204798","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3576f51-27a1-440f-97ce-05f6ff5c3ed6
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
Location: /v1/accounts/qa-f1e9c6204798
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62862485-f951-4b21-aefa-1d87efb3c43d","handle":"qa-f1e9c6204798","displayName":"QA f1e9c6204798","region":"eu","role":"user","createdAt":"2026-12-05T10:53:44.157009833Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7075bb2c-a424-4623-975e-42b1ad3da2e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7075bb2c-a424-4623-975e-42b1ad3da2e3
Content-Type: application/json

--- request body ---
{"handle":"qa-fd86c7ccf7a2","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-7075bb2c-a424-4623-975e-42b1ad3da2e3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_26a027fb-3de3-42a3-80d7-cd7fd8212b1c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-033bbf83-b139-41c9-93e1-30e43007af7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-033bbf83-b139-41c9-93e1-30e43007af7c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f1e9c6204798","subject":"Updates","message":"First"}

--- response: 201 in 41 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-033bbf83-b139-41c9-93e1-30e43007af7c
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
Location: /v1/conversations/cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d","subject":"Updates","status":"open","region":"eu","participants":["qa-fd86c7ccf7a2","qa-f1e9c6204798"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:44.284180343Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d/messages
correlation: qa-bbdaa5ac-b814-4722-a4c8-00bdef3b7b47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbdaa5ac-b814-4722-a4c8-00bdef3b7b47
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 40 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbdaa5ac-b814-4722-a4c8-00bdef3b7b47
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

{"id":"msg_5f2392b1-3366-4f94-a6e0-9597c21af5e4","conversationId":"cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d","sender":"qa-fd86c7ccf7a2","body":"Second","createdAt":"2026-12-05T10:53:44.369967611Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf8b0659-06e5-44a1-a301-fd9c6427974d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf8b0659-06e5-44a1-a301-fd9c6427974d
Content-Type: application/json

--- request body ---
{"handle":"qa-f1e9c6204798","password":"****"}

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf8b0659-06e5-44a1-a301-fd9c6427974d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62862485-f951-4b21-aefa-1d87efb3c43d"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d
correlation: qa-9aea998e-fabd-4709-a70d-9d6e88d5088a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aea998e-fabd-4709-a70d-9d6e88d5088a
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9aea998e-fabd-4709-a70d-9d6e88d5088a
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

{"id":"cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d","subject":"Updates","status":"open","region":"eu","participants":["qa-fd86c7ccf7a2","qa-f1e9c6204798"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-05T10:53:44.284180343Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d/read
correlation: qa-469299de-a74c-4cc5-bbad-83659ddf3db8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-469299de-a74c-4cc5-bbad-83659ddf3db8
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-469299de-a74c-4cc5-bbad-83659ddf3db8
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

{"conversationId":"cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d
correlation: qa-9a91af10-3ca0-47d5-a130-31ad220f46ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a91af10-3ca0-47d5-a130-31ad220f46ba
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a91af10-3ca0-47d5-a130-31ad220f46ba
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

{"id":"cnv_c4e0c35d-a6ba-45a2-ba56-853b8641176d","subject":"Updates","status":"open","region":"eu","participants":["qa-fd86c7ccf7a2","qa-f1e9c6204798"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-05T10:53:44.284180343Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6549124b-6858-4a5f-b5bb-647cf14ac8af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6549124b-6858-4a5f-b5bb-647cf14ac8af
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6549124b-6858-4a5f-b5bb-647cf14ac8af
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
correlation: qa-c41e6cd0-491a-4996-ac2f-98e62c96ffd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c41e6cd0-491a-4996-ac2f-98e62c96ffd0
Content-Type: application/json

--- request body ---
{"handle":"qa-f1e9c6204798","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c41e6cd0-491a-4996-ac2f-98e62c96ffd0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c41e6cd0-491a-4996-ac2f-98e62c96ffd0"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a65b97f3-a0b7-4395-8d51-7ef762b9c086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a65b97f3-a0b7-4395-8d51-7ef762b9c086
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a65b97f3-a0b7-4395-8d51-7ef762b9c086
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
correlation: qa-560b3a39-7aac-4ac6-8b5f-5337451902fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-560b3a39-7aac-4ac6-8b5f-5337451902fe
Content-Type: application/json

--- request body ---
{"handle":"qa-fd86c7ccf7a2","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-560b3a39-7aac-4ac6-8b5f-5337451902fe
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-560b3a39-7aac-4ac6-8b5f-5337451902fe"}
```
