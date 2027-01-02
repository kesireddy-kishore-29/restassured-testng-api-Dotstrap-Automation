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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-b2da59cf-f5a2-4120-a010-ba3b247df811` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-080bb0f1-586f-4455-9d96-7079beb4f28e` |
| 3 | `GET /health` | 200 | 8 | `qa-469291d1-ee95-4f2e-9996-96f4896bdf40` |
| 4 | `POST /v1/auth/token` | 200 | 14 | `qa-fe335033-82f2-4b16-ba99-d1134d22210b` |
| 5 | `GET /v1/accounts/me` | 200 | 7 | `qa-b9a43488-ae21-46d7-9cee-28555d2db011` |
| 6 | `PATCH /v1/accounts/me` | 200 | 7 | `qa-2900b6f9-bb5a-44c0-bf9f-81da63670320` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 6 | `qa-b2cc36bd-f880-44fb-9efd-bd5d583d44cb` |
| 8 | `POST /v1/conversations` | 201 | 8 | `qa-227375f4-b743-4f78-9510-c513d5d7786e` |
| 9 | `GET /v1/conversations` | 200 | 11 | `qa-5bdbd005-3cdb-43d2-a761-25bd2f58a28d` |
| 10 | `POST /v1/auth/token` | 200 | 15 | `qa-3753f657-0fc9-4df5-b226-0dc495ca117c` |
| 11 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-ec426a9c-72dd-44c5-a5eb-27c5651f58a0` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-472a6438-d8e4-4911-81d6-5e5f00f1c9ef` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 3 | `qa-d198fc40-8bf1-46de-8a16-562cfce76efc` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 3 | `qa-84f44649-4541-4434-ada5-476613af3a4a` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 3 | `qa-49e5155f-7e40-43a0-80f5-10b076fed2fb` |
| 16 | `GET /v1/credits/balance` | 200 | 2 | `qa-77047561-9bed-463a-9ab7-5603b3ed3b5a` |
| 17 | `GET /v1/credits/ledger` | 200 | 3 | `qa-75b0817c-50ba-4b52-bdd1-f78d47630ac5` |
| 18 | `POST /v1/credits/purchases` | 201 | 3 | `qa-f62ccf0d-4a1e-45ac-bcd7-5300e9e4368e` |
| 19 | `GET /v1/admin/stats` | 403 | 13 | `qa-cb33ebd9-bb42-42d0-8678-efa5c5777fab` |
| 20 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-e368e476-4157-4621-abf3-7dcef6084523` |
| 21 | `POST /v1/auth/token` | 401 | 6 | `qa-66c0bb51-acaf-4020-bcc2-c3aefa52e18c` |
| 22 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-50f2f242-5ce5-41bc-a7c1-d222f8aa94ff` |
| 23 | `POST /v1/auth/token` | 401 | 6 | `qa-366309fd-56ab-442f-9d14-b392575e4dbf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b2da59cf-f5a2-4120-a010-ba3b247df811

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2da59cf-f5a2-4120-a010-ba3b247df811
Content-Type: application/json

--- request body ---
{"handle":"qa-2b87d80a2dda","displayName":"QA 2b87d80a2dda","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2da59cf-f5a2-4120-a010-ba3b247df811
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 6
Location: /v1/accounts/qa-2b87d80a2dda
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c73a8cb-3d37-49a2-9be3-ca7077706abb","handle":"qa-2b87d80a2dda","displayName":"QA 2b87d80a2dda","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.514032122Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-080bb0f1-586f-4455-9d96-7079beb4f28e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-080bb0f1-586f-4455-9d96-7079beb4f28e
Content-Type: application/json

--- request body ---
{"handle":"qa-52dea3b9d4a7","displayName":"QA 52dea3b9d4a7","password":"****","region":"us"}

--- response: 201 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-080bb0f1-586f-4455-9d96-7079beb4f28e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 6
Location: /v1/accounts/qa-52dea3b9d4a7
X-Served-Region: us
Content-Length: 181

{"id":"acc_40537b54-9d4f-4fc8-b505-4b17dfccd1fb","handle":"qa-52dea3b9d4a7","displayName":"QA 52dea3b9d4a7","region":"us","role":"user","createdAt":"2026-12-29T09:44:24.534672667Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-469291d1-ee95-4f2e-9996-96f4896bdf40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-469291d1-ee95-4f2e-9996-96f4896bdf40
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-469291d1-ee95-4f2e-9996-96f4896bdf40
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
correlation: qa-fe335033-82f2-4b16-ba99-d1134d22210b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe335033-82f2-4b16-ba99-d1134d22210b
Content-Type: application/json

--- request body ---
{"handle":"qa-2b87d80a2dda","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe335033-82f2-4b16-ba99-d1134d22210b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c73a8cb-3d37-49a2-9be3-ca7077706abb"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9a43488-ae21-46d7-9cee-28555d2db011

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9a43488-ae21-46d7-9cee-28555d2db011
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9a43488-ae21-46d7-9cee-28555d2db011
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

{"id":"acc_9c73a8cb-3d37-49a2-9be3-ca7077706abb","handle":"qa-2b87d80a2dda","displayName":"QA 2b87d80a2dda","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.514032122Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2900b6f9-bb5a-44c0-bf9f-81da63670320

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2900b6f9-bb5a-44c0-bf9f-81da63670320
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2900b6f9-bb5a-44c0-bf9f-81da63670320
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

{"id":"acc_9c73a8cb-3d37-49a2-9be3-ca7077706abb","handle":"qa-2b87d80a2dda","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.514032122Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-52dea3b9d4a7
correlation: qa-b2cc36bd-f880-44fb-9efd-bd5d583d44cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2cc36bd-f880-44fb-9efd-bd5d583d44cb
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2cc36bd-f880-44fb-9efd-bd5d583d44cb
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

{"handle":"qa-52dea3b9d4a7","displayName":"QA 52dea3b9d4a7","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-227375f4-b743-4f78-9510-c513d5d7786e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-227375f4-b743-4f78-9510-c513d5d7786e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-52dea3b9d4a7","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-227375f4-b743-4f78-9510-c513d5d7786e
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
Location: /v1/conversations/cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389
X-Data-Region: us
Content-Length: 238

{"id":"cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-2b87d80a2dda","qa-52dea3b9d4a7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.617686721Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-5bdbd005-3cdb-43d2-a761-25bd2f58a28d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bdbd005-3cdb-43d2-a761-25bd2f58a28d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bdbd005-3cdb-43d2-a761-25bd2f58a28d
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

{"items":[{"id":"cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-2b87d80a2dda","qa-52dea3b9d4a7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.617686721Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-3753f657-0fc9-4df5-b226-0dc495ca117c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3753f657-0fc9-4df5-b226-0dc495ca117c
Content-Type: application/json

--- request body ---
{"handle":"qa-52dea3b9d4a7","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3753f657-0fc9-4df5-b226-0dc495ca117c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40537b54-9d4f-4fc8-b505-4b17dfccd1fb"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389
correlation: qa-ec426a9c-72dd-44c5-a5eb-27c5651f58a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec426a9c-72dd-44c5-a5eb-27c5651f58a0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec426a9c-72dd-44c5-a5eb-27c5651f58a0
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

{"id":"cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-2b87d80a2dda","qa-52dea3b9d4a7"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-29T09:44:24.617686721Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389/messages
correlation: qa-472a6438-d8e4-4911-81d6-5e5f00f1c9ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-472a6438-d8e4-4911-81d6-5e5f00f1c9ef
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-472a6438-d8e4-4911-81d6-5e5f00f1c9ef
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

{"items":[{"id":"msg_adea4c14-5492-4e82-bdb0-c4164f2dd84b","conversationId":"cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389","sender":"qa-2b87d80a2dda","body":"Hi","createdAt":"2026-12-29T09:44:24.617692960Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389/messages
correlation: qa-d198fc40-8bf1-46de-8a16-562cfce76efc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d198fc40-8bf1-46de-8a16-562cfce76efc
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d198fc40-8bf1-46de-8a16-562cfce76efc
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

{"id":"msg_7b437de0-2ba5-48fc-a8b4-855e1b899647","conversationId":"cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389","sender":"qa-52dea3b9d4a7","body":"Reply","createdAt":"2026-12-29T09:44:24.690955989Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389/read
correlation: qa-84f44649-4541-4434-ada5-476613af3a4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84f44649-4541-4434-ada5-476613af3a4a
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-84f44649-4541-4434-ada5-476613af3a4a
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

{"conversationId":"cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389/close
correlation: qa-49e5155f-7e40-43a0-80f5-10b076fed2fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49e5155f-7e40-43a0-80f5-10b076fed2fb
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-49e5155f-7e40-43a0-80f5-10b076fed2fb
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

{"id":"cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-2b87d80a2dda","qa-52dea3b9d4a7"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.617686721Z","closedAt":"2026-12-29T09:44:24.703953617Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-77047561-9bed-463a-9ab7-5603b3ed3b5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77047561-9bed-463a-9ab7-5603b3ed3b5a
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-77047561-9bed-463a-9ab7-5603b3ed3b5a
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

{"balance":4,"currency":"credits","accountId":"acc_9c73a8cb-3d37-49a2-9be3-ca7077706abb"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-75b0817c-50ba-4b52-bdd1-f78d47630ac5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75b0817c-50ba-4b52-bdd1-f78d47630ac5
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-75b0817c-50ba-4b52-bdd1-f78d47630ac5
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

{"items":[{"id":"led_f4c5d246-0f92-4c01-a6a6-2d46fd530016","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-29T09:44:24.514040762Z"},{"id":"led_9ea948d7-eab5-4ff6-8ab3-0dc43295cada","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_dbe2a98a-b7a0-4c03-85a0-411443af2389","createdAt":"2026-12-29T09:44:24.617676243Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f62ccf0d-4a1e-45ac-bcd7-5300e9e4368e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6bfd1b29024f4ea39dfb1e38d6142e20
X-Correlation-Id: qa-f62ccf0d-4a1e-45ac-bcd7-5300e9e4368e
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f62ccf0d-4a1e-45ac-bcd7-5300e9e4368e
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
Location: /v1/credits/purchases/pur_4ac4dbe1-ed7a-4935-b945-6b939c3b6f63
Content-Length: 144

{"id":"pur_4ac4dbe1-ed7a-4935-b945-6b939c3b6f63","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-29T09:44:24.721752533Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-cb33ebd9-bb42-42d0-8678-efa5c5777fab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb33ebd9-bb42-42d0-8678-efa5c5777fab
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb33ebd9-bb42-42d0-8678-efa5c5777fab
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-cb33ebd9-bb42-42d0-8678-efa5c5777fab"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e368e476-4157-4621-abf3-7dcef6084523

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e368e476-4157-4621-abf3-7dcef6084523
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e368e476-4157-4621-abf3-7dcef6084523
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
correlation: qa-66c0bb51-acaf-4020-bcc2-c3aefa52e18c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66c0bb51-acaf-4020-bcc2-c3aefa52e18c
Content-Type: application/json

--- request body ---
{"handle":"qa-52dea3b9d4a7","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66c0bb51-acaf-4020-bcc2-c3aefa52e18c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-66c0bb51-acaf-4020-bcc2-c3aefa52e18c"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50f2f242-5ce5-41bc-a7c1-d222f8aa94ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50f2f242-5ce5-41bc-a7c1-d222f8aa94ff
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50f2f242-5ce5-41bc-a7c1-d222f8aa94ff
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
correlation: qa-366309fd-56ab-442f-9d14-b392575e4dbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-366309fd-56ab-442f-9d14-b392575e4dbf
Content-Type: application/json

--- request body ---
{"handle":"qa-2b87d80a2dda","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-366309fd-56ab-442f-9d14-b392575e4dbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-366309fd-56ab-442f-9d14-b392575e4dbf"}
```
