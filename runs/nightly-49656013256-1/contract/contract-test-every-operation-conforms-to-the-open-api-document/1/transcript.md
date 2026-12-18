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
| 1 | `POST /v1/accounts` | 201 | 473 | `qa-149959b3-8feb-4ddf-a8d0-c3ec97875bc0` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-702dd171-657d-4448-8948-ac47ed3218cd` |
| 3 | `GET /health` | 200 | 44 | `qa-96c93dc6-290e-497d-be9a-ca77c20d1bbd` |
| 4 | `POST /v1/auth/token` | 200 | 47 | `qa-a4543bbe-4117-452f-a166-13ab090a2f60` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-72ecf44a-6f46-4f38-b6a4-8768ceeaad54` |
| 6 | `PATCH /v1/accounts/me` | 200 | 19 | `qa-8b08e1b6-2cd3-439e-9418-5fcf395640bd` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 18 | `qa-4abb917b-f4b3-4eeb-ba9a-05063b003383` |
| 8 | `POST /v1/conversations` | 201 | 8 | `qa-467995e3-7eac-47f8-a84d-1926aa4f1fe4` |
| 9 | `GET /v1/conversations` | 200 | 21 | `qa-196e275f-55fa-4d5d-ad30-edf25dbb4cd3` |
| 10 | `POST /v1/auth/token` | 200 | 22 | `qa-673379c5-ac24-45a2-985d-634e8a82c719` |
| 11 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-c3a7d441-7890-4fb4-a94f-2eed0962377e` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 16 | `qa-bdc64438-8eaa-4117-80ca-71b03b08145a` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-96455d6a-9207-4f58-b679-a35c4fba0fd3` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 14 | `qa-e6852eff-9083-47b6-b23b-082055f0d69f` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 16 | `qa-7b4cb920-eb6d-4c6b-9732-88506d423cd4` |
| 16 | `GET /v1/credits/balance` | 200 | 18 | `qa-78e4c1b3-de69-417b-8bb2-cddc7af45991` |
| 17 | `GET /v1/credits/ledger` | 200 | 8 | `qa-3a52fb6c-ad21-4192-9b9b-a5a332dfd10e` |
| 18 | `POST /v1/credits/purchases` | 201 | 9 | `qa-42e4a7c8-f55f-4d26-bced-b4445e96ffd4` |
| 19 | `GET /v1/admin/stats` | 403 | 15 | `qa-91aaa67c-062f-41cd-a0f8-b2040a9e5e60` |
| 20 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-42ab893d-cf5f-4ad4-9029-39aea1b7aa3d` |
| 21 | `POST /v1/auth/token` | 401 | 6 | `qa-34186444-64a9-4e51-b807-b433a5975fa8` |
| 22 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-46b00b25-b6bb-49ed-9f26-0bc66e5a120e` |
| 23 | `POST /v1/auth/token` | 401 | 10 | `qa-3efcb485-0e54-40e5-aa18-c64a16dcab97` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-149959b3-8feb-4ddf-a8d0-c3ec97875bc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-149959b3-8feb-4ddf-a8d0-c3ec97875bc0
Content-Type: application/json

--- request body ---
{"handle":"qa-8b737a23e543","displayName":"QA 8b737a23e543","password":"****","region":"eu"}

--- response: 201 in 473 ms ---
Date: Tue, 15 Dec 2026 21:50:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-149959b3-8feb-4ddf-a8d0-c3ec97875bc0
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
Location: /v1/accounts/qa-8b737a23e543
X-Served-Region: eu
Content-Length: 181

