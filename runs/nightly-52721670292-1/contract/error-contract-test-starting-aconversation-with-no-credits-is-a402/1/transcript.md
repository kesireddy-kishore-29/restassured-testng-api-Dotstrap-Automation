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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-61248a58-8b45-4fc4-a5ea-bc7e78ff4636` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-0b1b1b9c-a1ba-46a7-a142-b2db41c97de2` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-b1e69919-0a9b-4938-8d06-04827c69a2f8` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-0122e796-25bd-42db-8213-dc5c0b92ee11` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-703879b9-b07d-43d1-b4ec-1cc184ccdf6e` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-fb4e964c-84f4-4f49-b1d1-6003d2734701` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-052a2378-79e3-4755-af5e-0ecd62a6acdb` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-b14f51c6-5f1b-4cbe-a6eb-8fc9b14525d1` |
| 9 | `GET /v1/credits/balance` | 200 | 22 | `qa-c888ecf7-cf7e-4ca7-a808-c1e933c07d46` |
| 10 | `POST /v1/conversations` | 402 | 19 | `qa-8fd54faa-05e6-4da0-a205-69efb411a34b` |
| 11 | `GET /v1/credits/ledger` | 200 | 25 | `qa-d47d3b41-9f35-4ee7-a611-26ce6060fc01` |
| 12 | `POST /v1/auth/token` | 200 | 15 | `qa-96c5cba4-553b-4374-8c6e-610a73b404f4` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-556262ce-e810-4e24-bf94-287bcbe6b7ff` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-804bade9-2edc-4e67-9653-f8d0dc0d8f0e` |
| 15 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-31d3a7eb-6fcc-4413-8a8e-f45f36f1b293` |
| 16 | `POST /v1/auth/token` | 401 | 12 | `qa-03093d1d-e668-40c1-b3e1-7f4546082c1d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-61248a58-8b45-4fc4-a5ea-bc7e78ff4636

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61248a58-8b45-4fc4-a5ea-bc7e78ff4636
Content-Type: application/json

