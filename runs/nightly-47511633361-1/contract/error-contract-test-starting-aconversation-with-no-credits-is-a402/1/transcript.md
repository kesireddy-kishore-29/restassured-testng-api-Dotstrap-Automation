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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-56945e83-39ba-443b-b3b8-3ab5edb45a48` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-06483fd1-c3ad-463f-956e-2569d6ce5bbd` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-6c357da8-6d8d-49b5-9b73-cca32419bd66` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-c4b5d675-e01b-4b0b-8f73-2a7bdd19ed7f` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 33 | `qa-bf15fb00-f66a-47af-9cb9-98c6314a90a5` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-e9adeac8-c553-4269-9360-37a9d2f68a56` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-92e8f2d5-db55-4901-a345-46133c3f44c6` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 25 | `qa-0dc1af55-af47-45e7-88bf-f542b3018239` |
| 9 | `GET /v1/credits/balance` | 200 | 32 | `qa-9807b0d4-76bb-4415-9557-34315da52208` |
| 10 | `POST /v1/conversations` | 402 | 26 | `qa-d4a688c8-d9e6-427d-842d-2c992eda5759` |
| 11 | `GET /v1/credits/ledger` | 200 | 16 | `qa-c8a19261-8be1-4853-96cf-4a3267cdd6e0` |
| 12 | `POST /v1/auth/token` | 200 | 23 | `qa-bb9477cb-1abe-4b3d-8ed4-f1e020f28609` |
| 13 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-75ad8ee8-fc21-4773-91f5-59f369a3854c` |
| 14 | `POST /v1/auth/token` | 401 | 10 | `qa-8c9accb5-ffda-45db-907d-fc075d7a224f` |
| 15 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-0a0b5b60-0793-4dc2-9eb7-2eab467dfb74` |
| 16 | `POST /v1/auth/token` | 401 | 8 | `qa-d25e8ee5-1750-43c9-a960-11bd2d268abb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-56945e83-39ba-443b-b3b8-3ab5edb45a48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56945e83-39ba-443b-b3b8-3ab5edb45a48
Content-Type: application/json

--- request body ---
{"handle":"qa-ff6574452f47","displayName":"QA ff6574452f47","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-56945e83-39ba-443b-b3b8-3ab5edb45a48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Location: /v1/accounts/qa-ff6574452f47
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7ab54bb9-ace9-45bb-9675-cdcba80199b4","handle":"qa-ff6574452f47","displayName":"QA ff6574452f47","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.141249041Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-06483fd1-c3ad-463f-956e-2569d6ce5bbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06483fd1-c3ad-463f-956e-2569d6ce5bbd
Content-Type: application/json

--- request body ---
{"handle":"qa-3c02bea770ae","displayName":"QA 3c02bea770ae","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-06483fd1-c3ad-463f-956e-2569d6ce5bbd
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
Location: /v1/accounts/qa-3c02bea770ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a50ce39a-5232-4c45-8618-15b69de83df3","handle":"qa-3c02bea770ae","displayName":"QA 3c02bea770ae","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.188869938Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6c357da8-6d8d-49b5-9b73-cca32419bd66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c357da8-6d8d-49b5-9b73-cca32419bd66
Content-Type: application/json

--- request body ---
{"handle":"qa-ff6574452f47","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c357da8-6d8d-49b5-9b73-cca32419bd66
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ab54bb9-ace9-45bb-9675-cdcba80199b4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c4b5d675-e01b-4b0b-8f73-2a7bdd19ed7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4b5d675-e01b-4b0b-8f73-2a7bdd19ed7f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3c02bea770ae","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4b5d675-e01b-4b0b-8f73-2a7bdd19ed7f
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
Location: /v1/conversations/cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db","subject":"Error contract","status":"open","region":"eu","participants":["qa-ff6574452f47","qa-3c02bea770ae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.249073785Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db/messages
correlation: qa-bf15fb00-f66a-47af-9cb9-98c6314a90a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf15fb00-f66a-47af-9cb9-98c6314a90a5
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf15fb00-f66a-47af-9cb9-98c6314a90a5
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

{"id":"msg_6c12bd83-29cc-4d1f-a3fa-909fbef5b046","conversationId":"cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db","sender":"qa-ff6574452f47","body":"2","createdAt":"2026-12-05T10:53:50.309722193Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db/messages
correlation: qa-e9adeac8-c553-4269-9360-37a9d2f68a56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9adeac8-c553-4269-9360-37a9d2f68a56
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9adeac8-c553-4269-9360-37a9d2f68a56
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

{"id":"msg_63f73fae-c160-422d-8c84-0659ef8bb224","conversationId":"cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db","sender":"qa-ff6574452f47","body":"3","createdAt":"2026-12-05T10:53:50.341196571Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db/messages
correlation: qa-92e8f2d5-db55-4901-a345-46133c3f44c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92e8f2d5-db55-4901-a345-46133c3f44c6
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-92e8f2d5-db55-4901-a345-46133c3f44c6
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

{"id":"msg_034231e7-520a-4878-9104-1c126f306efe","conversationId":"cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db","sender":"qa-ff6574452f47","body":"4","createdAt":"2026-12-05T10:53:50.371146659Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db/messages
correlation: qa-0dc1af55-af47-45e7-88bf-f542b3018239

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dc1af55-af47-45e7-88bf-f542b3018239
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dc1af55-af47-45e7-88bf-f542b3018239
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

{"id":"msg_80ca803f-69d3-4409-a2cc-8f2d79af787e","conversationId":"cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db","sender":"qa-ff6574452f47","body":"5","createdAt":"2026-12-05T10:53:50.424230993Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-9807b0d4-76bb-4415-9557-34315da52208

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9807b0d4-76bb-4415-9557-34315da52208
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-9807b0d4-76bb-4415-9557-34315da52208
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

{"balance":0,"currency":"credits","accountId":"acc_7ab54bb9-ace9-45bb-9675-cdcba80199b4"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-d4a688c8-d9e6-427d-842d-2c992eda5759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4a688c8-d9e6-427d-842d-2c992eda5759
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3c02bea770ae","subject":"One more","message":"Hi"}

--- response: 402 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4a688c8-d9e6-427d-842d-2c992eda5759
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-d4a688c8-d9e6-427d-842d-2c992eda5759"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-c8a19261-8be1-4853-96cf-4a3267cdd6e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8a19261-8be1-4853-96cf-4a3267cdd6e0
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8a19261-8be1-4853-96cf-4a3267cdd6e0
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

{"items":[{"id":"led_77cb2586-806b-422e-83a2-939247c5e61a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-05T10:53:50.141259477Z"},{"id":"led_c13748d3-caad-458d-9fd7-fb817f5d30a4","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_f16bf5c9-249a-4bf4-9089-2a7737b798db","createdAt":"2026-12-05T10:53:50.249061086Z"},{"id":"led_ed92b071-2f47-4f42-847f-d78bf845225d","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_6c12bd83-29cc-4d1f-a3fa-909fbef5b046","createdAt":"2026-12-05T10:53:50.309714341Z"},{"id":"led_2ac671fc-dd70-45df-b4bc-7b685152aa17","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_63f73fae-c160-422d-8c84-0659ef8bb224","createdAt":"2026-12-05T10:53:50.341183481Z"},{"id":"led_0f655725-81b1-44cc-8efa-d5ef2159c022","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_034231e7-520a-4878-9104-1c126f306efe","createdAt":"2026-12-05T10:53:50.371131727Z"},{"id":"led_7cf837c5-9435-4666-9f9a-be4def05bae2","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_80ca803f-69d3-4409-a2cc-8f2d79af787e","createdAt":"2026-12-05T10:53:50.424220607Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-bb9477cb-1abe-4b3d-8ed4-f1e020f28609

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb9477cb-1abe-4b3d-8ed4-f1e020f28609
Content-Type: application/json

--- request body ---
{"handle":"qa-3c02bea770ae","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb9477cb-1abe-4b3d-8ed4-f1e020f28609
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a50ce39a-5232-4c45-8618-15b69de83df3"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75ad8ee8-fc21-4773-91f5-59f369a3854c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75ad8ee8-fc21-4773-91f5-59f369a3854c
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75ad8ee8-fc21-4773-91f5-59f369a3854c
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
correlation: qa-8c9accb5-ffda-45db-907d-fc075d7a224f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c9accb5-ffda-45db-907d-fc075d7a224f
Content-Type: application/json

--- request body ---
{"handle":"qa-3c02bea770ae","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c9accb5-ffda-45db-907d-fc075d7a224f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8c9accb5-ffda-45db-907d-fc075d7a224f"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a0b5b60-0793-4dc2-9eb7-2eab467dfb74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a0b5b60-0793-4dc2-9eb7-2eab467dfb74
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a0b5b60-0793-4dc2-9eb7-2eab467dfb74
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
correlation: qa-d25e8ee5-1750-43c9-a960-11bd2d268abb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d25e8ee5-1750-43c9-a960-11bd2d268abb
Content-Type: application/json

--- request body ---
{"handle":"qa-ff6574452f47","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d25e8ee5-1750-43c9-a960-11bd2d268abb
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d25e8ee5-1750-43c9-a960-11bd2d268abb"}
```