{"id":"acc_337c3a5e-5aee-4bd1-a5e4-9f438f1178a2","handle":"qa-8b737a23e543","displayName":"QA 8b737a23e543","region":"eu","role":"user","createdAt":"2026-12-15T21:50:28.687052596Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-702dd171-657d-4448-8948-ac47ed3218cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-702dd171-657d-4448-8948-ac47ed3218cd
Content-Type: application/json

--- request body ---
{"handle":"qa-f1bde55cf872","displayName":"QA f1bde55cf872","password":"****","region":"us"}

--- response: 201 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-702dd171-657d-4448-8948-ac47ed3218cd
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
Location: /v1/accounts/qa-f1bde55cf872
X-Served-Region: us
Content-Length: 181

{"id":"acc_dce44881-f281-4acd-8895-295c56199e7a","handle":"qa-f1bde55cf872","displayName":"QA f1bde55cf872","region":"us","role":"user","createdAt":"2026-12-15T21:50:29.098412264Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-96c93dc6-290e-497d-be9a-ca77c20d1bbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c93dc6-290e-497d-be9a-ca77c20d1bbd
Content-Type: application/json

--- response: 200 in 44 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-96c93dc6-290e-497d-be9a-ca77c20d1bbd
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
correlation: qa-a4543bbe-4117-452f-a166-13ab090a2f60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4543bbe-4117-452f-a166-13ab090a2f60
Content-Type: application/json

--- request body ---
{"handle":"qa-8b737a23e543","password":"****"}

--- response: 200 in 47 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4543bbe-4117-452f-a166-13ab090a2f60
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_337c3a5e-5aee-4bd1-a5e4-9f438f1178a2"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-72ecf44a-6f46-4f38-b6a4-8768ceeaad54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72ecf44a-6f46-4f38-b6a4-8768ceeaad54
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-72ecf44a-6f46-4f38-b6a4-8768ceeaad54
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

{"id":"acc_337c3a5e-5aee-4bd1-a5e4-9f438f1178a2","handle":"qa-8b737a23e543","displayName":"QA 8b737a23e543","region":"eu","role":"user","createdAt":"2026-12-15T21:50:28.687052596Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-8b08e1b6-2cd3-439e-9418-5fcf395640bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b08e1b6-2cd3-439e-9418-5fcf395640bd
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b08e1b6-2cd3-439e-9418-5fcf395640bd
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

{"id":"acc_337c3a5e-5aee-4bd1-a5e4-9f438f1178a2","handle":"qa-8b737a23e543","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-15T21:50:28.687052596Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-f1bde55cf872
correlation: qa-4abb917b-f4b3-4eeb-ba9a-05063b003383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4abb917b-f4b3-4eeb-ba9a-05063b003383
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-4abb917b-f4b3-4eeb-ba9a-05063b003383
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

{"handle":"qa-f1bde55cf872","displayName":"QA f1bde55cf872","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-467995e3-7eac-47f8-a84d-1926aa4f1fe4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-467995e3-7eac-47f8-a84d-1926aa4f1fe4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f1bde55cf872","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-467995e3-7eac-47f8-a84d-1926aa4f1fe4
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
Location: /v1/conversations/cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c
X-Data-Region: us
Content-Length: 238

{"id":"cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-8b737a23e543","qa-f1bde55cf872"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:29.382566342Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-196e275f-55fa-4d5d-ad30-edf25dbb4cd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-196e275f-55fa-4d5d-ad30-edf25dbb4cd3
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-196e275f-55fa-4d5d-ad30-edf25dbb4cd3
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

{"items":[{"id":"cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-8b737a23e543","qa-f1bde55cf872"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:29.382566342Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-673379c5-ac24-45a2-985d-634e8a82c719

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-673379c5-ac24-45a2-985d-634e8a82c719
Content-Type: application/json

--- request body ---
{"handle":"qa-f1bde55cf872","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-673379c5-ac24-45a2-985d-634e8a82c719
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dce44881-f281-4acd-8895-295c56199e7a"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c
correlation: qa-c3a7d441-7890-4fb4-a94f-2eed0962377e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3a7d441-7890-4fb4-a94f-2eed0962377e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3a7d441-7890-4fb4-a94f-2eed0962377e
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

{"id":"cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-8b737a23e543","qa-f1bde55cf872"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-15T21:50:29.382566342Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c/messages
correlation: qa-bdc64438-8eaa-4117-80ca-71b03b08145a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdc64438-8eaa-4117-80ca-71b03b08145a
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdc64438-8eaa-4117-80ca-71b03b08145a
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

{"items":[{"id":"msg_d9b936c7-6b6a-4d2d-bae3-44eb92e75fd4","conversationId":"cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c","sender":"qa-8b737a23e543","body":"Hi","createdAt":"2026-12-15T21:50:29.382590079Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c/messages
correlation: qa-96455d6a-9207-4f58-b679-a35c4fba0fd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96455d6a-9207-4f58-b679-a35c4fba0fd3
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-96455d6a-9207-4f58-b679-a35c4fba0fd3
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

{"id":"msg_9819c9a3-ab61-4d6c-b4bd-c75307d93ef6","conversationId":"cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c","sender":"qa-f1bde55cf872","body":"Reply","createdAt":"2026-12-15T21:50:29.523446257Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c/read
correlation: qa-e6852eff-9083-47b6-b23b-082055f0d69f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6852eff-9083-47b6-b23b-082055f0d69f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6852eff-9083-47b6-b23b-082055f0d69f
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

{"conversationId":"cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c/close
correlation: qa-7b4cb920-eb6d-4c6b-9732-88506d423cd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b4cb920-eb6d-4c6b-9732-88506d423cd4
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b4cb920-eb6d-4c6b-9732-88506d423cd4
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

{"id":"cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-8b737a23e543","qa-f1bde55cf872"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-15T21:50:29.382566342Z","closedAt":"2026-12-15T21:50:29.585541119Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-78e4c1b3-de69-417b-8bb2-cddc7af45991

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78e4c1b3-de69-417b-8bb2-cddc7af45991
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-78e4c1b3-de69-417b-8bb2-cddc7af45991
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

{"balance":4,"currency":"credits","accountId":"acc_337c3a5e-5aee-4bd1-a5e4-9f438f1178a2"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3a52fb6c-ad21-4192-9b9b-a5a332dfd10e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a52fb6c-ad21-4192-9b9b-a5a332dfd10e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a52fb6c-ad21-4192-9b9b-a5a332dfd10e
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

{"items":[{"id":"led_5fab00f9-8849-4699-995f-f8820df7934e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-15T21:50:28.687064423Z"},{"id":"led_536f7586-01d2-4f21-8b0b-d7a0e418b91e","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_d2d71a46-99a5-46b1-a4bf-b009a0b7fb9c","createdAt":"2026-12-15T21:50:29.382533740Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-42e4a7c8-f55f-4d26-bced-b4445e96ffd4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3fb2ba8e6cf549928e1698c08ec0cbb6
X-Correlation-Id: qa-42e4a7c8-f55f-4d26-bced-b4445e96ffd4
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-42e4a7c8-f55f-4d26-bced-b4445e96ffd4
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
Location: /v1/credits/purchases/pur_67578af0-e4a6-4e7e-b90b-a0fe3bd23fa6
Content-Length: 144

{"id":"pur_67578af0-e4a6-4e7e-b90b-a0fe3bd23fa6","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-15T21:50:29.651399119Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-91aaa67c-062f-41cd-a0f8-b2040a9e5e60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91aaa67c-062f-41cd-a0f8-b2040a9e5e60
Content-Type: application/json

--- response: 403 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91aaa67c-062f-41cd-a0f8-b2040a9e5e60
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-91aaa67c-062f-41cd-a0f8-b2040a9e5e60"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42ab893d-cf5f-4ad4-9029-39aea1b7aa3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42ab893d-cf5f-4ad4-9029-39aea1b7aa3d
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42ab893d-cf5f-4ad4-9029-39aea1b7aa3d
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
correlation: qa-34186444-64a9-4e51-b807-b433a5975fa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34186444-64a9-4e51-b807-b433a5975fa8
Content-Type: application/json

--- request body ---
{"handle":"qa-f1bde55cf872","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34186444-64a9-4e51-b807-b433a5975fa8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34186444-64a9-4e51-b807-b433a5975fa8"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46b00b25-b6bb-49ed-9f26-0bc66e5a120e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46b00b25-b6bb-49ed-9f26-0bc66e5a120e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46b00b25-b6bb-49ed-9f26-0bc66e5a120e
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
correlation: qa-3efcb485-0e54-40e5-aa18-c64a16dcab97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3efcb485-0e54-40e5-aa18-c64a16dcab97
Content-Type: application/json

--- request body ---
{"handle":"qa-8b737a23e543","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3efcb485-0e54-40e5-aa18-c64a16dcab97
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3efcb485-0e54-40e5-aa18-c64a16dcab97"}
```
