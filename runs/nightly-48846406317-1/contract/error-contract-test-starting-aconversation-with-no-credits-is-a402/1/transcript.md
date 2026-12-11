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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-a74eec2f-df50-4727-97e6-a362b1f04e7a` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-e8bd3415-f6d7-48cc-b5c1-740bd3967e6b` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-d3a915a1-91c9-4045-9fb3-ab6e92611b69` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-ea55c8ff-5882-475d-9a83-1c360ad69df3` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-469b465c-3257-4edd-ac0f-adabe2d46940` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-c1854616-03f4-476d-a88b-59c75e13feb9` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-2a2212de-10ff-4387-a65c-754db9e871f8` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-a6eae794-90c9-43cd-a01e-896fb3730927` |
| 9 | `GET /v1/credits/balance` | 200 | 25 | `qa-e0651bc4-9cc0-4268-9c7b-d1fcedb88bdd` |
| 10 | `POST /v1/conversations` | 402 | 12 | `qa-eb8ba97a-ae3e-480a-99a6-603508d20258` |
| 11 | `GET /v1/credits/ledger` | 200 | 19 | `qa-2633e34f-4fdf-4dbd-b2ab-9cc178e2b6d8` |
| 12 | `POST /v1/auth/token` | 200 | 23 | `qa-a671006a-ef8d-425e-a427-625ab59fc012` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-16da187e-fa4b-4cfd-8a43-3c3c8feca71a` |
| 14 | `POST /v1/auth/token` | 401 | 13 | `qa-316cdf13-2a6c-4d3c-aaa8-5a6d211e883b` |
| 15 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-be5aa524-de22-47e3-a121-713ae8d84e74` |
| 16 | `POST /v1/auth/token` | 401 | 8 | `qa-50628c98-8b4f-4579-8e8f-f6c4714da845` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a74eec2f-df50-4727-97e6-a362b1f04e7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a74eec2f-df50-4727-97e6-a362b1f04e7a
Content-Type: application/json

