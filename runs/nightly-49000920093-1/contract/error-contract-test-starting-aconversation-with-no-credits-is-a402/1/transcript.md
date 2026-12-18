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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-6280b66b-045d-48c7-ad05-95375741370d` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-dcabef80-7fd4-48e0-b9f9-7aed6612bab1` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-2cbf584f-9816-4157-81d4-af29fe260f97` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-de169ad2-6290-4423-89ba-fffdcf59f667` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-8c858eb8-4b65-42bc-bdcd-2d5919b87d89` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-02bdc520-8930-4adb-b286-0fef8dd29d93` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-9240215d-8a93-4b62-b1d6-9db08194937f` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-21f4f186-6de4-4edc-aa8a-8d00503d3a39` |
| 9 | `GET /v1/credits/balance` | 200 | 19 | `qa-8e5f302e-aa6d-4266-887f-6eca8399848c` |
| 10 | `POST /v1/conversations` | 402 | 17 | `qa-3f6456e1-f7fb-4666-8f3e-a2816898bfe8` |
| 11 | `GET /v1/credits/ledger` | 200 | 8 | `qa-9b1a9a34-a908-499d-88df-12972f13e429` |
| 12 | `POST /v1/auth/token` | 200 | 12 | `qa-6b6dae31-cea7-4335-87d6-6a0c50e7ca9e` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-721b1e7d-028f-41d4-89fa-ba1234dd5fb6` |
| 14 | `POST /v1/auth/token` | 401 | 11 | `qa-288c434c-b402-4380-b77b-44fe86aaf634` |
| 15 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-fafb697d-a4bd-4a59-88e8-e2b345d92108` |
| 16 | `POST /v1/auth/token` | 401 | 4 | `qa-ff8bd997-e42e-463d-a501-09852ec7321e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6280b66b-045d-48c7-ad05-95375741370d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6280b66b-045d-48c7-ad05-95375741370d
Content-Type: application/json

--- request body ---
{"handle":"qa-a40bb1f2cb26","displayName":"QA a40bb1f2cb26","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6280b66b-045d-48c7-ad05-95375741370d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 8
Location: /v1/accounts/qa-a40bb1f2cb26
X-Served-Region: eu
Content-Length: 181

{"id":"acc_75910d86-8ded-498d-b0b8-97b4a7428be6","handle":"qa-a40bb1f2cb26","displayName":"QA a40bb1f2cb26","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.513156513Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dcabef80-7fd4-48e0-b9f9-7aed6612bab1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcabef80-7fd4-48e0-b9f9-7aed6612bab1
Content-Type: application/json

--- request body ---
{"handle":"qa-738146a96798","displayName":"QA 738146a96798","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcabef80-7fd4-48e0-b9f9-7aed6612bab1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Location: /v1/accounts/qa-738146a96798
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c5dff8d4-818b-4581-b7f4-890d6d2c4576","handle":"qa-738146a96798","displayName":"QA 738146a96798","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.554109846Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2cbf584f-9816-4157-81d4-af29fe260f97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cbf584f-9816-4157-81d4-af29fe260f97
Content-Type: application/json

--- request body ---
{"handle":"qa-a40bb1f2cb26","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cbf584f-9816-4157-81d4-af29fe260f97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_75910d86-8ded-498d-b0b8-97b4a7428be6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-de169ad2-6290-4423-89ba-fffdcf59f667

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de169ad2-6290-4423-89ba-fffdcf59f667
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-738146a96798","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-de169ad2-6290-4423-89ba-fffdcf59f667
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
Location: /v1/conversations/cnv_df74852e-eebf-4f7a-afa6-5c400990827b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_df74852e-eebf-4f7a-afa6-5c400990827b","subject":"Error contract","status":"open","region":"eu","participants":["qa-a40bb1f2cb26","qa-738146a96798"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.653757852Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_df74852e-eebf-4f7a-afa6-5c400990827b/messages
correlation: qa-8c858eb8-4b65-42bc-bdcd-2d5919b87d89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c858eb8-4b65-42bc-bdcd-2d5919b87d89
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c858eb8-4b65-42bc-bdcd-2d5919b87d89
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

{"id":"msg_f5e483cb-0ab2-4839-9b33-06a11aa037b9","conversationId":"cnv_df74852e-eebf-4f7a-afa6-5c400990827b","sender":"qa-a40bb1f2cb26","body":"2","createdAt":"2026-12-12T17:00:10.709437338Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_df74852e-eebf-4f7a-afa6-5c400990827b/messages
correlation: qa-02bdc520-8930-4adb-b286-0fef8dd29d93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02bdc520-8930-4adb-b286-0fef8dd29d93
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-02bdc520-8930-4adb-b286-0fef8dd29d93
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

{"id":"msg_ff83ab84-9560-4361-af71-41c8ef5b74ea","conversationId":"cnv_df74852e-eebf-4f7a-afa6-5c400990827b","sender":"qa-a40bb1f2cb26","body":"3","createdAt":"2026-12-12T17:00:10.752837851Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_df74852e-eebf-4f7a-afa6-5c400990827b/messages
correlation: qa-9240215d-8a93-4b62-b1d6-9db08194937f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9240215d-8a93-4b62-b1d6-9db08194937f
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-9240215d-8a93-4b62-b1d6-9db08194937f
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

{"id":"msg_a00d793d-e1c5-451d-be83-d69ff853c881","conversationId":"cnv_df74852e-eebf-4f7a-afa6-5c400990827b","sender":"qa-a40bb1f2cb26","body":"4","createdAt":"2026-12-12T17:00:10.781687822Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_df74852e-eebf-4f7a-afa6-5c400990827b/messages
correlation: qa-21f4f186-6de4-4edc-aa8a-8d00503d3a39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21f4f186-6de4-4edc-aa8a-8d00503d3a39
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-21f4f186-6de4-4edc-aa8a-8d00503d3a39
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

{"id":"msg_d897d9ce-a091-4b09-a591-e048eb1d36d9","conversationId":"cnv_df74852e-eebf-4f7a-afa6-5c400990827b","sender":"qa-a40bb1f2cb26","body":"5","createdAt":"2026-12-12T17:00:10.819939518Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-8e5f302e-aa6d-4266-887f-6eca8399848c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e5f302e-aa6d-4266-887f-6eca8399848c
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e5f302e-aa6d-4266-887f-6eca8399848c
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

{"balance":0,"currency":"credits","accountId":"acc_75910d86-8ded-498d-b0b8-97b4a7428be6"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-3f6456e1-f7fb-4666-8f3e-a2816898bfe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f6456e1-f7fb-4666-8f3e-a2816898bfe8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-738146a96798","subject":"One more","message":"Hi"}

--- response: 402 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f6456e1-f7fb-4666-8f3e-a2816898bfe8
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-3f6456e1-f7fb-4666-8f3e-a2816898bfe8"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-9b1a9a34-a908-499d-88df-12972f13e429

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b1a9a34-a908-499d-88df-12972f13e429
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b1a9a34-a908-499d-88df-12972f13e429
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

{"items":[{"id":"led_9aa313f2-e7c6-4dbe-95c5-de0c50bd227d","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-12T17:00:10.513164726Z"},{"id":"led_1faec939-4ce4-4454-8e43-a245637974ac","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_df74852e-eebf-4f7a-afa6-5c400990827b","createdAt":"2026-12-12T17:00:10.653746331Z"},{"id":"led_379dc54f-f4ac-4fde-b902-b5e666cdc213","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_f5e483cb-0ab2-4839-9b33-06a11aa037b9","createdAt":"2026-12-12T17:00:10.709432759Z"},{"id":"led_5140ab00-8857-4259-b22d-81c90f084ca9","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_ff83ab84-9560-4361-af71-41c8ef5b74ea","createdAt":"2026-12-12T17:00:10.752831520Z"},{"id":"led_a1e5b051-0a04-4a1a-a005-8c5978b92e1d","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_a00d793d-e1c5-451d-be83-d69ff853c881","createdAt":"2026-12-12T17:00:10.781680063Z"},{"id":"led_369a5ab5-2453-4efc-9aee-406c0430932c","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_d897d9ce-a091-4b09-a591-e048eb1d36d9","createdAt":"2026-12-12T17:00:10.819934226Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-6b6dae31-cea7-4335-87d6-6a0c50e7ca9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b6dae31-cea7-4335-87d6-6a0c50e7ca9e
Content-Type: application/json

--- request body ---
{"handle":"qa-738146a96798","password":"****"}

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b6dae31-cea7-4335-87d6-6a0c50e7ca9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c5dff8d4-818b-4581-b7f4-890d6d2c4576"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-721b1e7d-028f-41d4-89fa-ba1234dd5fb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-721b1e7d-028f-41d4-89fa-ba1234dd5fb6
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-721b1e7d-028f-41d4-89fa-ba1234dd5fb6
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
correlation: qa-288c434c-b402-4380-b77b-44fe86aaf634

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-288c434c-b402-4380-b77b-44fe86aaf634
Content-Type: application/json

--- request body ---
{"handle":"qa-738146a96798","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-288c434c-b402-4380-b77b-44fe86aaf634
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-288c434c-b402-4380-b77b-44fe86aaf634"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fafb697d-a4bd-4a59-88e8-e2b345d92108

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fafb697d-a4bd-4a59-88e8-e2b345d92108
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fafb697d-a4bd-4a59-88e8-e2b345d92108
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
correlation: qa-ff8bd997-e42e-463d-a501-09852ec7321e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff8bd997-e42e-463d-a501-09852ec7321e
Content-Type: application/json

--- request body ---
{"handle":"qa-a40bb1f2cb26","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff8bd997-e42e-463d-a501-09852ec7321e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff8bd997-e42e-463d-a501-09852ec7321e"}
```
