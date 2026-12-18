# Transcript: Two people exchange messages; an outsider is kept out; closing stops the thread

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiActorConversationTest#twoPeopleConverseAndTheOwnerEndsIt` |
| Features | FEAT-CONV-01, FEAT-CONV-02, FEAT-CONV-03, FEAT-AUTHZ-01, FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 33 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 490 | `qa-59f823ab-fa4b-42a8-b983-9be59f40a132` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-10248353-dcd7-422f-b2e6-22abdb1a1f71` |
| 3 | `POST /v1/accounts` | 201 | 45 | `qa-672f7fd7-2909-478e-b2df-ff550aaa4acc` |
| 4 | `POST /v1/auth/token` | 200 | 68 | `qa-70928dbe-2cc6-4510-9a4c-57677fb0a5cd` |
| 5 | `POST /v1/conversations` | 201 | 23 | `qa-5f9f023b-f6a7-48de-84bd-c348f071a661` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-ef5a5e1f-0b97-43db-8cfa-8a88da701e1a` |
| 7 | `GET /v1/conversations` | 200 | 53 | `qa-5034dc91-b5b3-4860-8220-9fbf73991a2f` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 26 | `qa-610c69af-cdd0-417e-aa0a-94bd9d56d259` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 14 | `qa-55a750ab-c6ab-43a3-8bbb-f54ecef7e221` |
| 10 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-37aa531d-5b2d-4071-8a66-42104fe83b34` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-c200f54b-81df-4c22-b33d-79b88b6631e6` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-916883dd-78af-49f4-a718-fc2b2ec93ac6` |
| 13 | `GET /v1/conversations/{id}` | 200 | 27 | `qa-90dbf125-6b51-4579-bf38-2fdff453597c` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 14 | `qa-93fa7412-b61f-4f91-9342-fe1c01953b77` |
| 15 | `GET /v1/credits/balance` | 200 | 10 | `qa-c776007a-1a5f-4dd4-a66e-e399616e562a` |
| 16 | `GET /v1/credits/balance` | 200 | 10 | `qa-2d215e2f-f44e-457f-a960-3dbc09377afe` |
| 17 | `POST /v1/auth/token` | 200 | 10 | `qa-b2f41361-33dc-47bd-b009-43104db7ef11` |
| 18 | `GET /v1/conversations/{id}` | 403 | 5 | `qa-40194dbe-4d50-4b3d-a509-6a973e5e4a3f` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 7 | `qa-9a255de4-eda9-42fa-b5b9-d247dd4b77b8` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 8 | `qa-b41107e7-e87d-4fa4-9b11-86ea74682fa8` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-0d851c67-901b-48ab-80d3-7854813f1c4e` |
| 22 | `GET /v1/credits/balance` | 200 | 5 | `qa-5cc29d41-400a-4470-986a-5361e0452b3c` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-67db5b8f-1d87-4dc3-9c54-e174ecb70b67` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-8cfd00ac-bed7-4bde-ac37-8057867fe532` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-8a1c7709-0f39-46c2-81c9-2dae5c0a0c15` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-000a7041-9b81-4d6c-9a4c-4571e3847ae3` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-797ecb29-ebda-44ba-8d7a-e4f4f3050053` |
| 28 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-da6f66c5-9394-4c71-8718-2a9eef7acb57` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-0df26de5-1a34-430f-ac7d-170951f6ecf2` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-43ba3877-e891-4818-93fc-b1fb0776c21b` |
| 31 | `POST /v1/auth/token` | 401 | 5 | `qa-4d5f7c96-7833-43a0-b11f-3a3a5468f88d` |
| 32 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-046de6da-e6c8-4ee7-bd00-3b17c0d3a66a` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-a7672176-f7bc-4b21-b41e-90f5ba021bb3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-59f823ab-fa4b-42a8-b983-9be59f40a132

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59f823ab-fa4b-42a8-b983-9be59f40a132
Content-Type: application/json

--- request body ---
{"handle":"qa-e970dc95c5e0","displayName":"QA e970dc95c5e0","password":"****","region":"eu"}

--- response: 201 in 490 ms ---
Date: Wed, 16 Dec 2026 13:34:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-59f823ab-fa4b-42a8-b983-9be59f40a132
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
Location: /v1/accounts/qa-e970dc95c5e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73eaa85b-2b36-4ca1-ad69-bba16c6c0356","handle":"qa-e970dc95c5e0","displayName":"QA e970dc95c5e0","region":"eu","role":"user","createdAt":"2026-12-16T13:34:39.638596287Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-10248353-dcd7-422f-b2e6-22abdb1a1f71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10248353-dcd7-422f-b2e6-22abdb1a1f71
Content-Type: application/json

--- request body ---
{"handle":"qa-d9923f01e979","displayName":"QA d9923f01e979","password":"****","region":"us"}

--- response: 201 in 57 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-10248353-dcd7-422f-b2e6-22abdb1a1f71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-d9923f01e979
X-Served-Region: us
Content-Length: 181

{"id":"acc_af50f90f-1b8c-4586-8701-e85c5aa4874f","handle":"qa-d9923f01e979","displayName":"QA d9923f01e979","region":"us","role":"user","createdAt":"2026-12-16T13:34:40.133670477Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-672f7fd7-2909-478e-b2df-ff550aaa4acc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-672f7fd7-2909-478e-b2df-ff550aaa4acc
Content-Type: application/json

--- request body ---
{"handle":"qa-3ba5206ae2ac","displayName":"QA 3ba5206ae2ac","password":"****","region":"in"}

--- response: 201 in 45 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-672f7fd7-2909-478e-b2df-ff550aaa4acc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-3ba5206ae2ac
X-Served-Region: in
Content-Length: 181

{"id":"acc_901d157e-5eab-45f7-84f2-f2cf2625c987","handle":"qa-3ba5206ae2ac","displayName":"QA 3ba5206ae2ac","region":"in","role":"user","createdAt":"2026-12-16T13:34:40.209877045Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-70928dbe-2cc6-4510-9a4c-57677fb0a5cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70928dbe-2cc6-4510-9a4c-57677fb0a5cd
Content-Type: application/json

--- request body ---
{"handle":"qa-e970dc95c5e0","password":"****"}

--- response: 200 in 68 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-70928dbe-2cc6-4510-9a4c-57677fb0a5cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73eaa85b-2b36-4ca1-ad69-bba16c6c0356"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5f9f023b-f6a7-48de-84bd-c348f071a661

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f9f023b-f6a7-48de-84bd-c348f071a661
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d9923f01e979","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 23 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f9f023b-f6a7-48de-84bd-c348f071a661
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
Location: /v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1
X-Data-Region: us
Content-Length: 238

{"id":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","subject":"Project kickoff","status":"open","region":"us","participants":["qa-e970dc95c5e0","qa-d9923f01e979"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:40.376405936Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ef5a5e1f-0b97-43db-8cfa-8a88da701e1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef5a5e1f-0b97-43db-8cfa-8a88da701e1a
Content-Type: application/json

--- request body ---
{"handle":"qa-d9923f01e979","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef5a5e1f-0b97-43db-8cfa-8a88da701e1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af50f90f-1b8c-4586-8701-e85c5aa4874f"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-5034dc91-b5b3-4860-8220-9fbf73991a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5034dc91-b5b3-4860-8220-9fbf73991a2f
Content-Type: application/json

--- response: 200 in 53 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-5034dc91-b5b3-4860-8220-9fbf73991a2f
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
X-Served-Region: us
Content-Length: 260

{"items":[{"id":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","subject":"Project kickoff","status":"open","region":"us","participants":["qa-e970dc95c5e0","qa-d9923f01e979"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-16T13:34:40.376405936Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages
correlation: qa-610c69af-cdd0-417e-aa0a-94bd9d56d259

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-610c69af-cdd0-417e-aa0a-94bd9d56d259
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-610c69af-cdd0-417e-aa0a-94bd9d56d259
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
X-Served-Region: us
Content-Length: 234

{"items":[{"id":"msg_48c02cb1-5db9-4d35-ae2f-43fe286af058","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-e970dc95c5e0","body":"Hi Ben, got a minute?","createdAt":"2026-12-16T13:34:40.376419070Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/read
correlation: qa-55a750ab-c6ab-43a3-8bbb-f54ecef7e221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55a750ab-c6ab-43a3-8bbb-f54ecef7e221
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-55a750ab-c6ab-43a3-8bbb-f54ecef7e221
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
X-Served-Region: us
Content-Length: 77

{"conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1
correlation: qa-37aa531d-5b2d-4071-8a66-42104fe83b34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37aa531d-5b2d-4071-8a66-42104fe83b34
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-37aa531d-5b2d-4071-8a66-42104fe83b34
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","subject":"Project kickoff","status":"open","region":"us","participants":["qa-e970dc95c5e0","qa-d9923f01e979"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:40.376405936Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages
correlation: qa-c200f54b-81df-4c22-b33d-79b88b6631e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c200f54b-81df-4c22-b33d-79b88b6631e6
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 29 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c200f54b-81df-4c22-b33d-79b88b6631e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 206

{"id":"msg_1b668eb9-5833-43b9-8ca4-ee686eacea25","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-d9923f01e979","body":"Sure, now works","createdAt":"2026-12-16T13:34:41.072858739Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages
correlation: qa-916883dd-78af-49f4-a718-fc2b2ec93ac6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-916883dd-78af-49f4-a718-fc2b2ec93ac6
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 18 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-916883dd-78af-49f4-a718-fc2b2ec93ac6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 202

{"id":"msg_6166b0fc-e3ab-46f8-9973-e4ed79b6de41","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-d9923f01e979","body":"Calling you","createdAt":"2026-12-16T13:34:41.121294529Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1
correlation: qa-90dbf125-6b51-4579-bf38-2fdff453597c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90dbf125-6b51-4579-bf38-2fdff453597c
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-90dbf125-6b51-4579-bf38-2fdff453597c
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","subject":"Project kickoff","status":"open","region":"us","participants":["qa-e970dc95c5e0","qa-d9923f01e979"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-16T13:34:40.376405936Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages
correlation: qa-93fa7412-b61f-4f91-9342-fe1c01953b77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93fa7412-b61f-4f91-9342-fe1c01953b77
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-93fa7412-b61f-4f91-9342-fe1c01953b77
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
Content-Length: 644

{"items":[{"id":"msg_48c02cb1-5db9-4d35-ae2f-43fe286af058","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-e970dc95c5e0","body":"Hi Ben, got a minute?","createdAt":"2026-12-16T13:34:40.376419070Z"},{"id":"msg_1b668eb9-5833-43b9-8ca4-ee686eacea25","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-d9923f01e979","body":"Sure, now works","createdAt":"2026-12-16T13:34:41.072858739Z"},{"id":"msg_6166b0fc-e3ab-46f8-9973-e4ed79b6de41","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-d9923f01e979","body":"Calling you","createdAt":"2026-12-16T13:34:41.121294529Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-c776007a-1a5f-4dd4-a66e-e399616e562a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c776007a-1a5f-4dd4-a66e-e399616e562a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c776007a-1a5f-4dd4-a66e-e399616e562a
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
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_73eaa85b-2b36-4ca1-ad69-bba16c6c0356"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-2d215e2f-f44e-457f-a960-3dbc09377afe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d215e2f-f44e-457f-a960-3dbc09377afe
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d215e2f-f44e-457f-a960-3dbc09377afe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_af50f90f-1b8c-4586-8701-e85c5aa4874f"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-b2f41361-33dc-47bd-b009-43104db7ef11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2f41361-33dc-47bd-b009-43104db7ef11
Content-Type: application/json

--- request body ---
{"handle":"qa-3ba5206ae2ac","password":"****"}

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2f41361-33dc-47bd-b009-43104db7ef11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_901d157e-5eab-45f7-84f2-f2cf2625c987"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1
correlation: qa-40194dbe-4d50-4b3d-a509-6a973e5e4a3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40194dbe-4d50-4b3d-a509-6a973e5e4a3f
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40194dbe-4d50-4b3d-a509-6a973e5e4a3f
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
X-Served-Region: in
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","correlationId":"qa-40194dbe-4d50-4b3d-a509-6a973e5e4a3f"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages
correlation: qa-9a255de4-eda9-42fa-b5b9-d247dd4b77b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a255de4-eda9-42fa-b5b9-d247dd4b77b8
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a255de4-eda9-42fa-b5b9-d247dd4b77b8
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages","correlationId":"qa-9a255de4-eda9-42fa-b5b9-d247dd4b77b8"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages
correlation: qa-b41107e7-e87d-4fa4-9b11-86ea74682fa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b41107e7-e87d-4fa4-9b11-86ea74682fa8
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b41107e7-e87d-4fa4-9b11-86ea74682fa8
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages","correlationId":"qa-b41107e7-e87d-4fa4-9b11-86ea74682fa8"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-0d851c67-901b-48ab-80d3-7854813f1c4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d851c67-901b-48ab-80d3-7854813f1c4e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d851c67-901b-48ab-80d3-7854813f1c4e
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
X-Served-Region: in
Content-Length: 22

{"items":[],"total":0}
```

