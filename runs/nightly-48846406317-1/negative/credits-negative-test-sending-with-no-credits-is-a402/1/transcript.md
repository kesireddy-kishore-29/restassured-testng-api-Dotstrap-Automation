# Transcript: With no credits left, a message is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#sendingWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-57f04217-6f8f-451b-9792-e4c347cd513e` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-8369d1ff-a124-4554-b1ba-6835ba33a862` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-ff6e9afc-95e8-4b64-bd2c-4a638f2a3867` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-c911e419-fdd7-4035-9e7d-63f096a300ae` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-a63bb600-d5ff-4135-ae6b-0b88205f7c28` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-db9ef424-90cf-48d5-95ce-d88adf716650` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 6 | `qa-4e2d0e17-86a9-4e51-9f82-7fde9ba4c13e` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 5 | `qa-a2ecb26f-7f9f-4957-b890-82f1d9ed84c0` |
| 9 | `GET /v1/credits/balance` | 200 | 7 | `qa-6d60bd1b-87cd-4019-99bd-9bfcb9283b36` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 12 | `qa-da7c967f-7b1f-47fc-9054-fef8d147ee4b` |
| 11 | `GET /v1/credits/ledger` | 200 | 9 | `qa-6d8a2ac6-aa55-48b4-bce1-14e31b7e3f41` |
| 12 | `POST /v1/auth/token` | 200 | 7 | `qa-72b23c2e-4ee9-4287-ad28-f569692afcd0` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-88497ff9-b8bc-4d73-b46e-fb5b56697e3b` |
| 14 | `POST /v1/auth/token` | 401 | 23 | `qa-751e8654-b77b-4c58-bb50-06ced4f10c25` |
| 15 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-eaedfb92-270b-4f02-8b0f-2ee028037728` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-13f00d9a-0a29-4e13-9f70-6263b3397285` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-57f04217-6f8f-451b-9792-e4c347cd513e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57f04217-6f8f-451b-9792-e4c347cd513e
Content-Type: application/json

--- request body ---
{"handle":"qa-5bbb5f2016f2","displayName":"QA 5bbb5f2016f2","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-57f04217-6f8f-451b-9792-e4c347cd513e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-5bbb5f2016f2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_42a0625a-e7e1-490a-acdf-a9d1e88f0e52","handle":"qa-5bbb5f2016f2","displayName":"QA 5bbb5f2016f2","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.295234798Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8369d1ff-a124-4554-b1ba-6835ba33a862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8369d1ff-a124-4554-b1ba-6835ba33a862
Content-Type: application/json

--- request body ---
{"handle":"qa-69bfffa5d64f","displayName":"QA 69bfffa5d64f","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8369d1ff-a124-4554-b1ba-6835ba33a862
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-69bfffa5d64f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0770e1ba-8a05-4148-82b6-9ecad277c504","handle":"qa-69bfffa5d64f","displayName":"QA 69bfffa5d64f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.315505704Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ff6e9afc-95e8-4b64-bd2c-4a638f2a3867

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff6e9afc-95e8-4b64-bd2c-4a638f2a3867
Content-Type: application/json

--- request body ---
{"handle":"qa-5bbb5f2016f2","password":"****"}

--- response: 200 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff6e9afc-95e8-4b64-bd2c-4a638f2a3867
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_42a0625a-e7e1-490a-acdf-a9d1e88f0e52"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c911e419-fdd7-4035-9e7d-63f096a300ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c911e419-fdd7-4035-9e7d-63f096a300ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-69bfffa5d64f","subject":"Many messages","message":"1"}

--- response: 201 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c911e419-fdd7-4035-9e7d-63f096a300ae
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
Location: /v1/conversations/cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0","subject":"Many messages","status":"open","region":"eu","participants":["qa-5bbb5f2016f2","qa-69bfffa5d64f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:08.407536043Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0/messages
correlation: qa-a63bb600-d5ff-4135-ae6b-0b88205f7c28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a63bb600-d5ff-4135-ae6b-0b88205f7c28
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a63bb600-d5ff-4135-ae6b-0b88205f7c28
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

{"id":"msg_77ee723c-b7fc-4dcf-8eed-b4550880d862","conversationId":"cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0","sender":"qa-5bbb5f2016f2","body":"2","createdAt":"2026-12-11T18:22:08.437308882Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0/messages
correlation: qa-db9ef424-90cf-48d5-95ce-d88adf716650

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db9ef424-90cf-48d5-95ce-d88adf716650
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-db9ef424-90cf-48d5-95ce-d88adf716650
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

{"id":"msg_4411ece6-7ca4-408a-b19a-5d4156b747de","conversationId":"cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0","sender":"qa-5bbb5f2016f2","body":"3","createdAt":"2026-12-11T18:22:08.472744024Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0/messages
correlation: qa-4e2d0e17-86a9-4e51-9f82-7fde9ba4c13e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e2d0e17-86a9-4e51-9f82-7fde9ba4c13e
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e2d0e17-86a9-4e51-9f82-7fde9ba4c13e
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

{"id":"msg_e0b657db-4b41-4ad8-81f8-f3e9a1d7fda8","conversationId":"cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0","sender":"qa-5bbb5f2016f2","body":"4","createdAt":"2026-12-11T18:22:08.486189522Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0/messages
correlation: qa-a2ecb26f-7f9f-4957-b890-82f1d9ed84c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2ecb26f-7f9f-4957-b890-82f1d9ed84c0
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2ecb26f-7f9f-4957-b890-82f1d9ed84c0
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

{"id":"msg_0cc6c038-b78c-4519-8fa1-63fe12083bcc","conversationId":"cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0","sender":"qa-5bbb5f2016f2","body":"5","createdAt":"2026-12-11T18:22:08.498429472Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-6d60bd1b-87cd-4019-99bd-9bfcb9283b36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d60bd1b-87cd-4019-99bd-9bfcb9283b36
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d60bd1b-87cd-4019-99bd-9bfcb9283b36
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

{"balance":0,"currency":"credits","accountId":"acc_42a0625a-e7e1-490a-acdf-a9d1e88f0e52"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0/messages
correlation: qa-da7c967f-7b1f-47fc-9054-fef8d147ee4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da7c967f-7b1f-47fc-9054-fef8d147ee4b
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da7c967f-7b1f-47fc-9054-fef8d147ee4b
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
Content-Length: 320

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0/messages","correlationId":"qa-da7c967f-7b1f-47fc-9054-fef8d147ee4b"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-6d8a2ac6-aa55-48b4-bce1-14e31b7e3f41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d8a2ac6-aa55-48b4-bce1-14e31b7e3f41
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d8a2ac6-aa55-48b4-bce1-14e31b7e3f41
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

{"items":[{"id":"led_4e0deea2-101e-44f5-8719-5c53fd7601bb","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-11T18:22:08.295247657Z"},{"id":"led_7869af96-9aeb-49b5-be4d-46385ecafe4a","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_9184c7e7-e69f-4f51-8473-bf085b3b0cc0","createdAt":"2026-12-11T18:22:08.407504686Z"},{"id":"led_8f77c717-1e8d-43fb-93f7-6010ecab1218","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_77ee723c-b7fc-4dcf-8eed-b4550880d862","createdAt":"2026-12-11T18:22:08.437278036Z"},{"id":"led_3880d65a-0f33-4fea-890f-667532cecbec","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_4411ece6-7ca4-408a-b19a-5d4156b747de","createdAt":"2026-12-11T18:22:08.472715271Z"},{"id":"led_50634198-9fa7-4a4d-8f63-3e8aaf9fd02b","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_e0b657db-4b41-4ad8-81f8-f3e9a1d7fda8","createdAt":"2026-12-11T18:22:08.486149622Z"},{"id":"led_8dc25b4b-59ec-47a4-8885-46b4c03af3b9","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_0cc6c038-b78c-4519-8fa1-63fe12083bcc","createdAt":"2026-12-11T18:22:08.498404454Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-72b23c2e-4ee9-4287-ad28-f569692afcd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72b23c2e-4ee9-4287-ad28-f569692afcd0
Content-Type: application/json

--- request body ---
{"handle":"qa-69bfffa5d64f","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-72b23c2e-4ee9-4287-ad28-f569692afcd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0770e1ba-8a05-4148-82b6-9ecad277c504"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-88497ff9-b8bc-4d73-b46e-fb5b56697e3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88497ff9-b8bc-4d73-b46e-fb5b56697e3b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-88497ff9-b8bc-4d73-b46e-fb5b56697e3b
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
correlation: qa-751e8654-b77b-4c58-bb50-06ced4f10c25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-751e8654-b77b-4c58-bb50-06ced4f10c25
Content-Type: application/json

--- request body ---
{"handle":"qa-69bfffa5d64f","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-751e8654-b77b-4c58-bb50-06ced4f10c25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-751e8654-b77b-4c58-bb50-06ced4f10c25"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eaedfb92-270b-4f02-8b0f-2ee028037728

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaedfb92-270b-4f02-8b0f-2ee028037728
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eaedfb92-270b-4f02-8b0f-2ee028037728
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
correlation: qa-13f00d9a-0a29-4e13-9f70-6263b3397285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13f00d9a-0a29-4e13-9f70-6263b3397285
Content-Type: application/json

--- request body ---
{"handle":"qa-5bbb5f2016f2","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13f00d9a-0a29-4e13-9f70-6263b3397285
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-13f00d9a-0a29-4e13-9f70-6263b3397285"}
```
