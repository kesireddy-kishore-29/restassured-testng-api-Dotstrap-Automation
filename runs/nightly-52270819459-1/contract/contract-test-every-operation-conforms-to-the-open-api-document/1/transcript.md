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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-844f6b8e-5e09-4048-886b-056877c472ea` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-e144a936-bb12-47d1-97cb-b46be20be06b` |
| 3 | `GET /health` | 200 | 5 | `qa-bfdded46-6ea8-4d43-ad5a-57ef3aed00bb` |
| 4 | `POST /v1/auth/token` | 200 | 14 | `qa-5bdf3e4f-8a47-4400-84d6-5427300b8fb5` |
| 5 | `GET /v1/accounts/me` | 200 | 10 | `qa-78fa725f-2cc7-4183-a730-bab8569fd187` |
| 6 | `PATCH /v1/accounts/me` | 200 | 7 | `qa-349c7b1d-3231-4c3c-9847-34312029d94b` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 19 | `qa-ed59e8f1-820e-4779-9f46-f6d08ebbe901` |
| 8 | `POST /v1/conversations` | 201 | 8 | `qa-560c385f-930a-4a23-b9fa-b4c401eacc9d` |
| 9 | `GET /v1/conversations` | 200 | 14 | `qa-be1b7abd-6b54-42b7-aeac-2b948609f915` |
| 10 | `POST /v1/auth/token` | 200 | 6 | `qa-8e1213c0-f8ed-4cea-bb8c-f0ed5b45f514` |
| 11 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-c7bebfc4-8e18-4297-9df7-b9d2be9f9fa0` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-c76c5875-651c-44f5-aebe-5a7e22b1872e` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-57e9b0a6-9905-401e-8621-6d4b9262f146` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 10 | `qa-883e6903-dca6-4aaf-aa90-a8b5473f5360` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 11 | `qa-0a79f2a6-4d05-41ab-b8f2-2414a75f7401` |
| 16 | `GET /v1/credits/balance` | 200 | 4 | `qa-3a160bcb-fa16-46ba-b243-dc5abb1c30e7` |
| 17 | `GET /v1/credits/ledger` | 200 | 6 | `qa-8983109a-dd2c-42bb-854f-e0258d559aa5` |
| 18 | `POST /v1/credits/purchases` | 201 | 8 | `qa-f97e285d-8bd2-4dee-bd69-1a4d9bac770b` |
| 19 | `GET /v1/admin/stats` | 403 | 12 | `qa-1752ca24-30d7-463a-9978-409dfa7e99d0` |
| 20 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-aa72d7b5-55aa-4e3a-b6e8-4b75a7a57a91` |
| 21 | `POST /v1/auth/token` | 401 | 4 | `qa-2062f507-70b5-47f3-94d2-4ab4643eb667` |
| 22 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-3a572e8c-af0a-4472-8fc0-a1c917a01551` |
| 23 | `POST /v1/auth/token` | 401 | 4 | `qa-5c78642d-3145-4ef1-8bfe-17729e97aed7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-844f6b8e-5e09-4048-886b-056877c472ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-844f6b8e-5e09-4048-886b-056877c472ea
Content-Type: application/json

