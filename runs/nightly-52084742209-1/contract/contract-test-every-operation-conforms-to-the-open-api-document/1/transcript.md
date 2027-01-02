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
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-1526a958-711e-4e5b-bc26-3fd59a4240cc` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-b785a892-98ca-48e5-9fed-31279ef02c4b` |
| 3 | `GET /health` | 200 | 4 | `qa-e4db6318-3ae8-4eb1-b6ba-77e40ec33a7a` |
| 4 | `POST /v1/auth/token` | 200 | 7 | `qa-bf3b698d-301e-468f-bc70-b23d64438a69` |
| 5 | `GET /v1/accounts/me` | 200 | 5 | `qa-0df2a778-4da5-44bb-9392-c692603de922` |
| 6 | `PATCH /v1/accounts/me` | 200 | 5 | `qa-ba7b69a2-a376-446d-8545-9a2542b565f9` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 5 | `qa-20269fa6-d51a-4ac6-b0e9-d3e14d65e998` |
| 8 | `POST /v1/conversations` | 201 | 6 | `qa-f4a683ed-8b1e-43f3-adb0-05fd1b8e4028` |
| 9 | `GET /v1/conversations` | 200 | 7 | `qa-9c604458-b0f5-41f3-8326-b02ad8c7900a` |
| 10 | `POST /v1/auth/token` | 200 | 15 | `qa-6e191635-7fba-4b95-ba72-3055c26a3989` |
| 11 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-ca75aa77-2494-48f7-b959-32597a82565a` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 12 | `qa-3453f4dd-d0cc-4a81-a079-e55cda659a95` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 5 | `qa-76b0fba6-906b-4b4e-95bc-bd951782590f` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 6 | `qa-3c33821d-f425-4f7a-b861-49cafd34529b` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-8c4b356a-9106-4056-bb54-836c5bb48e88` |
| 16 | `GET /v1/credits/balance` | 200 | 5 | `qa-448c50c0-1c24-4967-8f05-464cdd6de618` |
| 17 | `GET /v1/credits/ledger` | 200 | 5 | `qa-aed061e4-3e1a-42e9-8f82-5a17ca30f058` |
| 18 | `POST /v1/credits/purchases` | 201 | 6 | `qa-767fa7f0-63dc-4698-b15b-2d5feb13650d` |
| 19 | `GET /v1/admin/stats` | 403 | 4 | `qa-05b8353b-3a58-4848-b110-6f1ee2e63e45` |
| 20 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0aa120d0-d38b-47b0-b11b-ce8708f64f86` |
| 21 | `POST /v1/auth/token` | 401 | 7 | `qa-b0f4aa3b-7404-40ee-9108-1bd006a50889` |
| 22 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-6b5c9979-b75b-407a-906d-374020bf7475` |
| 23 | `POST /v1/auth/token` | 401 | 4 | `qa-24b39c45-ed90-4b0b-8373-05b581075878` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1526a958-711e-4e5b-bc26-3fd59a4240cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1526a958-711e-4e5b-bc26-3fd59a4240cc
Content-Type: application/json

