# Transcript: With no credits left, starting a conversation is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#startingAConversationWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-232c93d4-c6d3-4e96-8696-ba4816096457` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-c3dbd6cf-50ad-428e-8e5e-245e1be2ef96` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-541e7736-a1a1-4fe4-baf2-717f5d90fd43` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-3ae0fcb2-e974-4e32-8e54-942a8182c8c0` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-ef49f8e5-7999-4918-b858-9408046716c0` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-23fc6921-c680-4271-9085-4e8a39844061` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 26 | `qa-4b8cd848-7c28-4cf9-86a7-bbcddb5c8652` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-a4d77b5d-d4a8-4732-b87a-ace9269dd9db` |
| 9 | `GET /v1/credits/balance` | 200 | 18 | `qa-a3b8e9e7-b86c-4cbb-866d-c272bf46e646` |
| 10 | `POST /v1/conversations` | 402 | 8 | `qa-1a76267a-90e1-4bc5-8684-0273c4390984` |
| 11 | `GET /v1/credits/ledger` | 200 | 6 | `qa-d9751f8c-1cda-4c23-841c-d3a2dea29fa3` |
| 12 | `POST /v1/auth/token` | 200 | 9 | `qa-f9185917-29f2-48d0-af30-52222c4462d9` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e7ae3a04-8569-4163-bc39-e460125349eb` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-2a7b0386-5fb3-42d5-9124-49106f661943` |
| 15 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-78814172-8abf-4495-9ee5-5f33b9ced4d4` |
| 16 | `POST /v1/auth/token` | 401 | 18 | `qa-cb67da97-c7be-4a94-8b2d-ec1942003f28` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-232c93d4-c6d3-4e96-8696-ba4816096457

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-232c93d4-c6d3-4e96-8696-ba4816096457
Content-Type: application/json

--- request body ---
{"handle":"qa-d159b9d740b1","displayName":"QA d159b9d740b1","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-232c93d4-c6d3-4e96-8696-ba4816096457
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Location: /v1/accounts/qa-d159b9d740b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_70aa396c-0333-46eb-8473-5e3b39eb7451","handle":"qa-d159b9d740b1","displayName":"QA d159b9d740b1","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.367387223Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c3dbd6cf-50ad-428e-8e5e-245e1be2ef96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3dbd6cf-50ad-428e-8e5e-245e1be2ef96
Content-Type: application/json

--- request body ---
{"handle":"qa-9f35c74a5cde","displayName":"QA 9f35c74a5cde","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3dbd6cf-50ad-428e-8e5e-245e1be2ef96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Location: /v1/accounts/qa-9f35c74a5cde
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb3312a0-88ed-44d3-b6aa-b10405849af2","handle":"qa-9f35c74a5cde","displayName":"QA 9f35c74a5cde","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.403968623Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-541e7736-a1a1-4fe4-baf2-717f5d90fd43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-541e7736-a1a1-4fe4-baf2-717f5d90fd43
Content-Type: application/json

--- request body ---
{"handle":"qa-d159b9d740b1","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-541e7736-a1a1-4fe4-baf2-717f5d90fd43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70aa396c-0333-46eb-8473-5e3b39eb7451"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3ae0fcb2-e974-4e32-8e54-942a8182c8c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ae0fcb2-e974-4e32-8e54-942a8182c8c0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9f35c74a5cde","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ae0fcb2-e974-4e32-8e54-942a8182c8c0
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
Location: /v1/conversations/cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c","subject":"Error contract","status":"open","region":"eu","participants":["qa-d159b9d740b1","qa-9f35c74a5cde"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.470421952Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c/messages
correlation: qa-ef49f8e5-7999-4918-b858-9408046716c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef49f8e5-7999-4918-b858-9408046716c0
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef49f8e5-7999-4918-b858-9408046716c0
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
Content-Length: 192

{"id":"msg_2082cae8-c2e1-4a68-a947-f03704194334","conversationId":"cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c","sender":"qa-d159b9d740b1","body":"2","createdAt":"2026-12-10T16:58:22.494703338Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c/messages
correlation: qa-23fc6921-c680-4271-9085-4e8a39844061

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23fc6921-c680-4271-9085-4e8a39844061
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-23fc6921-c680-4271-9085-4e8a39844061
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
Content-Length: 192

{"id":"msg_9f31bd2b-9b07-4ac6-9418-d2280aa5669a","conversationId":"cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c","sender":"qa-d159b9d740b1","body":"3","createdAt":"2026-12-10T16:58:22.523168215Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c/messages
correlation: qa-4b8cd848-7c28-4cf9-86a7-bbcddb5c8652

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b8cd848-7c28-4cf9-86a7-bbcddb5c8652
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b8cd848-7c28-4cf9-86a7-bbcddb5c8652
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
Content-Length: 192

{"id":"msg_ae573d20-f979-488a-bf7b-1515fee743d1","conversationId":"cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c","sender":"qa-d159b9d740b1","body":"4","createdAt":"2026-12-10T16:58:22.556865349Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c/messages
correlation: qa-a4d77b5d-d4a8-4732-b87a-ace9269dd9db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4d77b5d-d4a8-4732-b87a-ace9269dd9db
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4d77b5d-d4a8-4732-b87a-ace9269dd9db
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
X-Served-Region: eu
Content-Length: 192

{"id":"msg_448257fd-7a34-439b-888e-3a07ed43d4d3","conversationId":"cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c","sender":"qa-d159b9d740b1","body":"5","createdAt":"2026-12-10T16:58:22.602488954Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-a3b8e9e7-b86c-4cbb-866d-c272bf46e646

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3b8e9e7-b86c-4cbb-866d-c272bf46e646
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3b8e9e7-b86c-4cbb-866d-c272bf46e646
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
X-Served-Region: eu
Content-Length: 89

{"balance":0,"currency":"credits","accountId":"acc_70aa396c-0333-46eb-8473-5e3b39eb7451"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-1a76267a-90e1-4bc5-8684-0273c4390984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a76267a-90e1-4bc5-8684-0273c4390984
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9f35c74a5cde","subject":"One more","message":"Hi"}

--- response: 402 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a76267a-90e1-4bc5-8684-0273c4390984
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
X-Served-Region: eu
Content-Length: 270

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-1a76267a-90e1-4bc5-8684-0273c4390984"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d9751f8c-1cda-4c23-841c-d3a2dea29fa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9751f8c-1cda-4c23-841c-d3a2dea29fa3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9751f8c-1cda-4c23-841c-d3a2dea29fa3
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
X-Served-Region: eu
Content-Length: 1169

{"items":[{"id":"led_dcf9728c-7f79-4d61-8624-cc6e6613735d","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-10T16:58:22.367398103Z"},{"id":"led_5bfb796b-fef0-4c48-a036-87ccb8ded527","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_57cf278c-0e07-416f-ad23-5b8440dfbc5c","createdAt":"2026-12-10T16:58:22.470409609Z"},{"id":"led_bd39503a-3b32-40a0-827d-bd8722a01072","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_2082cae8-c2e1-4a68-a947-f03704194334","createdAt":"2026-12-10T16:58:22.494681828Z"},{"id":"led_4b370f24-748d-4cb6-9461-95c6b8c83981","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_9f31bd2b-9b07-4ac6-9418-d2280aa5669a","createdAt":"2026-12-10T16:58:22.523158588Z"},{"id":"led_69f2ac95-b0d3-4598-bbaa-82b15f5c52ff","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_ae573d20-f979-488a-bf7b-1515fee743d1","createdAt":"2026-12-10T16:58:22.556858206Z"},{"id":"led_7e9c2eb4-5487-46d7-ba51-cc2d818c35d5","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_448257fd-7a34-439b-888e-3a07ed43d4d3","createdAt":"2026-12-10T16:58:22.602480798Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-f9185917-29f2-48d0-af30-52222c4462d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9185917-29f2-48d0-af30-52222c4462d9
Content-Type: application/json

--- request body ---
{"handle":"qa-9f35c74a5cde","password":"****"}

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9185917-29f2-48d0-af30-52222c4462d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb3312a0-88ed-44d3-b6aa-b10405849af2"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7ae3a04-8569-4163-bc39-e460125349eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7ae3a04-8569-4163-bc39-e460125349eb
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7ae3a04-8569-4163-bc39-e460125349eb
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
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-2a7b0386-5fb3-42d5-9124-49106f661943

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a7b0386-5fb3-42d5-9124-49106f661943
Content-Type: application/json

--- request body ---
{"handle":"qa-9f35c74a5cde","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a7b0386-5fb3-42d5-9124-49106f661943
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a7b0386-5fb3-42d5-9124-49106f661943"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78814172-8abf-4495-9ee5-5f33b9ced4d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78814172-8abf-4495-9ee5-5f33b9ced4d4
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78814172-8abf-4495-9ee5-5f33b9ced4d4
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
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-cb67da97-c7be-4a94-8b2d-ec1942003f28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb67da97-c7be-4a94-8b2d-ec1942003f28
Content-Type: application/json

--- request body ---
{"handle":"qa-d159b9d740b1","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb67da97-c7be-4a94-8b2d-ec1942003f28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cb67da97-c7be-4a94-8b2d-ec1942003f28"}
```