--- request body ---
{"handle":"qa-8883791a1d29","displayName":"QA 8883791a1d29","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-61248a58-8b45-4fc4-a5ea-bc7e78ff4636
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Location: /v1/accounts/qa-8883791a1d29
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d31f4375-63de-491e-b2e1-b84105db4d01","handle":"qa-8883791a1d29","displayName":"QA 8883791a1d29","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.760532006Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0b1b1b9c-a1ba-46a7-a142-b2db41c97de2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b1b1b9c-a1ba-46a7-a142-b2db41c97de2
Content-Type: application/json

--- request body ---
{"handle":"qa-518f7c0e2603","displayName":"QA 518f7c0e2603","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b1b1b9c-a1ba-46a7-a142-b2db41c97de2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Location: /v1/accounts/qa-518f7c0e2603
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81b7b8d1-7bd3-4506-9e9d-5b46cd690540","handle":"qa-518f7c0e2603","displayName":"QA 518f7c0e2603","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.808172454Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b1e69919-0a9b-4938-8d06-04827c69a2f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1e69919-0a9b-4938-8d06-04827c69a2f8
Content-Type: application/json

--- request body ---
{"handle":"qa-8883791a1d29","password":"****"}

--- response: 200 in 50 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1e69919-0a9b-4938-8d06-04827c69a2f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d31f4375-63de-491e-b2e1-b84105db4d01"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0122e796-25bd-42db-8213-dc5c0b92ee11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0122e796-25bd-42db-8213-dc5c0b92ee11
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-518f7c0e2603","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0122e796-25bd-42db-8213-dc5c0b92ee11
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
Location: /v1/conversations/cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6","subject":"Error contract","status":"open","region":"eu","participants":["qa-8883791a1d29","qa-518f7c0e2603"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.908833277Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6/messages
correlation: qa-703879b9-b07d-43d1-b4ec-1cc184ccdf6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-703879b9-b07d-43d1-b4ec-1cc184ccdf6e
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-703879b9-b07d-43d1-b4ec-1cc184ccdf6e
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

{"id":"msg_387540bd-6fce-4839-ad7e-aa820d463998","conversationId":"cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6","sender":"qa-8883791a1d29","body":"2","createdAt":"2026-12-30T09:31:18.948775713Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6/messages
correlation: qa-fb4e964c-84f4-4f49-b1d1-6003d2734701

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb4e964c-84f4-4f49-b1d1-6003d2734701
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb4e964c-84f4-4f49-b1d1-6003d2734701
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

{"id":"msg_c32b64e5-e01a-4f41-89e8-3b057b94d653","conversationId":"cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6","sender":"qa-8883791a1d29","body":"3","createdAt":"2026-12-30T09:31:18.988762446Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6/messages
correlation: qa-052a2378-79e3-4755-af5e-0ecd62a6acdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-052a2378-79e3-4755-af5e-0ecd62a6acdb
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-052a2378-79e3-4755-af5e-0ecd62a6acdb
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

{"id":"msg_f886a1c9-4c9f-4da6-9f7b-b36aa99f8bec","conversationId":"cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6","sender":"qa-8883791a1d29","body":"4","createdAt":"2026-12-30T09:31:19.018297991Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6/messages
correlation: qa-b14f51c6-5f1b-4cbe-a6eb-8fc9b14525d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b14f51c6-5f1b-4cbe-a6eb-8fc9b14525d1
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b14f51c6-5f1b-4cbe-a6eb-8fc9b14525d1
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

{"id":"msg_13017426-ec4b-42b6-85cb-c262f971ecca","conversationId":"cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6","sender":"qa-8883791a1d29","body":"5","createdAt":"2026-12-30T09:31:19.039566144Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-c888ecf7-cf7e-4ca7-a808-c1e933c07d46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c888ecf7-cf7e-4ca7-a808-c1e933c07d46
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c888ecf7-cf7e-4ca7-a808-c1e933c07d46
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

{"balance":0,"currency":"credits","accountId":"acc_d31f4375-63de-491e-b2e1-b84105db4d01"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-8fd54faa-05e6-4da0-a205-69efb411a34b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fd54faa-05e6-4da0-a205-69efb411a34b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-518f7c0e2603","subject":"One more","message":"Hi"}

--- response: 402 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fd54faa-05e6-4da0-a205-69efb411a34b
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-8fd54faa-05e6-4da0-a205-69efb411a34b"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d47d3b41-9f35-4ee7-a611-26ce6060fc01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d47d3b41-9f35-4ee7-a611-26ce6060fc01
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d47d3b41-9f35-4ee7-a611-26ce6060fc01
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

{"items":[{"id":"led_8c199f97-b1b6-478e-b8cd-7b6f51b14327","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-30T09:31:18.760539497Z"},{"id":"led_ab6e115a-e0c1-4204-a95c-77b45684508a","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_1c8e7856-2e7b-47ab-b51e-066b8c6356a6","createdAt":"2026-12-30T09:31:18.908821439Z"},{"id":"led_b5b4e787-2f23-4adc-a426-559fbe0ef8dd","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_387540bd-6fce-4839-ad7e-aa820d463998","createdAt":"2026-12-30T09:31:18.948767601Z"},{"id":"led_ce331d71-2158-4a48-b52c-017bd23b41b2","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_c32b64e5-e01a-4f41-89e8-3b057b94d653","createdAt":"2026-12-30T09:31:18.988757178Z"},{"id":"led_9ef79caa-0468-4db4-ae92-f83b74b7a6b8","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_f886a1c9-4c9f-4da6-9f7b-b36aa99f8bec","createdAt":"2026-12-30T09:31:19.018293043Z"},{"id":"led_91c0054e-0314-4fe9-a0eb-ede5a5a72b44","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_13017426-ec4b-42b6-85cb-c262f971ecca","createdAt":"2026-12-30T09:31:19.039560616Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-96c5cba4-553b-4374-8c6e-610a73b404f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c5cba4-553b-4374-8c6e-610a73b404f4
Content-Type: application/json

--- request body ---
{"handle":"qa-518f7c0e2603","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-96c5cba4-553b-4374-8c6e-610a73b404f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81b7b8d1-7bd3-4506-9e9d-5b46cd690540"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-556262ce-e810-4e24-bf94-287bcbe6b7ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-556262ce-e810-4e24-bf94-287bcbe6b7ff
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-556262ce-e810-4e24-bf94-287bcbe6b7ff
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
correlation: qa-804bade9-2edc-4e67-9653-f8d0dc0d8f0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-804bade9-2edc-4e67-9653-f8d0dc0d8f0e
Content-Type: application/json

--- request body ---
{"handle":"qa-518f7c0e2603","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-804bade9-2edc-4e67-9653-f8d0dc0d8f0e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-804bade9-2edc-4e67-9653-f8d0dc0d8f0e"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-31d3a7eb-6fcc-4413-8a8e-f45f36f1b293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31d3a7eb-6fcc-4413-8a8e-f45f36f1b293
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-31d3a7eb-6fcc-4413-8a8e-f45f36f1b293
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
correlation: qa-03093d1d-e668-40c1-b3e1-7f4546082c1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03093d1d-e668-40c1-b3e1-7f4546082c1d
Content-Type: application/json

--- request body ---
{"handle":"qa-8883791a1d29","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03093d1d-e668-40c1-b3e1-7f4546082c1d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03093d1d-e668-40c1-b3e1-7f4546082c1d"}
```
