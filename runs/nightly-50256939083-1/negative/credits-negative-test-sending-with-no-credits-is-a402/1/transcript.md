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
| 1 | `POST /v1/accounts` | 201 | 345 | `qa-c60a119c-64aa-45c9-b996-2203e1137dd2` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-e95b57c7-7846-4464-a104-522a9b33863d` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-2b2caa4d-d5d8-4e6a-af05-bd11e1e6ad3e` |
| 4 | `POST /v1/conversations` | 201 | 50 | `qa-d53b544a-1dbe-4217-b6a9-2103a809b321` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 37 | `qa-b0ec8ba4-248f-4aab-ac37-3db1e4f417ec` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-c59c83ab-8a17-489a-9d72-886d74908add` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-9ccf556f-e563-4532-b0da-393b923080a3` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-6c14aae2-2c15-4b55-9c22-e78de01617d5` |
| 9 | `GET /v1/credits/balance` | 200 | 17 | `qa-e254e44c-f6bb-48f2-8e34-861a4909aabd` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 15 | `qa-2cd9d5f2-1638-4297-a55e-e666a54924ad` |
| 11 | `GET /v1/credits/ledger` | 200 | 30 | `qa-6e43f974-b4d1-4cc4-88e1-03e1783b79f8` |
| 12 | `POST /v1/auth/token` | 200 | 20 | `qa-f2481d99-2eab-4fb5-ad95-bc92ed79dd22` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-86a8c9e0-f26d-4cfd-9ac3-2917a1d3b3d5` |
| 14 | `POST /v1/auth/token` | 401 | 14 | `qa-1a373111-ce41-447b-b2cb-04b6a55566e5` |
| 15 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-c1eb22f0-38fa-4c9e-831e-b852bf59be86` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-c43f2034-a56c-44c9-9265-da03f45843d4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c60a119c-64aa-45c9-b996-2203e1137dd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c60a119c-64aa-45c9-b996-2203e1137dd2
Content-Type: application/json

--- request body ---
{"handle":"qa-384671ad5bde","displayName":"QA 384671ad5bde","password":"****","region":"eu"}

--- response: 201 in 345 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-c60a119c-64aa-45c9-b996-2203e1137dd2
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
Location: /v1/accounts/qa-384671ad5bde
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9d77db40-dc40-4330-9038-ff3f01fc7296","handle":"qa-384671ad5bde","displayName":"QA 384671ad5bde","region":"eu","role":"user","createdAt":"2026-12-18T08:27:59.314273666Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e95b57c7-7846-4464-a104-522a9b33863d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e95b57c7-7846-4464-a104-522a9b33863d
Content-Type: application/json

--- request body ---
{"handle":"qa-80a813383f92","displayName":"QA 80a813383f92","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-e95b57c7-7846-4464-a104-522a9b33863d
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
Location: /v1/accounts/qa-80a813383f92
X-Served-Region: eu
Content-Length: 181

{"id":"acc_571bc846-2dc7-4c4e-9896-25752a82630b","handle":"qa-80a813383f92","displayName":"QA 80a813383f92","region":"eu","role":"user","createdAt":"2026-12-18T08:27:59.688298595Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2b2caa4d-d5d8-4e6a-af05-bd11e1e6ad3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b2caa4d-d5d8-4e6a-af05-bd11e1e6ad3e
Content-Type: application/json

--- request body ---
{"handle":"qa-384671ad5bde","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b2caa4d-d5d8-4e6a-af05-bd11e1e6ad3e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9d77db40-dc40-4330-9038-ff3f01fc7296"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d53b544a-1dbe-4217-b6a9-2103a809b321

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d53b544a-1dbe-4217-b6a9-2103a809b321
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-80a813383f92","subject":"Many messages","message":"1"}

--- response: 201 in 50 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d53b544a-1dbe-4217-b6a9-2103a809b321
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
Location: /v1/conversations/cnv_ded31247-2637-4b4e-be01-9e2860f91528
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_ded31247-2637-4b4e-be01-9e2860f91528","subject":"Many messages","status":"open","region":"eu","participants":["qa-384671ad5bde","qa-80a813383f92"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:27:59.772251698Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ded31247-2637-4b4e-be01-9e2860f91528/messages
correlation: qa-b0ec8ba4-248f-4aab-ac37-3db1e4f417ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0ec8ba4-248f-4aab-ac37-3db1e4f417ec
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 37 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0ec8ba4-248f-4aab-ac37-3db1e4f417ec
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

{"id":"msg_f47c0903-0c3b-4f12-a103-efc8d98bd94e","conversationId":"cnv_ded31247-2637-4b4e-be01-9e2860f91528","sender":"qa-384671ad5bde","body":"2","createdAt":"2026-12-18T08:27:59.872402463Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_ded31247-2637-4b4e-be01-9e2860f91528/messages
correlation: qa-c59c83ab-8a17-489a-9d72-886d74908add

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c59c83ab-8a17-489a-9d72-886d74908add
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 11 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-c59c83ab-8a17-489a-9d72-886d74908add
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

{"id":"msg_882db081-6fe5-4f45-ba89-fd33e6e8bda3","conversationId":"cnv_ded31247-2637-4b4e-be01-9e2860f91528","sender":"qa-384671ad5bde","body":"3","createdAt":"2026-12-18T08:27:59.904227892Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ded31247-2637-4b4e-be01-9e2860f91528/messages
correlation: qa-9ccf556f-e563-4532-b0da-393b923080a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ccf556f-e563-4532-b0da-393b923080a3
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 19 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ccf556f-e563-4532-b0da-393b923080a3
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

{"id":"msg_d5fc8d31-ec1e-4bf8-a8dd-286c40f66889","conversationId":"cnv_ded31247-2637-4b4e-be01-9e2860f91528","sender":"qa-384671ad5bde","body":"4","createdAt":"2026-12-18T08:27:59.930925259Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_ded31247-2637-4b4e-be01-9e2860f91528/messages
correlation: qa-6c14aae2-2c15-4b55-9c22-e78de01617d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c14aae2-2c15-4b55-9c22-e78de01617d5
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 11 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c14aae2-2c15-4b55-9c22-e78de01617d5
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

{"id":"msg_d8be5720-ebb5-4def-a394-4d78c8a34e60","conversationId":"cnv_ded31247-2637-4b4e-be01-9e2860f91528","sender":"qa-384671ad5bde","body":"5","createdAt":"2026-12-18T08:27:59.954320395Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-e254e44c-f6bb-48f2-8e34-861a4909aabd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e254e44c-f6bb-48f2-8e34-861a4909aabd
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-e254e44c-f6bb-48f2-8e34-861a4909aabd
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

{"balance":0,"currency":"credits","accountId":"acc_9d77db40-dc40-4330-9038-ff3f01fc7296"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_ded31247-2637-4b4e-be01-9e2860f91528/messages
correlation: qa-2cd9d5f2-1638-4297-a55e-e666a54924ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cd9d5f2-1638-4297-a55e-e666a54924ad
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cd9d5f2-1638-4297-a55e-e666a54924ad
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_ded31247-2637-4b4e-be01-9e2860f91528/messages","correlationId":"qa-2cd9d5f2-1638-4297-a55e-e666a54924ad"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-6e43f974-b4d1-4cc4-88e1-03e1783b79f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e43f974-b4d1-4cc4-88e1-03e1783b79f8
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e43f974-b4d1-4cc4-88e1-03e1783b79f8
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

{"items":[{"id":"led_ceca0aa4-c0e4-4f77-8dc9-95f9952eaa5b","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-18T08:27:59.314280907Z"},{"id":"led_90a6d637-6d54-4b99-b9fe-5e2c317a83d0","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_ded31247-2637-4b4e-be01-9e2860f91528","createdAt":"2026-12-18T08:27:59.771833207Z"},{"id":"led_0d36392c-2aa4-4bfa-936d-16eda7d1dfb7","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_f47c0903-0c3b-4f12-a103-efc8d98bd94e","createdAt":"2026-12-18T08:27:59.872363756Z"},{"id":"led_e13ffbdb-d773-4149-8169-a757183d9259","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_882db081-6fe5-4f45-ba89-fd33e6e8bda3","createdAt":"2026-12-18T08:27:59.904215473Z"},{"id":"led_42376f67-4ea9-4b78-84c3-1ff6fd7d497a","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_d5fc8d31-ec1e-4bf8-a8dd-286c40f66889","createdAt":"2026-12-18T08:27:59.930896346Z"},{"id":"led_ff5e3193-430c-45a7-b3b1-5edf3797ebf3","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_d8be5720-ebb5-4def-a394-4d78c8a34e60","createdAt":"2026-12-18T08:27:59.954292423Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-f2481d99-2eab-4fb5-ad95-bc92ed79dd22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2481d99-2eab-4fb5-ad95-bc92ed79dd22
Content-Type: application/json

--- request body ---
{"handle":"qa-80a813383f92","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2481d99-2eab-4fb5-ad95-bc92ed79dd22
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_571bc846-2dc7-4c4e-9896-25752a82630b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-86a8c9e0-f26d-4cfd-9ac3-2917a1d3b3d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86a8c9e0-f26d-4cfd-9ac3-2917a1d3b3d5
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-86a8c9e0-f26d-4cfd-9ac3-2917a1d3b3d5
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
correlation: qa-1a373111-ce41-447b-b2cb-04b6a55566e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a373111-ce41-447b-b2cb-04b6a55566e5
Content-Type: application/json

--- request body ---
{"handle":"qa-80a813383f92","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a373111-ce41-447b-b2cb-04b6a55566e5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1a373111-ce41-447b-b2cb-04b6a55566e5"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1eb22f0-38fa-4c9e-831e-b852bf59be86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1eb22f0-38fa-4c9e-831e-b852bf59be86
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1eb22f0-38fa-4c9e-831e-b852bf59be86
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
correlation: qa-c43f2034-a56c-44c9-9265-da03f45843d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c43f2034-a56c-44c9-9265-da03f45843d4
Content-Type: application/json

--- request body ---
{"handle":"qa-384671ad5bde","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c43f2034-a56c-44c9-9265-da03f45843d4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c43f2034-a56c-44c9-9265-da03f45843d4"}
```
