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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-4b399b3f-64f8-4ad7-b3c4-2a4a44fcab5e` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-b4ad0509-7efe-4cc8-bd2e-fc12d549e77e` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-8a487941-bbc5-40cb-98e2-857d8c3a0e4e` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-8e2bc09d-1a94-4ac9-921d-47fd2e95f20d` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-c57478b0-7031-4fea-990e-91a8d90efd4b` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-d3d92292-02f3-40a0-a334-04cb741291e7` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-e9a501f0-c3a7-4171-beec-697b1c54af9f` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 32 | `qa-794f1f84-3858-45b5-a92b-34d15a689ac9` |
| 9 | `GET /v1/credits/balance` | 200 | 26 | `qa-e50ad243-c7c2-41d9-b849-d9750cadba3c` |
| 10 | `POST /v1/conversations` | 402 | 38 | `qa-e75f441e-129f-42a1-a20c-4186a871a84b` |
| 11 | `GET /v1/credits/ledger` | 200 | 20 | `qa-97b9d0ec-0c2e-4e5a-912a-31db8b68664c` |
| 12 | `POST /v1/auth/token` | 200 | 28 | `qa-d37d415a-a5b4-4819-b97d-29b4a3bc5eb3` |
| 13 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-a573901a-df51-4031-9350-6fdcb731f105` |
| 14 | `POST /v1/auth/token` | 401 | 20 | `qa-a616222e-8b96-49d0-bdca-a36475cfbd1d` |
| 15 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-b40ac2bf-4314-421b-ac2a-84227d8e6338` |
| 16 | `POST /v1/auth/token` | 401 | 20 | `qa-a4566c15-cfc5-41ca-a24b-bf1ab9aec44a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4b399b3f-64f8-4ad7-b3c4-2a4a44fcab5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b399b3f-64f8-4ad7-b3c4-2a4a44fcab5e
Content-Type: application/json

