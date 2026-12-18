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
| 1 | `POST /v1/accounts` | 201 | 551 | `qa-d7698660-098e-47d0-8250-a38c74293ebe` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-a9b49a36-2016-4d34-973a-efec6585d69b` |
| 3 | `GET /health` | 200 | 22 | `qa-128da872-f784-4bc3-be74-83f6ac25642f` |
| 4 | `POST /v1/auth/token` | 200 | 35 | `qa-abdee775-ae8f-49a7-a952-44e3bf162989` |
| 5 | `GET /v1/accounts/me` | 200 | 24 | `qa-61845c2c-98f1-48d4-943d-f00d6e4de708` |
| 6 | `PATCH /v1/accounts/me` | 200 | 39 | `qa-818e3644-10d8-4fe8-afc6-0b9a2f5d86ac` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 13 | `qa-3e268209-afb3-4d26-b35a-c22a84a29cb3` |
| 8 | `POST /v1/conversations` | 201 | 16 | `qa-19e5d8a4-1192-4b33-b58c-cfe1070eb97c` |
| 9 | `GET /v1/conversations` | 200 | 12 | `qa-41ed19e6-1e6e-4989-80e1-3b28b0d61d9e` |
| 10 | `POST /v1/auth/token` | 200 | 15 | `qa-1c0f2414-31bc-4d9f-a057-2f2c3c1334a4` |
| 11 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-6e00fd08-9a30-4e43-9425-71922ea03824` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-15ab9721-6a00-45f0-8881-e1bfc3a19ef1` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-bdd23ff7-0670-43a2-96ef-ea635450d0cd` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 13 | `qa-ca4c60b0-f753-4212-87d9-37efb9ac6cb1` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 22 | `qa-5980e62d-262b-4eb9-aa9d-0d41f2f30ce0` |
| 16 | `GET /v1/credits/balance` | 200 | 8 | `qa-5184b1d4-c4cf-4aa8-a7dc-674147f663c3` |
| 17 | `GET /v1/credits/ledger` | 200 | 9 | `qa-5964970e-7ff6-409b-b684-ce35a2136223` |
| 18 | `POST /v1/credits/purchases` | 201 | 9 | `qa-5e7b3eb7-ea48-43d6-8d1a-01ad2e734302` |
| 19 | `GET /v1/admin/stats` | 403 | 16 | `qa-8bf61b40-1c4c-4581-aa04-c12eaffddbe1` |
| 20 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-98a7fdea-0d9f-4ef7-859b-34f5669a51bb` |
| 21 | `POST /v1/auth/token` | 401 | 22 | `qa-5f0cde8a-5358-42de-9767-ce33f842632b` |
| 22 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-731bb4a6-6c19-496c-8b62-49a3a2de0a6a` |
| 23 | `POST /v1/auth/token` | 401 | 28 | `qa-d88ef43c-c0dc-4f3b-a2df-b98d59795985` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d7698660-098e-47d0-8250-a38c74293ebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7698660-098e-47d0-8250-a38c74293ebe
Content-Type: application/json

--- request body ---
{"handle":"qa-75b951522211","displayName":"QA 75b951522211","password":"****","region":"eu"}

--- response: 201 in 551 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7698660-098e-47d0-8250-a38c74293ebe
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
Location: /v1/accounts/qa-75b951522211
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b82330da-3b62-40a4-81fa-4c1ab924ac61","handle":"qa-75b951522211","displayName":"QA 75b951522211","region":"eu","role":"user","createdAt":"2026-12-13T16:11:37.073156043Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a9b49a36-2016-4d34-973a-efec6585d69b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9b49a36-2016-4d34-973a-efec6585d69b
Content-Type: application/json

