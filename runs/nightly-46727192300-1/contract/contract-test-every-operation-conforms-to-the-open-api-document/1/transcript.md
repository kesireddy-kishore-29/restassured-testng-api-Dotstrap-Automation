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
| 1 | `POST /v1/accounts` | 201 | 507 | `qa-4dc8d254-3797-4223-8396-688267d3eefd` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-13c1a7b8-a2f5-47e3-9e03-5137c1a6bded` |
| 3 | `GET /health` | 200 | 61 | `qa-013a8f2f-cd8a-4e1e-a6c4-237c9e9c369e` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-eb6e69cb-f42b-4608-8648-711bf43ebf44` |
| 5 | `GET /v1/accounts/me` | 200 | 20 | `qa-1acc6a0e-a8f7-4772-8819-0b2900617af9` |
| 6 | `PATCH /v1/accounts/me` | 200 | 21 | `qa-18ed321f-5238-4497-ad08-9924a4124539` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 22 | `qa-61839fd9-bee7-4586-8f6b-18cc47413fa6` |
| 8 | `POST /v1/conversations` | 201 | 23 | `qa-95b585d4-ca7e-43e8-a313-b0da0e6f98f3` |
| 9 | `GET /v1/conversations` | 200 | 16 | `qa-d052267b-0e3c-4e12-a28b-8769a808de54` |
| 10 | `POST /v1/auth/token` | 200 | 23 | `qa-d3c742f1-cc14-42e5-ae6b-0bcf4a0c9e44` |
| 11 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-62044d59-5588-468e-a975-2a44f9e39912` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 11 | `qa-9db06a63-825b-4de0-8ee6-f14371883642` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-5a6e10b9-06a5-4462-8221-66f40edf066d` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 20 | `qa-cc61080e-727e-475e-a09a-361a87d3ba7d` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 21 | `qa-89b44542-6f12-4066-880e-ce1575ee3cfe` |
| 16 | `GET /v1/credits/balance` | 200 | 8 | `qa-bd39ac95-a5d9-42df-b1be-1d37f70242d3` |
| 17 | `GET /v1/credits/ledger` | 200 | 9 | `qa-639f9e92-a84f-4eae-a4f5-5418802a61ae` |
| 18 | `POST /v1/credits/purchases` | 201 | 10 | `qa-b822e21a-48bf-4c90-97b1-b0ea8dde7b43` |
| 19 | `GET /v1/admin/stats` | 403 | 7 | `qa-c99f0046-4f04-4d6a-b462-f45cdad18362` |
| 20 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-ad0b28ef-ab68-4aad-8120-6af1915a7cec` |
| 21 | `POST /v1/auth/token` | 401 | 13 | `qa-a8014360-fe97-4913-82d5-1e078661f8a0` |
| 22 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-ccbf4c91-ab39-4b30-a652-f9154278fb0d` |
| 23 | `POST /v1/auth/token` | 401 | 33 | `qa-2d266d42-f092-4474-8602-c4b3ba07938a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4dc8d254-3797-4223-8396-688267d3eefd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dc8d254-3797-4223-8396-688267d3eefd
Content-Type: application/json

--- request body ---
{"handle":"qa-f5a2df6a2fb6","displayName":"QA f5a2df6a2fb6","password":"****","region":"eu"}

--- response: 201 in 507 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dc8d254-3797-4223-8396-688267d3eefd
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
Location: /v1/accounts/qa-f5a2df6a2fb6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_89d2652d-4b04-42af-838f-323955eb4f65","handle":"qa-f5a2df6a2fb6","displayName":"QA f5a2df6a2fb6","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.768785056Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-13c1a7b8-a2f5-47e3-9e03-5137c1a6bded

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13c1a7b8-a2f5-47e3-9e03-5137c1a6bded
Content-Type: application/json

--- request body ---
{"handle":"qa-b9e85c3daa1f","displayName":"QA b9e85c3daa1f","password":"****","region":"us"}

--- response: 201 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-13c1a7b8-a2f5-47e3-9e03-5137c1a6bded
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-b9e85c3daa1f
X-Served-Region: us
Content-Length: 181

{"id":"acc_31d9706d-550b-48da-93f1-256a3bc17a27","handle":"qa-b9e85c3daa1f","displayName":"QA b9e85c3daa1f","region":"us","role":"user","createdAt":"2026-12-01T19:31:39.252310204Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-013a8f2f-cd8a-4e1e-a6c4-237c9e9c369e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-013a8f2f-cd8a-4e1e-a6c4-237c9e9c369e
Content-Type: application/json

--- response: 200 in 61 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-013a8f2f-cd8a-4e1e-a6c4-237c9e9c369e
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
correlation: qa-eb6e69cb-f42b-4608-8648-711bf43ebf44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb6e69cb-f42b-4608-8648-711bf43ebf44
Content-Type: application/json

--- request body ---
{"handle":"qa-f5a2df6a2fb6","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb6e69cb-f42b-4608-8648-711bf43ebf44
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_89d2652d-4b04-42af-838f-323955eb4f65"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-1acc6a0e-a8f7-4772-8819-0b2900617af9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1acc6a0e-a8f7-4772-8819-0b2900617af9
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-1acc6a0e-a8f7-4772-8819-0b2900617af9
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

{"id":"acc_89d2652d-4b04-42af-838f-323955eb4f65","handle":"qa-f5a2df6a2fb6","displayName":"QA f5a2df6a2fb6","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.768785056Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-18ed321f-5238-4497-ad08-9924a4124539

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18ed321f-5238-4497-ad08-9924a4124539
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-18ed321f-5238-4497-ad08-9924a4124539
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

{"id":"acc_89d2652d-4b04-42af-838f-323955eb4f65","handle":"qa-f5a2df6a2fb6","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.768785056Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-b9e85c3daa1f
correlation: qa-61839fd9-bee7-4586-8f6b-18cc47413fa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61839fd9-bee7-4586-8f6b-18cc47413fa6
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-61839fd9-bee7-4586-8f6b-18cc47413fa6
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

{"handle":"qa-b9e85c3daa1f","displayName":"QA b9e85c3daa1f","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-95b585d4-ca7e-43e8-a313-b0da0e6f98f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95b585d4-ca7e-43e8-a313-b0da0e6f98f3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b9e85c3daa1f","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-95b585d4-ca7e-43e8-a313-b0da0e6f98f3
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
Location: /v1/conversations/cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd
X-Data-Region: us
Content-Length: 238

{"id":"cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f5a2df6a2fb6","qa-b9e85c3daa1f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:39.570991399Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-d052267b-0e3c-4e12-a28b-8769a808de54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d052267b-0e3c-4e12-a28b-8769a808de54
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-d052267b-0e3c-4e12-a28b-8769a808de54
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

{"items":[{"id":"cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f5a2df6a2fb6","qa-b9e85c3daa1f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:39.570991399Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d3c742f1-cc14-42e5-ae6b-0bcf4a0c9e44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3c742f1-cc14-42e5-ae6b-0bcf4a0c9e44
Content-Type: application/json

--- request body ---
{"handle":"qa-b9e85c3daa1f","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3c742f1-cc14-42e5-ae6b-0bcf4a0c9e44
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_31d9706d-550b-48da-93f1-256a3bc17a27"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd
correlation: qa-62044d59-5588-468e-a975-2a44f9e39912

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62044d59-5588-468e-a975-2a44f9e39912
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-62044d59-5588-468e-a975-2a44f9e39912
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

{"id":"cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f5a2df6a2fb6","qa-b9e85c3daa1f"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-01T19:31:39.570991399Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd/messages
correlation: qa-9db06a63-825b-4de0-8ee6-f14371883642

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9db06a63-825b-4de0-8ee6-f14371883642
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-9db06a63-825b-4de0-8ee6-f14371883642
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

{"items":[{"id":"msg_70bb613b-2a7d-4431-8123-3fcfc9891ae4","conversationId":"cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd","sender":"qa-f5a2df6a2fb6","body":"Hi","createdAt":"2026-12-01T19:31:39.571046623Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd/messages
correlation: qa-5a6e10b9-06a5-4462-8221-66f40edf066d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a6e10b9-06a5-4462-8221-66f40edf066d
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a6e10b9-06a5-4462-8221-66f40edf066d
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

{"id":"msg_4493ab5b-00e6-4cdb-8f5d-e8d5542bf3b4","conversationId":"cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd","sender":"qa-b9e85c3daa1f","body":"Reply","createdAt":"2026-12-01T19:31:39.694118246Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd/read
correlation: qa-cc61080e-727e-475e-a09a-361a87d3ba7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc61080e-727e-475e-a09a-361a87d3ba7d
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc61080e-727e-475e-a09a-361a87d3ba7d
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

{"conversationId":"cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd/close
correlation: qa-89b44542-6f12-4066-880e-ce1575ee3cfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89b44542-6f12-4066-880e-ce1575ee3cfe
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-89b44542-6f12-4066-880e-ce1575ee3cfe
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

{"id":"cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-f5a2df6a2fb6","qa-b9e85c3daa1f"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-01T19:31:39.570991399Z","closedAt":"2026-12-01T19:31:39.779088001Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-bd39ac95-a5d9-42df-b1be-1d37f70242d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd39ac95-a5d9-42df-b1be-1d37f70242d3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd39ac95-a5d9-42df-b1be-1d37f70242d3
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

{"balance":4,"currency":"credits","accountId":"acc_89d2652d-4b04-42af-838f-323955eb4f65"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-639f9e92-a84f-4eae-a4f5-5418802a61ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-639f9e92-a84f-4eae-a4f5-5418802a61ae
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-639f9e92-a84f-4eae-a4f5-5418802a61ae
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

{"items":[{"id":"led_e02b7264-0f86-4251-8b44-7c4331bf564e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-01T19:31:38.768807217Z"},{"id":"led_d87ae2c1-890e-41e9-b7a3-1fcbc81c479b","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_60f005b9-743c-4da2-864d-3c4701a2a7dd","createdAt":"2026-12-01T19:31:39.570974658Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b822e21a-48bf-4c90-97b1-b0ea8dde7b43

--- request headers ---
Accept: application/json
Idempotency-Key: qa-646a10cc2bfa46149854320aadc0779d
X-Correlation-Id: qa-b822e21a-48bf-4c90-97b1-b0ea8dde7b43
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-b822e21a-48bf-4c90-97b1-b0ea8dde7b43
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
Location: /v1/credits/purchases/pur_ebee22ad-75ad-4949-b6c0-cb19560499e0
Content-Length: 144

{"id":"pur_ebee22ad-75ad-4949-b6c0-cb19560499e0","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-01T19:31:39.837299595Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-c99f0046-4f04-4d6a-b462-f45cdad18362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c99f0046-4f04-4d6a-b462-f45cdad18362
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c99f0046-4f04-4d6a-b462-f45cdad18362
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-c99f0046-4f04-4d6a-b462-f45cdad18362"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad0b28ef-ab68-4aad-8120-6af1915a7cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad0b28ef-ab68-4aad-8120-6af1915a7cec
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad0b28ef-ab68-4aad-8120-6af1915a7cec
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
correlation: qa-a8014360-fe97-4913-82d5-1e078661f8a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8014360-fe97-4913-82d5-1e078661f8a0
Content-Type: application/json

--- request body ---
{"handle":"qa-b9e85c3daa1f","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8014360-fe97-4913-82d5-1e078661f8a0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8014360-fe97-4913-82d5-1e078661f8a0"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ccbf4c91-ab39-4b30-a652-f9154278fb0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccbf4c91-ab39-4b30-a652-f9154278fb0d
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ccbf4c91-ab39-4b30-a652-f9154278fb0d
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
correlation: qa-2d266d42-f092-4474-8602-c4b3ba07938a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d266d42-f092-4474-8602-c4b3ba07938a
Content-Type: application/json

--- request body ---
{"handle":"qa-f5a2df6a2fb6","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d266d42-f092-4474-8602-c4b3ba07938a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d266d42-f092-4474-8602-c4b3ba07938a"}
```
