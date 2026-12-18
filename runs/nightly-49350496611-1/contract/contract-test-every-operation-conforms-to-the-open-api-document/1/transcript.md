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
| 1 | `POST /v1/accounts` | 201 | 268 | `qa-f39d5226-05cc-4fc6-b7ee-2c7856909723` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-afd699c1-405b-449b-87ee-62600b84bf9f` |
| 3 | `GET /health` | 200 | 26 | `qa-9e542c2e-acc6-4239-bd73-6d8be315157f` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-65db2fde-e9d9-42c7-86cf-4d18c14794cf` |
| 5 | `GET /v1/accounts/me` | 200 | 20 | `qa-44e9133f-d4d5-4a82-bf3d-7fce502cb633` |
| 6 | `PATCH /v1/accounts/me` | 200 | 17 | `qa-511a3fdb-cf17-47ed-97d1-c879198c7bf0` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 16 | `qa-a68d7bdc-4c06-44f9-a7c6-c16446cd8c0e` |
| 8 | `POST /v1/conversations` | 201 | 13 | `qa-f585d265-9f05-48ec-b27a-3301ceadc6bd` |
| 9 | `GET /v1/conversations` | 200 | 9 | `qa-6cad25a0-e0f8-4244-872d-546b6b9bf9ab` |
| 10 | `POST /v1/auth/token` | 200 | 14 | `qa-eef8f697-b325-4cab-9483-9cad896e9160` |
| 11 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-157ee76c-fae0-41f2-80ee-3409ca0e4110` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-43388c73-2fb6-48dd-852a-e8b96ef2c1b0` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-104cf20b-e0ee-47e2-a902-4c2feba30831` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 6 | `qa-cab93187-0ac8-4cf7-a3de-6b0d93058c59` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-32546a6c-fc3a-4c36-9d28-121dcb198071` |
| 16 | `GET /v1/credits/balance` | 200 | 9 | `qa-a866458a-f243-4c7e-8d0e-846dd76c8a60` |
| 17 | `GET /v1/credits/ledger` | 200 | 7 | `qa-4fb63a23-bcf0-4bb2-9310-a4b295bb644d` |
| 18 | `POST /v1/credits/purchases` | 201 | 6 | `qa-e4d9df0d-0ce4-4a80-8409-d079673ea39b` |
| 19 | `GET /v1/admin/stats` | 403 | 6 | `qa-cfb9c97b-21b2-4d97-bba8-bb9fa6a8f4f7` |
| 20 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-a1136cab-397c-4e07-aa59-5e38d941813e` |
| 21 | `POST /v1/auth/token` | 401 | 6 | `qa-8bd52a9e-8045-49df-89d1-c85858bb2aec` |
| 22 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-a5df7240-db7e-41f2-b25b-6194b2c0caf0` |
| 23 | `POST /v1/auth/token` | 401 | 14 | `qa-8c6bb76c-016f-4da0-a3bb-8818d40cf087` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f39d5226-05cc-4fc6-b7ee-2c7856909723

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f39d5226-05cc-4fc6-b7ee-2c7856909723
Content-Type: application/json

--- request body ---
{"handle":"qa-9a9e2d8a2424","displayName":"QA 9a9e2d8a2424","password":"****","region":"eu"}

--- response: 201 in 268 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f39d5226-05cc-4fc6-b7ee-2c7856909723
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
Location: /v1/accounts/qa-9a9e2d8a2424
X-Served-Region: eu
Content-Length: 181

