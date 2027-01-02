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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-1b412c56-4bc6-4e36-82db-7047a24bc590` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-ada929a5-24ec-4d84-89f5-02e1cd311186` |
| 3 | `GET /health` | 200 | 6 | `qa-fee47825-252e-4b10-81e3-e82bb0ea15fe` |
| 4 | `POST /v1/auth/token` | 200 | 10 | `qa-a909993d-1c54-4d2c-9b06-1aae3b71d45a` |
| 5 | `GET /v1/accounts/me` | 200 | 7 | `qa-5d420042-d569-4d25-a9dd-cfc3401f4d0d` |
| 6 | `PATCH /v1/accounts/me` | 200 | 8 | `qa-2ab21776-da98-41b6-ba49-a64c1875309a` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-d73f3c39-b814-4988-a3af-ccee8d67b297` |
| 8 | `POST /v1/conversations` | 201 | 4 | `qa-517dcb61-75a0-47bc-b830-e102d1a8b369` |
| 9 | `GET /v1/conversations` | 200 | 7 | `qa-c881e9c6-8c28-4370-9409-0bf6b6065309` |
| 10 | `POST /v1/auth/token` | 200 | 9 | `qa-890d5efc-9160-43ee-9835-d0e96569b781` |
| 11 | `GET /v1/conversations/{id}` | 200 | 3 | `qa-8432f5c7-71c5-40fd-ba9e-3434da737c9b` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-ebf03d39-e774-4513-b653-d783dbbd0d83` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 31 | `qa-26da5757-941c-4d62-86e1-7d7df58b16b6` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 13 | `qa-90c1dea8-182b-4509-a17e-880f208969ea` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-029ee9fa-0f5f-46f4-aeed-b6942d1944ab` |
| 16 | `GET /v1/credits/balance` | 200 | 3 | `qa-b45253cf-f0a7-4e16-8eff-79f013913298` |
| 17 | `GET /v1/credits/ledger` | 200 | 4 | `qa-32ca5e46-4383-4676-aa41-0ac6afc9ab08` |
| 18 | `POST /v1/credits/purchases` | 201 | 4 | `qa-85d33793-a90e-49b5-9b0a-728577c8d6e2` |
| 19 | `GET /v1/admin/stats` | 403 | 7 | `qa-4a85a691-8eac-4b68-9d4c-1056f570fb4b` |
| 20 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-793652e4-88ea-49b9-955e-fe46d2d814b0` |
| 21 | `POST /v1/auth/token` | 401 | 9 | `qa-4eb36d66-b1e8-41fd-b3f7-fd6f40ed6220` |
| 22 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-50a9079a-4a9f-4230-94cc-6cff2ee3d334` |
| 23 | `POST /v1/auth/token` | 401 | 5 | `qa-9ed300ba-52c4-4178-a21d-0cec4a6d0e32` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1b412c56-4bc6-4e36-82db-7047a24bc590

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b412c56-4bc6-4e36-82db-7047a24bc590
Content-Type: application/json

--- request body ---
{"handle":"qa-55babccab64d","displayName":"QA 55babccab64d","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b412c56-4bc6-4e36-82db-7047a24bc590
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 7
Location: /v1/accounts/qa-55babccab64d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77225809-019c-47ec-ac18-0f7bd8531553","handle":"qa-55babccab64d","displayName":"QA 55babccab64d","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.227618536Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ada929a5-24ec-4d84-89f5-02e1cd311186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ada929a5-24ec-4d84-89f5-02e1cd311186
Content-Type: application/json

--- request body ---
{"handle":"qa-5766c2fe7407","displayName":"QA 5766c2fe7407","password":"****","region":"us"}

--- response: 201 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-ada929a5-24ec-4d84-89f5-02e1cd311186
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
Location: /v1/accounts/qa-5766c2fe7407
X-Served-Region: us
Content-Length: 181

{"id":"acc_4dc80bc9-c825-42a8-836f-a0138f019d37","handle":"qa-5766c2fe7407","displayName":"QA 5766c2fe7407","region":"us","role":"user","createdAt":"2027-01-02T09:20:02.251493842Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-fee47825-252e-4b10-81e3-e82bb0ea15fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fee47825-252e-4b10-81e3-e82bb0ea15fe
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-fee47825-252e-4b10-81e3-e82bb0ea15fe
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
correlation: qa-a909993d-1c54-4d2c-9b06-1aae3b71d45a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a909993d-1c54-4d2c-9b06-1aae3b71d45a
Content-Type: application/json

--- request body ---
{"handle":"qa-55babccab64d","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a909993d-1c54-4d2c-9b06-1aae3b71d45a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77225809-019c-47ec-ac18-0f7bd8531553"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d420042-d569-4d25-a9dd-cfc3401f4d0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d420042-d569-4d25-a9dd-cfc3401f4d0d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d420042-d569-4d25-a9dd-cfc3401f4d0d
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

{"id":"acc_77225809-019c-47ec-ac18-0f7bd8531553","handle":"qa-55babccab64d","displayName":"QA 55babccab64d","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.227618536Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2ab21776-da98-41b6-ba49-a64c1875309a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ab21776-da98-41b6-ba49-a64c1875309a
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ab21776-da98-41b6-ba49-a64c1875309a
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

{"id":"acc_77225809-019c-47ec-ac18-0f7bd8531553","handle":"qa-55babccab64d","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.227618536Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-5766c2fe7407
correlation: qa-d73f3c39-b814-4988-a3af-ccee8d67b297

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d73f3c39-b814-4988-a3af-ccee8d67b297
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-d73f3c39-b814-4988-a3af-ccee8d67b297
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

{"handle":"qa-5766c2fe7407","displayName":"QA 5766c2fe7407","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-517dcb61-75a0-47bc-b830-e102d1a8b369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-517dcb61-75a0-47bc-b830-e102d1a8b369
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5766c2fe7407","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-517dcb61-75a0-47bc-b830-e102d1a8b369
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
Location: /v1/conversations/cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5
X-Data-Region: us
Content-Length: 238

{"id":"cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-55babccab64d","qa-5766c2fe7407"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:02.329130256Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-c881e9c6-8c28-4370-9409-0bf6b6065309

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c881e9c6-8c28-4370-9409-0bf6b6065309
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-c881e9c6-8c28-4370-9409-0bf6b6065309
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

{"items":[{"id":"cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-55babccab64d","qa-5766c2fe7407"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:02.329130256Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-890d5efc-9160-43ee-9835-d0e96569b781

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-890d5efc-9160-43ee-9835-d0e96569b781
Content-Type: application/json

--- request body ---
{"handle":"qa-5766c2fe7407","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-890d5efc-9160-43ee-9835-d0e96569b781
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4dc80bc9-c825-42a8-836f-a0138f019d37"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5
correlation: qa-8432f5c7-71c5-40fd-ba9e-3434da737c9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8432f5c7-71c5-40fd-ba9e-3434da737c9b
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-8432f5c7-71c5-40fd-ba9e-3434da737c9b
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

{"id":"cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-55babccab64d","qa-5766c2fe7407"],"messageCount":1,"unreadCount":1,"createdAt":"2027-01-02T09:20:02.329130256Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5/messages
correlation: qa-ebf03d39-e774-4513-b653-d783dbbd0d83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebf03d39-e774-4513-b653-d783dbbd0d83
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebf03d39-e774-4513-b653-d783dbbd0d83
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

{"items":[{"id":"msg_8a5ab0a0-7165-4bdc-a5c9-61322854e974","conversationId":"cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5","sender":"qa-55babccab64d","body":"Hi","createdAt":"2027-01-02T09:20:02.329134353Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5/messages
correlation: qa-26da5757-941c-4d62-86e1-7d7df58b16b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26da5757-941c-4d62-86e1-7d7df58b16b6
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-26da5757-941c-4d62-86e1-7d7df58b16b6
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

{"id":"msg_ce63d16d-4cf4-4093-a465-7bfc08f314d7","conversationId":"cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5","sender":"qa-5766c2fe7407","body":"Reply","createdAt":"2027-01-02T09:20:02.386042210Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5/read
correlation: qa-90c1dea8-182b-4509-a17e-880f208969ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90c1dea8-182b-4509-a17e-880f208969ea
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-90c1dea8-182b-4509-a17e-880f208969ea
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

{"conversationId":"cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5/close
correlation: qa-029ee9fa-0f5f-46f4-aeed-b6942d1944ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-029ee9fa-0f5f-46f4-aeed-b6942d1944ab
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-029ee9fa-0f5f-46f4-aeed-b6942d1944ab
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

{"id":"cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-55babccab64d","qa-5766c2fe7407"],"messageCount":2,"unreadCount":0,"createdAt":"2027-01-02T09:20:02.329130256Z","closedAt":"2027-01-02T09:20:02.440840179Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-b45253cf-f0a7-4e16-8eff-79f013913298

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b45253cf-f0a7-4e16-8eff-79f013913298
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b45253cf-f0a7-4e16-8eff-79f013913298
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

{"balance":4,"currency":"credits","accountId":"acc_77225809-019c-47ec-ac18-0f7bd8531553"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-32ca5e46-4383-4676-aa41-0ac6afc9ab08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32ca5e46-4383-4676-aa41-0ac6afc9ab08
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-32ca5e46-4383-4676-aa41-0ac6afc9ab08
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

{"items":[{"id":"led_e84ac5b7-4b57-4f04-929d-13f1e438cd51","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-02T09:20:02.227621499Z"},{"id":"led_22749a27-8380-4c7b-a991-5fe6fbdb9a30","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_ba0d6f4e-ea7c-47d7-90cc-a755c065aed5","createdAt":"2027-01-02T09:20:02.329123768Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-85d33793-a90e-49b5-9b0a-728577c8d6e2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e78abe0d046d49388499001334c70f5e
X-Correlation-Id: qa-85d33793-a90e-49b5-9b0a-728577c8d6e2
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-85d33793-a90e-49b5-9b0a-728577c8d6e2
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
Location: /v1/credits/purchases/pur_b47abeca-03d2-4536-99e9-2b9ccd3a2cbf
Content-Length: 144

{"id":"pur_b47abeca-03d2-4536-99e9-2b9ccd3a2cbf","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2027-01-02T09:20:02.461676705Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-4a85a691-8eac-4b68-9d4c-1056f570fb4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a85a691-8eac-4b68-9d4c-1056f570fb4b
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a85a691-8eac-4b68-9d4c-1056f570fb4b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-4a85a691-8eac-4b68-9d4c-1056f570fb4b"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-793652e4-88ea-49b9-955e-fe46d2d814b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-793652e4-88ea-49b9-955e-fe46d2d814b0
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-793652e4-88ea-49b9-955e-fe46d2d814b0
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
correlation: qa-4eb36d66-b1e8-41fd-b3f7-fd6f40ed6220

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eb36d66-b1e8-41fd-b3f7-fd6f40ed6220
Content-Type: application/json

--- request body ---
{"handle":"qa-5766c2fe7407","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4eb36d66-b1e8-41fd-b3f7-fd6f40ed6220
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4eb36d66-b1e8-41fd-b3f7-fd6f40ed6220"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50a9079a-4a9f-4230-94cc-6cff2ee3d334

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50a9079a-4a9f-4230-94cc-6cff2ee3d334
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50a9079a-4a9f-4230-94cc-6cff2ee3d334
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
correlation: qa-9ed300ba-52c4-4178-a21d-0cec4a6d0e32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ed300ba-52c4-4178-a21d-0cec4a6d0e32
Content-Type: application/json

--- request body ---
{"handle":"qa-55babccab64d","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ed300ba-52c4-4178-a21d-0cec4a6d0e32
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9ed300ba-52c4-4178-a21d-0cec4a6d0e32"}
```
