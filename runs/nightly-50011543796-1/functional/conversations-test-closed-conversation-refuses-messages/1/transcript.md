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
| 1 | `POST /v1/accounts` | 201 | 350 | `qa-bcbd984f-f75f-47bd-97cc-6e4e36cf4424` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-570283c8-e093-434d-a744-05823d59ed8c` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-9f78e703-5708-4c42-a77f-fe560833557d` |
| 4 | `POST /v1/conversations` | 201 | 39 | `qa-e17b3882-2b94-44af-a6a6-315c028759b7` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 16 | `qa-2a34d107-e213-481c-adbe-a8359e7de2ba` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-f600176d-341f-402e-a947-172bbf259135` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 28 | `qa-9e954e63-d91b-4cf6-814e-9cbdb8fd31d3` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-821589ea-5810-4d17-9a6e-2e0c2fbd4d92` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-9c32fb12-f723-49ac-8556-73f3191dcf20` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-25c8d637-af40-40da-9b53-bde475fa9fd4` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-db177189-e0bc-4349-b530-81d4db502fdf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bcbd984f-f75f-47bd-97cc-6e4e36cf4424

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcbd984f-f75f-47bd-97cc-6e4e36cf4424
Content-Type: application/json

--- request body ---
{"handle":"qa-a6e8ac5dc9f0","displayName":"QA a6e8ac5dc9f0","password":"****","region":"eu"}

--- response: 201 in 350 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcbd984f-f75f-47bd-97cc-6e4e36cf4424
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
Location: /v1/accounts/qa-a6e8ac5dc9f0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_223c43d1-6f31-4eba-a224-ddc2d5fd39bc","handle":"qa-a6e8ac5dc9f0","displayName":"QA a6e8ac5dc9f0","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.616017741Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-570283c8-e093-434d-a744-05823d59ed8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-570283c8-e093-434d-a744-05823d59ed8c
Content-Type: application/json

--- request body ---
{"handle":"qa-ce42c518b8c8","displayName":"QA ce42c518b8c8","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-570283c8-e093-434d-a744-05823d59ed8c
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
Location: /v1/accounts/qa-ce42c518b8c8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9514a3ca-8986-400f-ab85-ae582bccec62","handle":"qa-ce42c518b8c8","displayName":"QA ce42c518b8c8","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.897152311Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9f78e703-5708-4c42-a77f-fe560833557d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f78e703-5708-4c42-a77f-fe560833557d
Content-Type: application/json

--- request body ---
{"handle":"qa-a6e8ac5dc9f0","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f78e703-5708-4c42-a77f-fe560833557d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_223c43d1-6f31-4eba-a224-ddc2d5fd39bc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e17b3882-2b94-44af-a6a6-315c028759b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e17b3882-2b94-44af-a6a6-315c028759b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ce42c518b8c8","subject":"Quick question","message":"Hi"}

--- response: 201 in 39 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-e17b3882-2b94-44af-a6a6-315c028759b7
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
Location: /v1/conversations/cnv_0e010ef9-ecb0-44b1-8bd2-32e8135ce5fb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0e010ef9-ecb0-44b1-8bd2-32e8135ce5fb","subject":"Quick question","status":"open","region":"eu","participants":["qa-a6e8ac5dc9f0","qa-ce42c518b8c8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:46.022170337Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0e010ef9-ecb0-44b1-8bd2-32e8135ce5fb/close
correlation: qa-2a34d107-e213-481c-adbe-a8359e7de2ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a34d107-e213-481c-adbe-a8359e7de2ba
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a34d107-e213-481c-adbe-a8359e7de2ba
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

{"id":"cnv_0e010ef9-ecb0-44b1-8bd2-32e8135ce5fb","subject":"Quick question","status":"closed","region":"eu","participants":["qa-a6e8ac5dc9f0","qa-ce42c518b8c8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:46.022170337Z","closedAt":"2026-12-17T08:35:46.128421683Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f600176d-341f-402e-a947-172bbf259135

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f600176d-341f-402e-a947-172bbf259135
Content-Type: application/json

--- request body ---
{"handle":"qa-ce42c518b8c8","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-f600176d-341f-402e-a947-172bbf259135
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9514a3ca-8986-400f-ab85-ae582bccec62"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_0e010ef9-ecb0-44b1-8bd2-32e8135ce5fb/messages
correlation: qa-9e954e63-d91b-4cf6-814e-9cbdb8fd31d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e954e63-d91b-4cf6-814e-9cbdb8fd31d3
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e954e63-d91b-4cf6-814e-9cbdb8fd31d3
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_0e010ef9-ecb0-44b1-8bd2-32e8135ce5fb/messages","correlationId":"qa-9e954e63-d91b-4cf6-814e-9cbdb8fd31d3"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-821589ea-5810-4d17-9a6e-2e0c2fbd4d92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-821589ea-5810-4d17-9a6e-2e0c2fbd4d92
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-821589ea-5810-4d17-9a6e-2e0c2fbd4d92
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
correlation: qa-9c32fb12-f723-49ac-8556-73f3191dcf20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c32fb12-f723-49ac-8556-73f3191dcf20
Content-Type: application/json

--- request body ---
{"handle":"qa-ce42c518b8c8","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c32fb12-f723-49ac-8556-73f3191dcf20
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c32fb12-f723-49ac-8556-73f3191dcf20"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25c8d637-af40-40da-9b53-bde475fa9fd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25c8d637-af40-40da-9b53-bde475fa9fd4
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25c8d637-af40-40da-9b53-bde475fa9fd4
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
correlation: qa-db177189-e0bc-4349-b530-81d4db502fdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db177189-e0bc-4349-b530-81d4db502fdf
Content-Type: application/json

--- request body ---
{"handle":"qa-a6e8ac5dc9f0","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db177189-e0bc-4349-b530-81d4db502fdf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db177189-e0bc-4349-b530-81d4db502fdf"}
```
