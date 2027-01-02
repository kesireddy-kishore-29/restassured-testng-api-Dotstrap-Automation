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
| 1 | `POST /v1/accounts` | 201 | 459 | `qa-ddc327e8-a923-4edc-b6a8-69db7f6bc808` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-d4b34e5f-d91e-4f77-ad85-cf31cd248e3a` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-5abc3a66-bb68-4068-bb7f-b910b750d8ce` |
| 4 | `POST /v1/conversations` | 201 | 50 | `qa-e6a05be1-20ef-462b-a62d-5767725f89ad` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 44 | `qa-a3a33296-eb93-418c-a066-840c49884d10` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-b67a9089-6d10-4377-ac62-28aa8189ba68` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-87bf2ce7-9276-48ac-8880-6ed1f41e4cf8` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-0a7e1395-47e5-43ff-9c39-21740ffd30fd` |
| 9 | `GET /v1/credits/balance` | 200 | 16 | `qa-3ee2ebc4-68a6-468a-b900-80e847e2b445` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 16 | `qa-039be178-e98b-4e29-8050-e48546dea9ab` |
| 11 | `GET /v1/credits/ledger` | 200 | 32 | `qa-a5aed1a6-5e74-4078-beee-69c5857bcbd9` |
| 12 | `POST /v1/auth/token` | 200 | 14 | `qa-02a538c3-8737-4c14-a046-8acd2c76a1b4` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-72fe65a8-4708-47d9-aef6-809ba922714c` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-671ae835-2fa6-4f31-b050-8051f03e5da9` |
| 15 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-5dfa2840-a046-4e98-9f2c-8ffee52409b4` |
| 16 | `POST /v1/auth/token` | 401 | 9 | `qa-6d4b00e5-a48e-4083-9870-17522d56affd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ddc327e8-a923-4edc-b6a8-69db7f6bc808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddc327e8-a923-4edc-b6a8-69db7f6bc808
Content-Type: application/json

--- request body ---
{"handle":"qa-45ad0d821076","displayName":"QA 45ad0d821076","password":"****","region":"eu"}

--- response: 201 in 459 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddc327e8-a923-4edc-b6a8-69db7f6bc808
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-45ad0d821076
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da1c1f36-bdad-4d53-bcd7-478c8a0d2b9d","handle":"qa-45ad0d821076","displayName":"QA 45ad0d821076","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.969364657Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d4b34e5f-d91e-4f77-ad85-cf31cd248e3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4b34e5f-d91e-4f77-ad85-cf31cd248e3a
Content-Type: application/json

--- request body ---
{"handle":"qa-4f576c36345d","displayName":"QA 4f576c36345d","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4b34e5f-d91e-4f77-ad85-cf31cd248e3a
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
Location: /v1/accounts/qa-4f576c36345d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4cba2d43-96d7-4f7a-a751-a3fbd2a0ab1d","handle":"qa-4f576c36345d","displayName":"QA 4f576c36345d","region":"eu","role":"user","createdAt":"2026-12-30T09:31:23.449373211Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5abc3a66-bb68-4068-bb7f-b910b750d8ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5abc3a66-bb68-4068-bb7f-b910b750d8ce
Content-Type: application/json

--- request body ---
{"handle":"qa-45ad0d821076","password":"****"}

--- response: 200 in 43 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5abc3a66-bb68-4068-bb7f-b910b750d8ce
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da1c1f36-bdad-4d53-bcd7-478c8a0d2b9d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e6a05be1-20ef-462b-a62d-5767725f89ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6a05be1-20ef-462b-a62d-5767725f89ad
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4f576c36345d","subject":"Many messages","message":"1"}

--- response: 201 in 50 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6a05be1-20ef-462b-a62d-5767725f89ad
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
Location: /v1/conversations/cnv_1b8def66-158a-4e08-993f-722aae7b5cd6
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_1b8def66-158a-4e08-993f-722aae7b5cd6","subject":"Many messages","status":"open","region":"eu","participants":["qa-45ad0d821076","qa-4f576c36345d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:23.614509762Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1b8def66-158a-4e08-993f-722aae7b5cd6/messages
correlation: qa-a3a33296-eb93-418c-a066-840c49884d10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3a33296-eb93-418c-a066-840c49884d10
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 44 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3a33296-eb93-418c-a066-840c49884d10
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

{"id":"msg_27e58ed3-ad3a-4b88-b54c-a3f96fba07fb","conversationId":"cnv_1b8def66-158a-4e08-993f-722aae7b5cd6","sender":"qa-45ad0d821076","body":"2","createdAt":"2026-12-30T09:31:23.763632485Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_1b8def66-158a-4e08-993f-722aae7b5cd6/messages
correlation: qa-b67a9089-6d10-4377-ac62-28aa8189ba68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67a9089-6d10-4377-ac62-28aa8189ba68
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b67a9089-6d10-4377-ac62-28aa8189ba68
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

{"id":"msg_75d5b3ac-c218-4b3b-a963-6efcfd81051c","conversationId":"cnv_1b8def66-158a-4e08-993f-722aae7b5cd6","sender":"qa-45ad0d821076","body":"3","createdAt":"2026-12-30T09:31:23.838031424Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_1b8def66-158a-4e08-993f-722aae7b5cd6/messages
correlation: qa-87bf2ce7-9276-48ac-8880-6ed1f41e4cf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87bf2ce7-9276-48ac-8880-6ed1f41e4cf8
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 24 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-87bf2ce7-9276-48ac-8880-6ed1f41e4cf8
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

{"id":"msg_dc5cab43-f5fa-40a6-b201-fc76cc4d76f8","conversationId":"cnv_1b8def66-158a-4e08-993f-722aae7b5cd6","sender":"qa-45ad0d821076","body":"4","createdAt":"2026-12-30T09:31:23.881086883Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_1b8def66-158a-4e08-993f-722aae7b5cd6/messages
correlation: qa-0a7e1395-47e5-43ff-9c39-21740ffd30fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a7e1395-47e5-43ff-9c39-21740ffd30fd
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a7e1395-47e5-43ff-9c39-21740ffd30fd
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

{"id":"msg_73eb6b1b-25b4-4f0d-b94d-6d7908231a70","conversationId":"cnv_1b8def66-158a-4e08-993f-722aae7b5cd6","sender":"qa-45ad0d821076","body":"5","createdAt":"2026-12-30T09:31:23.904014927Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-3ee2ebc4-68a6-468a-b900-80e847e2b445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ee2ebc4-68a6-468a-b900-80e847e2b445
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ee2ebc4-68a6-468a-b900-80e847e2b445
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

{"balance":0,"currency":"credits","accountId":"acc_da1c1f36-bdad-4d53-bcd7-478c8a0d2b9d"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_1b8def66-158a-4e08-993f-722aae7b5cd6/messages
correlation: qa-039be178-e98b-4e29-8050-e48546dea9ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-039be178-e98b-4e29-8050-e48546dea9ab
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-039be178-e98b-4e29-8050-e48546dea9ab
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_1b8def66-158a-4e08-993f-722aae7b5cd6/messages","correlationId":"qa-039be178-e98b-4e29-8050-e48546dea9ab"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a5aed1a6-5e74-4078-beee-69c5857bcbd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5aed1a6-5e74-4078-beee-69c5857bcbd9
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5aed1a6-5e74-4078-beee-69c5857bcbd9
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

{"items":[{"id":"led_8098ab2e-a7d1-4472-9560-f7341fe46c29","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-30T09:31:22.974182748Z"},{"id":"led_1c85ffa2-089e-4d7c-9163-e75cf492aa80","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_1b8def66-158a-4e08-993f-722aae7b5cd6","createdAt":"2026-12-30T09:31:23.608972387Z"},{"id":"led_0b55eb7d-f1e3-48f1-92e0-4465b7902850","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_27e58ed3-ad3a-4b88-b54c-a3f96fba07fb","createdAt":"2026-12-30T09:31:23.763591429Z"},{"id":"led_454d8d26-ed42-46db-959e-2747149c8a1e","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_75d5b3ac-c218-4b3b-a963-6efcfd81051c","createdAt":"2026-12-30T09:31:23.838018100Z"},{"id":"led_c2ccf18d-2779-4270-ae6e-e0309e9550cb","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_dc5cab43-f5fa-40a6-b201-fc76cc4d76f8","createdAt":"2026-12-30T09:31:23.881052199Z"},{"id":"led_4cb22335-e9bf-445b-b2eb-8524543032e6","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_73eb6b1b-25b4-4f0d-b94d-6d7908231a70","createdAt":"2026-12-30T09:31:23.903975564Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-02a538c3-8737-4c14-a046-8acd2c76a1b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02a538c3-8737-4c14-a046-8acd2c76a1b4
Content-Type: application/json

--- request body ---
{"handle":"qa-4f576c36345d","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-02a538c3-8737-4c14-a046-8acd2c76a1b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4cba2d43-96d7-4f7a-a751-a3fbd2a0ab1d"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72fe65a8-4708-47d9-aef6-809ba922714c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72fe65a8-4708-47d9-aef6-809ba922714c
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72fe65a8-4708-47d9-aef6-809ba922714c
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
correlation: qa-671ae835-2fa6-4f31-b050-8051f03e5da9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-671ae835-2fa6-4f31-b050-8051f03e5da9
Content-Type: application/json

--- request body ---
{"handle":"qa-4f576c36345d","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-671ae835-2fa6-4f31-b050-8051f03e5da9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-671ae835-2fa6-4f31-b050-8051f03e5da9"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5dfa2840-a046-4e98-9f2c-8ffee52409b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dfa2840-a046-4e98-9f2c-8ffee52409b4
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5dfa2840-a046-4e98-9f2c-8ffee52409b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 9
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-6d4b00e5-a48e-4083-9870-17522d56affd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d4b00e5-a48e-4083-9870-17522d56affd
Content-Type: application/json

--- request body ---
{"handle":"qa-45ad0d821076","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d4b00e5-a48e-4083-9870-17522d56affd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d4b00e5-a48e-4083-9870-17522d56affd"}
```
