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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-6453c1bc-67d3-40ba-a95d-ca2484d426ab` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-2decfc94-5e67-4770-a15c-19ff63a111b3` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-c5ed92bf-ba1d-4871-9583-6ea83af6c50b` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-3595621e-6a57-417a-9bc8-a45db1b23dc8` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 25 | `qa-bd56cfd9-f9b9-4825-abc2-71aa608fb46c` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-035ce54c-6d4b-44e8-a198-d7ddf11f9c98` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-bdf741e7-118f-4126-be88-206810f72af1` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-29bb809c-6730-4bb1-b6fc-245fae5ea8dc` |
| 9 | `GET /v1/credits/balance` | 200 | 10 | `qa-f0f407d2-3d2f-4f5e-b42f-f46d76c03f6d` |
| 10 | `POST /v1/conversations` | 402 | 10 | `qa-b0100fb9-a228-4d9e-9ea2-2dfb996ed427` |
| 11 | `GET /v1/credits/ledger` | 200 | 5 | `qa-fdd5fc6f-7a60-49d7-8df7-8194d4f24fef` |
| 12 | `POST /v1/auth/token` | 200 | 8 | `qa-50b28065-6b19-47d7-9a1b-afff939e5d98` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-b67c031c-8ba3-4c89-93bd-57a9c36e363f` |
| 14 | `POST /v1/auth/token` | 401 | 15 | `qa-daef6ab0-0588-4b25-9730-31cb9b6a5a12` |
| 15 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-1df20ac7-18de-4bd6-9715-3328a95c6690` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-77830079-91ef-47e9-a126-6bf6870ed9b4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6453c1bc-67d3-40ba-a95d-ca2484d426ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6453c1bc-67d3-40ba-a95d-ca2484d426ab
Content-Type: application/json

--- request body ---
{"handle":"qa-6cc26242cfa9","displayName":"QA 6cc26242cfa9","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6453c1bc-67d3-40ba-a95d-ca2484d426ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Location: /v1/accounts/qa-6cc26242cfa9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f094435c-4e3a-4ad4-8750-1cda165b8b09","handle":"qa-6cc26242cfa9","displayName":"QA 6cc26242cfa9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.480403272Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2decfc94-5e67-4770-a15c-19ff63a111b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2decfc94-5e67-4770-a15c-19ff63a111b3
Content-Type: application/json

--- request body ---
{"handle":"qa-efe40bcbcf79","displayName":"QA efe40bcbcf79","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2decfc94-5e67-4770-a15c-19ff63a111b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Location: /v1/accounts/qa-efe40bcbcf79
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bfde6c0d-6e85-4ff4-852d-9616886539bd","handle":"qa-efe40bcbcf79","displayName":"QA efe40bcbcf79","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.522007601Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c5ed92bf-ba1d-4871-9583-6ea83af6c50b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5ed92bf-ba1d-4871-9583-6ea83af6c50b
Content-Type: application/json

--- request body ---
{"handle":"qa-6cc26242cfa9","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5ed92bf-ba1d-4871-9583-6ea83af6c50b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f094435c-4e3a-4ad4-8750-1cda165b8b09"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3595621e-6a57-417a-9bc8-a45db1b23dc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3595621e-6a57-417a-9bc8-a45db1b23dc8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-efe40bcbcf79","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3595621e-6a57-417a-9bc8-a45db1b23dc8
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
Location: /v1/conversations/cnv_78836a1a-0e4b-4832-b490-34efd24e1037
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_78836a1a-0e4b-4832-b490-34efd24e1037","subject":"Error contract","status":"open","region":"eu","participants":["qa-6cc26242cfa9","qa-efe40bcbcf79"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.577796284Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_78836a1a-0e4b-4832-b490-34efd24e1037/messages
correlation: qa-bd56cfd9-f9b9-4825-abc2-71aa608fb46c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd56cfd9-f9b9-4825-abc2-71aa608fb46c
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd56cfd9-f9b9-4825-abc2-71aa608fb46c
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

{"id":"msg_a76ada3d-a4c5-47f2-a74e-28c3aeab62fe","conversationId":"cnv_78836a1a-0e4b-4832-b490-34efd24e1037","sender":"qa-6cc26242cfa9","body":"2","createdAt":"2026-12-14T17:40:24.611594198Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_78836a1a-0e4b-4832-b490-34efd24e1037/messages
correlation: qa-035ce54c-6d4b-44e8-a198-d7ddf11f9c98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-035ce54c-6d4b-44e8-a198-d7ddf11f9c98
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-035ce54c-6d4b-44e8-a198-d7ddf11f9c98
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

{"id":"msg_5ee1fd62-7966-4da9-a3b7-7f53c4dfcd18","conversationId":"cnv_78836a1a-0e4b-4832-b490-34efd24e1037","sender":"qa-6cc26242cfa9","body":"3","createdAt":"2026-12-14T17:40:24.652229086Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_78836a1a-0e4b-4832-b490-34efd24e1037/messages
correlation: qa-bdf741e7-118f-4126-be88-206810f72af1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdf741e7-118f-4126-be88-206810f72af1
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdf741e7-118f-4126-be88-206810f72af1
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

{"id":"msg_19f48416-87d7-44ab-b697-cf207ed481b9","conversationId":"cnv_78836a1a-0e4b-4832-b490-34efd24e1037","sender":"qa-6cc26242cfa9","body":"4","createdAt":"2026-12-14T17:40:24.672813852Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_78836a1a-0e4b-4832-b490-34efd24e1037/messages
correlation: qa-29bb809c-6730-4bb1-b6fc-245fae5ea8dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29bb809c-6730-4bb1-b6fc-245fae5ea8dc
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-29bb809c-6730-4bb1-b6fc-245fae5ea8dc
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

{"id":"msg_df902701-330b-47dd-9472-ed3e04239b15","conversationId":"cnv_78836a1a-0e4b-4832-b490-34efd24e1037","sender":"qa-6cc26242cfa9","body":"5","createdAt":"2026-12-14T17:40:24.694051470Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-f0f407d2-3d2f-4f5e-b42f-f46d76c03f6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0f407d2-3d2f-4f5e-b42f-f46d76c03f6d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0f407d2-3d2f-4f5e-b42f-f46d76c03f6d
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

{"balance":0,"currency":"credits","accountId":"acc_f094435c-4e3a-4ad4-8750-1cda165b8b09"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-b0100fb9-a228-4d9e-9ea2-2dfb996ed427

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0100fb9-a228-4d9e-9ea2-2dfb996ed427
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-efe40bcbcf79","subject":"One more","message":"Hi"}

--- response: 402 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0100fb9-a228-4d9e-9ea2-2dfb996ed427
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-b0100fb9-a228-4d9e-9ea2-2dfb996ed427"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-fdd5fc6f-7a60-49d7-8df7-8194d4f24fef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdd5fc6f-7a60-49d7-8df7-8194d4f24fef
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdd5fc6f-7a60-49d7-8df7-8194d4f24fef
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

{"items":[{"id":"led_47cfae06-5012-4a83-a773-7d48eb066182","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-14T17:40:24.480412215Z"},{"id":"led_9777b52e-fbb6-4c92-ac85-ad83f946387e","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_78836a1a-0e4b-4832-b490-34efd24e1037","createdAt":"2026-12-14T17:40:24.577786540Z"},{"id":"led_5027b4d0-14bc-4c20-bce0-ec54ee43428b","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_a76ada3d-a4c5-47f2-a74e-28c3aeab62fe","createdAt":"2026-12-14T17:40:24.603677222Z"},{"id":"led_485f511c-074b-4c35-b4f4-b1dfc4d3429f","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_5ee1fd62-7966-4da9-a3b7-7f53c4dfcd18","createdAt":"2026-12-14T17:40:24.652221625Z"},{"id":"led_a375657d-c399-470d-89af-6c19b566c478","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_19f48416-87d7-44ab-b697-cf207ed481b9","createdAt":"2026-12-14T17:40:24.672806201Z"},{"id":"led_8be8a7bd-4f3a-441c-9329-68175ea5bbbf","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_df902701-330b-47dd-9472-ed3e04239b15","createdAt":"2026-12-14T17:40:24.694044890Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-50b28065-6b19-47d7-9a1b-afff939e5d98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50b28065-6b19-47d7-9a1b-afff939e5d98
Content-Type: application/json

--- request body ---
{"handle":"qa-efe40bcbcf79","password":"****"}

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-50b28065-6b19-47d7-9a1b-afff939e5d98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfde6c0d-6e85-4ff4-852d-9616886539bd"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b67c031c-8ba3-4c89-93bd-57a9c36e363f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67c031c-8ba3-4c89-93bd-57a9c36e363f
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b67c031c-8ba3-4c89-93bd-57a9c36e363f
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
correlation: qa-daef6ab0-0588-4b25-9730-31cb9b6a5a12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daef6ab0-0588-4b25-9730-31cb9b6a5a12
Content-Type: application/json

--- request body ---
{"handle":"qa-efe40bcbcf79","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-daef6ab0-0588-4b25-9730-31cb9b6a5a12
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-daef6ab0-0588-4b25-9730-31cb9b6a5a12"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1df20ac7-18de-4bd6-9715-3328a95c6690

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1df20ac7-18de-4bd6-9715-3328a95c6690
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1df20ac7-18de-4bd6-9715-3328a95c6690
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
correlation: qa-77830079-91ef-47e9-a126-6bf6870ed9b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77830079-91ef-47e9-a126-6bf6870ed9b4
Content-Type: application/json

--- request body ---
{"handle":"qa-6cc26242cfa9","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77830079-91ef-47e9-a126-6bf6870ed9b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77830079-91ef-47e9-a126-6bf6870ed9b4"}
```
