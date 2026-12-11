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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-597542a0-f677-498c-a1ae-f9b5f062f080` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-cbf8a41b-c0ee-4e85-9061-4660cf25a03f` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-aa5c4566-02c1-4b2f-85de-e05f0c8a3e0f` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-f184b110-ce85-4580-b2c6-cdb63d8aab81` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-8eefd822-7592-47d4-91ba-acee366516ca` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-6f8f601f-a847-448c-b75d-46bfb2112315` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-9b4eaf2a-9859-495d-a750-4742eadcdf38` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-913489c8-bcc2-4222-82fd-c34e18fce1af` |
| 9 | `GET /v1/credits/balance` | 200 | 5 | `qa-25599b4a-9aff-48f3-8ca4-2a57abe81a17` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 10 | `qa-10d9eb8e-15df-452c-a967-313b47038c10` |
| 11 | `GET /v1/credits/ledger` | 200 | 12 | `qa-ae4ec741-33ed-416c-861a-6d31c6d656f9` |
| 12 | `POST /v1/auth/token` | 200 | 15 | `qa-49e0898d-89c4-43a1-8eed-364268a20b9c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f7a8ddde-e0f8-44a4-9e3a-4755a17967a6` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-93b5af69-9d7d-484e-b909-7cfcb6799ed1` |
| 15 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-0be4d557-d1cf-4de0-9b25-a0e75586eb36` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-111cdbc7-4ed0-48de-8111-eb8f176622a8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-597542a0-f677-498c-a1ae-f9b5f062f080

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-597542a0-f677-498c-a1ae-f9b5f062f080
Content-Type: application/json

