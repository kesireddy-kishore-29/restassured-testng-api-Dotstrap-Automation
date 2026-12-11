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
| 1 | `POST /v1/accounts` | 201 | 316 | `qa-1b320711-12bc-4901-ae8e-08664b9f1c26` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-a46c7985-e902-4b12-bb9a-500c0d5a6457` |
| 3 | `GET /health` | 200 | 31 | `qa-096dc377-cf8b-4edc-bd56-84a7de601399` |
| 4 | `POST /v1/auth/token` | 200 | 27 | `qa-79f00e20-cc0c-4cca-aac2-310eba97da42` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-5397f894-1748-4932-b8b8-15a54675d48c` |
| 6 | `PATCH /v1/accounts/me` | 200 | 22 | `qa-dc92c4e8-f6d8-4694-925b-b80660925ace` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-ae01a49d-a21f-44ff-8abd-f43fb6755c4e` |
| 8 | `POST /v1/conversations` | 201 | 10 | `qa-efae6c12-d2c6-4bf1-a48a-5b9f9a636864` |
| 9 | `GET /v1/conversations` | 200 | 10 | `qa-e753ea2c-7a0b-4989-b6e9-6af901b2d501` |
| 10 | `POST /v1/auth/token` | 200 | 30 | `qa-4518565c-0d78-4090-b8f4-052df9b9981c` |
| 11 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-b024a581-346f-4713-ba86-548e491ffc9a` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-eccbb49f-320c-4265-8f45-382189178ed0` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-21d86083-f4da-44c7-ae9e-d7ebd8cb98bb` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 18 | `qa-9ddb5dc1-6892-4324-9b89-8cf7bb9f5f13` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 9 | `qa-22ce17f8-691a-4300-b7a8-bf0dd1750a90` |
| 16 | `GET /v1/credits/balance` | 200 | 9 | `qa-0fe43829-0bd3-4b2b-b8a8-ea2cc8aeaa6b` |
| 17 | `GET /v1/credits/ledger` | 200 | 15 | `qa-a274f13d-c21e-4849-b1fb-34142f9c3c0a` |
| 18 | `POST /v1/credits/purchases` | 201 | 8 | `qa-9505c09f-3d12-452e-b5a3-c878561a0baf` |
| 19 | `GET /v1/admin/stats` | 403 | 6 | `qa-fbcdf108-5e6f-4b79-8367-b81b077187a6` |
| 20 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-4216c045-8fa4-45c9-aa24-29704836ba12` |
| 21 | `POST /v1/auth/token` | 401 | 8 | `qa-162ff587-b10a-4e8c-ab40-542edc2178f7` |
| 22 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-145b4a99-a54f-4b5d-a38d-ca203cd6c8b9` |
| 23 | `POST /v1/auth/token` | 401 | 17 | `qa-87e3b8cd-8197-4ac0-b47b-e94c9ad2453b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1b320711-12bc-4901-ae8e-08664b9f1c26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b320711-12bc-4901-ae8e-08664b9f1c26
Content-Type: application/json

--- request body ---
{"handle":"qa-d2338860b3ee","displayName":"QA d2338860b3ee","password":"****","region":"eu"}

--- response: 201 in 316 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b320711-12bc-4901-ae8e-08664b9f1c26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-d2338860b3ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1e8b5d46-03f7-4b95-83f9-6a2137b9c16b","handle":"qa-d2338860b3ee","displayName":"QA d2338860b3ee","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.118585781Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a46c7985-e902-4b12-bb9a-500c0d5a6457

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a46c7985-e902-4b12-bb9a-500c0d5a6457
Content-Type: application/json

--- request body ---
{"handle":"qa-8d6265f31a44","displayName":"QA 8d6265f31a44","password":"****","region":"us"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-a46c7985-e902-4b12-bb9a-500c0d5a6457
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
Location: /v1/accounts/qa-8d6265f31a44
X-Served-Region: us
Content-Length: 181

{"id":"acc_eeb38d0b-8e6a-4cad-a8e3-b7b6f6c7d4cd","handle":"qa-8d6265f31a44","displayName":"QA 8d6265f31a44","region":"us","role":"user","createdAt":"2026-12-03T00:40:39.418342975Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-096dc377-cf8b-4edc-bd56-84a7de601399

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-096dc377-cf8b-4edc-bd56-84a7de601399
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-096dc377-cf8b-4edc-bd56-84a7de601399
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
correlation: qa-79f00e20-cc0c-4cca-aac2-310eba97da42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79f00e20-cc0c-4cca-aac2-310eba97da42
Content-Type: application/json

--- request body ---
{"handle":"qa-d2338860b3ee","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-79f00e20-cc0c-4cca-aac2-310eba97da42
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1e8b5d46-03f7-4b95-83f9-6a2137b9c16b"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-5397f894-1748-4932-b8b8-15a54675d48c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5397f894-1748-4932-b8b8-15a54675d48c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5397f894-1748-4932-b8b8-15a54675d48c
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

{"id":"acc_1e8b5d46-03f7-4b95-83f9-6a2137b9c16b","handle":"qa-d2338860b3ee","displayName":"QA d2338860b3ee","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.118585781Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-dc92c4e8-f6d8-4694-925b-b80660925ace

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc92c4e8-f6d8-4694-925b-b80660925ace
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc92c4e8-f6d8-4694-925b-b80660925ace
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

{"id":"acc_1e8b5d46-03f7-4b95-83f9-6a2137b9c16b","handle":"qa-d2338860b3ee","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.118585781Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-8d6265f31a44
correlation: qa-ae01a49d-a21f-44ff-8abd-f43fb6755c4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae01a49d-a21f-44ff-8abd-f43fb6755c4e
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae01a49d-a21f-44ff-8abd-f43fb6755c4e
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

{"handle":"qa-8d6265f31a44","displayName":"QA 8d6265f31a44","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-efae6c12-d2c6-4bf1-a48a-5b9f9a636864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efae6c12-d2c6-4bf1-a48a-5b9f9a636864
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8d6265f31a44","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-efae6c12-d2c6-4bf1-a48a-5b9f9a636864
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
Location: /v1/conversations/cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1
X-Data-Region: us
Content-Length: 238

{"id":"cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-d2338860b3ee","qa-8d6265f31a44"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.605875868Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-e753ea2c-7a0b-4989-b6e9-6af901b2d501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e753ea2c-7a0b-4989-b6e9-6af901b2d501
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-e753ea2c-7a0b-4989-b6e9-6af901b2d501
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

{"items":[{"id":"cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-d2338860b3ee","qa-8d6265f31a44"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.605875868Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-4518565c-0d78-4090-b8f4-052df9b9981c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4518565c-0d78-4090-b8f4-052df9b9981c
Content-Type: application/json

--- request body ---
{"handle":"qa-8d6265f31a44","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-4518565c-0d78-4090-b8f4-052df9b9981c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eeb38d0b-8e6a-4cad-a8e3-b7b6f6c7d4cd"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1
correlation: qa-b024a581-346f-4713-ba86-548e491ffc9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b024a581-346f-4713-ba86-548e491ffc9a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-b024a581-346f-4713-ba86-548e491ffc9a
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

{"id":"cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-d2338860b3ee","qa-8d6265f31a44"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-03T00:40:39.605875868Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1/messages
correlation: qa-eccbb49f-320c-4265-8f45-382189178ed0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eccbb49f-320c-4265-8f45-382189178ed0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-eccbb49f-320c-4265-8f45-382189178ed0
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

{"items":[{"id":"msg_208ccac2-7be1-4195-aa47-d89ea20a6bca","conversationId":"cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1","sender":"qa-d2338860b3ee","body":"Hi","createdAt":"2026-12-03T00:40:39.605897661Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1/messages
correlation: qa-21d86083-f4da-44c7-ae9e-d7ebd8cb98bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21d86083-f4da-44c7-ae9e-d7ebd8cb98bb
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-21d86083-f4da-44c7-ae9e-d7ebd8cb98bb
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

{"id":"msg_ebea1b46-cf2f-4bb7-bec1-b0959cc1a107","conversationId":"cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1","sender":"qa-8d6265f31a44","body":"Reply","createdAt":"2026-12-03T00:40:39.719071963Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1/read
correlation: qa-9ddb5dc1-6892-4324-9b89-8cf7bb9f5f13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ddb5dc1-6892-4324-9b89-8cf7bb9f5f13
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ddb5dc1-6892-4324-9b89-8cf7bb9f5f13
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

{"conversationId":"cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1/close
correlation: qa-22ce17f8-691a-4300-b7a8-bf0dd1750a90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22ce17f8-691a-4300-b7a8-bf0dd1750a90
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-22ce17f8-691a-4300-b7a8-bf0dd1750a90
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

{"id":"cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-d2338860b3ee","qa-8d6265f31a44"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.605875868Z","closedAt":"2026-12-03T00:40:39.764169009Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-0fe43829-0bd3-4b2b-b8a8-ea2cc8aeaa6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fe43829-0bd3-4b2b-b8a8-ea2cc8aeaa6b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fe43829-0bd3-4b2b-b8a8-ea2cc8aeaa6b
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

{"balance":4,"currency":"credits","accountId":"acc_1e8b5d46-03f7-4b95-83f9-6a2137b9c16b"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a274f13d-c21e-4849-b1fb-34142f9c3c0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a274f13d-c21e-4849-b1fb-34142f9c3c0a
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-a274f13d-c21e-4849-b1fb-34142f9c3c0a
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

{"items":[{"id":"led_24b8a902-1fad-40f3-a128-d4ea68367b43","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-03T00:40:39.118595736Z"},{"id":"led_c7a73540-d7bd-42f4-93b5-ef84b40edf04","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_60859d1a-434c-4a5d-9824-a3459d7cadb1","createdAt":"2026-12-03T00:40:39.605847446Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9505c09f-3d12-452e-b5a3-c878561a0baf

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3a5ba2399c0c4c88b1707da6f751f366
X-Correlation-Id: qa-9505c09f-3d12-452e-b5a3-c878561a0baf
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-9505c09f-3d12-452e-b5a3-c878561a0baf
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
Location: /v1/credits/purchases/pur_bc75f77b-f3cf-4883-9644-b25a0f06e5e3
Content-Length: 144

{"id":"pur_bc75f77b-f3cf-4883-9644-b25a0f06e5e3","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-03T00:40:39.820030419Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-fbcdf108-5e6f-4b79-8367-b81b077187a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbcdf108-5e6f-4b79-8367-b81b077187a6
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbcdf108-5e6f-4b79-8367-b81b077187a6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-fbcdf108-5e6f-4b79-8367-b81b077187a6"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4216c045-8fa4-45c9-aa24-29704836ba12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4216c045-8fa4-45c9-aa24-29704836ba12
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4216c045-8fa4-45c9-aa24-29704836ba12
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
correlation: qa-162ff587-b10a-4e8c-ab40-542edc2178f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-162ff587-b10a-4e8c-ab40-542edc2178f7
Content-Type: application/json

--- request body ---
{"handle":"qa-8d6265f31a44","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-162ff587-b10a-4e8c-ab40-542edc2178f7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-162ff587-b10a-4e8c-ab40-542edc2178f7"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-145b4a99-a54f-4b5d-a38d-ca203cd6c8b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-145b4a99-a54f-4b5d-a38d-ca203cd6c8b9
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-145b4a99-a54f-4b5d-a38d-ca203cd6c8b9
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
correlation: qa-87e3b8cd-8197-4ac0-b47b-e94c9ad2453b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87e3b8cd-8197-4ac0-b47b-e94c9ad2453b
Content-Type: application/json

--- request body ---
{"handle":"qa-d2338860b3ee","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87e3b8cd-8197-4ac0-b47b-e94c9ad2453b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87e3b8cd-8197-4ac0-b47b-e94c9ad2453b"}
```
