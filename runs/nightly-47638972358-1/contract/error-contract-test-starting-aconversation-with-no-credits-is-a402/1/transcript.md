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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-558edc71-cc8f-4020-910c-54f993afacdd` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-e83590f4-ea31-40d5-bc9d-202c508b462c` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-ae47ba73-ea45-4363-8e7e-a2f465ebdb51` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-3699d2ff-c8b4-4845-82a2-a0248a3724d3` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-e3f065e2-c8ac-46a3-ac90-39fd098bb340` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-a0c0f1b5-1d9b-43c5-bb28-80c3967ebc77` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-9d72e97d-0244-4db7-9aac-d7057c84ff96` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-018f90e9-6675-4ccd-9e72-560e40ea8570` |
| 9 | `GET /v1/credits/balance` | 200 | 12 | `qa-10d8687c-6d5d-4765-b4f4-6961c11f5cb4` |
| 10 | `POST /v1/conversations` | 402 | 11 | `qa-452b4288-b922-4a84-aa03-a5a918689c5e` |
| 11 | `GET /v1/credits/ledger` | 200 | 11 | `qa-b2bb0853-f06f-432a-b037-5c111b38cf33` |
| 12 | `POST /v1/auth/token` | 200 | 17 | `qa-ed1a6d03-5717-44ea-b9dc-5d37e71e2ab6` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-8a5b7708-bbf0-4511-91c1-e044858ee407` |
| 14 | `POST /v1/auth/token` | 401 | 15 | `qa-93453a1f-944e-4620-9148-cefbde0a6145` |
| 15 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e9488657-bcad-48ff-836a-f933c3a27555` |
| 16 | `POST /v1/auth/token` | 401 | 14 | `qa-35384234-f514-49f8-abee-9a69ae98b17b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-558edc71-cc8f-4020-910c-54f993afacdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-558edc71-cc8f-4020-910c-54f993afacdd
Content-Type: application/json

--- request body ---
{"handle":"qa-c4b518af34d7","displayName":"QA c4b518af34d7","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-558edc71-cc8f-4020-910c-54f993afacdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Location: /v1/accounts/qa-c4b518af34d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9edbe187-975d-4673-80a5-41e2fb07e9b1","handle":"qa-c4b518af34d7","displayName":"QA c4b518af34d7","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.894398251Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e83590f4-ea31-40d5-bc9d-202c508b462c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e83590f4-ea31-40d5-bc9d-202c508b462c
Content-Type: application/json

--- request body ---
{"handle":"qa-6c181c83ffbd","displayName":"QA 6c181c83ffbd","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-e83590f4-ea31-40d5-bc9d-202c508b462c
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
Location: /v1/accounts/qa-6c181c83ffbd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e35912c4-c53f-4f49-8f75-8bbe85108185","handle":"qa-6c181c83ffbd","displayName":"QA 6c181c83ffbd","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.949887452Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ae47ba73-ea45-4363-8e7e-a2f465ebdb51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae47ba73-ea45-4363-8e7e-a2f465ebdb51
Content-Type: application/json

--- request body ---
{"handle":"qa-c4b518af34d7","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae47ba73-ea45-4363-8e7e-a2f465ebdb51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9edbe187-975d-4673-80a5-41e2fb07e9b1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3699d2ff-c8b4-4845-82a2-a0248a3724d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3699d2ff-c8b4-4845-82a2-a0248a3724d3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6c181c83ffbd","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-3699d2ff-c8b4-4845-82a2-a0248a3724d3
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
Location: /v1/conversations/cnv_26f35b1e-e781-487a-b164-c31f2dd15b33
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_26f35b1e-e781-487a-b164-c31f2dd15b33","subject":"Error contract","status":"open","region":"eu","participants":["qa-c4b518af34d7","qa-6c181c83ffbd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.011035607Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_26f35b1e-e781-487a-b164-c31f2dd15b33/messages
correlation: qa-e3f065e2-c8ac-46a3-ac90-39fd098bb340

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3f065e2-c8ac-46a3-ac90-39fd098bb340
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3f065e2-c8ac-46a3-ac90-39fd098bb340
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

{"id":"msg_fdc69745-6be3-448e-9f99-986a0ecb0246","conversationId":"cnv_26f35b1e-e781-487a-b164-c31f2dd15b33","sender":"qa-c4b518af34d7","body":"2","createdAt":"2026-12-06T10:33:03.040451851Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_26f35b1e-e781-487a-b164-c31f2dd15b33/messages
correlation: qa-a0c0f1b5-1d9b-43c5-bb28-80c3967ebc77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0c0f1b5-1d9b-43c5-bb28-80c3967ebc77
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0c0f1b5-1d9b-43c5-bb28-80c3967ebc77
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

{"id":"msg_783b930c-6e70-4c27-8a84-601afe722abd","conversationId":"cnv_26f35b1e-e781-487a-b164-c31f2dd15b33","sender":"qa-c4b518af34d7","body":"3","createdAt":"2026-12-06T10:33:03.071751473Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_26f35b1e-e781-487a-b164-c31f2dd15b33/messages
correlation: qa-9d72e97d-0244-4db7-9aac-d7057c84ff96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d72e97d-0244-4db7-9aac-d7057c84ff96
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d72e97d-0244-4db7-9aac-d7057c84ff96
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

{"id":"msg_f86ab44a-d22b-4559-ae2a-61da617f4c1a","conversationId":"cnv_26f35b1e-e781-487a-b164-c31f2dd15b33","sender":"qa-c4b518af34d7","body":"4","createdAt":"2026-12-06T10:33:03.103184771Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_26f35b1e-e781-487a-b164-c31f2dd15b33/messages
correlation: qa-018f90e9-6675-4ccd-9e72-560e40ea8570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-018f90e9-6675-4ccd-9e72-560e40ea8570
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-018f90e9-6675-4ccd-9e72-560e40ea8570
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

{"id":"msg_da3e5ab8-0378-4cba-bae5-57e5f2065a88","conversationId":"cnv_26f35b1e-e781-487a-b164-c31f2dd15b33","sender":"qa-c4b518af34d7","body":"5","createdAt":"2026-12-06T10:33:03.123255893Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-10d8687c-6d5d-4765-b4f4-6961c11f5cb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d8687c-6d5d-4765-b4f4-6961c11f5cb4
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-10d8687c-6d5d-4765-b4f4-6961c11f5cb4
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

{"balance":0,"currency":"credits","accountId":"acc_9edbe187-975d-4673-80a5-41e2fb07e9b1"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-452b4288-b922-4a84-aa03-a5a918689c5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-452b4288-b922-4a84-aa03-a5a918689c5e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6c181c83ffbd","subject":"One more","message":"Hi"}

--- response: 402 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-452b4288-b922-4a84-aa03-a5a918689c5e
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-452b4288-b922-4a84-aa03-a5a918689c5e"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b2bb0853-f06f-432a-b037-5c111b38cf33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2bb0853-f06f-432a-b037-5c111b38cf33
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2bb0853-f06f-432a-b037-5c111b38cf33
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

{"items":[{"id":"led_bad6c7c9-daa6-4c3d-81f0-0f4def0d3440","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-06T10:33:02.894407242Z"},{"id":"led_7346b120-ca0b-4bdf-a7b5-8d7083d595b0","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_26f35b1e-e781-487a-b164-c31f2dd15b33","createdAt":"2026-12-06T10:33:03.011027373Z"},{"id":"led_7e5fb1b8-0fd4-4813-87b3-9dd2506c223a","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_fdc69745-6be3-448e-9f99-986a0ecb0246","createdAt":"2026-12-06T10:33:03.040440519Z"},{"id":"led_e4c951f9-5998-4396-91ec-c62f4627d832","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_783b930c-6e70-4c27-8a84-601afe722abd","createdAt":"2026-12-06T10:33:03.071740501Z"},{"id":"led_c5e28dd9-8f05-4b83-852c-1b508e8be412","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_f86ab44a-d22b-4559-ae2a-61da617f4c1a","createdAt":"2026-12-06T10:33:03.103177779Z"},{"id":"led_d94e9379-345e-4a8a-94a8-be79325a080d","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_da3e5ab8-0378-4cba-bae5-57e5f2065a88","createdAt":"2026-12-06T10:33:03.123244155Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-ed1a6d03-5717-44ea-b9dc-5d37e71e2ab6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed1a6d03-5717-44ea-b9dc-5d37e71e2ab6
Content-Type: application/json

--- request body ---
{"handle":"qa-6c181c83ffbd","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed1a6d03-5717-44ea-b9dc-5d37e71e2ab6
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e35912c4-c53f-4f49-8f75-8bbe85108185"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8a5b7708-bbf0-4511-91c1-e044858ee407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a5b7708-bbf0-4511-91c1-e044858ee407
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8a5b7708-bbf0-4511-91c1-e044858ee407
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
correlation: qa-93453a1f-944e-4620-9148-cefbde0a6145

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93453a1f-944e-4620-9148-cefbde0a6145
Content-Type: application/json

--- request body ---
{"handle":"qa-6c181c83ffbd","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93453a1f-944e-4620-9148-cefbde0a6145
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-93453a1f-944e-4620-9148-cefbde0a6145"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e9488657-bcad-48ff-836a-f933c3a27555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9488657-bcad-48ff-836a-f933c3a27555
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e9488657-bcad-48ff-836a-f933c3a27555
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
correlation: qa-35384234-f514-49f8-abee-9a69ae98b17b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35384234-f514-49f8-abee-9a69ae98b17b
Content-Type: application/json

--- request body ---
{"handle":"qa-c4b518af34d7","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35384234-f514-49f8-abee-9a69ae98b17b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-35384234-f514-49f8-abee-9a69ae98b17b"}
```
