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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-3f6d0d0c-1e7c-4620-b341-93db69abebd9` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-a76b7253-f87b-48cc-9516-2e8b404ce887` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-f52624b1-65af-4abd-9f1d-ef343fc805b4` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-e3b01b0f-cf47-4e9e-8849-f2c3e2471185` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-29dc417a-9c00-47d1-a890-ec3b1e0dac9f` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 21 | `qa-5817b134-87c7-4249-af5c-f3e01e0176c4` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-1f3847e2-7ef7-4c4c-ba81-3c91f725e5b4` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 26 | `qa-c21152cc-f415-40d2-9fd1-3f9d2f9bbf90` |
| 9 | `GET /v1/credits/balance` | 200 | 10 | `qa-1e4f61d6-3491-49b2-a192-f2e3f4eded65` |
| 10 | `POST /v1/conversations` | 402 | 18 | `qa-d783df5e-bce2-4ef1-a660-a26ab340c92d` |
| 11 | `GET /v1/credits/ledger` | 200 | 42 | `qa-ffac5747-69f2-4623-a044-87ca7e5b6595` |
| 12 | `POST /v1/auth/token` | 200 | 27 | `qa-ffbab195-6f22-461f-8766-964f1414a5a9` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f9f9a623-d1e5-4fb6-ae03-e270a2e71350` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-02f05339-5b24-4c18-ba92-028b3b130aae` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-81727bbd-be6c-4dca-b608-7f7a3adc6eeb` |
| 16 | `POST /v1/auth/token` | 401 | 17 | `qa-b79a7c7f-fd87-4080-b19e-474e32832b2c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3f6d0d0c-1e7c-4620-b341-93db69abebd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f6d0d0c-1e7c-4620-b341-93db69abebd9
Content-Type: application/json

