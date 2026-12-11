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
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-17353708-d3ed-4909-baa2-aca0c32d8ed2` |
| 2 | `POST /v1/accounts` | 201 | 9 | `qa-b48ea5dd-c20d-4c9b-9a9f-f355d8adcf8a` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-c050034a-d8b8-42de-b825-7015ca9bcb4f` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-d5591950-a638-4c0e-908e-1684d23857a7` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 34 | `qa-3b930007-ef64-4e4f-ae2d-936c4d4f88d2` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-5f27d126-95f5-4926-a02f-2e66ed68154b` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-2be988da-586e-4c57-8bbc-f978da9739d5` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-df985efb-7534-4850-b71d-e89677ea8580` |
| 9 | `GET /v1/credits/balance` | 200 | 6 | `qa-cb5e1f16-fe26-453d-9f2d-6e4e61547761` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 5 | `qa-7d3dfd88-4ac8-41dc-afaf-ed23b683b17e` |
| 11 | `GET /v1/credits/ledger` | 200 | 11 | `qa-0a5de93d-c540-41bc-a6b0-a3243b43d811` |
| 12 | `POST /v1/auth/token` | 200 | 11 | `qa-e8e3418f-3a97-4606-8e27-f1714e92c4c5` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-d2247976-e1ef-4974-ba22-54aebce28bcb` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-f4417693-42c3-4279-a542-e13e98d45039` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b9231d80-f7a7-42e0-bfda-9fbe361b70a1` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-06cd9180-22d8-4f65-9078-7aa237fbe187` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-17353708-d3ed-4909-baa2-aca0c32d8ed2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17353708-d3ed-4909-baa2-aca0c32d8ed2
Content-Type: application/json