--- request body ---
{"handle":"qa-ee68635fbbe6","displayName":"QA ee68635fbbe6","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b399b3f-64f8-4ad7-b3c4-2a4a44fcab5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Location: /v1/accounts/qa-ee68635fbbe6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_581d71fc-03a0-4b60-abff-3e31a592c14e","handle":"qa-ee68635fbbe6","displayName":"QA ee68635fbbe6","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.917234469Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b4ad0509-7efe-4cc8-bd2e-fc12d549e77e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ad0509-7efe-4cc8-bd2e-fc12d549e77e
Content-Type: application/json

--- request body ---
{"handle":"qa-0b5843c01d3e","displayName":"QA 0b5843c01d3e","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4ad0509-7efe-4cc8-bd2e-fc12d549e77e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Location: /v1/accounts/qa-0b5843c01d3e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cbc1f0c1-40f1-498f-9cf6-480739fc559b","handle":"qa-0b5843c01d3e","displayName":"QA 0b5843c01d3e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.978350964Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8a487941-bbc5-40cb-98e2-857d8c3a0e4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a487941-bbc5-40cb-98e2-857d8c3a0e4e
Content-Type: application/json

--- request body ---
{"handle":"qa-ee68635fbbe6","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a487941-bbc5-40cb-98e2-857d8c3a0e4e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_581d71fc-03a0-4b60-abff-3e31a592c14e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8e2bc09d-1a94-4ac9-921d-47fd2e95f20d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e2bc09d-1a94-4ac9-921d-47fd2e95f20d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0b5843c01d3e","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e2bc09d-1a94-4ac9-921d-47fd2e95f20d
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
Location: /v1/conversations/cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90","subject":"Error contract","status":"open","region":"eu","participants":["qa-ee68635fbbe6","qa-0b5843c01d3e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.049914526Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90/messages
correlation: qa-c57478b0-7031-4fea-990e-91a8d90efd4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c57478b0-7031-4fea-990e-91a8d90efd4b
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c57478b0-7031-4fea-990e-91a8d90efd4b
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

{"id":"msg_14089de6-13ec-4c20-b09c-9194875f674d","conversationId":"cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90","sender":"qa-ee68635fbbe6","body":"2","createdAt":"2026-12-13T16:11:41.091207787Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90/messages
correlation: qa-d3d92292-02f3-40a0-a334-04cb741291e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3d92292-02f3-40a0-a334-04cb741291e7
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3d92292-02f3-40a0-a334-04cb741291e7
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

{"id":"msg_11954c9e-a978-435f-94f7-0f70b1e12f29","conversationId":"cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90","sender":"qa-ee68635fbbe6","body":"3","createdAt":"2026-12-13T16:11:41.118506581Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90/messages
correlation: qa-e9a501f0-c3a7-4171-beec-697b1c54af9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9a501f0-c3a7-4171-beec-697b1c54af9f
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9a501f0-c3a7-4171-beec-697b1c54af9f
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

{"id":"msg_088de101-df44-4bb9-ad50-ee07ebeb2021","conversationId":"cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90","sender":"qa-ee68635fbbe6","body":"4","createdAt":"2026-12-13T16:11:41.146294125Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90/messages
correlation: qa-794f1f84-3858-45b5-a92b-34d15a689ac9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-794f1f84-3858-45b5-a92b-34d15a689ac9
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-794f1f84-3858-45b5-a92b-34d15a689ac9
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

{"id":"msg_794c01b2-071e-4965-9cb9-6a308cd77599","conversationId":"cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90","sender":"qa-ee68635fbbe6","body":"5","createdAt":"2026-12-13T16:11:41.193185851Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-e50ad243-c7c2-41d9-b849-d9750cadba3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e50ad243-c7c2-41d9-b849-d9750cadba3c
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e50ad243-c7c2-41d9-b849-d9750cadba3c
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

{"balance":0,"currency":"credits","accountId":"acc_581d71fc-03a0-4b60-abff-3e31a592c14e"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-e75f441e-129f-42a1-a20c-4186a871a84b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e75f441e-129f-42a1-a20c-4186a871a84b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0b5843c01d3e","subject":"One more","message":"Hi"}

--- response: 402 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e75f441e-129f-42a1-a20c-4186a871a84b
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-e75f441e-129f-42a1-a20c-4186a871a84b"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-97b9d0ec-0c2e-4e5a-912a-31db8b68664c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97b9d0ec-0c2e-4e5a-912a-31db8b68664c
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-97b9d0ec-0c2e-4e5a-912a-31db8b68664c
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

{"items":[{"id":"led_ad97c5b9-039b-4e3c-b9c3-69706ef3b9b8","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-13T16:11:40.917246682Z"},{"id":"led_7303a7a4-ed1b-4c8c-8379-472456af8fef","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_e1359d7a-7e4a-4d37-bda8-8f1db5f03f90","createdAt":"2026-12-13T16:11:41.049901311Z"},{"id":"led_15899368-c2eb-4870-99a3-e503a2ab5009","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_14089de6-13ec-4c20-b09c-9194875f674d","createdAt":"2026-12-13T16:11:41.091176738Z"},{"id":"led_c579c38b-7b6c-487c-a53c-f3f331f77fd0","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_11954c9e-a978-435f-94f7-0f70b1e12f29","createdAt":"2026-12-13T16:11:41.118494388Z"},{"id":"led_f410671a-0f13-4c1a-a5c9-1d28cc26d9a2","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_088de101-df44-4bb9-ad50-ee07ebeb2021","createdAt":"2026-12-13T16:11:41.146285890Z"},{"id":"led_7d869e8f-86f4-4451-97ee-e1ba9c6dbde4","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_794c01b2-071e-4965-9cb9-6a308cd77599","createdAt":"2026-12-13T16:11:41.193170892Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-d37d415a-a5b4-4819-b97d-29b4a3bc5eb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d37d415a-a5b4-4819-b97d-29b4a3bc5eb3
Content-Type: application/json

--- request body ---
{"handle":"qa-0b5843c01d3e","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d37d415a-a5b4-4819-b97d-29b4a3bc5eb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cbc1f0c1-40f1-498f-9cf6-480739fc559b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a573901a-df51-4031-9350-6fdcb731f105

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a573901a-df51-4031-9350-6fdcb731f105
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a573901a-df51-4031-9350-6fdcb731f105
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
correlation: qa-a616222e-8b96-49d0-bdca-a36475cfbd1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a616222e-8b96-49d0-bdca-a36475cfbd1d
Content-Type: application/json

--- request body ---
{"handle":"qa-0b5843c01d3e","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a616222e-8b96-49d0-bdca-a36475cfbd1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a616222e-8b96-49d0-bdca-a36475cfbd1d"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b40ac2bf-4314-421b-ac2a-84227d8e6338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b40ac2bf-4314-421b-ac2a-84227d8e6338
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b40ac2bf-4314-421b-ac2a-84227d8e6338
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
correlation: qa-a4566c15-cfc5-41ca-a24b-bf1ab9aec44a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4566c15-cfc5-41ca-a24b-bf1ab9aec44a
Content-Type: application/json

--- request body ---
{"handle":"qa-ee68635fbbe6","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4566c15-cfc5-41ca-a24b-bf1ab9aec44a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a4566c15-cfc5-41ca-a24b-bf1ab9aec44a"}
```
