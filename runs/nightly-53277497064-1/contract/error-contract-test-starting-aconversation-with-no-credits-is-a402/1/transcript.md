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
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-e155d5d4-c94c-4778-bdcb-88d4ba05e790` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-92cacb2e-8140-42ad-8cdf-55d1792dcbab` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-d56e9418-90b2-46c0-993e-b85a66d87b74` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-98d8286e-c426-4eac-b3cb-303307fe55bc` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-2343a3b1-9e4f-4c63-b39e-6a0a3c6d51fa` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-52f25ab6-068d-47f6-896c-4c189d990364` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 34 | `qa-f4fc74f2-d22b-4425-901e-8c65fd33ca68` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-921d319f-bc8e-423b-b52c-17425aae1782` |
| 9 | `GET /v1/credits/balance` | 200 | 23 | `qa-156f1199-3dc8-4987-8e94-2535a8fb6bdc` |
| 10 | `POST /v1/conversations` | 402 | 22 | `qa-c859e7ac-bb8c-4079-80c6-ec4626373371` |
| 11 | `GET /v1/credits/ledger` | 200 | 25 | `qa-8cc48c56-cf00-4b26-84d7-f0115954e173` |
| 12 | `POST /v1/auth/token` | 200 | 12 | `qa-759b1e32-856e-4d23-9751-1bb3743252e5` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a337413a-0873-4856-9e69-e4af4aa7078e` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-e483fb75-3fcf-46de-b1cd-0c64e080a8c8` |
| 15 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-fd67b694-7fcf-4c04-b4c8-32d6dff76467` |
| 16 | `POST /v1/auth/token` | 401 | 4 | `qa-f2b57b0b-5273-49e1-96bf-e5b24e4db7ac` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e155d5d4-c94c-4778-bdcb-88d4ba05e790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e155d5d4-c94c-4778-bdcb-88d4ba05e790
Content-Type: application/json

