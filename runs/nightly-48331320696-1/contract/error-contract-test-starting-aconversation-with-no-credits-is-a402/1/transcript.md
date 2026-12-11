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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-a9cf5687-2976-481f-afd9-3a671cf9965d` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-4fddc123-e90d-4485-a4d1-1ed921cec7e2` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-42b7d33b-c1a8-4663-bc84-446b9e79f40d` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-e719e1d9-46f9-44e5-bee1-51038f0861c6` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-10d2678a-05d8-4194-a7bf-156b78632a77` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-a4d17673-fda0-4a5b-8233-00903644fad2` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-9d2f9b14-6d50-4623-9f18-c62d26386059` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-609e6f2a-0b81-4644-9469-1b7e9c606508` |
| 9 | `GET /v1/credits/balance` | 200 | 24 | `qa-20579548-9b7b-45d8-a735-3a34c9b8d298` |
| 10 | `POST /v1/conversations` | 402 | 6 | `qa-a90af756-e440-46a2-8735-3a64f05dff88` |
| 11 | `GET /v1/credits/ledger` | 200 | 6 | `qa-b93c1a68-97f1-479e-8989-3d8065b1740c` |
| 12 | `POST /v1/auth/token` | 200 | 6 | `qa-10a8c805-66ac-4820-b285-d0e9e682c8e0` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e259b883-22d3-447b-b3ae-6c258f7f4fec` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-e4894c93-4151-4a4e-8a86-8cd764eb0eb2` |
| 15 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-0afd9dd1-24f4-497f-b95f-5b2b04308704` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-d9e50e7b-4005-465d-925b-be2505f8e24c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a9cf5687-2976-481f-afd9-3a671cf9965d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9cf5687-2976-481f-afd9-3a671cf9965d
Content-Type: application/json

--- request body ---
{"handle":"qa-3e4d9303dba4","displayName":"QA 3e4d9303dba4","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9cf5687-2976-481f-afd9-3a671cf9965d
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
Location: /v1/accounts/qa-3e4d9303dba4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2532a878-2ef7-462b-a075-acd2ef6417cc","handle":"qa-3e4d9303dba4","displayName":"QA 3e4d9303dba4","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.848968159Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4fddc123-e90d-4485-a4d1-1ed921cec7e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fddc123-e90d-4485-a4d1-1ed921cec7e2
Content-Type: application/json

--- request body ---
{"handle":"qa-3b7f6118eb00","displayName":"QA 3b7f6118eb00","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fddc123-e90d-4485-a4d1-1ed921cec7e2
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
Location: /v1/accounts/qa-3b7f6118eb00
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fc4ef620-2d14-407b-ba25-4c6f7dc2b284","handle":"qa-3b7f6118eb00","displayName":"QA 3b7f6118eb00","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.901915818Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-42b7d33b-c1a8-4663-bc84-446b9e79f40d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42b7d33b-c1a8-4663-bc84-446b9e79f40d
Content-Type: application/json

--- request body ---
{"handle":"qa-3e4d9303dba4","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-42b7d33b-c1a8-4663-bc84-446b9e79f40d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2532a878-2ef7-462b-a075-acd2ef6417cc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e719e1d9-46f9-44e5-bee1-51038f0861c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e719e1d9-46f9-44e5-bee1-51038f0861c6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3b7f6118eb00","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e719e1d9-46f9-44e5-bee1-51038f0861c6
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
Location: /v1/conversations/cnv_9a8619bc-465d-4588-9766-01af89f27566
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9a8619bc-465d-4588-9766-01af89f27566","subject":"Error contract","status":"open","region":"eu","participants":["qa-3e4d9303dba4","qa-3b7f6118eb00"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.970649368Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9a8619bc-465d-4588-9766-01af89f27566/messages
correlation: qa-10d2678a-05d8-4194-a7bf-156b78632a77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d2678a-05d8-4194-a7bf-156b78632a77
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-10d2678a-05d8-4194-a7bf-156b78632a77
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

{"id":"msg_51288729-0e11-4fee-a65b-c3a98e3cf201","conversationId":"cnv_9a8619bc-465d-4588-9766-01af89f27566","sender":"qa-3e4d9303dba4","body":"2","createdAt":"2026-12-09T15:03:20.995870091Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_9a8619bc-465d-4588-9766-01af89f27566/messages
correlation: qa-a4d17673-fda0-4a5b-8233-00903644fad2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4d17673-fda0-4a5b-8233-00903644fad2
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4d17673-fda0-4a5b-8233-00903644fad2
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

{"id":"msg_9af73699-959e-4aaf-bfa1-7c2759665232","conversationId":"cnv_9a8619bc-465d-4588-9766-01af89f27566","sender":"qa-3e4d9303dba4","body":"3","createdAt":"2026-12-09T15:03:21.045396326Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_9a8619bc-465d-4588-9766-01af89f27566/messages
correlation: qa-9d2f9b14-6d50-4623-9f18-c62d26386059

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d2f9b14-6d50-4623-9f18-c62d26386059
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d2f9b14-6d50-4623-9f18-c62d26386059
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

{"id":"msg_d00a2902-dd2b-4b65-8464-dfe615aeb514","conversationId":"cnv_9a8619bc-465d-4588-9766-01af89f27566","sender":"qa-3e4d9303dba4","body":"4","createdAt":"2026-12-09T15:03:21.077382295Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_9a8619bc-465d-4588-9766-01af89f27566/messages
correlation: qa-609e6f2a-0b81-4644-9469-1b7e9c606508

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-609e6f2a-0b81-4644-9469-1b7e9c606508
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-609e6f2a-0b81-4644-9469-1b7e9c606508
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

{"id":"msg_b646682e-ee0f-44b5-920e-b8fbd4da8d41","conversationId":"cnv_9a8619bc-465d-4588-9766-01af89f27566","sender":"qa-3e4d9303dba4","body":"5","createdAt":"2026-12-09T15:03:21.095004166Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-20579548-9b7b-45d8-a735-3a34c9b8d298

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20579548-9b7b-45d8-a735-3a34c9b8d298
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-20579548-9b7b-45d8-a735-3a34c9b8d298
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

{"balance":0,"currency":"credits","accountId":"acc_2532a878-2ef7-462b-a075-acd2ef6417cc"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-a90af756-e440-46a2-8735-3a64f05dff88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90af756-e440-46a2-8735-3a64f05dff88
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3b7f6118eb00","subject":"One more","message":"Hi"}

--- response: 402 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a90af756-e440-46a2-8735-3a64f05dff88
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-a90af756-e440-46a2-8735-3a64f05dff88"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b93c1a68-97f1-479e-8989-3d8065b1740c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b93c1a68-97f1-479e-8989-3d8065b1740c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b93c1a68-97f1-479e-8989-3d8065b1740c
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

{"items":[{"id":"led_668ae114-8923-4b26-90d0-8210429d8559","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-09T15:03:20.848978119Z"},{"id":"led_bc012572-d45a-494f-889a-ac17933fd469","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_9a8619bc-465d-4588-9766-01af89f27566","createdAt":"2026-12-09T15:03:20.970639444Z"},{"id":"led_09e7daf1-2522-48da-a956-e51ad5bc99f2","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_51288729-0e11-4fee-a65b-c3a98e3cf201","createdAt":"2026-12-09T15:03:20.995819029Z"},{"id":"led_f3a4414d-8d48-405c-a7de-c112c26aa934","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_9af73699-959e-4aaf-bfa1-7c2759665232","createdAt":"2026-12-09T15:03:21.045388437Z"},{"id":"led_2443ed80-2a18-431d-95cf-b4889939225c","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_d00a2902-dd2b-4b65-8464-dfe615aeb514","createdAt":"2026-12-09T15:03:21.077376055Z"},{"id":"led_89dd4708-12b8-4be4-b237-8c77b6fc47a6","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_b646682e-ee0f-44b5-920e-b8fbd4da8d41","createdAt":"2026-12-09T15:03:21.094980247Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-10a8c805-66ac-4820-b285-d0e9e682c8e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10a8c805-66ac-4820-b285-d0e9e682c8e0
Content-Type: application/json

--- request body ---
{"handle":"qa-3b7f6118eb00","password":"****"}

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-10a8c805-66ac-4820-b285-d0e9e682c8e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc4ef620-2d14-407b-ba25-4c6f7dc2b284"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e259b883-22d3-447b-b3ae-6c258f7f4fec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e259b883-22d3-447b-b3ae-6c258f7f4fec
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e259b883-22d3-447b-b3ae-6c258f7f4fec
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
correlation: qa-e4894c93-4151-4a4e-8a86-8cd764eb0eb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4894c93-4151-4a4e-8a86-8cd764eb0eb2
Content-Type: application/json

--- request body ---
{"handle":"qa-3b7f6118eb00","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4894c93-4151-4a4e-8a86-8cd764eb0eb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4894c93-4151-4a4e-8a86-8cd764eb0eb2"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0afd9dd1-24f4-497f-b95f-5b2b04308704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0afd9dd1-24f4-497f-b95f-5b2b04308704
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0afd9dd1-24f4-497f-b95f-5b2b04308704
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
correlation: qa-d9e50e7b-4005-465d-925b-be2505f8e24c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9e50e7b-4005-465d-925b-be2505f8e24c
Content-Type: application/json

--- request body ---
{"handle":"qa-3e4d9303dba4","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d9e50e7b-4005-465d-925b-be2505f8e24c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d9e50e7b-4005-465d-925b-be2505f8e24c"}
```
