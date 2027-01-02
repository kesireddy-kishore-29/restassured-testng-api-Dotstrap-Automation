# Transcript: A closed conversation refuses new messages with 409

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#closedConversationRefusesMessages` |
| Features | FEAT-CONV-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 318 | `qa-cbfa4e93-1fd9-4135-ae9b-4fe61dd6ade4` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-16d7d291-b28f-48b5-aa98-303e95a9ad00` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-eaa7cc8f-e803-4720-a67d-84ca013336db` |
| 4 | `POST /v1/conversations` | 201 | 61 | `qa-3fb8acb2-883b-4710-a5f1-2dba7a157139` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 15 | `qa-184e2561-5928-415f-8ce7-4c53054daf95` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-ecd639bb-5651-494c-8a73-6b74a8478605` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 18 | `qa-ca6a629c-593d-4f14-8d7a-c92c02efcc90` |
| 8 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-4b549d61-1551-4145-9b34-3bc25466dbdb` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-ac331834-42f8-4e77-aad5-bb849732dae4` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-caeca409-41f1-44bd-87bf-06a54433f363` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-5fed610d-4575-422c-81dd-565d64490d74` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cbfa4e93-1fd9-4135-ae9b-4fe61dd6ade4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbfa4e93-1fd9-4135-ae9b-4fe61dd6ade4
Content-Type: application/json

--- request body ---
{"handle":"qa-c6abf44f4553","displayName":"QA c6abf44f4553","password":"****","region":"eu"}

--- response: 201 in 318 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbfa4e93-1fd9-4135-ae9b-4fe61dd6ade4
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
Location: /v1/accounts/qa-c6abf44f4553
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7b8dd9a8-5e1a-4709-9887-26dd7c3e0295","handle":"qa-c6abf44f4553","displayName":"QA c6abf44f4553","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.340975717Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-16d7d291-b28f-48b5-aa98-303e95a9ad00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16d7d291-b28f-48b5-aa98-303e95a9ad00
Content-Type: application/json

--- request body ---
{"handle":"qa-62ce8a180078","displayName":"QA 62ce8a180078","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-16d7d291-b28f-48b5-aa98-303e95a9ad00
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
Location: /v1/accounts/qa-62ce8a180078
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7bb8bdfe-371f-4ea7-a4c1-f91ea59dfc40","handle":"qa-62ce8a180078","displayName":"QA 62ce8a180078","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.721193072Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eaa7cc8f-e803-4720-a67d-84ca013336db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaa7cc8f-e803-4720-a67d-84ca013336db
Content-Type: application/json

--- request body ---
{"handle":"qa-c6abf44f4553","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-eaa7cc8f-e803-4720-a67d-84ca013336db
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b8dd9a8-5e1a-4709-9887-26dd7c3e0295"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3fb8acb2-883b-4710-a5f1-2dba7a157139

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fb8acb2-883b-4710-a5f1-2dba7a157139
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-62ce8a180078","subject":"Quick question","message":"Hi"}

--- response: 201 in 61 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fb8acb2-883b-4710-a5f1-2dba7a157139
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
Location: /v1/conversations/cnv_48b5949f-b6c8-46e3-b19a-410d32ab6e45
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_48b5949f-b6c8-46e3-b19a-410d32ab6e45","subject":"Quick question","status":"open","region":"eu","participants":["qa-c6abf44f4553","qa-62ce8a180078"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.831524239Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_48b5949f-b6c8-46e3-b19a-410d32ab6e45/close
correlation: qa-184e2561-5928-415f-8ce7-4c53054daf95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-184e2561-5928-415f-8ce7-4c53054daf95
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-184e2561-5928-415f-8ce7-4c53054daf95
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
Content-Length: 283

{"id":"cnv_48b5949f-b6c8-46e3-b19a-410d32ab6e45","subject":"Quick question","status":"closed","region":"eu","participants":["qa-c6abf44f4553","qa-62ce8a180078"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.831524239Z","closedAt":"2026-12-29T09:44:24.914605411Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ecd639bb-5651-494c-8a73-6b74a8478605

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecd639bb-5651-494c-8a73-6b74a8478605
Content-Type: application/json

--- request body ---
{"handle":"qa-62ce8a180078","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecd639bb-5651-494c-8a73-6b74a8478605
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7bb8bdfe-371f-4ea7-a4c1-f91ea59dfc40"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_48b5949f-b6c8-46e3-b19a-410d32ab6e45/messages
correlation: qa-ca6a629c-593d-4f14-8d7a-c92c02efcc90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca6a629c-593d-4f14-8d7a-c92c02efcc90
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca6a629c-593d-4f14-8d7a-c92c02efcc90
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
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_48b5949f-b6c8-46e3-b19a-410d32ab6e45/messages","correlationId":"qa-ca6a629c-593d-4f14-8d7a-c92c02efcc90"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b549d61-1551-4145-9b34-3bc25466dbdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b549d61-1551-4145-9b34-3bc25466dbdb
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b549d61-1551-4145-9b34-3bc25466dbdb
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-ac331834-42f8-4e77-aad5-bb849732dae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac331834-42f8-4e77-aad5-bb849732dae4
Content-Type: application/json

--- request body ---
{"handle":"qa-62ce8a180078","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac331834-42f8-4e77-aad5-bb849732dae4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ac331834-42f8-4e77-aad5-bb849732dae4"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-caeca409-41f1-44bd-87bf-06a54433f363

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caeca409-41f1-44bd-87bf-06a54433f363
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-caeca409-41f1-44bd-87bf-06a54433f363
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-5fed610d-4575-422c-81dd-565d64490d74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fed610d-4575-422c-81dd-565d64490d74
Content-Type: application/json

--- request body ---
{"handle":"qa-c6abf44f4553","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5fed610d-4575-422c-81dd-565d64490d74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5fed610d-4575-422c-81dd-565d64490d74"}
```