--- request body ---
{"handle":"qa-1e10a63e96b2","displayName":"QA 1e10a63e96b2","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f6d0d0c-1e7c-4620-b341-93db69abebd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Location: /v1/accounts/qa-1e10a63e96b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ef0c27db-c59d-4284-8a30-a07276a4ed84","handle":"qa-1e10a63e96b2","displayName":"QA 1e10a63e96b2","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.971384635Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a76b7253-f87b-48cc-9516-2e8b404ce887

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a76b7253-f87b-48cc-9516-2e8b404ce887
Content-Type: application/json

--- request body ---
{"handle":"qa-628c5cb63fa6","displayName":"QA 628c5cb63fa6","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a76b7253-f87b-48cc-9516-2e8b404ce887
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Location: /v1/accounts/qa-628c5cb63fa6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b36b59c7-96e7-4848-bcf8-f23ac5a63c3b","handle":"qa-628c5cb63fa6","displayName":"QA 628c5cb63fa6","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.025815556Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f52624b1-65af-4abd-9f1d-ef343fc805b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f52624b1-65af-4abd-9f1d-ef343fc805b4
Content-Type: application/json

--- request body ---
{"handle":"qa-1e10a63e96b2","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f52624b1-65af-4abd-9f1d-ef343fc805b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ef0c27db-c59d-4284-8a30-a07276a4ed84"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e3b01b0f-cf47-4e9e-8849-f2c3e2471185

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b01b0f-cf47-4e9e-8849-f2c3e2471185
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-628c5cb63fa6","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3b01b0f-cf47-4e9e-8849-f2c3e2471185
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
Location: /v1/conversations/cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671","subject":"Error contract","status":"open","region":"eu","participants":["qa-1e10a63e96b2","qa-628c5cb63fa6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.117889034Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671/messages
correlation: qa-29dc417a-9c00-47d1-a890-ec3b1e0dac9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29dc417a-9c00-47d1-a890-ec3b1e0dac9f
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-29dc417a-9c00-47d1-a890-ec3b1e0dac9f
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

{"id":"msg_a6274284-7c86-4886-a9ff-fe20fe72a664","conversationId":"cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671","sender":"qa-1e10a63e96b2","body":"2","createdAt":"2026-12-08T13:25:20.151351335Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671/messages
correlation: qa-5817b134-87c7-4249-af5c-f3e01e0176c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5817b134-87c7-4249-af5c-f3e01e0176c4
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5817b134-87c7-4249-af5c-f3e01e0176c4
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

{"id":"msg_2e4c097a-3e0a-4a7d-9335-b26ffb3aa998","conversationId":"cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671","sender":"qa-1e10a63e96b2","body":"3","createdAt":"2026-12-08T13:25:20.167545195Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671/messages
correlation: qa-1f3847e2-7ef7-4c4c-ba81-3c91f725e5b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f3847e2-7ef7-4c4c-ba81-3c91f725e5b4
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f3847e2-7ef7-4c4c-ba81-3c91f725e5b4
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

{"id":"msg_bb022e30-8d8b-406f-abb0-7c5e3b575f5d","conversationId":"cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671","sender":"qa-1e10a63e96b2","body":"4","createdAt":"2026-12-08T13:25:20.200770669Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671/messages
correlation: qa-c21152cc-f415-40d2-9fd1-3f9d2f9bbf90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c21152cc-f415-40d2-9fd1-3f9d2f9bbf90
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c21152cc-f415-40d2-9fd1-3f9d2f9bbf90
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

{"id":"msg_f9b7fe6b-9b28-453f-875f-7fdfe22bb509","conversationId":"cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671","sender":"qa-1e10a63e96b2","body":"5","createdAt":"2026-12-08T13:25:20.241553698Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-1e4f61d6-3491-49b2-a192-f2e3f4eded65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e4f61d6-3491-49b2-a192-f2e3f4eded65
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e4f61d6-3491-49b2-a192-f2e3f4eded65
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

{"balance":0,"currency":"credits","accountId":"acc_ef0c27db-c59d-4284-8a30-a07276a4ed84"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-d783df5e-bce2-4ef1-a660-a26ab340c92d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d783df5e-bce2-4ef1-a660-a26ab340c92d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-628c5cb63fa6","subject":"One more","message":"Hi"}

--- response: 402 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d783df5e-bce2-4ef1-a660-a26ab340c92d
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-d783df5e-bce2-4ef1-a660-a26ab340c92d"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ffac5747-69f2-4623-a044-87ca7e5b6595

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffac5747-69f2-4623-a044-87ca7e5b6595
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffac5747-69f2-4623-a044-87ca7e5b6595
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

{"items":[{"id":"led_ab016b9f-d859-44a2-a10d-067a4ede8f83","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-08T13:25:19.971396513Z"},{"id":"led_06246052-fabe-462a-bf41-9a2ac1d280d7","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_b5e49d96-e7bc-4d93-bd51-b88ba6ed9671","createdAt":"2026-12-08T13:25:20.117878866Z"},{"id":"led_c2493bbc-5196-4d8e-b8d2-68eb59213504","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_a6274284-7c86-4886-a9ff-fe20fe72a664","createdAt":"2026-12-08T13:25:20.151341831Z"},{"id":"led_8154e382-b01c-4299-988c-77ae8c7f091c","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_2e4c097a-3e0a-4a7d-9335-b26ffb3aa998","createdAt":"2026-12-08T13:25:20.167534745Z"},{"id":"led_a58f953d-8d6a-485a-b741-96644f3c1d7f","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_bb022e30-8d8b-406f-abb0-7c5e3b575f5d","createdAt":"2026-12-08T13:25:20.200761408Z"},{"id":"led_7b3a7031-a79f-4b14-aa7e-15c8280df045","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_f9b7fe6b-9b28-453f-875f-7fdfe22bb509","createdAt":"2026-12-08T13:25:20.241535314Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-ffbab195-6f22-461f-8766-964f1414a5a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffbab195-6f22-461f-8766-964f1414a5a9
Content-Type: application/json

--- request body ---
{"handle":"qa-628c5cb63fa6","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffbab195-6f22-461f-8766-964f1414a5a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b36b59c7-96e7-4848-bcf8-f23ac5a63c3b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9f9a623-d1e5-4fb6-ae03-e270a2e71350

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9f9a623-d1e5-4fb6-ae03-e270a2e71350
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9f9a623-d1e5-4fb6-ae03-e270a2e71350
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
correlation: qa-02f05339-5b24-4c18-ba92-028b3b130aae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02f05339-5b24-4c18-ba92-028b3b130aae
Content-Type: application/json

--- request body ---
{"handle":"qa-628c5cb63fa6","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02f05339-5b24-4c18-ba92-028b3b130aae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02f05339-5b24-4c18-ba92-028b3b130aae"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-81727bbd-be6c-4dca-b608-7f7a3adc6eeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81727bbd-be6c-4dca-b608-7f7a3adc6eeb
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-81727bbd-be6c-4dca-b608-7f7a3adc6eeb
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
correlation: qa-b79a7c7f-fd87-4080-b19e-474e32832b2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b79a7c7f-fd87-4080-b19e-474e32832b2c
Content-Type: application/json

--- request body ---
{"handle":"qa-1e10a63e96b2","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b79a7c7f-fd87-4080-b19e-474e32832b2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b79a7c7f-fd87-4080-b19e-474e32832b2c"}
```
