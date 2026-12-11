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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-c59a6223-dd28-413f-84e7-471d7a7d0856` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-16fc266e-b0ab-45f6-81fe-6f8b5b318613` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-02b0c24e-03c4-4a51-b1e8-25ee108f96c6` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-32bde658-29cc-4c9c-beca-86b638787025` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-e4a259f2-1052-4da3-ac2a-b51f7ba05e96` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-11fc4d86-5a31-4c0b-b3d7-b1f0e0afefe0` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-972cc769-58b9-46ec-a955-edd77a765c26` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-d57b55ea-31f2-486d-a1d4-41a66d2e9229` |
| 9 | `GET /v1/credits/balance` | 200 | 15 | `qa-90bdf217-a8ef-4889-bb68-6ec252c876a6` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 11 | `qa-f58c5070-a0df-4956-9e04-f1e158e1e527` |
| 11 | `GET /v1/credits/ledger` | 200 | 20 | `qa-b657156b-ad94-47fb-95fc-a81886498d55` |
| 12 | `POST /v1/auth/token` | 200 | 9 | `qa-c2e5ebaa-1a16-4124-9e7e-a1c9b1bb9c2d` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-cabfe5ef-c948-4880-88e0-d35a49307e25` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-a2d9fe96-7890-4099-884b-06559448c5eb` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f171e0d3-a15b-43b7-8557-bf48ce45e0e5` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-cbdf1f9b-0566-4f4e-8902-557d8fbe9757` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c59a6223-dd28-413f-84e7-471d7a7d0856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c59a6223-dd28-413f-84e7-471d7a7d0856
Content-Type: application/json