--- request body ---
{"handle":"qa-e408b8ceeb11","displayName":"QA e408b8ceeb11","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-1526a958-711e-4e5b-bc26-3fd59a4240cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Location: /v1/accounts/qa-e408b8ceeb11
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e65b9e2b-d3b8-455d-8970-d317789f7685","handle":"qa-e408b8ceeb11","displayName":"QA e408b8ceeb11","region":"eu","role":"user","createdAt":"2026-12-27T08:59:01.211980869Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b785a892-98ca-48e5-9fed-31279ef02c4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b785a892-98ca-48e5-9fed-31279ef02c4b
Content-Type: application/json

--- request body ---
{"handle":"qa-ea3423e3c689","displayName":"QA ea3423e3c689","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b785a892-98ca-48e5-9fed-31279ef02c4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Location: /v1/accounts/qa-ea3423e3c689
X-Served-Region: us
Content-Length: 181

{"id":"acc_2bc54c59-51ac-4c7f-8bd5-37bd091cc200","handle":"qa-ea3423e3c689","displayName":"QA ea3423e3c689","region":"us","role":"user","createdAt":"2026-12-27T08:59:01.239664266Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-e4db6318-3ae8-4eb1-b6ba-77e40ec33a7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4db6318-3ae8-4eb1-b6ba-77e40ec33a7a
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4db6318-3ae8-4eb1-b6ba-77e40ec33a7a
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
correlation: qa-bf3b698d-301e-468f-bc70-b23d64438a69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf3b698d-301e-468f-bc70-b23d64438a69
Content-Type: application/json

--- request body ---
{"handle":"qa-e408b8ceeb11","password":"****"}

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf3b698d-301e-468f-bc70-b23d64438a69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e65b9e2b-d3b8-455d-8970-d317789f7685"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-0df2a778-4da5-44bb-9392-c692603de922

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df2a778-4da5-44bb-9392-c692603de922
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0df2a778-4da5-44bb-9392-c692603de922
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

{"id":"acc_e65b9e2b-d3b8-455d-8970-d317789f7685","handle":"qa-e408b8ceeb11","displayName":"QA e408b8ceeb11","region":"eu","role":"user","createdAt":"2026-12-27T08:59:01.211980869Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ba7b69a2-a376-446d-8545-9a2542b565f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba7b69a2-a376-446d-8545-9a2542b565f9
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba7b69a2-a376-446d-8545-9a2542b565f9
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

{"id":"acc_e65b9e2b-d3b8-455d-8970-d317789f7685","handle":"qa-e408b8ceeb11","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-27T08:59:01.211980869Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-ea3423e3c689
correlation: qa-20269fa6-d51a-4ac6-b0e9-d3e14d65e998

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20269fa6-d51a-4ac6-b0e9-d3e14d65e998
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-20269fa6-d51a-4ac6-b0e9-d3e14d65e998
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

{"handle":"qa-ea3423e3c689","displayName":"QA ea3423e3c689","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-f4a683ed-8b1e-43f3-adb0-05fd1b8e4028

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4a683ed-8b1e-43f3-adb0-05fd1b8e4028
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ea3423e3c689","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4a683ed-8b1e-43f3-adb0-05fd1b8e4028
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
Location: /v1/conversations/cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec
X-Data-Region: us
Content-Length: 238

{"id":"cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e408b8ceeb11","qa-ea3423e3c689"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:01.299113730Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-9c604458-b0f5-41f3-8326-b02ad8c7900a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c604458-b0f5-41f3-8326-b02ad8c7900a
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c604458-b0f5-41f3-8326-b02ad8c7900a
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

{"items":[{"id":"cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e408b8ceeb11","qa-ea3423e3c689"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:01.299113730Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-6e191635-7fba-4b95-ba72-3055c26a3989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e191635-7fba-4b95-ba72-3055c26a3989
Content-Type: application/json

--- request body ---
{"handle":"qa-ea3423e3c689","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e191635-7fba-4b95-ba72-3055c26a3989
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2bc54c59-51ac-4c7f-8bd5-37bd091cc200"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec
correlation: qa-ca75aa77-2494-48f7-b959-32597a82565a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca75aa77-2494-48f7-b959-32597a82565a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca75aa77-2494-48f7-b959-32597a82565a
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

{"id":"cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e408b8ceeb11","qa-ea3423e3c689"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-27T08:59:01.299113730Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec/messages
correlation: qa-3453f4dd-d0cc-4a81-a079-e55cda659a95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3453f4dd-d0cc-4a81-a079-e55cda659a95
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3453f4dd-d0cc-4a81-a079-e55cda659a95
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

{"items":[{"id":"msg_ba51ec0c-f775-42da-a85a-fae20d0c5258","conversationId":"cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec","sender":"qa-e408b8ceeb11","body":"Hi","createdAt":"2026-12-27T08:59:01.299118137Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec/messages
correlation: qa-76b0fba6-906b-4b4e-95bc-bd951782590f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76b0fba6-906b-4b4e-95bc-bd951782590f
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-76b0fba6-906b-4b4e-95bc-bd951782590f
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

{"id":"msg_a9f43684-e1ab-41f1-99cb-32e91eaf996b","conversationId":"cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec","sender":"qa-ea3423e3c689","body":"Reply","createdAt":"2026-12-27T08:59:01.365905277Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec/read
correlation: qa-3c33821d-f425-4f7a-b861-49cafd34529b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c33821d-f425-4f7a-b861-49cafd34529b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c33821d-f425-4f7a-b861-49cafd34529b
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

{"conversationId":"cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec/close
correlation: qa-8c4b356a-9106-4056-bb54-836c5bb48e88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c4b356a-9106-4056-bb54-836c5bb48e88
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c4b356a-9106-4056-bb54-836c5bb48e88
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

{"id":"cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-e408b8ceeb11","qa-ea3423e3c689"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-27T08:59:01.299113730Z","closedAt":"2026-12-27T08:59:01.390408665Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-448c50c0-1c24-4967-8f05-464cdd6de618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-448c50c0-1c24-4967-8f05-464cdd6de618
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-448c50c0-1c24-4967-8f05-464cdd6de618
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

{"balance":4,"currency":"credits","accountId":"acc_e65b9e2b-d3b8-455d-8970-d317789f7685"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-aed061e4-3e1a-42e9-8f82-5a17ca30f058

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aed061e4-3e1a-42e9-8f82-5a17ca30f058
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-aed061e4-3e1a-42e9-8f82-5a17ca30f058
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

{"items":[{"id":"led_1b4b12dc-fc19-4187-93f6-dbf189a3e64c","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-27T08:59:01.211993889Z"},{"id":"led_7316f1d4-8a80-4e0f-9a0b-4b8daba969f0","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_7315660a-b4cf-4130-b099-bfcf73cdb5ec","createdAt":"2026-12-27T08:59:01.299106329Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-767fa7f0-63dc-4698-b15b-2d5feb13650d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2903e35c49a84c2ab47b90dce86f6ca2
X-Correlation-Id: qa-767fa7f0-63dc-4698-b15b-2d5feb13650d
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-767fa7f0-63dc-4698-b15b-2d5feb13650d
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
Location: /v1/credits/purchases/pur_d0babeb0-1157-487d-abc9-b607fc375f9b
Content-Length: 144

{"id":"pur_d0babeb0-1157-487d-abc9-b607fc375f9b","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-27T08:59:01.421865886Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-05b8353b-3a58-4848-b110-6f1ee2e63e45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05b8353b-3a58-4848-b110-6f1ee2e63e45
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05b8353b-3a58-4848-b110-6f1ee2e63e45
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-05b8353b-3a58-4848-b110-6f1ee2e63e45"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0aa120d0-d38b-47b0-b11b-ce8708f64f86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0aa120d0-d38b-47b0-b11b-ce8708f64f86
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0aa120d0-d38b-47b0-b11b-ce8708f64f86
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
correlation: qa-b0f4aa3b-7404-40ee-9108-1bd006a50889

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0f4aa3b-7404-40ee-9108-1bd006a50889
Content-Type: application/json

--- request body ---
{"handle":"qa-ea3423e3c689","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0f4aa3b-7404-40ee-9108-1bd006a50889
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0f4aa3b-7404-40ee-9108-1bd006a50889"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b5c9979-b75b-407a-906d-374020bf7475

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b5c9979-b75b-407a-906d-374020bf7475
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b5c9979-b75b-407a-906d-374020bf7475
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
correlation: qa-24b39c45-ed90-4b0b-8373-05b581075878

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24b39c45-ed90-4b0b-8373-05b581075878
Content-Type: application/json

--- request body ---
{"handle":"qa-e408b8ceeb11","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24b39c45-ed90-4b0b-8373-05b581075878
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-24b39c45-ed90-4b0b-8373-05b581075878"}
```
