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
| 1 | `POST /v1/accounts` | 201 | 338 | `qa-9d09ec07-2b3d-477c-bc96-8f7193ffac81` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-da963857-43ac-456f-b42c-5d16faa5aa9a` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-3dc2d473-03ed-4097-aa08-022bd03b74c0` |
| 4 | `POST /v1/conversations` | 201 | 45 | `qa-7ff52096-0fbd-46b2-a1e7-a1a255867593` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 19 | `qa-25237999-c986-4540-aa49-8891f2c526f7` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-b7bfe396-17ac-4440-9c91-c15b25fd6b0b` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 14 | `qa-2b43d54b-aecc-409c-ab2a-b483f42c52cf` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-bf6bdbb0-8395-49e4-ab68-13e360c8a71f` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-68302570-08d9-40f7-b83a-a139a26e71be` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-9cc121a2-e6ca-4527-801a-f29203a719cd` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-8fdd4d9c-50c8-4093-a13b-60b5272a24ad` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9d09ec07-2b3d-477c-bc96-8f7193ffac81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d09ec07-2b3d-477c-bc96-8f7193ffac81
Content-Type: application/json

--- request body ---
{"handle":"qa-745a18bae689","displayName":"QA 745a18bae689","password":"****","region":"eu"}

--- response: 201 in 338 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d09ec07-2b3d-477c-bc96-8f7193ffac81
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
Location: /v1/accounts/qa-745a18bae689
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dda61fe2-1c1a-439d-8ed8-fedbc449050b","handle":"qa-745a18bae689","displayName":"QA 745a18bae689","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.028949607Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-da963857-43ac-456f-b42c-5d16faa5aa9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da963857-43ac-456f-b42c-5d16faa5aa9a
Content-Type: application/json

--- request body ---
{"handle":"qa-2cf23acec479","displayName":"QA 2cf23acec479","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-da963857-43ac-456f-b42c-5d16faa5aa9a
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
Location: /v1/accounts/qa-2cf23acec479
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d719037a-3615-4a14-8894-56fdb6c129d8","handle":"qa-2cf23acec479","displayName":"QA 2cf23acec479","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.422895618Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3dc2d473-03ed-4097-aa08-022bd03b74c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dc2d473-03ed-4097-aa08-022bd03b74c0
Content-Type: application/json

--- request body ---
{"handle":"qa-745a18bae689","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3dc2d473-03ed-4097-aa08-022bd03b74c0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dda61fe2-1c1a-439d-8ed8-fedbc449050b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7ff52096-0fbd-46b2-a1e7-a1a255867593

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ff52096-0fbd-46b2-a1e7-a1a255867593
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2cf23acec479","subject":"Quick question","message":"Hi"}

--- response: 201 in 45 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ff52096-0fbd-46b2-a1e7-a1a255867593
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
Location: /v1/conversations/cnv_23a85a61-a016-4a4a-98d6-36553a1ad2ad
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_23a85a61-a016-4a4a-98d6-36553a1ad2ad","subject":"Quick question","status":"open","region":"eu","participants":["qa-745a18bae689","qa-2cf23acec479"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.558466846Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_23a85a61-a016-4a4a-98d6-36553a1ad2ad/close
correlation: qa-25237999-c986-4540-aa49-8891f2c526f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25237999-c986-4540-aa49-8891f2c526f7
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-25237999-c986-4540-aa49-8891f2c526f7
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

{"id":"cnv_23a85a61-a016-4a4a-98d6-36553a1ad2ad","subject":"Quick question","status":"closed","region":"eu","participants":["qa-745a18bae689","qa-2cf23acec479"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.558466846Z","closedAt":"2026-12-01T19:31:43.677041226Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b7bfe396-17ac-4440-9c91-c15b25fd6b0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7bfe396-17ac-4440-9c91-c15b25fd6b0b
Content-Type: application/json

--- request body ---
{"handle":"qa-2cf23acec479","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7bfe396-17ac-4440-9c91-c15b25fd6b0b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d719037a-3615-4a14-8894-56fdb6c129d8"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_23a85a61-a016-4a4a-98d6-36553a1ad2ad/messages
correlation: qa-2b43d54b-aecc-409c-ab2a-b483f42c52cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b43d54b-aecc-409c-ab2a-b483f42c52cf
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b43d54b-aecc-409c-ab2a-b483f42c52cf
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_23a85a61-a016-4a4a-98d6-36553a1ad2ad/messages","correlationId":"qa-2b43d54b-aecc-409c-ab2a-b483f42c52cf"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf6bdbb0-8395-49e4-ab68-13e360c8a71f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf6bdbb0-8395-49e4-ab68-13e360c8a71f
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf6bdbb0-8395-49e4-ab68-13e360c8a71f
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
correlation: qa-68302570-08d9-40f7-b83a-a139a26e71be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68302570-08d9-40f7-b83a-a139a26e71be
Content-Type: application/json

--- request body ---
{"handle":"qa-2cf23acec479","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68302570-08d9-40f7-b83a-a139a26e71be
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-68302570-08d9-40f7-b83a-a139a26e71be"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9cc121a2-e6ca-4527-801a-f29203a719cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cc121a2-e6ca-4527-801a-f29203a719cd
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9cc121a2-e6ca-4527-801a-f29203a719cd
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
correlation: qa-8fdd4d9c-50c8-4093-a13b-60b5272a24ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fdd4d9c-50c8-4093-a13b-60b5272a24ad
Content-Type: application/json

--- request body ---
{"handle":"qa-745a18bae689","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fdd4d9c-50c8-4093-a13b-60b5272a24ad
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8fdd4d9c-50c8-4093-a13b-60b5272a24ad"}
```
