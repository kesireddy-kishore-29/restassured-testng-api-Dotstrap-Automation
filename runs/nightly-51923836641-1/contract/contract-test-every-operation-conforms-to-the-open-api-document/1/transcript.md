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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-ad5d0a65-f749-47c9-9e3f-0c1e283bedb9` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-34288ec2-6d30-4991-a4b8-aaf091222bf6` |
| 3 | `GET /health` | 200 | 7 | `qa-0528e08f-05c5-4f1c-9e6f-7f077c8b43b2` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-b6afa937-198a-4482-bfd7-a7bb14482a6e` |
| 5 | `GET /v1/accounts/me` | 200 | 2 | `qa-0e36f852-7e3b-402c-92f6-9f8009997e3f` |
| 6 | `PATCH /v1/accounts/me` | 200 | 6 | `qa-430cb8a5-666b-452a-88ea-ef43c3b83261` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-1b01db9d-d6d7-4755-987e-db1c6d010ae0` |
| 8 | `POST /v1/conversations` | 201 | 7 | `qa-57bb7187-682a-4129-aab3-9dfd617b1bef` |
| 9 | `GET /v1/conversations` | 200 | 11 | `qa-7431510b-e78c-491c-abf1-6072e0047196` |
| 10 | `POST /v1/auth/token` | 200 | 8 | `qa-6f36f1c7-7f7a-49b0-a76d-19690abb85e0` |
| 11 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-a937c8b0-4e19-4def-8736-eb74ab126a68` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-71911951-7f6b-4d8a-bbb4-e450bc57f622` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-45fb0060-185d-42d6-821e-7edafa11675d` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 8 | `qa-d0221264-ceb8-4246-82ca-831ea771401c` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 8 | `qa-bf2fd099-7dd1-4ccc-a6ef-db5de2ba8ddc` |
| 16 | `GET /v1/credits/balance` | 200 | 6 | `qa-a5309097-1ae9-49ac-bc68-6c48a572463d` |
| 17 | `GET /v1/credits/ledger` | 200 | 6 | `qa-97d7bd1f-12cd-436c-a0dd-2c25db9673d2` |
| 18 | `POST /v1/credits/purchases` | 201 | 9 | `qa-d629196c-3b9a-493d-b029-2c18c1632824` |
| 19 | `GET /v1/admin/stats` | 403 | 9 | `qa-c7b203e1-d0e0-470f-8603-83ede9354986` |
| 20 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-c2decda4-0a88-47b2-97ec-79d12cba66b9` |
| 21 | `POST /v1/auth/token` | 401 | 6 | `qa-7080bbcb-acb0-4384-a3cf-781291c5f1d5` |
| 22 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-e6f4ac71-c54b-4455-9551-877a7f4f7b06` |
| 23 | `POST /v1/auth/token` | 401 | 4 | `qa-59cb9b2b-877d-4df2-a5d8-0640817339f5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ad5d0a65-f749-47c9-9e3f-0c1e283bedb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad5d0a65-f749-47c9-9e3f-0c1e283bedb9
Content-Type: application/json

