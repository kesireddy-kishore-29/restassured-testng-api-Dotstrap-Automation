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
| 1 | `POST /v1/accounts` | 201 | 379 | `qa-2d61f11c-3faa-4af9-9ee3-7fed0effc9d8` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-231bbaa2-ae9e-429b-95e7-b6f661cd3536` |
| 3 | `GET /health` | 200 | 39 | `qa-639840d4-f5be-4c59-b12b-c9e0fb4ddea7` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-e0d24fa2-3c0d-44db-b993-8c8b00dd54fd` |
| 5 | `GET /v1/accounts/me` | 200 | 19 | `qa-3a846c45-4629-4499-b9a4-267a2cc8096c` |
| 6 | `PATCH /v1/accounts/me` | 200 | 19 | `qa-77a54047-1299-4bd5-bd2d-d706e862b9c7` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 18 | `qa-90e2a885-9d5f-45ae-848b-be5e20ca274e` |
| 8 | `POST /v1/conversations` | 201 | 18 | `qa-8dbb1a72-0cb0-4ad7-9b9b-483aa253daa9` |
| 9 | `GET /v1/conversations` | 200 | 8 | `qa-84d82996-054d-49fa-a88d-b4154de67872` |
| 10 | `POST /v1/auth/token` | 200 | 13 | `qa-a0c40b52-8f8c-4195-ad18-2bb2378a9230` |
| 11 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-36a33f40-6cf7-44ad-86a7-588993e26c3b` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-5230c371-b170-424a-9b4c-dbb5c3c28be9` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-4387c6e3-95af-4861-8c2c-2f540df02715` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 6 | `qa-81713d63-8e6e-4642-9b03-e426995fdb04` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 11 | `qa-f617606d-92b9-4c64-8e27-ba09ecfa66c1` |
| 16 | `GET /v1/credits/balance` | 200 | 14 | `qa-565dccdc-c3a2-46a2-9ee0-a0f322c6550b` |
| 17 | `GET /v1/credits/ledger` | 200 | 10 | `qa-6a828f0f-5593-4b22-bf1b-b106f07ddfb1` |
| 18 | `POST /v1/credits/purchases` | 201 | 5 | `qa-3059e91a-8be0-4d6b-ac28-09e5763ab182` |
| 19 | `GET /v1/admin/stats` | 403 | 5 | `qa-ab24f155-6de3-4db7-9260-c26a65d2eca3` |
| 20 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-968e251d-817f-4c57-94c1-6b282cc4b2e3` |
| 21 | `POST /v1/auth/token` | 401 | 7 | `qa-287afbfd-315f-421d-972f-0aad24b3c03b` |
| 22 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d15ea412-a891-4794-8103-c1683d88a285` |
| 23 | `POST /v1/auth/token` | 401 | 12 | `qa-90526e12-603c-41a5-b358-c83a2f0db527` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2d61f11c-3faa-4af9-9ee3-7fed0effc9d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d61f11c-3faa-4af9-9ee3-7fed0effc9d8
Content-Type: application/json

--- request body ---
{"handle":"qa-57c8f3e4b6eb","displayName":"QA 57c8f3e4b6eb","password":"****","region":"eu"}

--- response: 201 in 379 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d61f11c-3faa-4af9-9ee3-7fed0effc9d8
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
Location: /v1/accounts/qa-57c8f3e4b6eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4676b393-dbe2-4b21-aefb-215044b4cd2a","handle":"qa-57c8f3e4b6eb","displayName":"QA 57c8f3e4b6eb","region":"eu","role":"user","createdAt":"2026-12-08T13:25:16.647738907Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-231bbaa2-ae9e-429b-95e7-b6f661cd3536

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-231bbaa2-ae9e-429b-95e7-b6f661cd3536
Content-Type: application/json

--- request body ---
{"handle":"qa-6f146ad96491","displayName":"QA 6f146ad96491","password":"****","region":"us"}

--- response: 201 in 41 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-231bbaa2-ae9e-429b-95e7-b6f661cd3536
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-6f146ad96491
X-Served-Region: us
Content-Length: 181

{"id":"acc_4caa738c-fbd8-4e89-994d-0fa89b3dbf7e","handle":"qa-6f146ad96491","displayName":"QA 6f146ad96491","region":"us","role":"user","createdAt":"2026-12-08T13:25:17.084599433Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-639840d4-f5be-4c59-b12b-c9e0fb4ddea7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-639840d4-f5be-4c59-b12b-c9e0fb4ddea7
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-639840d4-f5be-4c59-b12b-c9e0fb4ddea7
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
correlation: qa-e0d24fa2-3c0d-44db-b993-8c8b00dd54fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0d24fa2-3c0d-44db-b993-8c8b00dd54fd
Content-Type: application/json

--- request body ---
{"handle":"qa-57c8f3e4b6eb","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0d24fa2-3c0d-44db-b993-8c8b00dd54fd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4676b393-dbe2-4b21-aefb-215044b4cd2a"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a846c45-4629-4499-b9a4-267a2cc8096c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a846c45-4629-4499-b9a4-267a2cc8096c
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a846c45-4629-4499-b9a4-267a2cc8096c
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

{"id":"acc_4676b393-dbe2-4b21-aefb-215044b4cd2a","handle":"qa-57c8f3e4b6eb","displayName":"QA 57c8f3e4b6eb","region":"eu","role":"user","createdAt":"2026-12-08T13:25:16.647738907Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-77a54047-1299-4bd5-bd2d-d706e862b9c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77a54047-1299-4bd5-bd2d-d706e862b9c7
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-77a54047-1299-4bd5-bd2d-d706e862b9c7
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

{"id":"acc_4676b393-dbe2-4b21-aefb-215044b4cd2a","handle":"qa-57c8f3e4b6eb","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-08T13:25:16.647738907Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-6f146ad96491
correlation: qa-90e2a885-9d5f-45ae-848b-be5e20ca274e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90e2a885-9d5f-45ae-848b-be5e20ca274e
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-90e2a885-9d5f-45ae-848b-be5e20ca274e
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

{"handle":"qa-6f146ad96491","displayName":"QA 6f146ad96491","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-8dbb1a72-0cb0-4ad7-9b9b-483aa253daa9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dbb1a72-0cb0-4ad7-9b9b-483aa253daa9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6f146ad96491","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8dbb1a72-0cb0-4ad7-9b9b-483aa253daa9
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
Location: /v1/conversations/cnv_0db6ef46-0496-45ba-896f-88088acc27bc
X-Data-Region: us
Content-Length: 238

{"id":"cnv_0db6ef46-0496-45ba-896f-88088acc27bc","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-57c8f3e4b6eb","qa-6f146ad96491"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.357200201Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-84d82996-054d-49fa-a88d-b4154de67872

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84d82996-054d-49fa-a88d-b4154de67872
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-84d82996-054d-49fa-a88d-b4154de67872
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

{"items":[{"id":"cnv_0db6ef46-0496-45ba-896f-88088acc27bc","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-57c8f3e4b6eb","qa-6f146ad96491"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.357200201Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a0c40b52-8f8c-4195-ad18-2bb2378a9230

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0c40b52-8f8c-4195-ad18-2bb2378a9230
Content-Type: application/json

--- request body ---
{"handle":"qa-6f146ad96491","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0c40b52-8f8c-4195-ad18-2bb2378a9230
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4caa738c-fbd8-4e89-994d-0fa89b3dbf7e"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_0db6ef46-0496-45ba-896f-88088acc27bc
correlation: qa-36a33f40-6cf7-44ad-86a7-588993e26c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36a33f40-6cf7-44ad-86a7-588993e26c3b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-36a33f40-6cf7-44ad-86a7-588993e26c3b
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

{"id":"cnv_0db6ef46-0496-45ba-896f-88088acc27bc","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-57c8f3e4b6eb","qa-6f146ad96491"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-08T13:25:17.357200201Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_0db6ef46-0496-45ba-896f-88088acc27bc/messages
correlation: qa-5230c371-b170-424a-9b4c-dbb5c3c28be9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5230c371-b170-424a-9b4c-dbb5c3c28be9
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5230c371-b170-424a-9b4c-dbb5c3c28be9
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

{"items":[{"id":"msg_074d9641-c09b-45a9-b2ba-78ade7da9e65","conversationId":"cnv_0db6ef46-0496-45ba-896f-88088acc27bc","sender":"qa-57c8f3e4b6eb","body":"Hi","createdAt":"2026-12-08T13:25:17.357221128Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_0db6ef46-0496-45ba-896f-88088acc27bc/messages
correlation: qa-4387c6e3-95af-4861-8c2c-2f540df02715

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4387c6e3-95af-4861-8c2c-2f540df02715
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4387c6e3-95af-4861-8c2c-2f540df02715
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

{"id":"msg_680c7ccf-2be0-401c-acb4-2427ed7d7837","conversationId":"cnv_0db6ef46-0496-45ba-896f-88088acc27bc","sender":"qa-6f146ad96491","body":"Reply","createdAt":"2026-12-08T13:25:17.486810251Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_0db6ef46-0496-45ba-896f-88088acc27bc/read
correlation: qa-81713d63-8e6e-4642-9b03-e426995fdb04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81713d63-8e6e-4642-9b03-e426995fdb04
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-81713d63-8e6e-4642-9b03-e426995fdb04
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

{"conversationId":"cnv_0db6ef46-0496-45ba-896f-88088acc27bc","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_0db6ef46-0496-45ba-896f-88088acc27bc/close
correlation: qa-f617606d-92b9-4c64-8e27-ba09ecfa66c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f617606d-92b9-4c64-8e27-ba09ecfa66c1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f617606d-92b9-4c64-8e27-ba09ecfa66c1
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

{"id":"cnv_0db6ef46-0496-45ba-896f-88088acc27bc","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-57c8f3e4b6eb","qa-6f146ad96491"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.357200201Z","closedAt":"2026-12-08T13:25:17.530178146Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-565dccdc-c3a2-46a2-9ee0-a0f322c6550b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-565dccdc-c3a2-46a2-9ee0-a0f322c6550b
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-565dccdc-c3a2-46a2-9ee0-a0f322c6550b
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

{"balance":4,"currency":"credits","accountId":"acc_4676b393-dbe2-4b21-aefb-215044b4cd2a"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-6a828f0f-5593-4b22-bf1b-b106f07ddfb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a828f0f-5593-4b22-bf1b-b106f07ddfb1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a828f0f-5593-4b22-bf1b-b106f07ddfb1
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

{"items":[{"id":"led_4f5e9325-ecd5-48d9-b7ca-0d42bbc13d96","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-08T13:25:16.647761835Z"},{"id":"led_d4319cba-3fe7-4ded-b2f7-1568ef74dba5","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_0db6ef46-0496-45ba-896f-88088acc27bc","createdAt":"2026-12-08T13:25:17.357184755Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3059e91a-8be0-4d6b-ac28-09e5763ab182

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0105a64a319749b1ae6c12d222924028
X-Correlation-Id: qa-3059e91a-8be0-4d6b-ac28-09e5763ab182
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3059e91a-8be0-4d6b-ac28-09e5763ab182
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
Location: /v1/credits/purchases/pur_9ebab404-5e55-409b-b494-8e0fbea686a5
Content-Length: 144

{"id":"pur_9ebab404-5e55-409b-b494-8e0fbea686a5","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-08T13:25:17.581331988Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-ab24f155-6de3-4db7-9260-c26a65d2eca3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab24f155-6de3-4db7-9260-c26a65d2eca3
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab24f155-6de3-4db7-9260-c26a65d2eca3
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-ab24f155-6de3-4db7-9260-c26a65d2eca3"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-968e251d-817f-4c57-94c1-6b282cc4b2e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-968e251d-817f-4c57-94c1-6b282cc4b2e3
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-968e251d-817f-4c57-94c1-6b282cc4b2e3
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
correlation: qa-287afbfd-315f-421d-972f-0aad24b3c03b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-287afbfd-315f-421d-972f-0aad24b3c03b
Content-Type: application/json

--- request body ---
{"handle":"qa-6f146ad96491","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-287afbfd-315f-421d-972f-0aad24b3c03b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-287afbfd-315f-421d-972f-0aad24b3c03b"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d15ea412-a891-4794-8103-c1683d88a285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d15ea412-a891-4794-8103-c1683d88a285
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d15ea412-a891-4794-8103-c1683d88a285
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
correlation: qa-90526e12-603c-41a5-b358-c83a2f0db527

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90526e12-603c-41a5-b358-c83a2f0db527
Content-Type: application/json

--- request body ---
{"handle":"qa-57c8f3e4b6eb","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90526e12-603c-41a5-b358-c83a2f0db527
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-90526e12-603c-41a5-b358-c83a2f0db527"}
```
