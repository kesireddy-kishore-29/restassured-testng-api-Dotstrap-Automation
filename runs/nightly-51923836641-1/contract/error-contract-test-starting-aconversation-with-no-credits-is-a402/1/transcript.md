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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-2bf52fa4-6c36-4d78-9167-284e6a7e4acc` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-8b82be0a-743b-443f-acae-64dfd81c5ecc` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-1d938a81-9de0-4cbc-a2e6-04137fa26b9d` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-9eb5a6ff-5d84-4de3-956b-0853734bd81d` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 36 | `qa-fe0eaef5-f8ac-464f-91f8-0bf55bc318bc` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-ff28c43c-e051-4a4c-ada8-80f22366bcb4` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-33adc4f7-c88c-487e-807f-440df7364ceb` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-ec3297fd-3c91-4ef1-82c6-893bc55c31c1` |
| 9 | `GET /v1/credits/balance` | 200 | 29 | `qa-c063040b-9e44-4fcb-8225-68c871289d78` |
| 10 | `POST /v1/conversations` | 402 | 12 | `qa-2b281093-0254-46af-88d5-cbadaad50cd3` |
| 11 | `GET /v1/credits/ledger` | 200 | 32 | `qa-18b39ac9-7c87-416a-8c38-031b9bad09d9` |
| 12 | `POST /v1/auth/token` | 200 | 17 | `qa-21e231e8-8841-42b1-b7ac-30ad3e194471` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-52013747-a259-4347-8b22-c3a91dd97095` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-a468843c-5c01-43fc-ad29-5222691554df` |
| 15 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-042abb76-c4ec-406b-ab42-ca460f6d746e` |
| 16 | `POST /v1/auth/token` | 401 | 24 | `qa-354108b2-a01a-4771-b59f-6bd0083e5573` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2bf52fa4-6c36-4d78-9167-284e6a7e4acc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bf52fa4-6c36-4d78-9167-284e6a7e4acc
Content-Type: application/json

