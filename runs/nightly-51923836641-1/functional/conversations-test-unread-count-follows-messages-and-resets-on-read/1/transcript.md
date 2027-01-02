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
| 1 | `POST /v1/accounts` | 201 | 399 | `qa-15ecff3d-5edf-4c43-baa7-22d8c6040a24` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-8d2b3343-4405-46d1-a05a-be789466d0f2` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-322b2bc5-0d03-4bd8-8209-0bf9cc14fd58` |
| 4 | `POST /v1/conversations` | 201 | 60 | `qa-7721fac0-b24c-4e31-92f3-e5b1a2084f13` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 37 | `qa-cae97d6b-0158-4723-9c9d-3915d5da386e` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-7391b187-b48b-4ea1-be6c-9b00ecccf63c` |
| 7 | `GET /v1/conversations/{id}` | 200 | 20 | `qa-dcb12c53-a275-46d4-b047-a540bb411ccf` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 22 | `qa-6b1be072-6bcc-46a0-a3a4-77820f414091` |
| 9 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-be2314b9-f020-49f5-bf0d-cb40d66b2220` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-8c790b01-ad27-4cad-9bc5-90143267db44` |
| 11 | `POST /v1/auth/token` | 401 | 16 | `qa-6e0f47ce-62f5-43de-b317-d0823751b9c0` |
| 12 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-ad98e146-b4aa-476f-bad3-184d81314e32` |
| 13 | `POST /v1/auth/token` | 401 | 11 | `qa-0908fde3-f50c-4b96-ae04-18849ccde874` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-15ecff3d-5edf-4c43-baa7-22d8c6040a24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15ecff3d-5edf-4c43-baa7-22d8c6040a24
Content-Type: application/json

--- request body ---
{"handle":"qa-8f595171e4a9","displayName":"QA 8f595171e4a9","password":"****","region":"eu"}

--- response: 201 in 399 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-15ecff3d-5edf-4c43-baa7-22d8c6040a24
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
Location: /v1/accounts/qa-8f595171e4a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_050ff847-5bfe-4a62-9f76-7bdc569cec3c","handle":"qa-8f595171e4a9","displayName":"QA 8f595171e4a9","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.420044827Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8d2b3343-4405-46d1-a05a-be789466d0f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d2b3343-4405-46d1-a05a-be789466d0f2
Content-Type: application/json

--- request body ---
{"handle":"qa-dc22836ce473","displayName":"QA dc22836ce473","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d2b3343-4405-46d1-a05a-be789466d0f2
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
Location: /v1/accounts/qa-dc22836ce473
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47b8e065-29ae-4394-bf29-2f0ebf73e041","handle":"qa-dc22836ce473","displayName":"QA dc22836ce473","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.830900349Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-322b2bc5-0d03-4bd8-8209-0bf9cc14fd58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-322b2bc5-0d03-4bd8-8209-0bf9cc14fd58
Content-Type: application/json

--- request body ---
{"handle":"qa-8f595171e4a9","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-322b2bc5-0d03-4bd8-8209-0bf9cc14fd58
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_050ff847-5bfe-4a62-9f76-7bdc569cec3c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7721fac0-b24c-4e31-92f3-e5b1a2084f13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7721fac0-b24c-4e31-92f3-e5b1a2084f13
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-dc22836ce473","subject":"Updates","message":"First"}

--- response: 201 in 60 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-7721fac0-b24c-4e31-92f3-e5b1a2084f13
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
Location: /v1/conversations/cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba","subject":"Updates","status":"open","region":"eu","participants":["qa-8f595171e4a9","qa-dc22836ce473"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:51.975361904Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba/messages
correlation: qa-cae97d6b-0158-4723-9c9d-3915d5da386e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cae97d6b-0158-4723-9c9d-3915d5da386e
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 37 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-cae97d6b-0158-4723-9c9d-3915d5da386e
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

{"id":"msg_f70d7123-40c3-499e-b222-b693b37a234a","conversationId":"cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba","sender":"qa-8f595171e4a9","body":"Second","createdAt":"2026-12-26T08:47:52.104729942Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7391b187-b48b-4ea1-be6c-9b00ecccf63c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7391b187-b48b-4ea1-be6c-9b00ecccf63c
Content-Type: application/json

--- request body ---
{"handle":"qa-dc22836ce473","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7391b187-b48b-4ea1-be6c-9b00ecccf63c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47b8e065-29ae-4394-bf29-2f0ebf73e041"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba
correlation: qa-dcb12c53-a275-46d4-b047-a540bb411ccf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcb12c53-a275-46d4-b047-a540bb411ccf
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcb12c53-a275-46d4-b047-a540bb411ccf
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

{"id":"cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba","subject":"Updates","status":"open","region":"eu","participants":["qa-8f595171e4a9","qa-dc22836ce473"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-26T08:47:51.975361904Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba/read
correlation: qa-6b1be072-6bcc-46a0-a3a4-77820f414091

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b1be072-6bcc-46a0-a3a4-77820f414091
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b1be072-6bcc-46a0-a3a4-77820f414091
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

{"conversationId":"cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba
correlation: qa-be2314b9-f020-49f5-bf0d-cb40d66b2220

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be2314b9-f020-49f5-bf0d-cb40d66b2220
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-be2314b9-f020-49f5-bf0d-cb40d66b2220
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

{"id":"cnv_0e5985ba-53d7-48d8-8c90-6e0e026aa7ba","subject":"Updates","status":"open","region":"eu","participants":["qa-8f595171e4a9","qa-dc22836ce473"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-26T08:47:51.975361904Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8c790b01-ad27-4cad-9bc5-90143267db44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c790b01-ad27-4cad-9bc5-90143267db44
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8c790b01-ad27-4cad-9bc5-90143267db44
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
correlation: qa-6e0f47ce-62f5-43de-b317-d0823751b9c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e0f47ce-62f5-43de-b317-d0823751b9c0
Content-Type: application/json

--- request body ---
{"handle":"qa-dc22836ce473","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e0f47ce-62f5-43de-b317-d0823751b9c0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6e0f47ce-62f5-43de-b317-d0823751b9c0"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad98e146-b4aa-476f-bad3-184d81314e32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad98e146-b4aa-476f-bad3-184d81314e32
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad98e146-b4aa-476f-bad3-184d81314e32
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
correlation: qa-0908fde3-f50c-4b96-ae04-18849ccde874

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0908fde3-f50c-4b96-ae04-18849ccde874
Content-Type: application/json

--- request body ---
{"handle":"qa-8f595171e4a9","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0908fde3-f50c-4b96-ae04-18849ccde874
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0908fde3-f50c-4b96-ae04-18849ccde874"}
```
