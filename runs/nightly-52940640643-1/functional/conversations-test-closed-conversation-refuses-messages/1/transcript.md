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
| 1 | `POST /v1/accounts` | 201 | 447 | `qa-8b6e0119-4d6e-4206-b30a-179abbccba83` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-74a98057-fcc4-4c3b-98d2-5e03961a4b71` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-ea87dc38-3d4c-4142-a348-a249debc109e` |
| 4 | `POST /v1/conversations` | 201 | 48 | `qa-ae6f3e4a-fcb7-462f-8adc-a4d74049f221` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 29 | `qa-2f0547fd-cdb0-4b20-9af3-d724c573abce` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-3de58e23-3723-446e-8cd7-118f73ac573d` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 28 | `qa-b98bc5ea-58a6-4df4-a6c6-7d712eeabf61` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-95103559-bc54-47a6-8828-1730ebb6fedc` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-4c50fe03-3be8-48ab-bac5-9d5c0deec154` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7c3a72ff-47ce-4fcd-af69-0794a6b3514b` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-0670dfda-88c4-4ac4-a5a7-7907cc727ef6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b6e0119-4d6e-4206-b30a-179abbccba83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b6e0119-4d6e-4206-b30a-179abbccba83
Content-Type: application/json

--- request body ---
{"handle":"qa-c1fa643ed57b","displayName":"QA c1fa643ed57b","password":"****","region":"eu"}

--- response: 201 in 447 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b6e0119-4d6e-4206-b30a-179abbccba83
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
Location: /v1/accounts/qa-c1fa643ed57b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e469ad1e-e081-4574-915b-cb05bd1f08cd","handle":"qa-c1fa643ed57b","displayName":"QA c1fa643ed57b","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.891726336Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-74a98057-fcc4-4c3b-98d2-5e03961a4b71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74a98057-fcc4-4c3b-98d2-5e03961a4b71
Content-Type: application/json

--- request body ---
{"handle":"qa-8d3f7a9bb9f3","displayName":"QA 8d3f7a9bb9f3","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-74a98057-fcc4-4c3b-98d2-5e03961a4b71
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
Location: /v1/accounts/qa-8d3f7a9bb9f3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d5ea5c4d-9aa7-4c98-a449-4710b3804747","handle":"qa-8d3f7a9bb9f3","displayName":"QA 8d3f7a9bb9f3","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.322985512Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ea87dc38-3d4c-4142-a348-a249debc109e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea87dc38-3d4c-4142-a348-a249debc109e
Content-Type: application/json

--- request body ---
{"handle":"qa-c1fa643ed57b","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea87dc38-3d4c-4142-a348-a249debc109e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e469ad1e-e081-4574-915b-cb05bd1f08cd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ae6f3e4a-fcb7-462f-8adc-a4d74049f221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae6f3e4a-fcb7-462f-8adc-a4d74049f221
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8d3f7a9bb9f3","subject":"Quick question","message":"Hi"}

--- response: 201 in 48 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae6f3e4a-fcb7-462f-8adc-a4d74049f221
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
Location: /v1/conversations/cnv_88d471af-f8b3-4cb5-936f-f88c6da22b4b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_88d471af-f8b3-4cb5-936f-f88c6da22b4b","subject":"Quick question","status":"open","region":"eu","participants":["qa-c1fa643ed57b","qa-8d3f7a9bb9f3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.461034443Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_88d471af-f8b3-4cb5-936f-f88c6da22b4b/close
correlation: qa-2f0547fd-cdb0-4b20-9af3-d724c573abce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f0547fd-cdb0-4b20-9af3-d724c573abce
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f0547fd-cdb0-4b20-9af3-d724c573abce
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

{"id":"cnv_88d471af-f8b3-4cb5-936f-f88c6da22b4b","subject":"Quick question","status":"closed","region":"eu","participants":["qa-c1fa643ed57b","qa-8d3f7a9bb9f3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.461034443Z","closedAt":"2026-12-31T09:35:26.594621610Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3de58e23-3723-446e-8cd7-118f73ac573d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3de58e23-3723-446e-8cd7-118f73ac573d
Content-Type: application/json

--- request body ---
{"handle":"qa-8d3f7a9bb9f3","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-3de58e23-3723-446e-8cd7-118f73ac573d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d5ea5c4d-9aa7-4c98-a449-4710b3804747"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_88d471af-f8b3-4cb5-936f-f88c6da22b4b/messages
correlation: qa-b98bc5ea-58a6-4df4-a6c6-7d712eeabf61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b98bc5ea-58a6-4df4-a6c6-7d712eeabf61
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b98bc5ea-58a6-4df4-a6c6-7d712eeabf61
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_88d471af-f8b3-4cb5-936f-f88c6da22b4b/messages","correlationId":"qa-b98bc5ea-58a6-4df4-a6c6-7d712eeabf61"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95103559-bc54-47a6-8828-1730ebb6fedc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95103559-bc54-47a6-8828-1730ebb6fedc
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95103559-bc54-47a6-8828-1730ebb6fedc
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
correlation: qa-4c50fe03-3be8-48ab-bac5-9d5c0deec154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c50fe03-3be8-48ab-bac5-9d5c0deec154
Content-Type: application/json

--- request body ---
{"handle":"qa-8d3f7a9bb9f3","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c50fe03-3be8-48ab-bac5-9d5c0deec154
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c50fe03-3be8-48ab-bac5-9d5c0deec154"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7c3a72ff-47ce-4fcd-af69-0794a6b3514b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c3a72ff-47ce-4fcd-af69-0794a6b3514b
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7c3a72ff-47ce-4fcd-af69-0794a6b3514b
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
correlation: qa-0670dfda-88c4-4ac4-a5a7-7907cc727ef6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0670dfda-88c4-4ac4-a5a7-7907cc727ef6
Content-Type: application/json

--- request body ---
{"handle":"qa-c1fa643ed57b","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0670dfda-88c4-4ac4-a5a7-7907cc727ef6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0670dfda-88c4-4ac4-a5a7-7907cc727ef6"}
```
