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
| 1 | `POST /v1/accounts` | 201 | 384 | `qa-da85f995-cb67-448d-8bc8-93b4b7c007ad` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-66c8327c-2780-447f-a6e4-88f810c02620` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-b7bbf54e-d8b8-447e-bd84-bd9340c7334d` |
| 4 | `POST /v1/conversations` | 201 | 45 | `qa-ce92ae8f-80b8-46bd-8713-9ad736bce9d0` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 34 | `qa-0d8ef145-d54b-4a02-9d82-5d4d68bf4475` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-bf221abb-4c10-4a6d-be57-1e90e9f769e0` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-fa560752-fcf3-4b4f-925b-224262bf6984` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-2ebde3a8-d7c3-4d53-b3aa-ab1179510501` |
| 9 | `GET /v1/credits/balance` | 200 | 22 | `qa-2ceff8ea-bab0-4bb9-a70e-bb58c5e5fda9` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 23 | `qa-2db2a60e-8b06-4f4e-a54a-5b918ac6e353` |
| 11 | `GET /v1/credits/ledger` | 200 | 15 | `qa-3205639d-72ef-497b-914d-99dbbed1a8cb` |
| 12 | `POST /v1/auth/token` | 200 | 15 | `qa-6b5c2e82-57e2-409f-9bf4-f8efaef1c6b1` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-870f63b8-0201-48c6-a9e3-a92970856d15` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-5abdb9d1-d8ed-4724-9b58-c80c4c015c00` |
| 15 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-93c6fa29-caa8-4c05-96c5-08cb5aaa661f` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-6c2a6d65-ff0c-41a4-b294-4cff86e054c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-da85f995-cb67-448d-8bc8-93b4b7c007ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da85f995-cb67-448d-8bc8-93b4b7c007ad
Content-Type: application/json

--- request body ---
{"handle":"qa-f6cb8ddd446c","displayName":"QA f6cb8ddd446c","password":"****","region":"eu"}

--- response: 201 in 384 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-da85f995-cb67-448d-8bc8-93b4b7c007ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-f6cb8ddd446c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e2fbe44-0d96-43d3-8043-5784b0d580d2","handle":"qa-f6cb8ddd446c","displayName":"QA f6cb8ddd446c","region":"eu","role":"user","createdAt":"2026-12-26T08:47:58.675420140Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-66c8327c-2780-447f-a6e4-88f810c02620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66c8327c-2780-447f-a6e4-88f810c02620
Content-Type: application/json