--- request body ---
{"handle":"qa-acd1e61e25ba","displayName":"QA acd1e61e25ba","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bf52fa4-6c36-4d78-9167-284e6a7e4acc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Location: /v1/accounts/qa-acd1e61e25ba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_879ebe53-aead-45bd-a54b-007d9754ecba","handle":"qa-acd1e61e25ba","displayName":"QA acd1e61e25ba","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.707523805Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8b82be0a-743b-443f-acae-64dfd81c5ecc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b82be0a-743b-443f-acae-64dfd81c5ecc
Content-Type: application/json

--- request body ---
{"handle":"qa-f41ef0ea2ae7","displayName":"QA f41ef0ea2ae7","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b82be0a-743b-443f-acae-64dfd81c5ecc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Location: /v1/accounts/qa-f41ef0ea2ae7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98107c8a-dfb2-4424-9f69-58a1d4304853","handle":"qa-f41ef0ea2ae7","displayName":"QA f41ef0ea2ae7","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.761819263Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1d938a81-9de0-4cbc-a2e6-04137fa26b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d938a81-9de0-4cbc-a2e6-04137fa26b9d
Content-Type: application/json

--- request body ---
{"handle":"qa-acd1e61e25ba","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d938a81-9de0-4cbc-a2e6-04137fa26b9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_879ebe53-aead-45bd-a54b-007d9754ecba"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9eb5a6ff-5d84-4de3-956b-0853734bd81d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9eb5a6ff-5d84-4de3-956b-0853734bd81d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f41ef0ea2ae7","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9eb5a6ff-5d84-4de3-956b-0853734bd81d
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
Location: /v1/conversations/cnv_9ff44d81-53cf-423f-9141-946701dcfbc1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9ff44d81-53cf-423f-9141-946701dcfbc1","subject":"Error contract","status":"open","region":"eu","participants":["qa-acd1e61e25ba","qa-f41ef0ea2ae7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.854295781Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9ff44d81-53cf-423f-9141-946701dcfbc1/messages
correlation: qa-fe0eaef5-f8ac-464f-91f8-0bf55bc318bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe0eaef5-f8ac-464f-91f8-0bf55bc318bc
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe0eaef5-f8ac-464f-91f8-0bf55bc318bc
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

{"id":"msg_d9284287-4ba3-459a-838f-a7579bc81928","conversationId":"cnv_9ff44d81-53cf-423f-9141-946701dcfbc1","sender":"qa-acd1e61e25ba","body":"2","createdAt":"2026-12-26T08:47:55.904451170Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_9ff44d81-53cf-423f-9141-946701dcfbc1/messages
correlation: qa-ff28c43c-e051-4a4c-ada8-80f22366bcb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff28c43c-e051-4a4c-ada8-80f22366bcb4
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff28c43c-e051-4a4c-ada8-80f22366bcb4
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

{"id":"msg_d1c2cfb9-3eed-4671-a5a4-f13b6817b3e5","conversationId":"cnv_9ff44d81-53cf-423f-9141-946701dcfbc1","sender":"qa-acd1e61e25ba","body":"3","createdAt":"2026-12-26T08:47:55.968606097Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_9ff44d81-53cf-423f-9141-946701dcfbc1/messages
correlation: qa-33adc4f7-c88c-487e-807f-440df7364ceb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33adc4f7-c88c-487e-807f-440df7364ceb
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-33adc4f7-c88c-487e-807f-440df7364ceb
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

{"id":"msg_a084a07a-54f1-4c6d-b4f6-917c981ac269","conversationId":"cnv_9ff44d81-53cf-423f-9141-946701dcfbc1","sender":"qa-acd1e61e25ba","body":"4","createdAt":"2026-12-26T08:47:56.007140021Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_9ff44d81-53cf-423f-9141-946701dcfbc1/messages
correlation: qa-ec3297fd-3c91-4ef1-82c6-893bc55c31c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec3297fd-3c91-4ef1-82c6-893bc55c31c1
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec3297fd-3c91-4ef1-82c6-893bc55c31c1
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

{"id":"msg_b01f8db3-bf3e-4896-8b92-244cf5ce7555","conversationId":"cnv_9ff44d81-53cf-423f-9141-946701dcfbc1","sender":"qa-acd1e61e25ba","body":"5","createdAt":"2026-12-26T08:47:56.043184092Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-c063040b-9e44-4fcb-8225-68c871289d78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c063040b-9e44-4fcb-8225-68c871289d78
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c063040b-9e44-4fcb-8225-68c871289d78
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

{"balance":0,"currency":"credits","accountId":"acc_879ebe53-aead-45bd-a54b-007d9754ecba"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-2b281093-0254-46af-88d5-cbadaad50cd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b281093-0254-46af-88d5-cbadaad50cd3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f41ef0ea2ae7","subject":"One more","message":"Hi"}

--- response: 402 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b281093-0254-46af-88d5-cbadaad50cd3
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-2b281093-0254-46af-88d5-cbadaad50cd3"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-18b39ac9-7c87-416a-8c38-031b9bad09d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18b39ac9-7c87-416a-8c38-031b9bad09d9
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-18b39ac9-7c87-416a-8c38-031b9bad09d9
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

{"items":[{"id":"led_db8db3f2-613e-4c19-9bdd-24a62f3c09a1","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-26T08:47:55.707535051Z"},{"id":"led_ef6117fd-613a-42f4-a144-3539974b5025","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_9ff44d81-53cf-423f-9141-946701dcfbc1","createdAt":"2026-12-26T08:47:55.854272447Z"},{"id":"led_3f642dde-c36b-458c-b5ac-26e690457174","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_d9284287-4ba3-459a-838f-a7579bc81928","createdAt":"2026-12-26T08:47:55.904438361Z"},{"id":"led_a267610d-273d-4628-8280-903f8ef2f1f3","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_d1c2cfb9-3eed-4671-a5a4-f13b6817b3e5","createdAt":"2026-12-26T08:47:55.968596062Z"},{"id":"led_d0ace90e-7da3-4215-a9c2-ea5eb0de5923","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_a084a07a-54f1-4c6d-b4f6-917c981ac269","createdAt":"2026-12-26T08:47:56.007132029Z"},{"id":"led_e030962f-9c10-468b-8260-7f52c023cc5e","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_b01f8db3-bf3e-4896-8b92-244cf5ce7555","createdAt":"2026-12-26T08:47:56.043175139Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-21e231e8-8841-42b1-b7ac-30ad3e194471

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21e231e8-8841-42b1-b7ac-30ad3e194471
Content-Type: application/json

--- request body ---
{"handle":"qa-f41ef0ea2ae7","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-21e231e8-8841-42b1-b7ac-30ad3e194471
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98107c8a-dfb2-4424-9f69-58a1d4304853"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52013747-a259-4347-8b22-c3a91dd97095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52013747-a259-4347-8b22-c3a91dd97095
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52013747-a259-4347-8b22-c3a91dd97095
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
correlation: qa-a468843c-5c01-43fc-ad29-5222691554df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a468843c-5c01-43fc-ad29-5222691554df
Content-Type: application/json

--- request body ---
{"handle":"qa-f41ef0ea2ae7","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a468843c-5c01-43fc-ad29-5222691554df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a468843c-5c01-43fc-ad29-5222691554df"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-042abb76-c4ec-406b-ab42-ca460f6d746e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-042abb76-c4ec-406b-ab42-ca460f6d746e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-042abb76-c4ec-406b-ab42-ca460f6d746e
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
correlation: qa-354108b2-a01a-4771-b59f-6bd0083e5573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-354108b2-a01a-4771-b59f-6bd0083e5573
Content-Type: application/json

--- request body ---
{"handle":"qa-acd1e61e25ba","password":"****"}

--- response: 401 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-354108b2-a01a-4771-b59f-6bd0083e5573
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-354108b2-a01a-4771-b59f-6bd0083e5573"}
```