--- request body ---
{"handle":"qa-cfa901ec54a2","displayName":"QA cfa901ec54a2","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-597542a0-f677-498c-a1ae-f9b5f062f080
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
Location: /v1/accounts/qa-cfa901ec54a2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_16e1ee75-47dc-4579-9ef6-aae3084fde14","handle":"qa-cfa901ec54a2","displayName":"QA cfa901ec54a2","region":"eu","role":"user","createdAt":"2026-12-07T11:44:43.777141305Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cbf8a41b-c0ee-4e85-9061-4660cf25a03f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbf8a41b-c0ee-4e85-9061-4660cf25a03f
Content-Type: application/json

--- request body ---
{"handle":"qa-d7afd7c88d2b","displayName":"QA d7afd7c88d2b","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbf8a41b-c0ee-4e85-9061-4660cf25a03f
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
Location: /v1/accounts/qa-d7afd7c88d2b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f234f727-5326-4ad0-8df3-4f70d8082c9f","handle":"qa-d7afd7c88d2b","displayName":"QA d7afd7c88d2b","region":"eu","role":"user","createdAt":"2026-12-07T11:44:43.802313107Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-aa5c4566-02c1-4b2f-85de-e05f0c8a3e0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa5c4566-02c1-4b2f-85de-e05f0c8a3e0f
Content-Type: application/json

--- request body ---
{"handle":"qa-cfa901ec54a2","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa5c4566-02c1-4b2f-85de-e05f0c8a3e0f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_16e1ee75-47dc-4579-9ef6-aae3084fde14"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f184b110-ce85-4580-b2c6-cdb63d8aab81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f184b110-ce85-4580-b2c6-cdb63d8aab81
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d7afd7c88d2b","subject":"Many messages","message":"1"}

--- response: 201 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f184b110-ce85-4580-b2c6-cdb63d8aab81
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
Location: /v1/conversations/cnv_d6b48cef-7069-4073-b76a-6f50b3074644
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_d6b48cef-7069-4073-b76a-6f50b3074644","subject":"Many messages","status":"open","region":"eu","participants":["qa-cfa901ec54a2","qa-d7afd7c88d2b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:43.865339052Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d6b48cef-7069-4073-b76a-6f50b3074644/messages
correlation: qa-8eefd822-7592-47d4-91ba-acee366516ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eefd822-7592-47d4-91ba-acee366516ca
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8eefd822-7592-47d4-91ba-acee366516ca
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

{"id":"msg_2c915827-3dcf-4c74-9f10-56ecd76e7b1e","conversationId":"cnv_d6b48cef-7069-4073-b76a-6f50b3074644","sender":"qa-cfa901ec54a2","body":"2","createdAt":"2026-12-07T11:44:43.879953973Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_d6b48cef-7069-4073-b76a-6f50b3074644/messages
correlation: qa-6f8f601f-a847-448c-b75d-46bfb2112315

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f8f601f-a847-448c-b75d-46bfb2112315
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f8f601f-a847-448c-b75d-46bfb2112315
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

{"id":"msg_178e2f75-bd54-4ced-9e39-dd03f2d0ba1f","conversationId":"cnv_d6b48cef-7069-4073-b76a-6f50b3074644","sender":"qa-cfa901ec54a2","body":"3","createdAt":"2026-12-07T11:44:43.909425197Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d6b48cef-7069-4073-b76a-6f50b3074644/messages
correlation: qa-9b4eaf2a-9859-495d-a750-4742eadcdf38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b4eaf2a-9859-495d-a750-4742eadcdf38
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b4eaf2a-9859-495d-a750-4742eadcdf38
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

{"id":"msg_e9c3cac7-6fdb-4b5d-8c97-e51c90bf6982","conversationId":"cnv_d6b48cef-7069-4073-b76a-6f50b3074644","sender":"qa-cfa901ec54a2","body":"4","createdAt":"2026-12-07T11:44:43.926144977Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_d6b48cef-7069-4073-b76a-6f50b3074644/messages
correlation: qa-913489c8-bcc2-4222-82fd-c34e18fce1af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-913489c8-bcc2-4222-82fd-c34e18fce1af
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-913489c8-bcc2-4222-82fd-c34e18fce1af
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

{"id":"msg_f4314da1-c606-4c6d-9d18-2cb337bf8a63","conversationId":"cnv_d6b48cef-7069-4073-b76a-6f50b3074644","sender":"qa-cfa901ec54a2","body":"5","createdAt":"2026-12-07T11:44:43.941578523Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-25599b4a-9aff-48f3-8ca4-2a57abe81a17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25599b4a-9aff-48f3-8ca4-2a57abe81a17
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-25599b4a-9aff-48f3-8ca4-2a57abe81a17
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

{"balance":0,"currency":"credits","accountId":"acc_16e1ee75-47dc-4579-9ef6-aae3084fde14"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_d6b48cef-7069-4073-b76a-6f50b3074644/messages
correlation: qa-10d9eb8e-15df-452c-a967-313b47038c10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d9eb8e-15df-452c-a967-313b47038c10
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10d9eb8e-15df-452c-a967-313b47038c10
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_d6b48cef-7069-4073-b76a-6f50b3074644/messages","correlationId":"qa-10d9eb8e-15df-452c-a967-313b47038c10"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ae4ec741-33ed-416c-861a-6d31c6d656f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae4ec741-33ed-416c-861a-6d31c6d656f9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae4ec741-33ed-416c-861a-6d31c6d656f9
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

{"items":[{"id":"led_7f769188-1777-4e31-87a4-b44c06a38dc7","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-07T11:44:43.777164100Z"},{"id":"led_56c1cdb6-3d93-4094-9e8d-03719bd3bc92","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_d6b48cef-7069-4073-b76a-6f50b3074644","createdAt":"2026-12-07T11:44:43.865312292Z"},{"id":"led_ccb104c6-78d2-4fe5-93a2-c5d7c239ab6b","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_2c915827-3dcf-4c74-9f10-56ecd76e7b1e","createdAt":"2026-12-07T11:44:43.879931729Z"},{"id":"led_1653e08b-a758-4d07-9d7f-ac8df1e17ac9","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_178e2f75-bd54-4ced-9e39-dd03f2d0ba1f","createdAt":"2026-12-07T11:44:43.909383454Z"},{"id":"led_8c483b42-f0f8-48ba-8687-13231421360d","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_e9c3cac7-6fdb-4b5d-8c97-e51c90bf6982","createdAt":"2026-12-07T11:44:43.926095893Z"},{"id":"led_c617b4c9-74dd-493f-bfbc-6c07fd44c614","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_f4314da1-c606-4c6d-9d18-2cb337bf8a63","createdAt":"2026-12-07T11:44:43.941553445Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-49e0898d-89c4-43a1-8eed-364268a20b9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49e0898d-89c4-43a1-8eed-364268a20b9c
Content-Type: application/json

--- request body ---
{"handle":"qa-d7afd7c88d2b","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-49e0898d-89c4-43a1-8eed-364268a20b9c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f234f727-5326-4ad0-8df3-4f70d8082c9f"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7a8ddde-e0f8-44a4-9e3a-4755a17967a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7a8ddde-e0f8-44a4-9e3a-4755a17967a6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7a8ddde-e0f8-44a4-9e3a-4755a17967a6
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
correlation: qa-93b5af69-9d7d-484e-b909-7cfcb6799ed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93b5af69-9d7d-484e-b909-7cfcb6799ed1
Content-Type: application/json

--- request body ---
{"handle":"qa-d7afd7c88d2b","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93b5af69-9d7d-484e-b909-7cfcb6799ed1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-93b5af69-9d7d-484e-b909-7cfcb6799ed1"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0be4d557-d1cf-4de0-9b25-a0e75586eb36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0be4d557-d1cf-4de0-9b25-a0e75586eb36
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0be4d557-d1cf-4de0-9b25-a0e75586eb36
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
correlation: qa-111cdbc7-4ed0-48de-8111-eb8f176622a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-111cdbc7-4ed0-48de-8111-eb8f176622a8
Content-Type: application/json

--- request body ---
{"handle":"qa-cfa901ec54a2","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-111cdbc7-4ed0-48de-8111-eb8f176622a8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-111cdbc7-4ed0-48de-8111-eb8f176622a8"}
```
