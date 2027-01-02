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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-00d79431-2fdc-4604-b88a-1ed80ee4b4af` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-b2fc54c8-72e1-4b35-9551-ba1936fa0615` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-e1b2e0e1-e7b8-4a07-b81e-3f1ec9d328ad` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-793b9ee0-3cce-4066-9578-05e150a248fb` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-4cbd2e09-8c9b-475c-b889-ee39dc5bcd85` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-ced04479-91de-4e6d-8b8f-5b2aa11cb433` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-e64c6d48-646d-4319-9c06-1ee82a6953af` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-f2ca108b-acce-4f9a-b168-ec36137eaa2c` |
| 9 | `GET /v1/credits/balance` | 200 | 19 | `qa-0562f395-5bfc-49e4-b1ec-3207b2557399` |
| 10 | `POST /v1/conversations` | 402 | 26 | `qa-0a3b06c1-bbbb-4f2a-a78c-c4c217e11c70` |
| 11 | `GET /v1/credits/ledger` | 200 | 35 | `qa-2343e579-1ee3-42fa-8928-610e038520c7` |
| 12 | `POST /v1/auth/token` | 200 | 22 | `qa-eadcc943-f6bb-4296-9f8d-ce665ea3bd7b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-cf74f258-c154-435e-a3f3-4c13c577ac25` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-6f1f5b7b-4460-4f88-a76e-c8acebfdd4bf` |
| 15 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-1acea65b-1601-41e1-b929-30839eae0562` |
| 16 | `POST /v1/auth/token` | 401 | 9 | `qa-92dbe6e3-91e9-43b6-9b2e-ab466ff749dc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-00d79431-2fdc-4604-b88a-1ed80ee4b4af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00d79431-2fdc-4604-b88a-1ed80ee4b4af
Content-Type: application/json

--- request body ---
{"handle":"qa-d8aff66e7a11","displayName":"QA d8aff66e7a11","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-00d79431-2fdc-4604-b88a-1ed80ee4b4af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Location: /v1/accounts/qa-d8aff66e7a11
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a21ba94-31b9-4d48-ba68-77ef7988e58f","handle":"qa-d8aff66e7a11","displayName":"QA d8aff66e7a11","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.476183391Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b2fc54c8-72e1-4b35-9551-ba1936fa0615

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2fc54c8-72e1-4b35-9551-ba1936fa0615
Content-Type: application/json

--- request body ---
{"handle":"qa-5e839349d3cc","displayName":"QA 5e839349d3cc","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2fc54c8-72e1-4b35-9551-ba1936fa0615
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Location: /v1/accounts/qa-5e839349d3cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5527201d-874d-44ac-9ee1-cf8181ff30ce","handle":"qa-5e839349d3cc","displayName":"QA 5e839349d3cc","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.511065803Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1b2e0e1-e7b8-4a07-b81e-3f1ec9d328ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1b2e0e1-e7b8-4a07-b81e-3f1ec9d328ad
Content-Type: application/json

--- request body ---
{"handle":"qa-d8aff66e7a11","password":"****"}

--- response: 200 in 52 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1b2e0e1-e7b8-4a07-b81e-3f1ec9d328ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a21ba94-31b9-4d48-ba68-77ef7988e58f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-793b9ee0-3cce-4066-9578-05e150a248fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-793b9ee0-3cce-4066-9578-05e150a248fb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5e839349d3cc","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-793b9ee0-3cce-4066-9578-05e150a248fb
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
Location: /v1/conversations/cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1","subject":"Error contract","status":"open","region":"eu","participants":["qa-d8aff66e7a11","qa-5e839349d3cc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.630239528Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1/messages
correlation: qa-4cbd2e09-8c9b-475c-b889-ee39dc5bcd85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cbd2e09-8c9b-475c-b889-ee39dc5bcd85
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cbd2e09-8c9b-475c-b889-ee39dc5bcd85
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

{"id":"msg_062bf183-2d36-4ad5-8698-e047b9c1c603","conversationId":"cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1","sender":"qa-d8aff66e7a11","body":"2","createdAt":"2026-12-24T08:59:20.697570687Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1/messages
correlation: qa-ced04479-91de-4e6d-8b8f-5b2aa11cb433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ced04479-91de-4e6d-8b8f-5b2aa11cb433
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ced04479-91de-4e6d-8b8f-5b2aa11cb433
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

{"id":"msg_d2d99fcb-435a-41ae-9c0d-a5e69e0c6cd8","conversationId":"cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1","sender":"qa-d8aff66e7a11","body":"3","createdAt":"2026-12-24T08:59:20.750246999Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1/messages
correlation: qa-e64c6d48-646d-4319-9c06-1ee82a6953af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e64c6d48-646d-4319-9c06-1ee82a6953af
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e64c6d48-646d-4319-9c06-1ee82a6953af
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

{"id":"msg_eaddb589-9464-4591-a4df-0d88a8abaa2a","conversationId":"cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1","sender":"qa-d8aff66e7a11","body":"4","createdAt":"2026-12-24T08:59:20.798746139Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1/messages
correlation: qa-f2ca108b-acce-4f9a-b168-ec36137eaa2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2ca108b-acce-4f9a-b168-ec36137eaa2c
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2ca108b-acce-4f9a-b168-ec36137eaa2c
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

{"id":"msg_2ab1ed57-114d-4e47-abaa-e46d8bbace7b","conversationId":"cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1","sender":"qa-d8aff66e7a11","body":"5","createdAt":"2026-12-24T08:59:20.833223396Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-0562f395-5bfc-49e4-b1ec-3207b2557399

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0562f395-5bfc-49e4-b1ec-3207b2557399
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0562f395-5bfc-49e4-b1ec-3207b2557399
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

{"balance":0,"currency":"credits","accountId":"acc_3a21ba94-31b9-4d48-ba68-77ef7988e58f"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-0a3b06c1-bbbb-4f2a-a78c-c4c217e11c70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a3b06c1-bbbb-4f2a-a78c-c4c217e11c70
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5e839349d3cc","subject":"One more","message":"Hi"}

--- response: 402 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a3b06c1-bbbb-4f2a-a78c-c4c217e11c70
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-0a3b06c1-bbbb-4f2a-a78c-c4c217e11c70"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-2343e579-1ee3-42fa-8928-610e038520c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2343e579-1ee3-42fa-8928-610e038520c7
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2343e579-1ee3-42fa-8928-610e038520c7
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

{"items":[{"id":"led_a9bf4970-ccec-43f6-9724-ba2d9d899423","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-24T08:59:20.476193339Z"},{"id":"led_b3cbafe3-90c1-40e8-8885-22f28536b0c1","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_22ba1f89-804c-4f72-bd75-8c90256acfa1","createdAt":"2026-12-24T08:59:20.630220679Z"},{"id":"led_abafa444-77e4-4e0f-bde4-17e9f082a0cb","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_062bf183-2d36-4ad5-8698-e047b9c1c603","createdAt":"2026-12-24T08:59:20.697558919Z"},{"id":"led_498a528c-2ffb-48f2-868b-f860b7c1de1e","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_d2d99fcb-435a-41ae-9c0d-a5e69e0c6cd8","createdAt":"2026-12-24T08:59:20.750235782Z"},{"id":"led_8600dbd4-e60f-4c2e-988d-ef3ab22cec3a","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_eaddb589-9464-4591-a4df-0d88a8abaa2a","createdAt":"2026-12-24T08:59:20.798735797Z"},{"id":"led_51de9c03-8cd3-47fb-ae83-486a5ada9db7","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_2ab1ed57-114d-4e47-abaa-e46d8bbace7b","createdAt":"2026-12-24T08:59:20.833218135Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-eadcc943-f6bb-4296-9f8d-ce665ea3bd7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eadcc943-f6bb-4296-9f8d-ce665ea3bd7b
Content-Type: application/json

--- request body ---
{"handle":"qa-5e839349d3cc","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-eadcc943-f6bb-4296-9f8d-ce665ea3bd7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5527201d-874d-44ac-9ee1-cf8181ff30ce"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf74f258-c154-435e-a3f3-4c13c577ac25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf74f258-c154-435e-a3f3-4c13c577ac25
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf74f258-c154-435e-a3f3-4c13c577ac25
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
correlation: qa-6f1f5b7b-4460-4f88-a76e-c8acebfdd4bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f1f5b7b-4460-4f88-a76e-c8acebfdd4bf
Content-Type: application/json

--- request body ---
{"handle":"qa-5e839349d3cc","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f1f5b7b-4460-4f88-a76e-c8acebfdd4bf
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6f1f5b7b-4460-4f88-a76e-c8acebfdd4bf"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1acea65b-1601-41e1-b929-30839eae0562

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1acea65b-1601-41e1-b929-30839eae0562
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1acea65b-1601-41e1-b929-30839eae0562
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
correlation: qa-92dbe6e3-91e9-43b6-9b2e-ab466ff749dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92dbe6e3-91e9-43b6-9b2e-ab466ff749dc
Content-Type: application/json

--- request body ---
{"handle":"qa-d8aff66e7a11","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92dbe6e3-91e9-43b6-9b2e-ab466ff749dc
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-92dbe6e3-91e9-43b6-9b2e-ab466ff749dc"}
```
