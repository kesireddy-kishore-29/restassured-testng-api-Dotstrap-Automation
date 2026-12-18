# Transcript: Every operation in the OpenAPI document answers as documented (checked per response)

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#everyOperationConformsToTheOpenApiDocument` |
| Features | FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 23 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 359 | `qa-879cf1ee-66da-4f05-9782-1d74c800662c` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-4ad0ce8e-bd9d-4847-9f9c-e49588d0ad7d` |
| 3 | `GET /health` | 200 | 38 | `qa-38346902-d157-47d6-a169-e7b9322ed2cd` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-f95459dc-71c4-4232-a296-2d9ebb03cd31` |
| 5 | `GET /v1/accounts/me` | 200 | 14 | `qa-90d5b89d-b86d-458e-b324-1c9504185f1b` |
| 6 | `PATCH /v1/accounts/me` | 200 | 13 | `qa-ad0a351a-f140-4429-adaf-b2802ecd070e` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-b3cfa4a7-287e-4006-8d1d-05ddb9fcd0ed` |
| 8 | `POST /v1/conversations` | 201 | 12 | `qa-9ca5f72d-9dbd-4b2b-a1e4-506c6455795c` |
| 9 | `GET /v1/conversations` | 200 | 9 | `qa-780c4949-a302-40a5-bbf3-2be646bed342` |
| 10 | `POST /v1/auth/token` | 200 | 22 | `qa-f9651047-e3a6-48cb-8d9e-83f6a74b09d9` |
| 11 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-0b0a3d38-2e2c-4ec8-b8fd-e6f4b4ad7676` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 12 | `qa-1523b04d-1ddf-4e83-95a7-18b795858e96` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-56ff165e-3cb3-4453-8e2b-4d77f95d863d` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-d405fc38-665c-4288-8a7a-19f631e024f1` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 16 | `qa-1eae030e-9375-4237-8771-cba2f59361d0` |
| 16 | `GET /v1/credits/balance` | 200 | 14 | `qa-8c7a44fe-c07d-4ee0-8678-c9c965420057` |
| 17 | `GET /v1/credits/ledger` | 200 | 6 | `qa-19cbcf2f-ed26-401c-bac3-9120728d5d32` |
| 18 | `POST /v1/credits/purchases` | 201 | 8 | `qa-904a61c9-9313-47dc-91c7-036821a33613` |
| 19 | `GET /v1/admin/stats` | 403 | 4 | `qa-dc671d58-2870-4cf1-9d76-05d4dd627565` |
| 20 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-69e948ba-d911-4d2a-a094-882afa01e9a0` |
| 21 | `POST /v1/auth/token` | 401 | 5 | `qa-ed2462c4-98cd-43eb-bf75-763d719878a6` |
| 22 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-423bd826-2f91-4285-8feb-e3c217155820` |
| 23 | `POST /v1/auth/token` | 401 | 17 | `qa-5e41d899-8e03-4294-92c8-581015cbcff5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-879cf1ee-66da-4f05-9782-1d74c800662c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-879cf1ee-66da-4f05-9782-1d74c800662c
Content-Type: application/json

--- request body ---
{"handle":"qa-1bd1cb2ba289","displayName":"QA 1bd1cb2ba289","password":"****","region":"eu"}

--- response: 201 in 359 ms ---
Date: Sat, 12 Dec 2026 17:00:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-879cf1ee-66da-4f05-9782-1d74c800662c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-1bd1cb2ba289
X-Served-Region: eu
Content-Length: 181

{"id":"acc_34bd194a-7359-4a21-8b05-99a01ed9d441","handle":"qa-1bd1cb2ba289","displayName":"QA 1bd1cb2ba289","region":"eu","role":"user","createdAt":"2026-12-12T17:00:07.682543795Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4ad0ce8e-bd9d-4847-9f9c-e49588d0ad7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ad0ce8e-bd9d-4847-9f9c-e49588d0ad7d
Content-Type: application/json

--- request body ---
{"handle":"qa-e7dd69265ce2","displayName":"QA e7dd69265ce2","password":"****","region":"us"}

--- response: 201 in 43 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ad0ce8e-bd9d-4847-9f9c-e49588d0ad7d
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
Location: /v1/accounts/qa-e7dd69265ce2
X-Served-Region: us
Content-Length: 181

{"id":"acc_5f57a881-db70-475e-abe7-e0f43b6c5115","handle":"qa-e7dd69265ce2","displayName":"QA e7dd69265ce2","region":"us","role":"user","createdAt":"2026-12-12T17:00:08.084165167Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-38346902-d157-47d6-a169-e7b9322ed2cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38346902-d157-47d6-a169-e7b9322ed2cd
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-38346902-d157-47d6-a169-e7b9322ed2cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f95459dc-71c4-4232-a296-2d9ebb03cd31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f95459dc-71c4-4232-a296-2d9ebb03cd31
Content-Type: application/json

--- request body ---
{"handle":"qa-1bd1cb2ba289","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f95459dc-71c4-4232-a296-2d9ebb03cd31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_34bd194a-7359-4a21-8b05-99a01ed9d441"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-90d5b89d-b86d-458e-b324-1c9504185f1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90d5b89d-b86d-458e-b324-1c9504185f1b
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-90d5b89d-b86d-458e-b324-1c9504185f1b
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
Content-Length: 181

{"id":"acc_34bd194a-7359-4a21-8b05-99a01ed9d441","handle":"qa-1bd1cb2ba289","displayName":"QA 1bd1cb2ba289","region":"eu","role":"user","createdAt":"2026-12-12T17:00:07.682543795Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ad0a351a-f140-4429-adaf-b2802ecd070e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad0a351a-f140-4429-adaf-b2802ecd070e
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad0a351a-f140-4429-adaf-b2802ecd070e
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
Content-Length: 178

{"id":"acc_34bd194a-7359-4a21-8b05-99a01ed9d441","handle":"qa-1bd1cb2ba289","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-12T17:00:07.682543795Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-e7dd69265ce2
correlation: qa-b3cfa4a7-287e-4006-8d1d-05ddb9fcd0ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3cfa4a7-287e-4006-8d1d-05ddb9fcd0ed
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3cfa4a7-287e-4006-8d1d-05ddb9fcd0ed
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
Content-Length: 74

{"handle":"qa-e7dd69265ce2","displayName":"QA e7dd69265ce2","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-9ca5f72d-9dbd-4b2b-a1e4-506c6455795c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ca5f72d-9dbd-4b2b-a1e4-506c6455795c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e7dd69265ce2","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ca5f72d-9dbd-4b2b-a1e4-506c6455795c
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
Location: /v1/conversations/cnv_67f9637c-23e1-4581-a798-64421bd7cc6f
X-Data-Region: us
Content-Length: 238

{"id":"cnv_67f9637c-23e1-4581-a798-64421bd7cc6f","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-1bd1cb2ba289","qa-e7dd69265ce2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.281666213Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-780c4949-a302-40a5-bbf3-2be646bed342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-780c4949-a302-40a5-bbf3-2be646bed342
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-780c4949-a302-40a5-bbf3-2be646bed342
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
Content-Length: 260

{"items":[{"id":"cnv_67f9637c-23e1-4581-a798-64421bd7cc6f","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-1bd1cb2ba289","qa-e7dd69265ce2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.281666213Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f9651047-e3a6-48cb-8d9e-83f6a74b09d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9651047-e3a6-48cb-8d9e-83f6a74b09d9
Content-Type: application/json

--- request body ---
{"handle":"qa-e7dd69265ce2","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9651047-e3a6-48cb-8d9e-83f6a74b09d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f57a881-db70-475e-abe7-e0f43b6c5115"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_67f9637c-23e1-4581-a798-64421bd7cc6f
correlation: qa-0b0a3d38-2e2c-4ec8-b8fd-e6f4b4ad7676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b0a3d38-2e2c-4ec8-b8fd-e6f4b4ad7676
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b0a3d38-2e2c-4ec8-b8fd-e6f4b4ad7676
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_67f9637c-23e1-4581-a798-64421bd7cc6f","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-1bd1cb2ba289","qa-e7dd69265ce2"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-12T17:00:08.281666213Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_67f9637c-23e1-4581-a798-64421bd7cc6f/messages
correlation: qa-1523b04d-1ddf-4e83-95a7-18b795858e96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1523b04d-1ddf-4e83-95a7-18b795858e96
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1523b04d-1ddf-4e83-95a7-18b795858e96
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
X-Served-Region: us
Content-Length: 215

{"items":[{"id":"msg_ab5053c3-be52-4dce-aada-3e2f2a75e77b","conversationId":"cnv_67f9637c-23e1-4581-a798-64421bd7cc6f","sender":"qa-1bd1cb2ba289","body":"Hi","createdAt":"2026-12-12T17:00:08.281683407Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_67f9637c-23e1-4581-a798-64421bd7cc6f/messages
correlation: qa-56ff165e-3cb3-4453-8e2b-4d77f95d863d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56ff165e-3cb3-4453-8e2b-4d77f95d863d
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-56ff165e-3cb3-4453-8e2b-4d77f95d863d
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
X-Served-Region: us
Content-Length: 196

{"id":"msg_c08c0f11-8a90-434b-babc-c5b9a38c0e17","conversationId":"cnv_67f9637c-23e1-4581-a798-64421bd7cc6f","sender":"qa-e7dd69265ce2","body":"Reply","createdAt":"2026-12-12T17:00:08.399313410Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_67f9637c-23e1-4581-a798-64421bd7cc6f/read
correlation: qa-d405fc38-665c-4288-8a7a-19f631e024f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d405fc38-665c-4288-8a7a-19f631e024f1
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d405fc38-665c-4288-8a7a-19f631e024f1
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
Content-Length: 77

{"conversationId":"cnv_67f9637c-23e1-4581-a798-64421bd7cc6f","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_67f9637c-23e1-4581-a798-64421bd7cc6f/close
correlation: qa-1eae030e-9375-4237-8771-cba2f59361d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1eae030e-9375-4237-8771-cba2f59361d0
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1eae030e-9375-4237-8771-cba2f59361d0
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
Content-Length: 284

{"id":"cnv_67f9637c-23e1-4581-a798-64421bd7cc6f","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-1bd1cb2ba289","qa-e7dd69265ce2"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.281666213Z","closedAt":"2026-12-12T17:00:08.465963853Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-8c7a44fe-c07d-4ee0-8678-c9c965420057

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c7a44fe-c07d-4ee0-8678-c9c965420057
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c7a44fe-c07d-4ee0-8678-c9c965420057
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
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_34bd194a-7359-4a21-8b05-99a01ed9d441"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-19cbcf2f-ed26-401c-bac3-9120728d5d32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19cbcf2f-ed26-401c-bac3-9120728d5d32
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-19cbcf2f-ed26-401c-bac3-9120728d5d32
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
Content-Length: 393

{"items":[{"id":"led_50c51410-cf42-41c6-b769-53f56976a14f","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-12T17:00:07.682798714Z"},{"id":"led_52cd5024-2943-42dc-86c9-2338621f0082","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_67f9637c-23e1-4581-a798-64421bd7cc6f","createdAt":"2026-12-12T17:00:08.281654800Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-904a61c9-9313-47dc-91c7-036821a33613

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e540ef6cdf3349299a453689829ad573
X-Correlation-Id: qa-904a61c9-9313-47dc-91c7-036821a33613
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-904a61c9-9313-47dc-91c7-036821a33613
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_10e9de79-49ad-4f21-b694-9cc3b8d8b085
Content-Length: 144

{"id":"pur_10e9de79-49ad-4f21-b694-9cc3b8d8b085","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-12T17:00:08.517103655Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-dc671d58-2870-4cf1-9d76-05d4dd627565

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc671d58-2870-4cf1-9d76-05d4dd627565
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc671d58-2870-4cf1-9d76-05d4dd627565
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-dc671d58-2870-4cf1-9d76-05d4dd627565"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69e948ba-d911-4d2a-a094-882afa01e9a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69e948ba-d911-4d2a-a094-882afa01e9a0
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69e948ba-d911-4d2a-a094-882afa01e9a0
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
X-Served-Region: us
```

## 21. POST /v1/auth/token

```text
#21 POST http://localhost:7070/v1/auth/token
correlation: qa-ed2462c4-98cd-43eb-bf75-763d719878a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed2462c4-98cd-43eb-bf75-763d719878a6
Content-Type: application/json

--- request body ---
{"handle":"qa-e7dd69265ce2","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed2462c4-98cd-43eb-bf75-763d719878a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed2462c4-98cd-43eb-bf75-763d719878a6"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-423bd826-2f91-4285-8feb-e3c217155820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-423bd826-2f91-4285-8feb-e3c217155820
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-423bd826-2f91-4285-8feb-e3c217155820
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
```

## 23. POST /v1/auth/token

```text
#23 POST http://localhost:7070/v1/auth/token
correlation: qa-5e41d899-8e03-4294-92c8-581015cbcff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e41d899-8e03-4294-92c8-581015cbcff5
Content-Type: application/json

--- request body ---
{"handle":"qa-1bd1cb2ba289","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e41d899-8e03-4294-92c8-581015cbcff5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e41d899-8e03-4294-92c8-581015cbcff5"}
```
