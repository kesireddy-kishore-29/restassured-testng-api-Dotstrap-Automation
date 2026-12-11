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
| 1 | `POST /v1/accounts` | 201 | 473 | `qa-0d8a8931-c6a1-4538-a114-8ccf2ea9a3ac` |
| 2 | `POST /v1/accounts` | 201 | 188 | `qa-3c861cc1-728f-416c-96b3-5d37382de07c` |
| 3 | `GET /health` | 200 | 79 | `qa-30264aa9-81ba-4e2d-87e2-72164a41886c` |
| 4 | `POST /v1/auth/token` | 200 | 69 | `qa-e5c4c136-1bdb-4437-b0ef-4768ea3facc7` |
| 5 | `GET /v1/accounts/me` | 200 | 24 | `qa-338009c9-7ef4-4eae-bb03-fd2624741f3e` |
| 6 | `PATCH /v1/accounts/me` | 200 | 31 | `qa-446566ce-8e06-468b-93d7-d72e2c2abc8d` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 24 | `qa-9501370e-a5cf-484c-9bb8-e8659c471bf7` |
| 8 | `POST /v1/conversations` | 201 | 12 | `qa-145005a1-99cb-4cd5-9f62-e51381e2ec6d` |
| 9 | `GET /v1/conversations` | 200 | 15 | `qa-a117083e-afd8-4f8a-bff3-e8634ea0f3c3` |
| 10 | `POST /v1/auth/token` | 200 | 28 | `qa-0a321112-b0e3-4912-9de6-9a675e513c34` |
| 11 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-a57af3a7-e0bd-44e8-aa39-f3a2ee997eee` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 17 | `qa-59efacc4-6dfb-4ce4-9cc7-37b4c422dbd3` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-6a62409e-c56e-400a-9f37-a9bad0648b76` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-377d7bbe-3bcd-4329-ab63-c48475b2fa45` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 20 | `qa-32eb2578-6932-4500-b2a3-7b71603ef870` |
| 16 | `GET /v1/credits/balance` | 200 | 14 | `qa-b782e2b5-4571-436f-b4c5-a7b5dcdf69fc` |
| 17 | `GET /v1/credits/ledger` | 200 | 12 | `qa-28129809-be3f-4b3a-bb6a-b346d2285f5f` |
| 18 | `POST /v1/credits/purchases` | 201 | 11 | `qa-99be9325-2723-4648-a158-3d6be5385b18` |
| 19 | `GET /v1/admin/stats` | 403 | 16 | `qa-38c5efcd-2e98-42ce-947e-362bb2bf50d6` |
| 20 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-2ea8efbb-df2b-40da-b003-6406e4036ac3` |
| 21 | `POST /v1/auth/token` | 401 | 16 | `qa-4f2ab1fa-0618-4a8a-a78f-81ebb86bc286` |
| 22 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-2056681a-4f45-4828-bd54-94971ce72bde` |
| 23 | `POST /v1/auth/token` | 401 | 30 | `qa-01bb0e74-401f-4f9c-861d-f9f696410218` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0d8a8931-c6a1-4538-a114-8ccf2ea9a3ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d8a8931-c6a1-4538-a114-8ccf2ea9a3ac
Content-Type: application/json

--- request body ---
{"handle":"qa-a6e22afdb3c5","displayName":"QA a6e22afdb3c5","password":"****","region":"eu"}

--- response: 201 in 473 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d8a8931-c6a1-4538-a114-8ccf2ea9a3ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-a6e22afdb3c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a07213b4-fab7-479e-90d4-a0caf45927d3","handle":"qa-a6e22afdb3c5","displayName":"QA a6e22afdb3c5","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.449711404Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c861cc1-728f-416c-96b3-5d37382de07c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c861cc1-728f-416c-96b3-5d37382de07c
Content-Type: application/json

--- request body ---
{"handle":"qa-8a53bd7da938","displayName":"QA 8a53bd7da938","password":"****","region":"us"}

--- response: 201 in 188 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c861cc1-728f-416c-96b3-5d37382de07c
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
Location: /v1/accounts/qa-8a53bd7da938
X-Served-Region: us
Content-Length: 181

{"id":"acc_1c4c4bd0-743d-4bb1-bed0-ff036ed93595","handle":"qa-8a53bd7da938","displayName":"QA 8a53bd7da938","region":"us","role":"user","createdAt":"2026-12-04T03:19:52.037375087Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-30264aa9-81ba-4e2d-87e2-72164a41886c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30264aa9-81ba-4e2d-87e2-72164a41886c
Content-Type: application/json

--- response: 200 in 79 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-30264aa9-81ba-4e2d-87e2-72164a41886c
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
correlation: qa-e5c4c136-1bdb-4437-b0ef-4768ea3facc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5c4c136-1bdb-4437-b0ef-4768ea3facc7
Content-Type: application/json

--- request body ---
{"handle":"qa-a6e22afdb3c5","password":"****"}

--- response: 200 in 69 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5c4c136-1bdb-4437-b0ef-4768ea3facc7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a07213b4-fab7-479e-90d4-a0caf45927d3"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-338009c9-7ef4-4eae-bb03-fd2624741f3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-338009c9-7ef4-4eae-bb03-fd2624741f3e
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-338009c9-7ef4-4eae-bb03-fd2624741f3e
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

{"id":"acc_a07213b4-fab7-479e-90d4-a0caf45927d3","handle":"qa-a6e22afdb3c5","displayName":"QA a6e22afdb3c5","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.449711404Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-446566ce-8e06-468b-93d7-d72e2c2abc8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-446566ce-8e06-468b-93d7-d72e2c2abc8d
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-446566ce-8e06-468b-93d7-d72e2c2abc8d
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

{"id":"acc_a07213b4-fab7-479e-90d4-a0caf45927d3","handle":"qa-a6e22afdb3c5","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.449711404Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-8a53bd7da938
correlation: qa-9501370e-a5cf-484c-9bb8-e8659c471bf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9501370e-a5cf-484c-9bb8-e8659c471bf7
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9501370e-a5cf-484c-9bb8-e8659c471bf7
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

{"handle":"qa-8a53bd7da938","displayName":"QA 8a53bd7da938","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-145005a1-99cb-4cd5-9f62-e51381e2ec6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-145005a1-99cb-4cd5-9f62-e51381e2ec6d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8a53bd7da938","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-145005a1-99cb-4cd5-9f62-e51381e2ec6d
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
Location: /v1/conversations/cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda
X-Data-Region: us
Content-Length: 238

{"id":"cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a6e22afdb3c5","qa-8a53bd7da938"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.456785073Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-a117083e-afd8-4f8a-bff3-e8634ea0f3c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a117083e-afd8-4f8a-bff3-e8634ea0f3c3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a117083e-afd8-4f8a-bff3-e8634ea0f3c3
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

{"items":[{"id":"cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a6e22afdb3c5","qa-8a53bd7da938"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.456785073Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0a321112-b0e3-4912-9de6-9a675e513c34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a321112-b0e3-4912-9de6-9a675e513c34
Content-Type: application/json

--- request body ---
{"handle":"qa-8a53bd7da938","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a321112-b0e3-4912-9de6-9a675e513c34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c4c4bd0-743d-4bb1-bed0-ff036ed93595"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda
correlation: qa-a57af3a7-e0bd-44e8-aa39-f3a2ee997eee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a57af3a7-e0bd-44e8-aa39-f3a2ee997eee
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a57af3a7-e0bd-44e8-aa39-f3a2ee997eee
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

{"id":"cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a6e22afdb3c5","qa-8a53bd7da938"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-04T03:19:52.456785073Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda/messages
correlation: qa-59efacc4-6dfb-4ce4-9cc7-37b4c422dbd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59efacc4-6dfb-4ce4-9cc7-37b4c422dbd3
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-59efacc4-6dfb-4ce4-9cc7-37b4c422dbd3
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

{"items":[{"id":"msg_09765a46-4a28-49c7-9c2f-aa3f6e61c004","conversationId":"cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda","sender":"qa-a6e22afdb3c5","body":"Hi","createdAt":"2026-12-04T03:19:52.456823104Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda/messages
correlation: qa-6a62409e-c56e-400a-9f37-a9bad0648b76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a62409e-c56e-400a-9f37-a9bad0648b76
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a62409e-c56e-400a-9f37-a9bad0648b76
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

{"id":"msg_305876bf-285f-4380-a7ec-617854fdf4ae","conversationId":"cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda","sender":"qa-8a53bd7da938","body":"Reply","createdAt":"2026-12-04T03:19:52.618506870Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda/read
correlation: qa-377d7bbe-3bcd-4329-ab63-c48475b2fa45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-377d7bbe-3bcd-4329-ab63-c48475b2fa45
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-377d7bbe-3bcd-4329-ab63-c48475b2fa45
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

{"conversationId":"cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda/close
correlation: qa-32eb2578-6932-4500-b2a3-7b71603ef870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32eb2578-6932-4500-b2a3-7b71603ef870
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-32eb2578-6932-4500-b2a3-7b71603ef870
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

{"id":"cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-a6e22afdb3c5","qa-8a53bd7da938"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.456785073Z","closedAt":"2026-12-04T03:19:52.676018484Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-b782e2b5-4571-436f-b4c5-a7b5dcdf69fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b782e2b5-4571-436f-b4c5-a7b5dcdf69fc
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b782e2b5-4571-436f-b4c5-a7b5dcdf69fc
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

{"balance":4,"currency":"credits","accountId":"acc_a07213b4-fab7-479e-90d4-a0caf45927d3"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-28129809-be3f-4b3a-bb6a-b346d2285f5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28129809-be3f-4b3a-bb6a-b346d2285f5f
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-28129809-be3f-4b3a-bb6a-b346d2285f5f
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

{"items":[{"id":"led_c77d4c8f-4207-4fb3-8d34-9c01373579d2","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-04T03:19:51.450076945Z"},{"id":"led_1ce26d56-f74a-465e-80e7-e09123ff2940","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_4831beab-bd71-42d9-adc3-7ba1f2e3ceda","createdAt":"2026-12-04T03:19:52.456738857Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-99be9325-2723-4648-a158-3d6be5385b18

--- request headers ---
Accept: application/json
Idempotency-Key: qa-022fb21d8b3b4684aab7ea43f88d8f20
X-Correlation-Id: qa-99be9325-2723-4648-a158-3d6be5385b18
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-99be9325-2723-4648-a158-3d6be5385b18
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
Location: /v1/credits/purchases/pur_6f45426b-1506-450b-bbc3-cb5ee762bde0
Content-Length: 144

{"id":"pur_6f45426b-1506-450b-bbc3-cb5ee762bde0","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-04T03:19:52.758366593Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-38c5efcd-2e98-42ce-947e-362bb2bf50d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38c5efcd-2e98-42ce-947e-362bb2bf50d6
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38c5efcd-2e98-42ce-947e-362bb2bf50d6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-38c5efcd-2e98-42ce-947e-362bb2bf50d6"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2ea8efbb-df2b-40da-b003-6406e4036ac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ea8efbb-df2b-40da-b003-6406e4036ac3
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2ea8efbb-df2b-40da-b003-6406e4036ac3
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
correlation: qa-4f2ab1fa-0618-4a8a-a78f-81ebb86bc286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f2ab1fa-0618-4a8a-a78f-81ebb86bc286
Content-Type: application/json

--- request body ---
{"handle":"qa-8a53bd7da938","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f2ab1fa-0618-4a8a-a78f-81ebb86bc286
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f2ab1fa-0618-4a8a-a78f-81ebb86bc286"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2056681a-4f45-4828-bd54-94971ce72bde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2056681a-4f45-4828-bd54-94971ce72bde
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2056681a-4f45-4828-bd54-94971ce72bde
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
correlation: qa-01bb0e74-401f-4f9c-861d-f9f696410218

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01bb0e74-401f-4f9c-861d-f9f696410218
Content-Type: application/json

--- request body ---
{"handle":"qa-a6e22afdb3c5","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01bb0e74-401f-4f9c-861d-f9f696410218
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-01bb0e74-401f-4f9c-861d-f9f696410218"}
```
