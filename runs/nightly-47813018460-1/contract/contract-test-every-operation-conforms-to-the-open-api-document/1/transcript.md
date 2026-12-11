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
| 1 | `POST /v1/accounts` | 201 | 513 | `qa-fbbbded2-00b5-42f2-829f-fb69946a4373` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-6e41bc27-87c6-46e6-bcfb-faf2a3c4bd7f` |
| 3 | `GET /health` | 200 | 51 | `qa-d95921a0-b958-4ecf-9d0f-0d7d7d78c2dd` |
| 4 | `POST /v1/auth/token` | 200 | 57 | `qa-8dfcff60-78a5-43f1-b96f-d5fb08f9e92d` |
| 5 | `GET /v1/accounts/me` | 200 | 27 | `qa-8e14f486-9926-41ba-a839-41ff22f4335d` |
| 6 | `PATCH /v1/accounts/me` | 200 | 28 | `qa-d667be2f-6942-47d3-8570-7daa8597325b` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 33 | `qa-d559b086-bb2b-45ea-b8ce-e1546a87dba3` |
| 8 | `POST /v1/conversations` | 201 | 20 | `qa-e2240ad6-b381-4a5b-8d33-d42c3791e3f4` |
| 9 | `GET /v1/conversations` | 200 | 12 | `qa-a3c74189-b2f0-413e-9dd9-0ce805a9b536` |
| 10 | `POST /v1/auth/token` | 200 | 11 | `qa-e26e32b1-3d55-4920-9317-8e58ff79b6f2` |
| 11 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-1361ebc9-b719-454b-b20c-14c0939e6660` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 17 | `qa-1a468ceb-3d10-4a09-9459-b12539a3fe9c` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-6e624466-1ba9-46e0-835c-e9780dafd269` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 17 | `qa-e8146bfc-348c-4d1c-8fda-c9af46e76e12` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 17 | `qa-a7ee8c59-9855-459b-9bbe-46a77fdf38ce` |
| 16 | `GET /v1/credits/balance` | 200 | 12 | `qa-214c3471-b0c8-483d-b407-bd692f7da9d2` |
| 17 | `GET /v1/credits/ledger` | 200 | 11 | `qa-3e0918db-c4d1-4b81-a119-5449c09f3479` |
| 18 | `POST /v1/credits/purchases` | 201 | 16 | `qa-05791620-b700-4434-bd5b-1dd3fcede8d4` |
| 19 | `GET /v1/admin/stats` | 403 | 8 | `qa-5e8d6635-5f9b-45bf-9c30-067fffa41452` |
| 20 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-518d5197-2338-4a43-9b3e-8178fd80e30d` |
| 21 | `POST /v1/auth/token` | 401 | 8 | `qa-161da9d4-306e-438b-b33a-db41ff5d8e59` |
| 22 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-bbb4406d-adf4-42d1-b837-d0126cc52b47` |
| 23 | `POST /v1/auth/token` | 401 | 40 | `qa-afc59bd1-aa36-4a0c-8b05-3848cbedef1a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fbbbded2-00b5-42f2-829f-fb69946a4373

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbbbded2-00b5-42f2-829f-fb69946a4373
Content-Type: application/json

--- request body ---
{"handle":"qa-17fc43ddfb46","displayName":"QA 17fc43ddfb46","password":"****","region":"eu"}

--- response: 201 in 513 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbbbded2-00b5-42f2-829f-fb69946a4373
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-17fc43ddfb46
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c7e3f28f-39a3-4df0-b005-2bde9c3ff8c9","handle":"qa-17fc43ddfb46","displayName":"QA 17fc43ddfb46","region":"eu","role":"user","createdAt":"2026-12-07T11:44:48.109439696Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6e41bc27-87c6-46e6-bcfb-faf2a3c4bd7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e41bc27-87c6-46e6-bcfb-faf2a3c4bd7f
Content-Type: application/json

--- request body ---
{"handle":"qa-e0e568656a1d","displayName":"QA e0e568656a1d","password":"****","region":"us"}

--- response: 201 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e41bc27-87c6-46e6-bcfb-faf2a3c4bd7f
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
Location: /v1/accounts/qa-e0e568656a1d
X-Served-Region: us
Content-Length: 181