--- request body ---
{"handle":"qa-f4ec25a0db97","displayName":"QA f4ec25a0db97","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad5d0a65-f749-47c9-9e3f-0c1e283bedb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 6
Location: /v1/accounts/qa-f4ec25a0db97
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1af220e4-74e7-4819-b527-088121edd4bd","handle":"qa-f4ec25a0db97","displayName":"QA f4ec25a0db97","region":"eu","role":"user","createdAt":"2026-12-26T08:47:57.226665538Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-34288ec2-6d30-4991-a4b8-aaf091222bf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34288ec2-6d30-4991-a4b8-aaf091222bf6
Content-Type: application/json

--- request body ---
{"handle":"qa-3eee1176179f","displayName":"QA 3eee1176179f","password":"****","region":"us"}

--- response: 201 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-34288ec2-6d30-4991-a4b8-aaf091222bf6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 6
Location: /v1/accounts/qa-3eee1176179f
X-Served-Region: us
Content-Length: 181

{"id":"acc_b8472c6f-8221-40c3-b1d6-e45d3cc98e5a","handle":"qa-3eee1176179f","displayName":"QA 3eee1176179f","region":"us","role":"user","createdAt":"2026-12-26T08:47:57.255994916Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-0528e08f-05c5-4f1c-9e6f-7f077c8b43b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0528e08f-05c5-4f1c-9e6f-7f077c8b43b2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-0528e08f-05c5-4f1c-9e6f-7f077c8b43b2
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
correlation: qa-b6afa937-198a-4482-bfd7-a7bb14482a6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6afa937-198a-4482-bfd7-a7bb14482a6e
Content-Type: application/json

--- request body ---
{"handle":"qa-f4ec25a0db97","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6afa937-198a-4482-bfd7-a7bb14482a6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1af220e4-74e7-4819-b527-088121edd4bd"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e36f852-7e3b-402c-92f6-9f8009997e3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e36f852-7e3b-402c-92f6-9f8009997e3f
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e36f852-7e3b-402c-92f6-9f8009997e3f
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

{"id":"acc_1af220e4-74e7-4819-b527-088121edd4bd","handle":"qa-f4ec25a0db97","displayName":"QA f4ec25a0db97","region":"eu","role":"user","createdAt":"2026-12-26T08:47:57.226665538Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-430cb8a5-666b-452a-88ea-ef43c3b83261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-430cb8a5-666b-452a-88ea-ef43c3b83261
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-430cb8a5-666b-452a-88ea-ef43c3b83261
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

{"id":"acc_1af220e4-74e7-4819-b527-088121edd4bd","handle":"qa-f4ec25a0db97","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-26T08:47:57.226665538Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-3eee1176179f
correlation: qa-1b01db9d-d6d7-4755-987e-db1c6d010ae0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b01db9d-d6d7-4755-987e-db1c6d010ae0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b01db9d-d6d7-4755-987e-db1c6d010ae0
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

{"handle":"qa-3eee1176179f","displayName":"QA 3eee1176179f","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-57bb7187-682a-4129-aab3-9dfd617b1bef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57bb7187-682a-4129-aab3-9dfd617b1bef
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3eee1176179f","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-57bb7187-682a-4129-aab3-9dfd617b1bef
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
Location: /v1/conversations/cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54
X-Data-Region: us
Content-Length: 238

{"id":"cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f4ec25a0db97","qa-3eee1176179f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:57.355898257Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-7431510b-e78c-491c-abf1-6072e0047196

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7431510b-e78c-491c-abf1-6072e0047196
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-7431510b-e78c-491c-abf1-6072e0047196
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

{"items":[{"id":"cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f4ec25a0db97","qa-3eee1176179f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:57.355898257Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-6f36f1c7-7f7a-49b0-a76d-19690abb85e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f36f1c7-7f7a-49b0-a76d-19690abb85e0
Content-Type: application/json

--- request body ---
{"handle":"qa-3eee1176179f","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f36f1c7-7f7a-49b0-a76d-19690abb85e0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b8472c6f-8221-40c3-b1d6-e45d3cc98e5a"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54
correlation: qa-a937c8b0-4e19-4def-8736-eb74ab126a68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a937c8b0-4e19-4def-8736-eb74ab126a68
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-a937c8b0-4e19-4def-8736-eb74ab126a68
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

{"id":"cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f4ec25a0db97","qa-3eee1176179f"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-26T08:47:57.355898257Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54/messages
correlation: qa-71911951-7f6b-4d8a-bbb4-e450bc57f622

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71911951-7f6b-4d8a-bbb4-e450bc57f622
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-71911951-7f6b-4d8a-bbb4-e450bc57f622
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

{"items":[{"id":"msg_546b1d57-d4a0-4791-9fde-59512403e305","conversationId":"cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54","sender":"qa-f4ec25a0db97","body":"Hi","createdAt":"2026-12-26T08:47:57.355903956Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54/messages
correlation: qa-45fb0060-185d-42d6-821e-7edafa11675d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45fb0060-185d-42d6-821e-7edafa11675d
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-45fb0060-185d-42d6-821e-7edafa11675d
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

{"id":"msg_abccd169-7f78-44d5-8ea7-fc5081efd676","conversationId":"cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54","sender":"qa-3eee1176179f","body":"Reply","createdAt":"2026-12-26T08:47:57.442631960Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54/read
correlation: qa-d0221264-ceb8-4246-82ca-831ea771401c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0221264-ceb8-4246-82ca-831ea771401c
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0221264-ceb8-4246-82ca-831ea771401c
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

{"conversationId":"cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54/close
correlation: qa-bf2fd099-7dd1-4ccc-a6ef-db5de2ba8ddc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf2fd099-7dd1-4ccc-a6ef-db5de2ba8ddc
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf2fd099-7dd1-4ccc-a6ef-db5de2ba8ddc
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

{"id":"cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-f4ec25a0db97","qa-3eee1176179f"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-26T08:47:57.355898257Z","closedAt":"2026-12-26T08:47:57.472000363Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-a5309097-1ae9-49ac-bc68-6c48a572463d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5309097-1ae9-49ac-bc68-6c48a572463d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5309097-1ae9-49ac-bc68-6c48a572463d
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

{"balance":4,"currency":"credits","accountId":"acc_1af220e4-74e7-4819-b527-088121edd4bd"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-97d7bd1f-12cd-436c-a0dd-2c25db9673d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97d7bd1f-12cd-436c-a0dd-2c25db9673d2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-97d7bd1f-12cd-436c-a0dd-2c25db9673d2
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

{"items":[{"id":"led_5a6dddd8-13b2-42d1-baa8-8a7ec7effce8","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-26T08:47:57.226674493Z"},{"id":"led_3c51123f-3e22-453b-aa38-ed661383f404","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_edb3054f-2d77-4509-8752-0ac0d3f40b54","createdAt":"2026-12-26T08:47:57.355883702Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d629196c-3b9a-493d-b029-2c18c1632824

--- request headers ---
Accept: application/json
Idempotency-Key: qa-802aa2eaff7845819020c86ac48fcc49
X-Correlation-Id: qa-d629196c-3b9a-493d-b029-2c18c1632824
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-d629196c-3b9a-493d-b029-2c18c1632824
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
Location: /v1/credits/purchases/pur_6b048432-ce22-4cb4-85d6-91b1c7318940
Content-Length: 144

{"id":"pur_6b048432-ce22-4cb4-85d6-91b1c7318940","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-26T08:47:57.518465919Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-c7b203e1-d0e0-470f-8603-83ede9354986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7b203e1-d0e0-470f-8603-83ede9354986
Content-Type: application/json

--- response: 403 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7b203e1-d0e0-470f-8603-83ede9354986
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-c7b203e1-d0e0-470f-8603-83ede9354986"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c2decda4-0a88-47b2-97ec-79d12cba66b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2decda4-0a88-47b2-97ec-79d12cba66b9
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c2decda4-0a88-47b2-97ec-79d12cba66b9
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
correlation: qa-7080bbcb-acb0-4384-a3cf-781291c5f1d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7080bbcb-acb0-4384-a3cf-781291c5f1d5
Content-Type: application/json

--- request body ---
{"handle":"qa-3eee1176179f","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7080bbcb-acb0-4384-a3cf-781291c5f1d5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7080bbcb-acb0-4384-a3cf-781291c5f1d5"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e6f4ac71-c54b-4455-9551-877a7f4f7b06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6f4ac71-c54b-4455-9551-877a7f4f7b06
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e6f4ac71-c54b-4455-9551-877a7f4f7b06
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
correlation: qa-59cb9b2b-877d-4df2-a5d8-0640817339f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59cb9b2b-877d-4df2-a5d8-0640817339f5
Content-Type: application/json

--- request body ---
{"handle":"qa-f4ec25a0db97","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59cb9b2b-877d-4df2-a5d8-0640817339f5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-59cb9b2b-877d-4df2-a5d8-0640817339f5"}
```
