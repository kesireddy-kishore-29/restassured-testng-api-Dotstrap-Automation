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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-ede5e744-f15d-447b-9d4f-6cd1abbc95ee` |
| 2 | `POST /v1/accounts` | 201 | 60 | `qa-55fb2a10-4d8b-4070-8966-4c46f86eb411` |
| 3 | `GET /health` | 200 | 69 | `qa-afb00164-22c0-4703-9336-657edc42521f` |
| 4 | `POST /v1/auth/token` | 200 | 42 | `qa-670c1dd1-2119-45a0-9ed4-aaa07a263595` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-ecd8cf5f-1964-4f5e-85e2-742fcfa01f05` |
| 6 | `PATCH /v1/accounts/me` | 200 | 29 | `qa-64503ae3-38bb-48d3-9d2d-e14e4428d9a9` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-9bbb86ea-7eb7-4b7f-be8f-5b2e861c72fb` |
| 8 | `POST /v1/conversations` | 201 | 22 | `qa-878baa53-f605-4aaf-b4bc-6af5fcd82606` |
| 9 | `GET /v1/conversations` | 200 | 19 | `qa-f72bff48-4441-46ea-ae6d-14472f156a64` |
| 10 | `POST /v1/auth/token` | 200 | 27 | `qa-96e62cd7-aaa7-4488-8e2c-1f3a5f4e62c4` |
| 11 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-0e901b4b-8479-4173-949b-a45573bf5f8d` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-b6a84834-d067-42bc-8bd5-de49b6f9b9c1` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-80e10719-3f6a-456d-b52a-834ec4454f9b` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 28 | `qa-5ac032f6-d9d1-45e3-bc7e-51c80634e485` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 22 | `qa-27cf5f25-f8c3-4be0-b0ef-e32d4a98452b` |
| 16 | `GET /v1/credits/balance` | 200 | 16 | `qa-7abb4fb7-cf9e-4473-867b-3db996b9f012` |
| 17 | `GET /v1/credits/ledger` | 200 | 10 | `qa-5467d477-20bc-4372-be1f-ae4b397b62c4` |
| 18 | `POST /v1/credits/purchases` | 201 | 17 | `qa-a170d43a-437b-432c-b4ff-4de463da7bb3` |
| 19 | `GET /v1/admin/stats` | 403 | 20 | `qa-2d6bbb64-8ad9-44d8-99b9-fc11fb1fadd6` |
| 20 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-2e0fd301-8ca9-47e2-9cfa-83e0a2105560` |
| 21 | `POST /v1/auth/token` | 401 | 34 | `qa-2934b840-4976-459b-9e6f-3e34c7a3544e` |
| 22 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-29e2a276-c1d6-4cb5-b28e-4fc8306a4ad4` |
| 23 | `POST /v1/auth/token` | 401 | 36 | `qa-fd838c5b-22fd-4aae-9f31-42f3be335ba3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ede5e744-f15d-447b-9d4f-6cd1abbc95ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ede5e744-f15d-447b-9d4f-6cd1abbc95ee
Content-Type: application/json

--- request body ---
{"handle":"qa-874b47e217b8","displayName":"QA 874b47e217b8","password":"****","region":"eu"}

--- response: 201 in 484 ms ---
Date: Fri, 11 Dec 2026 18:22:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ede5e744-f15d-447b-9d4f-6cd1abbc95ee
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
Location: /v1/accounts/qa-874b47e217b8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8a80a77d-99d4-4204-b072-86dccd15d07c","handle":"qa-874b47e217b8","displayName":"QA 874b47e217b8","region":"eu","role":"user","createdAt":"2026-12-11T18:22:14.571151937Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-55fb2a10-4d8b-4070-8966-4c46f86eb411

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55fb2a10-4d8b-4070-8966-4c46f86eb411
Content-Type: application/json

--- request body ---
{"handle":"qa-448149eadb27","displayName":"QA 448149eadb27","password":"****","region":"us"}

--- response: 201 in 60 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-55fb2a10-4d8b-4070-8966-4c46f86eb411
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-448149eadb27
X-Served-Region: us
Content-Length: 181

{"id":"acc_3a749785-5501-4a77-b1df-649a878ac65d","handle":"qa-448149eadb27","displayName":"QA 448149eadb27","region":"us","role":"user","createdAt":"2026-12-11T18:22:15.063339488Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-afb00164-22c0-4703-9336-657edc42521f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afb00164-22c0-4703-9336-657edc42521f
Content-Type: application/json

--- response: 200 in 69 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-afb00164-22c0-4703-9336-657edc42521f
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
correlation: qa-670c1dd1-2119-45a0-9ed4-aaa07a263595

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-670c1dd1-2119-45a0-9ed4-aaa07a263595
Content-Type: application/json

--- request body ---
{"handle":"qa-874b47e217b8","password":"****"}

--- response: 200 in 42 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-670c1dd1-2119-45a0-9ed4-aaa07a263595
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a80a77d-99d4-4204-b072-86dccd15d07c"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-ecd8cf5f-1964-4f5e-85e2-742fcfa01f05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecd8cf5f-1964-4f5e-85e2-742fcfa01f05
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecd8cf5f-1964-4f5e-85e2-742fcfa01f05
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

{"id":"acc_8a80a77d-99d4-4204-b072-86dccd15d07c","handle":"qa-874b47e217b8","displayName":"QA 874b47e217b8","region":"eu","role":"user","createdAt":"2026-12-11T18:22:14.571151937Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-64503ae3-38bb-48d3-9d2d-e14e4428d9a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64503ae3-38bb-48d3-9d2d-e14e4428d9a9
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 29 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-64503ae3-38bb-48d3-9d2d-e14e4428d9a9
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

{"id":"acc_8a80a77d-99d4-4204-b072-86dccd15d07c","handle":"qa-874b47e217b8","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-11T18:22:14.571151937Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-448149eadb27
correlation: qa-9bbb86ea-7eb7-4b7f-be8f-5b2e861c72fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bbb86ea-7eb7-4b7f-be8f-5b2e861c72fb
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bbb86ea-7eb7-4b7f-be8f-5b2e861c72fb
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

{"handle":"qa-448149eadb27","displayName":"QA 448149eadb27","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-878baa53-f605-4aaf-b4bc-6af5fcd82606

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-878baa53-f605-4aaf-b4bc-6af5fcd82606
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-448149eadb27","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-878baa53-f605-4aaf-b4bc-6af5fcd82606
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
Location: /v1/conversations/cnv_57015f23-0225-4c1a-821c-d7fa469a2118
X-Data-Region: us
Content-Length: 238

{"id":"cnv_57015f23-0225-4c1a-821c-d7fa469a2118","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-874b47e217b8","qa-448149eadb27"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.371911179Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-f72bff48-4441-46ea-ae6d-14472f156a64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f72bff48-4441-46ea-ae6d-14472f156a64
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f72bff48-4441-46ea-ae6d-14472f156a64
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

{"items":[{"id":"cnv_57015f23-0225-4c1a-821c-d7fa469a2118","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-874b47e217b8","qa-448149eadb27"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.371911179Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-96e62cd7-aaa7-4488-8e2c-1f3a5f4e62c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96e62cd7-aaa7-4488-8e2c-1f3a5f4e62c4
Content-Type: application/json

--- request body ---
{"handle":"qa-448149eadb27","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-96e62cd7-aaa7-4488-8e2c-1f3a5f4e62c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a749785-5501-4a77-b1df-649a878ac65d"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_57015f23-0225-4c1a-821c-d7fa469a2118
correlation: qa-0e901b4b-8479-4173-949b-a45573bf5f8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e901b4b-8479-4173-949b-a45573bf5f8d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e901b4b-8479-4173-949b-a45573bf5f8d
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

{"id":"cnv_57015f23-0225-4c1a-821c-d7fa469a2118","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-874b47e217b8","qa-448149eadb27"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-11T18:22:15.371911179Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_57015f23-0225-4c1a-821c-d7fa469a2118/messages
correlation: qa-b6a84834-d067-42bc-8bd5-de49b6f9b9c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6a84834-d067-42bc-8bd5-de49b6f9b9c1
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6a84834-d067-42bc-8bd5-de49b6f9b9c1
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

{"items":[{"id":"msg_0733a519-3551-43e8-bdd1-eec0dbfabd99","conversationId":"cnv_57015f23-0225-4c1a-821c-d7fa469a2118","sender":"qa-874b47e217b8","body":"Hi","createdAt":"2026-12-11T18:22:15.371944629Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_57015f23-0225-4c1a-821c-d7fa469a2118/messages
correlation: qa-80e10719-3f6a-456d-b52a-834ec4454f9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80e10719-3f6a-456d-b52a-834ec4454f9b
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-80e10719-3f6a-456d-b52a-834ec4454f9b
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

{"id":"msg_be0fb750-d816-47f2-9097-a5246ae4ddc4","conversationId":"cnv_57015f23-0225-4c1a-821c-d7fa469a2118","sender":"qa-448149eadb27","body":"Reply","createdAt":"2026-12-11T18:22:15.539929032Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_57015f23-0225-4c1a-821c-d7fa469a2118/read
correlation: qa-5ac032f6-d9d1-45e3-bc7e-51c80634e485

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ac032f6-d9d1-45e3-bc7e-51c80634e485
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ac032f6-d9d1-45e3-bc7e-51c80634e485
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

{"conversationId":"cnv_57015f23-0225-4c1a-821c-d7fa469a2118","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_57015f23-0225-4c1a-821c-d7fa469a2118/close
correlation: qa-27cf5f25-f8c3-4be0-b0ef-e32d4a98452b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27cf5f25-f8c3-4be0-b0ef-e32d4a98452b
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-27cf5f25-f8c3-4be0-b0ef-e32d4a98452b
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

{"id":"cnv_57015f23-0225-4c1a-821c-d7fa469a2118","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-874b47e217b8","qa-448149eadb27"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.371911179Z","closedAt":"2026-12-11T18:22:15.628127510Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-7abb4fb7-cf9e-4473-867b-3db996b9f012

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7abb4fb7-cf9e-4473-867b-3db996b9f012
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7abb4fb7-cf9e-4473-867b-3db996b9f012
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

{"balance":4,"currency":"credits","accountId":"acc_8a80a77d-99d4-4204-b072-86dccd15d07c"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-5467d477-20bc-4372-be1f-ae4b397b62c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5467d477-20bc-4372-be1f-ae4b397b62c4
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5467d477-20bc-4372-be1f-ae4b397b62c4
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

{"items":[{"id":"led_8265a495-9606-4ea1-b483-6df0ab942b34","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-11T18:22:14.571523353Z"},{"id":"led_f7eb0adc-cf11-43a6-90af-93a1f452474e","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_57015f23-0225-4c1a-821c-d7fa469a2118","createdAt":"2026-12-11T18:22:15.371893863Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a170d43a-437b-432c-b4ff-4de463da7bb3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-033bc61ffed5446bb5a48b55ec9278a7
X-Correlation-Id: qa-a170d43a-437b-432c-b4ff-4de463da7bb3
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a170d43a-437b-432c-b4ff-4de463da7bb3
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
Location: /v1/credits/purchases/pur_5c07290f-59d9-4385-ab9e-95ec32ccbe6e
Content-Length: 144

{"id":"pur_5c07290f-59d9-4385-ab9e-95ec32ccbe6e","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-11T18:22:15.711414580Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-2d6bbb64-8ad9-44d8-99b9-fc11fb1fadd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d6bbb64-8ad9-44d8-99b9-fc11fb1fadd6
Content-Type: application/json

--- response: 403 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d6bbb64-8ad9-44d8-99b9-fc11fb1fadd6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-2d6bbb64-8ad9-44d8-99b9-fc11fb1fadd6"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2e0fd301-8ca9-47e2-9cfa-83e0a2105560

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e0fd301-8ca9-47e2-9cfa-83e0a2105560
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2e0fd301-8ca9-47e2-9cfa-83e0a2105560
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
correlation: qa-2934b840-4976-459b-9e6f-3e34c7a3544e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2934b840-4976-459b-9e6f-3e34c7a3544e
Content-Type: application/json

--- request body ---
{"handle":"qa-448149eadb27","password":"****"}

--- response: 401 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2934b840-4976-459b-9e6f-3e34c7a3544e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2934b840-4976-459b-9e6f-3e34c7a3544e"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29e2a276-c1d6-4cb5-b28e-4fc8306a4ad4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29e2a276-c1d6-4cb5-b28e-4fc8306a4ad4
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29e2a276-c1d6-4cb5-b28e-4fc8306a4ad4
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
correlation: qa-fd838c5b-22fd-4aae-9f31-42f3be335ba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd838c5b-22fd-4aae-9f31-42f3be335ba3
Content-Type: application/json

--- request body ---
{"handle":"qa-874b47e217b8","password":"****"}

--- response: 401 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd838c5b-22fd-4aae-9f31-42f3be335ba3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fd838c5b-22fd-4aae-9f31-42f3be335ba3"}
```