--- request body ---
{"handle":"qa-6b7ab89422be","displayName":"QA 6b7ab89422be","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a74eec2f-df50-4727-97e6-a362b1f04e7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Location: /v1/accounts/qa-6b7ab89422be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c69c9c8-239f-4a70-b7c6-8f05b59c3491","handle":"qa-6b7ab89422be","displayName":"QA 6b7ab89422be","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.286505770Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e8bd3415-f6d7-48cc-b5c1-740bd3967e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8bd3415-f6d7-48cc-b5c1-740bd3967e6b
Content-Type: application/json

--- request body ---
{"handle":"qa-634ce47423a0","displayName":"QA 634ce47423a0","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8bd3415-f6d7-48cc-b5c1-740bd3967e6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Location: /v1/accounts/qa-634ce47423a0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ae8c805-20ee-4bad-91b6-28e4b996307a","handle":"qa-634ce47423a0","displayName":"QA 634ce47423a0","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.359596531Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d3a915a1-91c9-4045-9fb3-ab6e92611b69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3a915a1-91c9-4045-9fb3-ab6e92611b69
Content-Type: application/json

--- request body ---
{"handle":"qa-6b7ab89422be","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3a915a1-91c9-4045-9fb3-ab6e92611b69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c69c9c8-239f-4a70-b7c6-8f05b59c3491"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ea55c8ff-5882-475d-9a83-1c360ad69df3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea55c8ff-5882-475d-9a83-1c360ad69df3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-634ce47423a0","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea55c8ff-5882-475d-9a83-1c360ad69df3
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
Location: /v1/conversations/cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b","subject":"Error contract","status":"open","region":"eu","participants":["qa-6b7ab89422be","qa-634ce47423a0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.457284187Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b/messages
correlation: qa-469b465c-3257-4edd-ac0f-adabe2d46940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-469b465c-3257-4edd-ac0f-adabe2d46940
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-469b465c-3257-4edd-ac0f-adabe2d46940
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

{"id":"msg_6d4837db-454d-449f-9caf-013ddade4a34","conversationId":"cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b","sender":"qa-6b7ab89422be","body":"2","createdAt":"2026-12-11T18:22:18.505377103Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b/messages
correlation: qa-c1854616-03f4-476d-a88b-59c75e13feb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1854616-03f4-476d-a88b-59c75e13feb9
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1854616-03f4-476d-a88b-59c75e13feb9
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

{"id":"msg_8b83f3ff-fb41-4178-b64d-20c5da229413","conversationId":"cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b","sender":"qa-6b7ab89422be","body":"3","createdAt":"2026-12-11T18:22:18.546518074Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b/messages
correlation: qa-2a2212de-10ff-4387-a65c-754db9e871f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a2212de-10ff-4387-a65c-754db9e871f8
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a2212de-10ff-4387-a65c-754db9e871f8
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

{"id":"msg_0e810e61-cc99-4457-99fb-1778b2631245","conversationId":"cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b","sender":"qa-6b7ab89422be","body":"4","createdAt":"2026-12-11T18:22:18.581389402Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b/messages
correlation: qa-a6eae794-90c9-43cd-a01e-896fb3730927

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6eae794-90c9-43cd-a01e-896fb3730927
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6eae794-90c9-43cd-a01e-896fb3730927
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

{"id":"msg_13bede06-8b1f-44e2-aaa1-30f73e42cb3e","conversationId":"cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b","sender":"qa-6b7ab89422be","body":"5","createdAt":"2026-12-11T18:22:18.621818635Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-e0651bc4-9cc0-4268-9c7b-d1fcedb88bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0651bc4-9cc0-4268-9c7b-d1fcedb88bdd
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0651bc4-9cc0-4268-9c7b-d1fcedb88bdd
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

{"balance":0,"currency":"credits","accountId":"acc_0c69c9c8-239f-4a70-b7c6-8f05b59c3491"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-eb8ba97a-ae3e-480a-99a6-603508d20258

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb8ba97a-ae3e-480a-99a6-603508d20258
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-634ce47423a0","subject":"One more","message":"Hi"}

--- response: 402 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb8ba97a-ae3e-480a-99a6-603508d20258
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-eb8ba97a-ae3e-480a-99a6-603508d20258"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-2633e34f-4fdf-4dbd-b2ab-9cc178e2b6d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2633e34f-4fdf-4dbd-b2ab-9cc178e2b6d8
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2633e34f-4fdf-4dbd-b2ab-9cc178e2b6d8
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

{"items":[{"id":"led_71259eab-33ee-4b92-8c90-19c6e90074f9","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-11T18:22:18.286519560Z"},{"id":"led_33952517-0a59-45f6-9cff-b78a3a7efef5","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_6cbe43ed-e202-49c1-b7bf-d50428862f1b","createdAt":"2026-12-11T18:22:18.457271878Z"},{"id":"led_b8ee20e3-5e33-4123-abca-41493bf58ada","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_6d4837db-454d-449f-9caf-013ddade4a34","createdAt":"2026-12-11T18:22:18.505363733Z"},{"id":"led_da146b51-3dad-40b1-a10b-5d0f927099d9","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_8b83f3ff-fb41-4178-b64d-20c5da229413","createdAt":"2026-12-11T18:22:18.546509441Z"},{"id":"led_563c2365-bcc8-4bc4-bf15-e27ba2fce880","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_0e810e61-cc99-4457-99fb-1778b2631245","createdAt":"2026-12-11T18:22:18.581366518Z"},{"id":"led_b8f1000d-c41c-4865-9ec2-f62cc076fa3e","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_13bede06-8b1f-44e2-aaa1-30f73e42cb3e","createdAt":"2026-12-11T18:22:18.621804564Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-a671006a-ef8d-425e-a427-625ab59fc012

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a671006a-ef8d-425e-a427-625ab59fc012
Content-Type: application/json

--- request body ---
{"handle":"qa-634ce47423a0","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a671006a-ef8d-425e-a427-625ab59fc012
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ae8c805-20ee-4bad-91b6-28e4b996307a"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16da187e-fa4b-4cfd-8a43-3c3c8feca71a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16da187e-fa4b-4cfd-8a43-3c3c8feca71a
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16da187e-fa4b-4cfd-8a43-3c3c8feca71a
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
correlation: qa-316cdf13-2a6c-4d3c-aaa8-5a6d211e883b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-316cdf13-2a6c-4d3c-aaa8-5a6d211e883b
Content-Type: application/json

--- request body ---
{"handle":"qa-634ce47423a0","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-316cdf13-2a6c-4d3c-aaa8-5a6d211e883b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-316cdf13-2a6c-4d3c-aaa8-5a6d211e883b"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be5aa524-de22-47e3-a121-713ae8d84e74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be5aa524-de22-47e3-a121-713ae8d84e74
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be5aa524-de22-47e3-a121-713ae8d84e74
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
correlation: qa-50628c98-8b4f-4579-8e8f-f6c4714da845

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50628c98-8b4f-4579-8e8f-f6c4714da845
Content-Type: application/json

--- request body ---
{"handle":"qa-6b7ab89422be","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50628c98-8b4f-4579-8e8f-f6c4714da845
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-50628c98-8b4f-4579-8e8f-f6c4714da845"}
```