--- request body ---
{"handle":"qa-68ceb4f6b3ef","displayName":"QA 68ceb4f6b3ef","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c59a6223-dd28-413f-84e7-471d7a7d0856
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-68ceb4f6b3ef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fba8c5dd-27f9-43f0-a3aa-e0ef8324ba96","handle":"qa-68ceb4f6b3ef","displayName":"QA 68ceb4f6b3ef","region":"eu","role":"user","createdAt":"2026-12-06T10:32:51.910546495Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-16fc266e-b0ab-45f6-81fe-6f8b5b318613

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16fc266e-b0ab-45f6-81fe-6f8b5b318613
Content-Type: application/json

--- request body ---
{"handle":"qa-966327997c75","displayName":"QA 966327997c75","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-16fc266e-b0ab-45f6-81fe-6f8b5b318613
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-966327997c75
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e154d948-1879-4df7-8520-8bc4126adb0e","handle":"qa-966327997c75","displayName":"QA 966327997c75","region":"eu","role":"user","createdAt":"2026-12-06T10:32:51.940814928Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-02b0c24e-03c4-4a51-b1e8-25ee108f96c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b0c24e-03c4-4a51-b1e8-25ee108f96c6
Content-Type: application/json

--- request body ---
{"handle":"qa-68ceb4f6b3ef","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-02b0c24e-03c4-4a51-b1e8-25ee108f96c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fba8c5dd-27f9-43f0-a3aa-e0ef8324ba96"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-32bde658-29cc-4c9c-beca-86b638787025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32bde658-29cc-4c9c-beca-86b638787025
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-966327997c75","subject":"Many messages","message":"1"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-32bde658-29cc-4c9c-beca-86b638787025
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
Location: /v1/conversations/cnv_a9071bc5-9267-4915-a254-ffce5d51c368
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_a9071bc5-9267-4915-a254-ffce5d51c368","subject":"Many messages","status":"open","region":"eu","participants":["qa-68ceb4f6b3ef","qa-966327997c75"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:51.999576148Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a9071bc5-9267-4915-a254-ffce5d51c368/messages
correlation: qa-e4a259f2-1052-4da3-ac2a-b51f7ba05e96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4a259f2-1052-4da3-ac2a-b51f7ba05e96
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4a259f2-1052-4da3-ac2a-b51f7ba05e96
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

{"id":"msg_f4f797ba-1afe-4127-a1c7-f4566b7cb618","conversationId":"cnv_a9071bc5-9267-4915-a254-ffce5d51c368","sender":"qa-68ceb4f6b3ef","body":"2","createdAt":"2026-12-06T10:32:52.022116653Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_a9071bc5-9267-4915-a254-ffce5d51c368/messages
correlation: qa-11fc4d86-5a31-4c0b-b3d7-b1f0e0afefe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11fc4d86-5a31-4c0b-b3d7-b1f0e0afefe0
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-11fc4d86-5a31-4c0b-b3d7-b1f0e0afefe0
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

{"id":"msg_f6694f53-2b7c-4fc3-abc5-7b53a0874775","conversationId":"cnv_a9071bc5-9267-4915-a254-ffce5d51c368","sender":"qa-68ceb4f6b3ef","body":"3","createdAt":"2026-12-06T10:32:52.045381839Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a9071bc5-9267-4915-a254-ffce5d51c368/messages
correlation: qa-972cc769-58b9-46ec-a955-edd77a765c26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-972cc769-58b9-46ec-a955-edd77a765c26
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-972cc769-58b9-46ec-a955-edd77a765c26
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

{"id":"msg_fb33db9a-3c1f-478d-9acf-8de4aa78924c","conversationId":"cnv_a9071bc5-9267-4915-a254-ffce5d51c368","sender":"qa-68ceb4f6b3ef","body":"4","createdAt":"2026-12-06T10:32:52.060116789Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_a9071bc5-9267-4915-a254-ffce5d51c368/messages
correlation: qa-d57b55ea-31f2-486d-a1d4-41a66d2e9229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d57b55ea-31f2-486d-a1d4-41a66d2e9229
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-d57b55ea-31f2-486d-a1d4-41a66d2e9229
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

{"id":"msg_869fd67b-5f3a-4a07-9771-985cda2d5c74","conversationId":"cnv_a9071bc5-9267-4915-a254-ffce5d51c368","sender":"qa-68ceb4f6b3ef","body":"5","createdAt":"2026-12-06T10:32:52.082163576Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-90bdf217-a8ef-4889-bb68-6ec252c876a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90bdf217-a8ef-4889-bb68-6ec252c876a6
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-90bdf217-a8ef-4889-bb68-6ec252c876a6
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

{"balance":0,"currency":"credits","accountId":"acc_fba8c5dd-27f9-43f0-a3aa-e0ef8324ba96"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_a9071bc5-9267-4915-a254-ffce5d51c368/messages
correlation: qa-f58c5070-a0df-4956-9e04-f1e158e1e527

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f58c5070-a0df-4956-9e04-f1e158e1e527
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f58c5070-a0df-4956-9e04-f1e158e1e527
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_a9071bc5-9267-4915-a254-ffce5d51c368/messages","correlationId":"qa-f58c5070-a0df-4956-9e04-f1e158e1e527"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b657156b-ad94-47fb-95fc-a81886498d55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b657156b-ad94-47fb-95fc-a81886498d55
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b657156b-ad94-47fb-95fc-a81886498d55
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

{"items":[{"id":"led_695c7b6c-351a-4205-829a-2649b657532f","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-06T10:32:51.910555689Z"},{"id":"led_db10c695-e2c7-4c2b-9344-5019863646dc","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_a9071bc5-9267-4915-a254-ffce5d51c368","createdAt":"2026-12-06T10:32:51.999542537Z"},{"id":"led_e90dbc4b-2695-4091-8643-d554fd59c168","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_f4f797ba-1afe-4127-a1c7-f4566b7cb618","createdAt":"2026-12-06T10:32:52.022092296Z"},{"id":"led_bf7d7ea0-13b9-40e2-8972-8248fbb43977","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_f6694f53-2b7c-4fc3-abc5-7b53a0874775","createdAt":"2026-12-06T10:32:52.045355219Z"},{"id":"led_c0624601-97da-4826-88ae-c56ebd92f770","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_fb33db9a-3c1f-478d-9acf-8de4aa78924c","createdAt":"2026-12-06T10:32:52.060075417Z"},{"id":"led_1b8aacc8-9cc2-4a17-be0c-03e94805358c","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_869fd67b-5f3a-4a07-9771-985cda2d5c74","createdAt":"2026-12-06T10:32:52.082132710Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-c2e5ebaa-1a16-4124-9e7e-a1c9b1bb9c2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2e5ebaa-1a16-4124-9e7e-a1c9b1bb9c2d
Content-Type: application/json

--- request body ---
{"handle":"qa-966327997c75","password":"****"}

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2e5ebaa-1a16-4124-9e7e-a1c9b1bb9c2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e154d948-1879-4df7-8520-8bc4126adb0e"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cabfe5ef-c948-4880-88e0-d35a49307e25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cabfe5ef-c948-4880-88e0-d35a49307e25
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cabfe5ef-c948-4880-88e0-d35a49307e25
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
correlation: qa-a2d9fe96-7890-4099-884b-06559448c5eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2d9fe96-7890-4099-884b-06559448c5eb
Content-Type: application/json

--- request body ---
{"handle":"qa-966327997c75","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2d9fe96-7890-4099-884b-06559448c5eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2d9fe96-7890-4099-884b-06559448c5eb"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f171e0d3-a15b-43b7-8557-bf48ce45e0e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f171e0d3-a15b-43b7-8557-bf48ce45e0e5
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f171e0d3-a15b-43b7-8557-bf48ce45e0e5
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
correlation: qa-cbdf1f9b-0566-4f4e-8902-557d8fbe9757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbdf1f9b-0566-4f4e-8902-557d8fbe9757
Content-Type: application/json

--- request body ---
{"handle":"qa-68ceb4f6b3ef","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cbdf1f9b-0566-4f4e-8902-557d8fbe9757
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cbdf1f9b-0566-4f4e-8902-557d8fbe9757"}
```