--- request body ---
{"handle":"qa-fb05f0a7965f","displayName":"QA fb05f0a7965f","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-66c8327c-2780-447f-a6e4-88f810c02620
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-fb05f0a7965f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2385c32-cbf0-4a62-80c9-eb66b9b895b7","handle":"qa-fb05f0a7965f","displayName":"QA fb05f0a7965f","region":"eu","role":"user","createdAt":"2026-12-26T08:47:59.008747274Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b7bbf54e-d8b8-447e-bd84-bd9340c7334d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7bbf54e-d8b8-447e-bd84-bd9340c7334d
Content-Type: application/json

--- request body ---
{"handle":"qa-f6cb8ddd446c","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7bbf54e-d8b8-447e-bd84-bd9340c7334d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e2fbe44-0d96-43d3-8043-5784b0d580d2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ce92ae8f-80b8-46bd-8713-9ad736bce9d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce92ae8f-80b8-46bd-8713-9ad736bce9d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fb05f0a7965f","subject":"Many messages","message":"1"}

--- response: 201 in 45 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce92ae8f-80b8-46bd-8713-9ad736bce9d0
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
Location: /v1/conversations/cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2","subject":"Many messages","status":"open","region":"eu","participants":["qa-f6cb8ddd446c","qa-fb05f0a7965f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:59.117015264Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2/messages
correlation: qa-0d8ef145-d54b-4a02-9d82-5d4d68bf4475

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d8ef145-d54b-4a02-9d82-5d4d68bf4475
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d8ef145-d54b-4a02-9d82-5d4d68bf4475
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

{"id":"msg_459a89a9-7882-4e72-b3c8-e549ee205595","conversationId":"cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2","sender":"qa-f6cb8ddd446c","body":"2","createdAt":"2026-12-26T08:47:59.244645723Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2/messages
correlation: qa-bf221abb-4c10-4a6d-be57-1e90e9f769e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf221abb-4c10-4a6d-be57-1e90e9f769e0
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf221abb-4c10-4a6d-be57-1e90e9f769e0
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

{"id":"msg_d764b6b9-4a50-413b-8f9b-40fde2f55d3e","conversationId":"cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2","sender":"qa-f6cb8ddd446c","body":"3","createdAt":"2026-12-26T08:47:59.273741518Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2/messages
correlation: qa-fa560752-fcf3-4b4f-925b-224262bf6984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa560752-fcf3-4b4f-925b-224262bf6984
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa560752-fcf3-4b4f-925b-224262bf6984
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

{"id":"msg_e2c69f5a-2948-426e-aef4-073909edea34","conversationId":"cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2","sender":"qa-f6cb8ddd446c","body":"4","createdAt":"2026-12-26T08:47:59.290558361Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2/messages
correlation: qa-2ebde3a8-d7c3-4d53-b3aa-ab1179510501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ebde3a8-d7c3-4d53-b3aa-ab1179510501
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ebde3a8-d7c3-4d53-b3aa-ab1179510501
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

{"id":"msg_e5e109f6-3374-4e1d-971f-88b4b7dbc5b2","conversationId":"cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2","sender":"qa-f6cb8ddd446c","body":"5","createdAt":"2026-12-26T08:47:59.306390985Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-2ceff8ea-bab0-4bb9-a70e-bb58c5e5fda9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ceff8ea-bab0-4bb9-a70e-bb58c5e5fda9
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ceff8ea-bab0-4bb9-a70e-bb58c5e5fda9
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

{"balance":0,"currency":"credits","accountId":"acc_6e2fbe44-0d96-43d3-8043-5784b0d580d2"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2/messages
correlation: qa-2db2a60e-8b06-4f4e-a54a-5b918ac6e353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2db2a60e-8b06-4f4e-a54a-5b918ac6e353
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2db2a60e-8b06-4f4e-a54a-5b918ac6e353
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2/messages","correlationId":"qa-2db2a60e-8b06-4f4e-a54a-5b918ac6e353"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3205639d-72ef-497b-914d-99dbbed1a8cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3205639d-72ef-497b-914d-99dbbed1a8cb
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-3205639d-72ef-497b-914d-99dbbed1a8cb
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

{"items":[{"id":"led_fba83fae-cc01-4180-ab01-86ecd0c87f12","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-26T08:47:58.675446981Z"},{"id":"led_6881b727-38e0-4b41-9f3a-056c1f9e8eaf","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_ed3772ce-559e-4128-bc7e-f4f543454ce2","createdAt":"2026-12-26T08:47:59.116547569Z"},{"id":"led_54c56673-89c7-4afd-876a-2cffededdeb0","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_459a89a9-7882-4e72-b3c8-e549ee205595","createdAt":"2026-12-26T08:47:59.244621909Z"},{"id":"led_851e8840-68d7-4189-90be-72fe02e93a22","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_d764b6b9-4a50-413b-8f9b-40fde2f55d3e","createdAt":"2026-12-26T08:47:59.273731409Z"},{"id":"led_27d9ea89-2a7e-4fad-a3e8-58cd2dacd894","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_e2c69f5a-2948-426e-aef4-073909edea34","createdAt":"2026-12-26T08:47:59.290540438Z"},{"id":"led_284f9f0e-c5a1-4ef9-9e95-13364ce66287","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_e5e109f6-3374-4e1d-971f-88b4b7dbc5b2","createdAt":"2026-12-26T08:47:59.306370785Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-6b5c2e82-57e2-409f-9bf4-f8efaef1c6b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b5c2e82-57e2-409f-9bf4-f8efaef1c6b1
Content-Type: application/json

--- request body ---
{"handle":"qa-fb05f0a7965f","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b5c2e82-57e2-409f-9bf4-f8efaef1c6b1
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2385c32-cbf0-4a62-80c9-eb66b9b895b7"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-870f63b8-0201-48c6-a9e3-a92970856d15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-870f63b8-0201-48c6-a9e3-a92970856d15
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-870f63b8-0201-48c6-a9e3-a92970856d15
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
correlation: qa-5abdb9d1-d8ed-4724-9b58-c80c4c015c00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5abdb9d1-d8ed-4724-9b58-c80c4c015c00
Content-Type: application/json

--- request body ---
{"handle":"qa-fb05f0a7965f","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5abdb9d1-d8ed-4724-9b58-c80c4c015c00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5abdb9d1-d8ed-4724-9b58-c80c4c015c00"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-93c6fa29-caa8-4c05-96c5-08cb5aaa661f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93c6fa29-caa8-4c05-96c5-08cb5aaa661f
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-93c6fa29-caa8-4c05-96c5-08cb5aaa661f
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
correlation: qa-6c2a6d65-ff0c-41a4-b294-4cff86e054c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c2a6d65-ff0c-41a4-b294-4cff86e054c0
Content-Type: application/json

--- request body ---
{"handle":"qa-f6cb8ddd446c","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c2a6d65-ff0c-41a4-b294-4cff86e054c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c2a6d65-ff0c-41a4-b294-4cff86e054c0"}
```