--- request body ---
{"handle":"qa-7470e93d59e4","displayName":"QA 7470e93d59e4","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e155d5d4-c94c-4778-bdcb-88d4ba05e790
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Location: /v1/accounts/qa-7470e93d59e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd3d318d-cd20-4de0-a4fb-e01f38d21b10","handle":"qa-7470e93d59e4","displayName":"QA 7470e93d59e4","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.100313484Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-92cacb2e-8140-42ad-8cdf-55d1792dcbab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92cacb2e-8140-42ad-8cdf-55d1792dcbab
Content-Type: application/json

--- request body ---
{"handle":"qa-2b4c3e5c992c","displayName":"QA 2b4c3e5c992c","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-92cacb2e-8140-42ad-8cdf-55d1792dcbab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Location: /v1/accounts/qa-2b4c3e5c992c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa604925-dfd2-4dba-9438-dde3f836a704","handle":"qa-2b4c3e5c992c","displayName":"QA 2b4c3e5c992c","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.133241274Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d56e9418-90b2-46c0-993e-b85a66d87b74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d56e9418-90b2-46c0-993e-b85a66d87b74
Content-Type: application/json

--- request body ---
{"handle":"qa-7470e93d59e4","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d56e9418-90b2-46c0-993e-b85a66d87b74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd3d318d-cd20-4de0-a4fb-e01f38d21b10"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-98d8286e-c426-4eac-b3cb-303307fe55bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98d8286e-c426-4eac-b3cb-303307fe55bc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2b4c3e5c992c","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-98d8286e-c426-4eac-b3cb-303307fe55bc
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
Location: /v1/conversations/cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3","subject":"Error contract","status":"open","region":"eu","participants":["qa-7470e93d59e4","qa-2b4c3e5c992c"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.219981827Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3/messages
correlation: qa-2343a3b1-9e4f-4c63-b39e-6a0a3c6d51fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2343a3b1-9e4f-4c63-b39e-6a0a3c6d51fa
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-2343a3b1-9e4f-4c63-b39e-6a0a3c6d51fa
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

{"id":"msg_dbd2590f-8e45-441a-a9b3-c7e8c52a092e","conversationId":"cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3","sender":"qa-7470e93d59e4","body":"2","createdAt":"2027-01-02T09:20:01.239204726Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3/messages
correlation: qa-52f25ab6-068d-47f6-896c-4c189d990364

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52f25ab6-068d-47f6-896c-4c189d990364
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-52f25ab6-068d-47f6-896c-4c189d990364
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

{"id":"msg_9ccffb70-393e-4d35-8512-7ce300138857","conversationId":"cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3","sender":"qa-7470e93d59e4","body":"3","createdAt":"2027-01-02T09:20:01.273399633Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3/messages
correlation: qa-f4fc74f2-d22b-4425-901e-8c65fd33ca68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4fc74f2-d22b-4425-901e-8c65fd33ca68
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 34 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4fc74f2-d22b-4425-901e-8c65fd33ca68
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

{"id":"msg_37ed7e31-2df6-4919-827a-ae074b6ad19d","conversationId":"cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3","sender":"qa-7470e93d59e4","body":"4","createdAt":"2027-01-02T09:20:01.312650966Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3/messages
correlation: qa-921d319f-bc8e-423b-b52c-17425aae1782

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-921d319f-bc8e-423b-b52c-17425aae1782
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-921d319f-bc8e-423b-b52c-17425aae1782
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

{"id":"msg_c4a29ab3-bb5f-4d50-aa37-67a96e271a42","conversationId":"cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3","sender":"qa-7470e93d59e4","body":"5","createdAt":"2027-01-02T09:20:01.345077520Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-156f1199-3dc8-4987-8e94-2535a8fb6bdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-156f1199-3dc8-4987-8e94-2535a8fb6bdc
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-156f1199-3dc8-4987-8e94-2535a8fb6bdc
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

{"balance":0,"currency":"credits","accountId":"acc_fd3d318d-cd20-4de0-a4fb-e01f38d21b10"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-c859e7ac-bb8c-4079-80c6-ec4626373371

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c859e7ac-bb8c-4079-80c6-ec4626373371
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2b4c3e5c992c","subject":"One more","message":"Hi"}

--- response: 402 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c859e7ac-bb8c-4079-80c6-ec4626373371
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-c859e7ac-bb8c-4079-80c6-ec4626373371"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8cc48c56-cf00-4b26-84d7-f0115954e173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cc48c56-cf00-4b26-84d7-f0115954e173
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cc48c56-cf00-4b26-84d7-f0115954e173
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

{"items":[{"id":"led_091d3819-31da-45e8-8c38-393d2b44b97a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-02T09:20:01.100325358Z"},{"id":"led_5307897d-d715-43d4-b8ce-ecf985d7f153","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_efd5840c-72c7-4cc9-8e3a-53029b59b2d3","createdAt":"2027-01-02T09:20:01.219965871Z"},{"id":"led_afa8b85d-f0ac-4a67-9c59-1e351fda0dec","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_dbd2590f-8e45-441a-a9b3-c7e8c52a092e","createdAt":"2027-01-02T09:20:01.239196207Z"},{"id":"led_8c0b6355-1933-401d-9c0b-c8d20770a107","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_9ccffb70-393e-4d35-8512-7ce300138857","createdAt":"2027-01-02T09:20:01.273388500Z"},{"id":"led_f3410a48-4ef2-4dc8-b265-59113bf6ef1b","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_37ed7e31-2df6-4919-827a-ae074b6ad19d","createdAt":"2027-01-02T09:20:01.312645830Z"},{"id":"led_3bad175b-575f-475b-a3d6-a2fa3b53061b","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_c4a29ab3-bb5f-4d50-aa37-67a96e271a42","createdAt":"2027-01-02T09:20:01.345065688Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-759b1e32-856e-4d23-9751-1bb3743252e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-759b1e32-856e-4d23-9751-1bb3743252e5
Content-Type: application/json

--- request body ---
{"handle":"qa-2b4c3e5c992c","password":"****"}

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-759b1e32-856e-4d23-9751-1bb3743252e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa604925-dfd2-4dba-9438-dde3f836a704"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a337413a-0873-4856-9e69-e4af4aa7078e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a337413a-0873-4856-9e69-e4af4aa7078e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a337413a-0873-4856-9e69-e4af4aa7078e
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
correlation: qa-e483fb75-3fcf-46de-b1cd-0c64e080a8c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e483fb75-3fcf-46de-b1cd-0c64e080a8c8
Content-Type: application/json

--- request body ---
{"handle":"qa-2b4c3e5c992c","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e483fb75-3fcf-46de-b1cd-0c64e080a8c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e483fb75-3fcf-46de-b1cd-0c64e080a8c8"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd67b694-7fcf-4c04-b4c8-32d6dff76467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd67b694-7fcf-4c04-b4c8-32d6dff76467
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd67b694-7fcf-4c04-b4c8-32d6dff76467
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
correlation: qa-f2b57b0b-5273-49e1-96bf-e5b24e4db7ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2b57b0b-5273-49e1-96bf-e5b24e4db7ac
Content-Type: application/json

--- request body ---
{"handle":"qa-7470e93d59e4","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2b57b0b-5273-49e1-96bf-e5b24e4db7ac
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2b57b0b-5273-49e1-96bf-e5b24e4db7ac"}
```