{"id":"acc_34fcd0c0-f7d1-4951-8a50-cfcd34b7cf2b","handle":"qa-9a9e2d8a2424","displayName":"QA 9a9e2d8a2424","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.196204024Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-afd699c1-405b-449b-87ee-62600b84bf9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afd699c1-405b-449b-87ee-62600b84bf9f
Content-Type: application/json

--- request body ---
{"handle":"qa-59e582233b06","displayName":"QA 59e582233b06","password":"****","region":"us"}

--- response: 201 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-afd699c1-405b-449b-87ee-62600b84bf9f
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
Location: /v1/accounts/qa-59e582233b06
X-Served-Region: us
Content-Length: 181

{"id":"acc_8dff47e0-2583-4aa3-a1d8-933b35e61121","handle":"qa-59e582233b06","displayName":"QA 59e582233b06","region":"us","role":"user","createdAt":"2026-12-14T17:40:22.471630769Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-9e542c2e-acc6-4239-bd73-6d8be315157f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e542c2e-acc6-4239-bd73-6d8be315157f
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e542c2e-acc6-4239-bd73-6d8be315157f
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
correlation: qa-65db2fde-e9d9-42c7-86cf-4d18c14794cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65db2fde-e9d9-42c7-86cf-4d18c14794cf
Content-Type: application/json

--- request body ---
{"handle":"qa-9a9e2d8a2424","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-65db2fde-e9d9-42c7-86cf-4d18c14794cf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_34fcd0c0-f7d1-4951-8a50-cfcd34b7cf2b"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-44e9133f-d4d5-4a82-bf3d-7fce502cb633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44e9133f-d4d5-4a82-bf3d-7fce502cb633
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-44e9133f-d4d5-4a82-bf3d-7fce502cb633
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

{"id":"acc_34fcd0c0-f7d1-4951-8a50-cfcd34b7cf2b","handle":"qa-9a9e2d8a2424","displayName":"QA 9a9e2d8a2424","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.196204024Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-511a3fdb-cf17-47ed-97d1-c879198c7bf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-511a3fdb-cf17-47ed-97d1-c879198c7bf0
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-511a3fdb-cf17-47ed-97d1-c879198c7bf0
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

{"id":"acc_34fcd0c0-f7d1-4951-8a50-cfcd34b7cf2b","handle":"qa-9a9e2d8a2424","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.196204024Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-59e582233b06
correlation: qa-a68d7bdc-4c06-44f9-a7c6-c16446cd8c0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68d7bdc-4c06-44f9-a7c6-c16446cd8c0e
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a68d7bdc-4c06-44f9-a7c6-c16446cd8c0e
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

{"handle":"qa-59e582233b06","displayName":"QA 59e582233b06","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-f585d265-9f05-48ec-b27a-3301ceadc6bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f585d265-9f05-48ec-b27a-3301ceadc6bd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-59e582233b06","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f585d265-9f05-48ec-b27a-3301ceadc6bd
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
Location: /v1/conversations/cnv_5b614094-2ace-48c5-b830-ab4b213089d7
X-Data-Region: us
Content-Length: 238

{"id":"cnv_5b614094-2ace-48c5-b830-ab4b213089d7","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-9a9e2d8a2424","qa-59e582233b06"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:22.693804542Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-6cad25a0-e0f8-4244-872d-546b6b9bf9ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cad25a0-e0f8-4244-872d-546b6b9bf9ab
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cad25a0-e0f8-4244-872d-546b6b9bf9ab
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

{"items":[{"id":"cnv_5b614094-2ace-48c5-b830-ab4b213089d7","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-9a9e2d8a2424","qa-59e582233b06"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:22.693804542Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-eef8f697-b325-4cab-9483-9cad896e9160

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eef8f697-b325-4cab-9483-9cad896e9160
Content-Type: application/json

--- request body ---
{"handle":"qa-59e582233b06","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-eef8f697-b325-4cab-9483-9cad896e9160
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8dff47e0-2583-4aa3-a1d8-933b35e61121"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_5b614094-2ace-48c5-b830-ab4b213089d7
correlation: qa-157ee76c-fae0-41f2-80ee-3409ca0e4110

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-157ee76c-fae0-41f2-80ee-3409ca0e4110
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-157ee76c-fae0-41f2-80ee-3409ca0e4110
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

{"id":"cnv_5b614094-2ace-48c5-b830-ab4b213089d7","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-9a9e2d8a2424","qa-59e582233b06"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-14T17:40:22.693804542Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_5b614094-2ace-48c5-b830-ab4b213089d7/messages
correlation: qa-43388c73-2fb6-48dd-852a-e8b96ef2c1b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43388c73-2fb6-48dd-852a-e8b96ef2c1b0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-43388c73-2fb6-48dd-852a-e8b96ef2c1b0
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

{"items":[{"id":"msg_589d31e3-7a3c-4dbb-a07f-c5de37abdc51","conversationId":"cnv_5b614094-2ace-48c5-b830-ab4b213089d7","sender":"qa-9a9e2d8a2424","body":"Hi","createdAt":"2026-12-14T17:40:22.693825123Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_5b614094-2ace-48c5-b830-ab4b213089d7/messages
correlation: qa-104cf20b-e0ee-47e2-a902-4c2feba30831

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-104cf20b-e0ee-47e2-a902-4c2feba30831
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-104cf20b-e0ee-47e2-a902-4c2feba30831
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

{"id":"msg_1683cf29-9035-4a16-bc6d-99635f605a1c","conversationId":"cnv_5b614094-2ace-48c5-b830-ab4b213089d7","sender":"qa-59e582233b06","body":"Reply","createdAt":"2026-12-14T17:40:22.773458638Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_5b614094-2ace-48c5-b830-ab4b213089d7/read
correlation: qa-cab93187-0ac8-4cf7-a3de-6b0d93058c59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cab93187-0ac8-4cf7-a3de-6b0d93058c59
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-cab93187-0ac8-4cf7-a3de-6b0d93058c59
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

{"conversationId":"cnv_5b614094-2ace-48c5-b830-ab4b213089d7","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_5b614094-2ace-48c5-b830-ab4b213089d7/close
correlation: qa-32546a6c-fc3a-4c36-9d28-121dcb198071

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32546a6c-fc3a-4c36-9d28-121dcb198071
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-32546a6c-fc3a-4c36-9d28-121dcb198071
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

{"id":"cnv_5b614094-2ace-48c5-b830-ab4b213089d7","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-9a9e2d8a2424","qa-59e582233b06"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-14T17:40:22.693804542Z","closedAt":"2026-12-14T17:40:22.804744447Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-a866458a-f243-4c7e-8d0e-846dd76c8a60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a866458a-f243-4c7e-8d0e-846dd76c8a60
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a866458a-f243-4c7e-8d0e-846dd76c8a60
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

{"balance":4,"currency":"credits","accountId":"acc_34fcd0c0-f7d1-4951-8a50-cfcd34b7cf2b"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4fb63a23-bcf0-4bb2-9310-a4b295bb644d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fb63a23-bcf0-4bb2-9310-a4b295bb644d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fb63a23-bcf0-4bb2-9310-a4b295bb644d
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

{"items":[{"id":"led_b3e40a2d-6250-4bfc-b8ba-c4376500e2d8","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-14T17:40:22.199702872Z"},{"id":"led_b0537659-7a60-4da6-b472-4b310ffc2664","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_5b614094-2ace-48c5-b830-ab4b213089d7","createdAt":"2026-12-14T17:40:22.693778413Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e4d9df0d-0ce4-4a80-8409-d079673ea39b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4466bfc8af984cf28f9b66eca9cc823e
X-Correlation-Id: qa-e4d9df0d-0ce4-4a80-8409-d079673ea39b
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4d9df0d-0ce4-4a80-8409-d079673ea39b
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
Location: /v1/credits/purchases/pur_f2f74fee-6585-472b-8ece-cf0dcf7b6d00
Content-Length: 144

{"id":"pur_f2f74fee-6585-472b-8ece-cf0dcf7b6d00","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-14T17:40:22.846701791Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-cfb9c97b-21b2-4d97-bba8-bb9fa6a8f4f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb9c97b-21b2-4d97-bba8-bb9fa6a8f4f7
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfb9c97b-21b2-4d97-bba8-bb9fa6a8f4f7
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-cfb9c97b-21b2-4d97-bba8-bb9fa6a8f4f7"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a1136cab-397c-4e07-aa59-5e38d941813e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1136cab-397c-4e07-aa59-5e38d941813e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a1136cab-397c-4e07-aa59-5e38d941813e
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
correlation: qa-8bd52a9e-8045-49df-89d1-c85858bb2aec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bd52a9e-8045-49df-89d1-c85858bb2aec
Content-Type: application/json

--- request body ---
{"handle":"qa-59e582233b06","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bd52a9e-8045-49df-89d1-c85858bb2aec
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8bd52a9e-8045-49df-89d1-c85858bb2aec"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a5df7240-db7e-41f2-b25b-6194b2c0caf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5df7240-db7e-41f2-b25b-6194b2c0caf0
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a5df7240-db7e-41f2-b25b-6194b2c0caf0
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
correlation: qa-8c6bb76c-016f-4da0-a3bb-8818d40cf087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c6bb76c-016f-4da0-a3bb-8818d40cf087
Content-Type: application/json

--- request body ---
{"handle":"qa-9a9e2d8a2424","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c6bb76c-016f-4da0-a3bb-8818d40cf087
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8c6bb76c-016f-4da0-a3bb-8818d40cf087"}
```