## 22. GET /v1/credits/balance

```text
#22 GET http://localhost:7070/v1/credits/balance
correlation: qa-5cc29d41-400a-4470-986a-5361e0452b3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cc29d41-400a-4470-986a-5361e0452b3c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cc29d41-400a-4470-986a-5361e0452b3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_901d157e-5eab-45f7-84f2-f2cf2625c987"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/close
correlation: qa-67db5b8f-1d87-4dc3-9c54-e174ecb70b67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67db5b8f-1d87-4dc3-9c54-e174ecb70b67
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-67db5b8f-1d87-4dc3-9c54-e174ecb70b67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-e970dc95c5e0","qa-d9923f01e979"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-16T13:34:40.376405936Z","closedAt":"2026-12-16T13:34:41.648154810Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/close
correlation: qa-8cfd00ac-bed7-4bde-ac37-8057867fe532

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cfd00ac-bed7-4bde-ac37-8057867fe532
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cfd00ac-bed7-4bde-ac37-8057867fe532
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-e970dc95c5e0","qa-d9923f01e979"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-16T13:34:40.376405936Z","closedAt":"2026-12-16T13:34:41.648154810Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages
correlation: qa-8a1c7709-0f39-46c2-81c9-2dae5c0a0c15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a1c7709-0f39-46c2-81c9-2dae5c0a0c15
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a1c7709-0f39-46c2-81c9-2dae5c0a0c15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 644

{"items":[{"id":"msg_48c02cb1-5db9-4d35-ae2f-43fe286af058","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-e970dc95c5e0","body":"Hi Ben, got a minute?","createdAt":"2026-12-16T13:34:40.376419070Z"},{"id":"msg_1b668eb9-5833-43b9-8ca4-ee686eacea25","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-d9923f01e979","body":"Sure, now works","createdAt":"2026-12-16T13:34:41.072858739Z"},{"id":"msg_6166b0fc-e3ab-46f8-9973-e4ed79b6de41","conversationId":"cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1","sender":"qa-d9923f01e979","body":"Calling you","createdAt":"2026-12-16T13:34:41.121294529Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages
correlation: qa-000a7041-9b81-4d6c-9a4c-4571e3847ae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-000a7041-9b81-4d6c-9a4c-4571e3847ae3
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-000a7041-9b81-4d6c-9a4c-4571e3847ae3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_652c030a-bca0-41b5-b88f-ee3b9bb208a1/messages","correlationId":"qa-000a7041-9b81-4d6c-9a4c-4571e3847ae3"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-797ecb29-ebda-44ba-8d7a-e4f4f3050053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-797ecb29-ebda-44ba-8d7a-e4f4f3050053
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-797ecb29-ebda-44ba-8d7a-e4f4f3050053
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_af50f90f-1b8c-4586-8701-e85c5aa4874f"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da6f66c5-9394-4c71-8718-2a9eef7acb57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da6f66c5-9394-4c71-8718-2a9eef7acb57
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da6f66c5-9394-4c71-8718-2a9eef7acb57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: in
```