--- request body ---
{"handle":"qa-f6f630ef2eac","displayName":"QA f6f630ef2eac","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-844f6b8e-5e09-4048-886b-056877c472ea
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
Location: /v1/accounts/qa-f6f630ef2eac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98ed8366-55cb-44f9-ac82-a804a599c5fc","handle":"qa-f6f630ef2eac","displayName":"QA f6f630ef2eac","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.909384436Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e144a936-bb12-47d1-97cb-b46be20be06b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e144a936-bb12-47d1-97cb-b46be20be06b
Content-Type: application/json

--- request body ---
{"handle":"qa-b38920533b2d","displayName":"QA b38920533b2d","password":"****","region":"us"}

--- response: 201 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e144a936-bb12-47d1-97cb-b46be20be06b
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
Location: /v1/accounts/qa-b38920533b2d
X-Served-Region: us
Content-Length: 181

{"id":"acc_40cd4419-fd4e-44c5-a96e-666d9bc8c126","handle":"qa-b38920533b2d","displayName":"QA b38920533b2d","region":"us","role":"user","createdAt":"2026-12-28T09:57:26.930316172Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-bfdded46-6ea8-4d43-ad5a-57ef3aed00bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfdded46-6ea8-4d43-ad5a-57ef3aed00bb
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfdded46-6ea8-4d43-ad5a-57ef3aed00bb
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
correlation: qa-5bdf3e4f-8a47-4400-84d6-5427300b8fb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bdf3e4f-8a47-4400-84d6-5427300b8fb5
Content-Type: application/json

--- request body ---
{"handle":"qa-f6f630ef2eac","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bdf3e4f-8a47-4400-84d6-5427300b8fb5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98ed8366-55cb-44f9-ac82-a804a599c5fc"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-78fa725f-2cc7-4183-a730-bab8569fd187

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78fa725f-2cc7-4183-a730-bab8569fd187
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-78fa725f-2cc7-4183-a730-bab8569fd187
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

{"id":"acc_98ed8366-55cb-44f9-ac82-a804a599c5fc","handle":"qa-f6f630ef2eac","displayName":"QA f6f630ef2eac","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.909384436Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-349c7b1d-3231-4c3c-9847-34312029d94b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-349c7b1d-3231-4c3c-9847-34312029d94b
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-349c7b1d-3231-4c3c-9847-34312029d94b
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

{"id":"acc_98ed8366-55cb-44f9-ac82-a804a599c5fc","handle":"qa-f6f630ef2eac","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.909384436Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-b38920533b2d
correlation: qa-ed59e8f1-820e-4779-9f46-f6d08ebbe901

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed59e8f1-820e-4779-9f46-f6d08ebbe901
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed59e8f1-820e-4779-9f46-f6d08ebbe901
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

{"handle":"qa-b38920533b2d","displayName":"QA b38920533b2d","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-560c385f-930a-4a23-b9fa-b4c401eacc9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-560c385f-930a-4a23-b9fa-b4c401eacc9d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b38920533b2d","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-560c385f-930a-4a23-b9fa-b4c401eacc9d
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
Location: /v1/conversations/cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59
X-Data-Region: us
Content-Length: 238

{"id":"cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f6f630ef2eac","qa-b38920533b2d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:27.030745541Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-be1b7abd-6b54-42b7-aeac-2b948609f915

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be1b7abd-6b54-42b7-aeac-2b948609f915
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-be1b7abd-6b54-42b7-aeac-2b948609f915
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

{"items":[{"id":"cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f6f630ef2eac","qa-b38920533b2d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:27.030745541Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8e1213c0-f8ed-4cea-bb8c-f0ed5b45f514

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e1213c0-f8ed-4cea-bb8c-f0ed5b45f514
Content-Type: application/json

--- request body ---
{"handle":"qa-b38920533b2d","password":"****"}

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e1213c0-f8ed-4cea-bb8c-f0ed5b45f514
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40cd4419-fd4e-44c5-a96e-666d9bc8c126"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59
correlation: qa-c7bebfc4-8e18-4297-9df7-b9d2be9f9fa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7bebfc4-8e18-4297-9df7-b9d2be9f9fa0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7bebfc4-8e18-4297-9df7-b9d2be9f9fa0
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

{"id":"cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f6f630ef2eac","qa-b38920533b2d"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-28T09:57:27.030745541Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59/messages
correlation: qa-c76c5875-651c-44f5-aebe-5a7e22b1872e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c76c5875-651c-44f5-aebe-5a7e22b1872e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c76c5875-651c-44f5-aebe-5a7e22b1872e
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

{"items":[{"id":"msg_dca69df6-19de-4a30-a402-52beb1f41191","conversationId":"cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59","sender":"qa-f6f630ef2eac","body":"Hi","createdAt":"2026-12-28T09:57:27.030750608Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59/messages
correlation: qa-57e9b0a6-9905-401e-8621-6d4b9262f146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57e9b0a6-9905-401e-8621-6d4b9262f146
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-57e9b0a6-9905-401e-8621-6d4b9262f146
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

{"id":"msg_e79e43f0-6235-4652-baef-3328235678ee","conversationId":"cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59","sender":"qa-b38920533b2d","body":"Reply","createdAt":"2026-12-28T09:57:27.111097106Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59/read
correlation: qa-883e6903-dca6-4aaf-aa90-a8b5473f5360

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-883e6903-dca6-4aaf-aa90-a8b5473f5360
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-883e6903-dca6-4aaf-aa90-a8b5473f5360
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

{"conversationId":"cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59/close
correlation: qa-0a79f2a6-4d05-41ab-b8f2-2414a75f7401

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a79f2a6-4d05-41ab-b8f2-2414a75f7401
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a79f2a6-4d05-41ab-b8f2-2414a75f7401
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

{"id":"cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-f6f630ef2eac","qa-b38920533b2d"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-28T09:57:27.030745541Z","closedAt":"2026-12-28T09:57:27.143817302Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-3a160bcb-fa16-46ba-b243-dc5abb1c30e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a160bcb-fa16-46ba-b243-dc5abb1c30e7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a160bcb-fa16-46ba-b243-dc5abb1c30e7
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

{"balance":4,"currency":"credits","accountId":"acc_98ed8366-55cb-44f9-ac82-a804a599c5fc"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8983109a-dd2c-42bb-854f-e0258d559aa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8983109a-dd2c-42bb-854f-e0258d559aa5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-8983109a-dd2c-42bb-854f-e0258d559aa5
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

{"items":[{"id":"led_a204208a-41c8-403a-aea0-4edf58f86928","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-28T09:57:26.909397616Z"},{"id":"led_49bac55d-6aa1-4c5a-aef0-42dce1b7c1b9","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_23dd45a9-c8b7-4dd2-b5ec-d7398385dd59","createdAt":"2026-12-28T09:57:27.030737188Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f97e285d-8bd2-4dee-bd69-1a4d9bac770b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c425eaa3b634429bbe3181dc3b28db5e
X-Correlation-Id: qa-f97e285d-8bd2-4dee-bd69-1a4d9bac770b
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f97e285d-8bd2-4dee-bd69-1a4d9bac770b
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
Location: /v1/credits/purchases/pur_ea5adb40-4ce4-4259-bbba-6a1b2cc518a1
Content-Length: 144

{"id":"pur_ea5adb40-4ce4-4259-bbba-6a1b2cc518a1","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-28T09:57:27.174296555Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-1752ca24-30d7-463a-9978-409dfa7e99d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1752ca24-30d7-463a-9978-409dfa7e99d0
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1752ca24-30d7-463a-9978-409dfa7e99d0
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-1752ca24-30d7-463a-9978-409dfa7e99d0"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa72d7b5-55aa-4e3a-b6e8-4b75a7a57a91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa72d7b5-55aa-4e3a-b6e8-4b75a7a57a91
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa72d7b5-55aa-4e3a-b6e8-4b75a7a57a91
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
correlation: qa-2062f507-70b5-47f3-94d2-4ab4643eb667

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2062f507-70b5-47f3-94d2-4ab4643eb667
Content-Type: application/json

--- request body ---
{"handle":"qa-b38920533b2d","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2062f507-70b5-47f3-94d2-4ab4643eb667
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2062f507-70b5-47f3-94d2-4ab4643eb667"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a572e8c-af0a-4472-8fc0-a1c917a01551

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a572e8c-af0a-4472-8fc0-a1c917a01551
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a572e8c-af0a-4472-8fc0-a1c917a01551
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
correlation: qa-5c78642d-3145-4ef1-8bfe-17729e97aed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c78642d-3145-4ef1-8bfe-17729e97aed7
Content-Type: application/json

--- request body ---
{"handle":"qa-f6f630ef2eac","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c78642d-3145-4ef1-8bfe-17729e97aed7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5c78642d-3145-4ef1-8bfe-17729e97aed7"}
```