--- request body ---
{"handle":"qa-5ebff1e34704","displayName":"QA 5ebff1e34704","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9b49a36-2016-4d34-973a-efec6585d69b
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
Location: /v1/accounts/qa-5ebff1e34704
X-Served-Region: us
Content-Length: 181

{"id":"acc_da42021b-ec58-47d6-8a48-21036b3192c6","handle":"qa-5ebff1e34704","displayName":"QA 5ebff1e34704","region":"us","role":"user","createdAt":"2026-12-13T16:11:37.617007521Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-128da872-f784-4bc3-be74-83f6ac25642f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-128da872-f784-4bc3-be74-83f6ac25642f
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-128da872-f784-4bc3-be74-83f6ac25642f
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
correlation: qa-abdee775-ae8f-49a7-a952-44e3bf162989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abdee775-ae8f-49a7-a952-44e3bf162989
Content-Type: application/json

--- request body ---
{"handle":"qa-75b951522211","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-abdee775-ae8f-49a7-a952-44e3bf162989
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b82330da-3b62-40a4-81fa-4c1ab924ac61"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-61845c2c-98f1-48d4-943d-f00d6e4de708

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61845c2c-98f1-48d4-943d-f00d6e4de708
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-61845c2c-98f1-48d4-943d-f00d6e4de708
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

{"id":"acc_b82330da-3b62-40a4-81fa-4c1ab924ac61","handle":"qa-75b951522211","displayName":"QA 75b951522211","region":"eu","role":"user","createdAt":"2026-12-13T16:11:37.073156043Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-818e3644-10d8-4fe8-afc6-0b9a2f5d86ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-818e3644-10d8-4fe8-afc6-0b9a2f5d86ac
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-818e3644-10d8-4fe8-afc6-0b9a2f5d86ac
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

{"id":"acc_b82330da-3b62-40a4-81fa-4c1ab924ac61","handle":"qa-75b951522211","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-13T16:11:37.073156043Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-5ebff1e34704
correlation: qa-3e268209-afb3-4d26-b35a-c22a84a29cb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e268209-afb3-4d26-b35a-c22a84a29cb3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e268209-afb3-4d26-b35a-c22a84a29cb3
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

{"handle":"qa-5ebff1e34704","displayName":"QA 5ebff1e34704","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-19e5d8a4-1192-4b33-b58c-cfe1070eb97c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19e5d8a4-1192-4b33-b58c-cfe1070eb97c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5ebff1e34704","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-19e5d8a4-1192-4b33-b58c-cfe1070eb97c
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
Location: /v1/conversations/cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6
X-Data-Region: us
Content-Length: 238

{"id":"cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-75b951522211","qa-5ebff1e34704"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:37.915222083Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-41ed19e6-1e6e-4989-80e1-3b28b0d61d9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41ed19e6-1e6e-4989-80e1-3b28b0d61d9e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-41ed19e6-1e6e-4989-80e1-3b28b0d61d9e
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

{"items":[{"id":"cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-75b951522211","qa-5ebff1e34704"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:37.915222083Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1c0f2414-31bc-4d9f-a057-2f2c3c1334a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c0f2414-31bc-4d9f-a057-2f2c3c1334a4
Content-Type: application/json

--- request body ---
{"handle":"qa-5ebff1e34704","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c0f2414-31bc-4d9f-a057-2f2c3c1334a4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da42021b-ec58-47d6-8a48-21036b3192c6"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6
correlation: qa-6e00fd08-9a30-4e43-9425-71922ea03824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e00fd08-9a30-4e43-9425-71922ea03824
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e00fd08-9a30-4e43-9425-71922ea03824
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

{"id":"cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-75b951522211","qa-5ebff1e34704"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-13T16:11:37.915222083Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6/messages
correlation: qa-15ab9721-6a00-45f0-8881-e1bfc3a19ef1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15ab9721-6a00-45f0-8881-e1bfc3a19ef1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-15ab9721-6a00-45f0-8881-e1bfc3a19ef1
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

{"items":[{"id":"msg_4b33d6e1-18ef-4329-ae35-bbe07450dea6","conversationId":"cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6","sender":"qa-75b951522211","body":"Hi","createdAt":"2026-12-13T16:11:37.915259634Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6/messages
correlation: qa-bdd23ff7-0670-43a2-96ef-ea635450d0cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdd23ff7-0670-43a2-96ef-ea635450d0cd
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdd23ff7-0670-43a2-96ef-ea635450d0cd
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

{"id":"msg_7f57fb26-3bec-41cf-b24f-9462858d670b","conversationId":"cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6","sender":"qa-5ebff1e34704","body":"Reply","createdAt":"2026-12-13T16:11:38.063230204Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6/read
correlation: qa-ca4c60b0-f753-4212-87d9-37efb9ac6cb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca4c60b0-f753-4212-87d9-37efb9ac6cb1
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca4c60b0-f753-4212-87d9-37efb9ac6cb1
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

{"conversationId":"cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6/close
correlation: qa-5980e62d-262b-4eb9-aa9d-0d41f2f30ce0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5980e62d-262b-4eb9-aa9d-0d41f2f30ce0
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5980e62d-262b-4eb9-aa9d-0d41f2f30ce0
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

{"id":"cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-75b951522211","qa-5ebff1e34704"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-13T16:11:37.915222083Z","closedAt":"2026-12-13T16:11:38.139228539Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-5184b1d4-c4cf-4aa8-a7dc-674147f663c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5184b1d4-c4cf-4aa8-a7dc-674147f663c3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5184b1d4-c4cf-4aa8-a7dc-674147f663c3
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

{"balance":4,"currency":"credits","accountId":"acc_b82330da-3b62-40a4-81fa-4c1ab924ac61"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-5964970e-7ff6-409b-b684-ce35a2136223

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5964970e-7ff6-409b-b684-ce35a2136223
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5964970e-7ff6-409b-b684-ce35a2136223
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

{"items":[{"id":"led_4b7cb53b-8317-419f-817f-1524d28f9c55","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-13T16:11:37.073463222Z"},{"id":"led_4f998164-cf94-4a78-b960-258a57058b10","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_7fdf0830-a6fe-457a-a33f-6f14ab4808c6","createdAt":"2026-12-13T16:11:37.915172289Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5e7b3eb7-ea48-43d6-8d1a-01ad2e734302

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b9232bb41fe64cae8f921d209baad4e6
X-Correlation-Id: qa-5e7b3eb7-ea48-43d6-8d1a-01ad2e734302
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e7b3eb7-ea48-43d6-8d1a-01ad2e734302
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
Location: /v1/credits/purchases/pur_6d8f2c77-1105-4b98-a62d-88a439b07ee3
Content-Length: 144

{"id":"pur_6d8f2c77-1105-4b98-a62d-88a439b07ee3","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-13T16:11:38.201707913Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-8bf61b40-1c4c-4581-aa04-c12eaffddbe1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bf61b40-1c4c-4581-aa04-c12eaffddbe1
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bf61b40-1c4c-4581-aa04-c12eaffddbe1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-8bf61b40-1c4c-4581-aa04-c12eaffddbe1"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-98a7fdea-0d9f-4ef7-859b-34f5669a51bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98a7fdea-0d9f-4ef7-859b-34f5669a51bb
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-98a7fdea-0d9f-4ef7-859b-34f5669a51bb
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
correlation: qa-5f0cde8a-5358-42de-9767-ce33f842632b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f0cde8a-5358-42de-9767-ce33f842632b
Content-Type: application/json

--- request body ---
{"handle":"qa-5ebff1e34704","password":"****"}

--- response: 401 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f0cde8a-5358-42de-9767-ce33f842632b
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5f0cde8a-5358-42de-9767-ce33f842632b"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-731bb4a6-6c19-496c-8b62-49a3a2de0a6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-731bb4a6-6c19-496c-8b62-49a3a2de0a6a
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-731bb4a6-6c19-496c-8b62-49a3a2de0a6a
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
correlation: qa-d88ef43c-c0dc-4f3b-a2df-b98d59795985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d88ef43c-c0dc-4f3b-a2df-b98d59795985
Content-Type: application/json

--- request body ---
{"handle":"qa-75b951522211","password":"****"}

--- response: 401 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d88ef43c-c0dc-4f3b-a2df-b98d59795985
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d88ef43c-c0dc-4f3b-a2df-b98d59795985"}
```