--- request body ---
{"handle":"qa-577b80121b7e","displayName":"QA 577b80121b7e","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-17353708-d3ed-4909-baa2-aca0c32d8ed2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-577b80121b7e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_687a4035-7059-46d3-9f78-49b1b80783ac","handle":"qa-577b80121b7e","displayName":"QA 577b80121b7e","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.222601732Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b48ea5dd-c20d-4c9b-9a9f-f355d8adcf8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b48ea5dd-c20d-4c9b-9a9f-f355d8adcf8a
Content-Type: application/json

--- request body ---
{"handle":"qa-70ef38afb46e","displayName":"QA 70ef38afb46e","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-b48ea5dd-c20d-4c9b-9a9f-f355d8adcf8a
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
Location: /v1/accounts/qa-70ef38afb46e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8a05b384-8d65-4d64-b56d-da34971f2bd7","handle":"qa-70ef38afb46e","displayName":"QA 70ef38afb46e","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.237752612Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c050034a-d8b8-42de-b825-7015ca9bcb4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c050034a-d8b8-42de-b825-7015ca9bcb4f
Content-Type: application/json

--- request body ---
{"handle":"qa-577b80121b7e","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c050034a-d8b8-42de-b825-7015ca9bcb4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_687a4035-7059-46d3-9f78-49b1b80783ac"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d5591950-a638-4c0e-908e-1684d23857a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5591950-a638-4c0e-908e-1684d23857a7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-70ef38afb46e","subject":"Many messages","message":"1"}

--- response: 201 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5591950-a638-4c0e-908e-1684d23857a7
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
Location: /v1/conversations/cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e","subject":"Many messages","status":"open","region":"eu","participants":["qa-577b80121b7e","qa-70ef38afb46e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:38.280421101Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e/messages
correlation: qa-3b930007-ef64-4e4f-ae2d-936c4d4f88d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b930007-ef64-4e4f-ae2d-936c4d4f88d2
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b930007-ef64-4e4f-ae2d-936c4d4f88d2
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

{"id":"msg_b7ff130e-0b2d-4566-900b-26a4ba7ce934","conversationId":"cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e","sender":"qa-577b80121b7e","body":"2","createdAt":"2026-12-01T19:31:38.316253208Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e/messages
correlation: qa-5f27d126-95f5-4926-a02f-2e66ed68154b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f27d126-95f5-4926-a02f-2e66ed68154b
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f27d126-95f5-4926-a02f-2e66ed68154b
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

{"id":"msg_f1c09950-075c-45a2-936c-1c8ee5231096","conversationId":"cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e","sender":"qa-577b80121b7e","body":"3","createdAt":"2026-12-01T19:31:38.363444413Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e/messages
correlation: qa-2be988da-586e-4c57-8bbc-f978da9739d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2be988da-586e-4c57-8bbc-f978da9739d5
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-2be988da-586e-4c57-8bbc-f978da9739d5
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

{"id":"msg_6ee00d36-8374-48ad-9765-ad73b78a2394","conversationId":"cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e","sender":"qa-577b80121b7e","body":"4","createdAt":"2026-12-01T19:31:38.386645338Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e/messages
correlation: qa-df985efb-7534-4850-b71d-e89677ea8580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df985efb-7534-4850-b71d-e89677ea8580
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-df985efb-7534-4850-b71d-e89677ea8580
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

{"id":"msg_726c014c-3004-4ca5-b4e8-bbbdd0beed53","conversationId":"cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e","sender":"qa-577b80121b7e","body":"5","createdAt":"2026-12-01T19:31:38.405526945Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-cb5e1f16-fe26-453d-9f2d-6e4e61547761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb5e1f16-fe26-453d-9f2d-6e4e61547761
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb5e1f16-fe26-453d-9f2d-6e4e61547761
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

{"balance":0,"currency":"credits","accountId":"acc_687a4035-7059-46d3-9f78-49b1b80783ac"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e/messages
correlation: qa-7d3dfd88-4ac8-41dc-afaf-ed23b683b17e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d3dfd88-4ac8-41dc-afaf-ed23b683b17e
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d3dfd88-4ac8-41dc-afaf-ed23b683b17e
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e/messages","correlationId":"qa-7d3dfd88-4ac8-41dc-afaf-ed23b683b17e"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-0a5de93d-c540-41bc-a6b0-a3243b43d811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a5de93d-c540-41bc-a6b0-a3243b43d811
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a5de93d-c540-41bc-a6b0-a3243b43d811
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

{"items":[{"id":"led_905e8082-2c61-440d-b287-c5e9b5b88ee9","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-01T19:31:38.222612790Z"},{"id":"led_f4cccebd-a1c1-4e49-95dd-9b866838f434","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_fc8e260e-5105-457e-a57c-a6d274e23c4e","createdAt":"2026-12-01T19:31:38.280396906Z"},{"id":"led_ed11ebf6-1327-4190-bb5c-2cbce29fa46e","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_b7ff130e-0b2d-4566-900b-26a4ba7ce934","createdAt":"2026-12-01T19:31:38.316224694Z"},{"id":"led_979ff7fb-e767-4d9a-beaf-f2cfaf2acbe0","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_f1c09950-075c-45a2-936c-1c8ee5231096","createdAt":"2026-12-01T19:31:38.363422230Z"},{"id":"led_74e8a491-e6e2-4bba-99e8-4cac2d917daf","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_6ee00d36-8374-48ad-9765-ad73b78a2394","createdAt":"2026-12-01T19:31:38.386614229Z"},{"id":"led_02104900-3803-4364-b828-f93a7a092d7e","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_726c014c-3004-4ca5-b4e8-bbbdd0beed53","createdAt":"2026-12-01T19:31:38.405503683Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-e8e3418f-3a97-4606-8e27-f1714e92c4c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8e3418f-3a97-4606-8e27-f1714e92c4c5
Content-Type: application/json

--- request body ---
{"handle":"qa-70ef38afb46e","password":"****"}

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8e3418f-3a97-4606-8e27-f1714e92c4c5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a05b384-8d65-4d64-b56d-da34971f2bd7"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d2247976-e1ef-4974-ba22-54aebce28bcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2247976-e1ef-4974-ba22-54aebce28bcb
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d2247976-e1ef-4974-ba22-54aebce28bcb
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
correlation: qa-f4417693-42c3-4279-a542-e13e98d45039

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4417693-42c3-4279-a542-e13e98d45039
Content-Type: application/json

--- request body ---
{"handle":"qa-70ef38afb46e","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4417693-42c3-4279-a542-e13e98d45039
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4417693-42c3-4279-a542-e13e98d45039"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9231d80-f7a7-42e0-bfda-9fbe361b70a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9231d80-f7a7-42e0-bfda-9fbe361b70a1
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9231d80-f7a7-42e0-bfda-9fbe361b70a1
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
correlation: qa-06cd9180-22d8-4f65-9078-7aa237fbe187

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06cd9180-22d8-4f65-9078-7aa237fbe187
Content-Type: application/json

--- request body ---
{"handle":"qa-577b80121b7e","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06cd9180-22d8-4f65-9078-7aa237fbe187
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06cd9180-22d8-4f65-9078-7aa237fbe187"}
```
