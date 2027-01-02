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
| 1 | `POST /v1/accounts` | 201 | 448 | `qa-98137ca9-7d7a-4e9d-8f1a-83ce0282805c` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-acdb16f7-877e-48cd-8d8c-80a31e1fb48e` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-8e7b8fc3-2af5-4b6b-9bec-515277746cf6` |
| 4 | `POST /v1/conversations` | 201 | 44 | `qa-ea2d6125-87dd-4a7b-b8ca-8ffabd390bad` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 34 | `qa-f43425ae-137c-47ae-b73f-1c8bb8e755e3` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-c9f7b004-81bb-443d-9c62-69ab4974024b` |
| 7 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-e212f284-2c1f-4d48-b1d5-ef3c1021fd04` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 12 | `qa-878db863-7c8d-442b-9b98-7e8789570f5e` |
| 9 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-0c24414c-1ba6-49d4-b01b-f83670639b25` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f6259b46-b5d5-4a8b-87bf-28fd2881d6c0` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-2b4a2078-5aea-46bc-9e0a-97348c371c83` |
| 12 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-999f34e9-f357-4aa8-a16d-de82f68515d0` |
| 13 | `POST /v1/auth/token` | 401 | 10 | `qa-c59f33e3-ede5-4141-b88e-fb8a8d67835a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-98137ca9-7d7a-4e9d-8f1a-83ce0282805c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98137ca9-7d7a-4e9d-8f1a-83ce0282805c
Content-Type: application/json

--- request body ---
{"handle":"qa-0f6524412a94","displayName":"QA 0f6524412a94","password":"****","region":"eu"}

--- response: 201 in 448 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-98137ca9-7d7a-4e9d-8f1a-83ce0282805c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-0f6524412a94
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8bdfcb9-b24c-40f0-842b-46830d9a5784","handle":"qa-0f6524412a94","displayName":"QA 0f6524412a94","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.890111782Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-acdb16f7-877e-48cd-8d8c-80a31e1fb48e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acdb16f7-877e-48cd-8d8c-80a31e1fb48e
Content-Type: application/json

--- request body ---
{"handle":"qa-7a4907167bb1","displayName":"QA 7a4907167bb1","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-acdb16f7-877e-48cd-8d8c-80a31e1fb48e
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
Location: /v1/accounts/qa-7a4907167bb1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_45c5f6fb-a8f7-4d78-8815-f7d690812210","handle":"qa-7a4907167bb1","displayName":"QA 7a4907167bb1","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.334384142Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8e7b8fc3-2af5-4b6b-9bec-515277746cf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e7b8fc3-2af5-4b6b-9bec-515277746cf6
Content-Type: application/json

--- request body ---
{"handle":"qa-0f6524412a94","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e7b8fc3-2af5-4b6b-9bec-515277746cf6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8bdfcb9-b24c-40f0-842b-46830d9a5784"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ea2d6125-87dd-4a7b-b8ca-8ffabd390bad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea2d6125-87dd-4a7b-b8ca-8ffabd390bad
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7a4907167bb1","subject":"Updates","message":"First"}

--- response: 201 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea2d6125-87dd-4a7b-b8ca-8ffabd390bad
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
Location: /v1/conversations/cnv_7e99ac34-7e67-4ac6-953d-c6190649384b
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_7e99ac34-7e67-4ac6-953d-c6190649384b","subject":"Updates","status":"open","region":"eu","participants":["qa-0f6524412a94","qa-7a4907167bb1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.466529485Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7e99ac34-7e67-4ac6-953d-c6190649384b/messages
correlation: qa-f43425ae-137c-47ae-b73f-1c8bb8e755e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f43425ae-137c-47ae-b73f-1c8bb8e755e3
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f43425ae-137c-47ae-b73f-1c8bb8e755e3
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

{"id":"msg_0add4386-95d9-4b5d-9fd9-03f0c3dcb8b1","conversationId":"cnv_7e99ac34-7e67-4ac6-953d-c6190649384b","sender":"qa-0f6524412a94","body":"Second","createdAt":"2026-12-31T09:35:26.595897149Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c9f7b004-81bb-443d-9c62-69ab4974024b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9f7b004-81bb-443d-9c62-69ab4974024b
Content-Type: application/json

--- request body ---
{"handle":"qa-7a4907167bb1","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9f7b004-81bb-443d-9c62-69ab4974024b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_45c5f6fb-a8f7-4d78-8815-f7d690812210"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_7e99ac34-7e67-4ac6-953d-c6190649384b
correlation: qa-e212f284-2c1f-4d48-b1d5-ef3c1021fd04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e212f284-2c1f-4d48-b1d5-ef3c1021fd04
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e212f284-2c1f-4d48-b1d5-ef3c1021fd04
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

{"id":"cnv_7e99ac34-7e67-4ac6-953d-c6190649384b","subject":"Updates","status":"open","region":"eu","participants":["qa-0f6524412a94","qa-7a4907167bb1"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-31T09:35:26.466529485Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_7e99ac34-7e67-4ac6-953d-c6190649384b/read
correlation: qa-878db863-7c8d-442b-9b98-7e8789570f5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-878db863-7c8d-442b-9b98-7e8789570f5e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-878db863-7c8d-442b-9b98-7e8789570f5e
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

{"conversationId":"cnv_7e99ac34-7e67-4ac6-953d-c6190649384b","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_7e99ac34-7e67-4ac6-953d-c6190649384b
correlation: qa-0c24414c-1ba6-49d4-b01b-f83670639b25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c24414c-1ba6-49d4-b01b-f83670639b25
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c24414c-1ba6-49d4-b01b-f83670639b25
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

{"id":"cnv_7e99ac34-7e67-4ac6-953d-c6190649384b","subject":"Updates","status":"open","region":"eu","participants":["qa-0f6524412a94","qa-7a4907167bb1"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.466529485Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6259b46-b5d5-4a8b-87bf-28fd2881d6c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6259b46-b5d5-4a8b-87bf-28fd2881d6c0
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6259b46-b5d5-4a8b-87bf-28fd2881d6c0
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
correlation: qa-2b4a2078-5aea-46bc-9e0a-97348c371c83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b4a2078-5aea-46bc-9e0a-97348c371c83
Content-Type: application/json

--- request body ---
{"handle":"qa-7a4907167bb1","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b4a2078-5aea-46bc-9e0a-97348c371c83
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2b4a2078-5aea-46bc-9e0a-97348c371c83"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-999f34e9-f357-4aa8-a16d-de82f68515d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-999f34e9-f357-4aa8-a16d-de82f68515d0
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-999f34e9-f357-4aa8-a16d-de82f68515d0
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
correlation: qa-c59f33e3-ede5-4141-b88e-fb8a8d67835a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c59f33e3-ede5-4141-b88e-fb8a8d67835a
Content-Type: application/json

--- request body ---
{"handle":"qa-0f6524412a94","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c59f33e3-ede5-4141-b88e-fb8a8d67835a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c59f33e3-ede5-4141-b88e-fb8a8d67835a"}
```