{"id":"acc_0ad98d68-5e41-4c22-bf62-b5c22e1f0265","handle":"qa-e0e568656a1d","displayName":"QA e0e568656a1d","region":"us","role":"user","createdAt":"2026-12-07T11:44:48.557100815Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-d95921a0-b958-4ecf-9d0f-0d7d7d78c2dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d95921a0-b958-4ecf-9d0f-0d7d7d78c2dd
Content-Type: application/json

--- response: 200 in 51 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d95921a0-b958-4ecf-9d0f-0d7d7d78c2dd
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
correlation: qa-8dfcff60-78a5-43f1-b96f-d5fb08f9e92d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dfcff60-78a5-43f1-b96f-d5fb08f9e92d
Content-Type: application/json

--- request body ---
{"handle":"qa-17fc43ddfb46","password":"****"}

--- response: 200 in 57 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8dfcff60-78a5-43f1-b96f-d5fb08f9e92d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c7e3f28f-39a3-4df0-b005-2bde9c3ff8c9"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e14f486-9926-41ba-a839-41ff22f4335d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e14f486-9926-41ba-a839-41ff22f4335d
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e14f486-9926-41ba-a839-41ff22f4335d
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

{"id":"acc_c7e3f28f-39a3-4df0-b005-2bde9c3ff8c9","handle":"qa-17fc43ddfb46","displayName":"QA 17fc43ddfb46","region":"eu","role":"user","createdAt":"2026-12-07T11:44:48.109439696Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-d667be2f-6942-47d3-8570-7daa8597325b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d667be2f-6942-47d3-8570-7daa8597325b
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d667be2f-6942-47d3-8570-7daa8597325b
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

{"id":"acc_c7e3f28f-39a3-4df0-b005-2bde9c3ff8c9","handle":"qa-17fc43ddfb46","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-07T11:44:48.109439696Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-e0e568656a1d
correlation: qa-d559b086-bb2b-45ea-b8ce-e1546a87dba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d559b086-bb2b-45ea-b8ce-e1546a87dba3
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d559b086-bb2b-45ea-b8ce-e1546a87dba3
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

{"handle":"qa-e0e568656a1d","displayName":"QA e0e568656a1d","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-e2240ad6-b381-4a5b-8d33-d42c3791e3f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2240ad6-b381-4a5b-8d33-d42c3791e3f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e0e568656a1d","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2240ad6-b381-4a5b-8d33-d42c3791e3f4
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
Location: /v1/conversations/cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221
X-Data-Region: us
Content-Length: 238

{"id":"cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-17fc43ddfb46","qa-e0e568656a1d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:48.943259682Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-a3c74189-b2f0-413e-9dd9-0ce805a9b536

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3c74189-b2f0-413e-9dd9-0ce805a9b536
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3c74189-b2f0-413e-9dd9-0ce805a9b536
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

{"items":[{"id":"cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-17fc43ddfb46","qa-e0e568656a1d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:48.943259682Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e26e32b1-3d55-4920-9317-8e58ff79b6f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e26e32b1-3d55-4920-9317-8e58ff79b6f2
Content-Type: application/json

--- request body ---
{"handle":"qa-e0e568656a1d","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e26e32b1-3d55-4920-9317-8e58ff79b6f2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0ad98d68-5e41-4c22-bf62-b5c22e1f0265"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221
correlation: qa-1361ebc9-b719-454b-b20c-14c0939e6660

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1361ebc9-b719-454b-b20c-14c0939e6660
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-1361ebc9-b719-454b-b20c-14c0939e6660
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

{"id":"cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-17fc43ddfb46","qa-e0e568656a1d"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-07T11:44:48.943259682Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221/messages
correlation: qa-1a468ceb-3d10-4a09-9459-b12539a3fe9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a468ceb-3d10-4a09-9459-b12539a3fe9c
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a468ceb-3d10-4a09-9459-b12539a3fe9c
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

{"items":[{"id":"msg_effd0ee5-00d1-44d6-8c18-6b8d22ddc184","conversationId":"cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221","sender":"qa-17fc43ddfb46","body":"Hi","createdAt":"2026-12-07T11:44:48.943315134Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221/messages
correlation: qa-6e624466-1ba9-46e0-835c-e9780dafd269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e624466-1ba9-46e0-835c-e9780dafd269
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e624466-1ba9-46e0-835c-e9780dafd269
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

{"id":"msg_8b03e6fa-2f8a-4428-a748-028d3d176d33","conversationId":"cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221","sender":"qa-e0e568656a1d","body":"Reply","createdAt":"2026-12-07T11:44:49.070049307Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221/read
correlation: qa-e8146bfc-348c-4d1c-8fda-c9af46e76e12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8146bfc-348c-4d1c-8fda-c9af46e76e12
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8146bfc-348c-4d1c-8fda-c9af46e76e12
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

{"conversationId":"cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221/close
correlation: qa-a7ee8c59-9855-459b-9bbe-46a77fdf38ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7ee8c59-9855-459b-9bbe-46a77fdf38ce
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7ee8c59-9855-459b-9bbe-46a77fdf38ce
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

{"id":"cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-17fc43ddfb46","qa-e0e568656a1d"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-07T11:44:48.943259682Z","closedAt":"2026-12-07T11:44:49.154663833Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-214c3471-b0c8-483d-b407-bd692f7da9d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-214c3471-b0c8-483d-b407-bd692f7da9d2
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-214c3471-b0c8-483d-b407-bd692f7da9d2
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

{"balance":4,"currency":"credits","accountId":"acc_c7e3f28f-39a3-4df0-b005-2bde9c3ff8c9"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3e0918db-c4d1-4b81-a119-5449c09f3479

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e0918db-c4d1-4b81-a119-5449c09f3479
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e0918db-c4d1-4b81-a119-5449c09f3479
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

{"items":[{"id":"led_6c4177c0-72c6-48f7-bfda-83b5bef5019d","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-07T11:44:48.109465675Z"},{"id":"led_c3d908e7-f1f5-47a8-96ad-bf1cc6bea5b3","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_672ccb7b-2ec2-4696-ab0c-1c71c323f221","createdAt":"2026-12-07T11:44:48.943217129Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-05791620-b700-4434-bd5b-1dd3fcede8d4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ee220514e0fd4e9084cf4a8db78a0725
X-Correlation-Id: qa-05791620-b700-4434-bd5b-1dd3fcede8d4
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-05791620-b700-4434-bd5b-1dd3fcede8d4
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
Location: /v1/credits/purchases/pur_3bfe1006-c11e-4b6b-b631-11c887ffcff1
Content-Length: 144

{"id":"pur_3bfe1006-c11e-4b6b-b631-11c887ffcff1","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-07T11:44:49.227631957Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-5e8d6635-5f9b-45bf-9c30-067fffa41452

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e8d6635-5f9b-45bf-9c30-067fffa41452
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e8d6635-5f9b-45bf-9c30-067fffa41452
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-5e8d6635-5f9b-45bf-9c30-067fffa41452"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-518d5197-2338-4a43-9b3e-8178fd80e30d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-518d5197-2338-4a43-9b3e-8178fd80e30d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-518d5197-2338-4a43-9b3e-8178fd80e30d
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
correlation: qa-161da9d4-306e-438b-b33a-db41ff5d8e59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-161da9d4-306e-438b-b33a-db41ff5d8e59
Content-Type: application/json

--- request body ---
{"handle":"qa-e0e568656a1d","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-161da9d4-306e-438b-b33a-db41ff5d8e59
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-161da9d4-306e-438b-b33a-db41ff5d8e59"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bbb4406d-adf4-42d1-b837-d0126cc52b47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbb4406d-adf4-42d1-b837-d0126cc52b47
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bbb4406d-adf4-42d1-b837-d0126cc52b47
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
correlation: qa-afc59bd1-aa36-4a0c-8b05-3848cbedef1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afc59bd1-aa36-4a0c-8b05-3848cbedef1a
Content-Type: application/json

--- request body ---
{"handle":"qa-17fc43ddfb46","password":"****"}

--- response: 401 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afc59bd1-aa36-4a0c-8b05-3848cbedef1a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afc59bd1-aa36-4a0c-8b05-3848cbedef1a"}
```