## 29. POST /v1/auth/token

```text
#29 POST http://localhost:7070/v1/auth/token
correlation: qa-0df26de5-1a34-430f-ac7d-170951f6ecf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df26de5-1a34-430f-ac7d-170951f6ecf2
Content-Type: application/json

--- request body ---
{"handle":"qa-3ba5206ae2ac","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0df26de5-1a34-430f-ac7d-170951f6ecf2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0df26de5-1a34-430f-ac7d-170951f6ecf2"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-43ba3877-e891-4818-93fc-b1fb0776c21b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43ba3877-e891-4818-93fc-b1fb0776c21b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-43ba3877-e891-4818-93fc-b1fb0776c21b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-4d5f7c96-7833-43a0-b11f-3a3a5468f88d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d5f7c96-7833-43a0-b11f-3a3a5468f88d
Content-Type: application/json

--- request body ---
{"handle":"qa-d9923f01e979","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d5f7c96-7833-43a0-b11f-3a3a5468f88d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d5f7c96-7833-43a0-b11f-3a3a5468f88d"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-046de6da-e6c8-4ee7-bd00-3b17c0d3a66a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-046de6da-e6c8-4ee7-bd00-3b17c0d3a66a
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-046de6da-e6c8-4ee7-bd00-3b17c0d3a66a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 9
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-a7672176-f7bc-4b21-b41e-90f5ba021bb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7672176-f7bc-4b21-b41e-90f5ba021bb3
Content-Type: application/json

--- request body ---
{"handle":"qa-e970dc95c5e0","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7672176-f7bc-4b21-b41e-90f5ba021bb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7672176-f7bc-4b21-b41e-90f5ba021bb3"}
```
