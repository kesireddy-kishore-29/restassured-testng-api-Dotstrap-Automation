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
| 1 | `POST /v1/accounts` | 201 | 353 | `qa-bc85b58f-ffcb-4c04-abf0-fc1af9b892c4` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-65280f2e-3d00-4f28-b987-e39630691393` |
| 3 | `GET /health` | 200 | 60 | `qa-7581128b-0d24-4e42-b2ae-2c6ef3bb503f` |
| 4 | `POST /v1/auth/token` | 200 | 19 | `qa-519934bb-5f30-45c0-87e0-b5cdc464c637` |
| 5 | `GET /v1/accounts/me` | 200 | 15 | `qa-ea07ea74-d77c-4cee-8de4-acbc1b00f870` |
| 6 | `PATCH /v1/accounts/me` | 200 | 13 | `qa-f52c73c9-ff19-47fb-9095-2cc9ad0456d2` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-8d4d94ff-61da-4e9f-85b4-2e18e463ec83` |
| 8 | `POST /v1/conversations` | 201 | 15 | `qa-a6f3f76d-bbe6-42e8-ba6f-655dd552930c` |
| 9 | `GET /v1/conversations` | 200 | 11 | `qa-79032612-02ee-425b-af47-1f317c42ab77` |
| 10 | `POST /v1/auth/token` | 200 | 10 | `qa-604612b1-0533-43f4-9fbd-ffe844d1d897` |
| 11 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-a1096de6-93b9-436e-95c4-bebb460d428c` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-7a27e3f3-7fdb-4eb1-aa39-e6fd3abe0343` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-50277b78-28d7-44cf-bd19-812a9597085a` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 6 | `qa-a01e1351-7452-450c-a44d-4fdf9b04c08a` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-3aeb44e3-4f35-4ba3-80ff-af308eac6554` |
| 16 | `GET /v1/credits/balance` | 200 | 5 | `qa-f9b13d70-52d1-40a5-ad6c-a913cdf9cb8c` |
| 17 | `GET /v1/credits/ledger` | 200 | 10 | `qa-fbefa171-6c9f-4cff-a768-0569a0380121` |
| 18 | `POST /v1/credits/purchases` | 201 | 5 | `qa-6a4ba219-192e-4245-b31c-46b1be20bdd7` |
| 19 | `GET /v1/admin/stats` | 403 | 10 | `qa-72956804-e78d-4206-9d85-a6e9729c6423` |
| 20 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-180d808b-42e5-491d-bf11-281d447c54fd` |
| 21 | `POST /v1/auth/token` | 401 | 28 | `qa-0fe72dfd-864a-4950-b99b-5b275e075abf` |
| 22 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-e4d5fbe6-8835-4a81-95b6-591ebe3d9237` |
| 23 | `POST /v1/auth/token` | 401 | 16 | `qa-3ddc6e6f-471d-4761-b6cd-64fdc1aa738d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc85b58f-ffcb-4c04-abf0-fc1af9b892c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc85b58f-ffcb-4c04-abf0-fc1af9b892c4
Content-Type: application/json

--- request body ---
{"handle":"qa-4f6c03e39e67","displayName":"QA 4f6c03e39e67","password":"****","region":"eu"}

--- response: 201 in 353 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc85b58f-ffcb-4c04-abf0-fc1af9b892c4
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
Location: /v1/accounts/qa-4f6c03e39e67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8387b5da-0b18-4227-aa5c-c05978029dac","handle":"qa-4f6c03e39e67","displayName":"QA 4f6c03e39e67","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.076363102Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-65280f2e-3d00-4f28-b987-e39630691393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65280f2e-3d00-4f28-b987-e39630691393
Content-Type: application/json

--- request body ---
{"handle":"qa-6e7f99522284","displayName":"QA 6e7f99522284","password":"****","region":"us"}

--- response: 201 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-65280f2e-3d00-4f28-b987-e39630691393
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-6e7f99522284
X-Served-Region: us
Content-Length: 181

{"id":"acc_10589985-cf3f-4af9-881b-ac10167526fb","handle":"qa-6e7f99522284","displayName":"QA 6e7f99522284","region":"us","role":"user","createdAt":"2026-12-09T15:03:18.392353987Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-7581128b-0d24-4e42-b2ae-2c6ef3bb503f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7581128b-0d24-4e42-b2ae-2c6ef3bb503f
Content-Type: application/json

--- response: 200 in 60 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7581128b-0d24-4e42-b2ae-2c6ef3bb503f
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
correlation: qa-519934bb-5f30-45c0-87e0-b5cdc464c637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-519934bb-5f30-45c0-87e0-b5cdc464c637
Content-Type: application/json

--- request body ---
{"handle":"qa-4f6c03e39e67","password":"****"}

--- response: 200 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-519934bb-5f30-45c0-87e0-b5cdc464c637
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8387b5da-0b18-4227-aa5c-c05978029dac"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea07ea74-d77c-4cee-8de4-acbc1b00f870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea07ea74-d77c-4cee-8de4-acbc1b00f870
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea07ea74-d77c-4cee-8de4-acbc1b00f870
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

{"id":"acc_8387b5da-0b18-4227-aa5c-c05978029dac","handle":"qa-4f6c03e39e67","displayName":"QA 4f6c03e39e67","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.076363102Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-f52c73c9-ff19-47fb-9095-2cc9ad0456d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f52c73c9-ff19-47fb-9095-2cc9ad0456d2
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f52c73c9-ff19-47fb-9095-2cc9ad0456d2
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

{"id":"acc_8387b5da-0b18-4227-aa5c-c05978029dac","handle":"qa-4f6c03e39e67","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.076363102Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-6e7f99522284
correlation: qa-8d4d94ff-61da-4e9f-85b4-2e18e463ec83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d4d94ff-61da-4e9f-85b4-2e18e463ec83
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d4d94ff-61da-4e9f-85b4-2e18e463ec83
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

{"handle":"qa-6e7f99522284","displayName":"QA 6e7f99522284","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-a6f3f76d-bbe6-42e8-ba6f-655dd552930c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6f3f76d-bbe6-42e8-ba6f-655dd552930c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6e7f99522284","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6f3f76d-bbe6-42e8-ba6f-655dd552930c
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
Location: /v1/conversations/cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac
X-Data-Region: us
Content-Length: 238

{"id":"cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-4f6c03e39e67","qa-6e7f99522284"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:18.650882128Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-79032612-02ee-425b-af47-1f317c42ab77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79032612-02ee-425b-af47-1f317c42ab77
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-79032612-02ee-425b-af47-1f317c42ab77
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

{"items":[{"id":"cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-4f6c03e39e67","qa-6e7f99522284"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:18.650882128Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-604612b1-0533-43f4-9fbd-ffe844d1d897

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-604612b1-0533-43f4-9fbd-ffe844d1d897
Content-Type: application/json

--- request body ---
{"handle":"qa-6e7f99522284","password":"****"}

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-604612b1-0533-43f4-9fbd-ffe844d1d897
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_10589985-cf3f-4af9-881b-ac10167526fb"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac
correlation: qa-a1096de6-93b9-436e-95c4-bebb460d428c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1096de6-93b9-436e-95c4-bebb460d428c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1096de6-93b9-436e-95c4-bebb460d428c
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

{"id":"cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-4f6c03e39e67","qa-6e7f99522284"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-09T15:03:18.650882128Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac/messages
correlation: qa-7a27e3f3-7fdb-4eb1-aa39-e6fd3abe0343

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a27e3f3-7fdb-4eb1-aa39-e6fd3abe0343
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a27e3f3-7fdb-4eb1-aa39-e6fd3abe0343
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

{"items":[{"id":"msg_fd24aae3-bc42-4352-8530-e0e4b931e772","conversationId":"cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac","sender":"qa-4f6c03e39e67","body":"Hi","createdAt":"2026-12-09T15:03:18.650899715Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac/messages
correlation: qa-50277b78-28d7-44cf-bd19-812a9597085a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50277b78-28d7-44cf-bd19-812a9597085a
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-50277b78-28d7-44cf-bd19-812a9597085a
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

{"id":"msg_35643b6b-5a96-4e84-9a76-12c5a0813c2d","conversationId":"cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac","sender":"qa-6e7f99522284","body":"Reply","createdAt":"2026-12-09T15:03:18.741818671Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac/read
correlation: qa-a01e1351-7452-450c-a44d-4fdf9b04c08a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a01e1351-7452-450c-a44d-4fdf9b04c08a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a01e1351-7452-450c-a44d-4fdf9b04c08a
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

{"conversationId":"cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac/close
correlation: qa-3aeb44e3-4f35-4ba3-80ff-af308eac6554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aeb44e3-4f35-4ba3-80ff-af308eac6554
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3aeb44e3-4f35-4ba3-80ff-af308eac6554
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

{"id":"cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-4f6c03e39e67","qa-6e7f99522284"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-09T15:03:18.650882128Z","closedAt":"2026-12-09T15:03:18.770581755Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-f9b13d70-52d1-40a5-ad6c-a913cdf9cb8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9b13d70-52d1-40a5-ad6c-a913cdf9cb8c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9b13d70-52d1-40a5-ad6c-a913cdf9cb8c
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

{"balance":4,"currency":"credits","accountId":"acc_8387b5da-0b18-4227-aa5c-c05978029dac"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-fbefa171-6c9f-4cff-a768-0569a0380121

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbefa171-6c9f-4cff-a768-0569a0380121
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbefa171-6c9f-4cff-a768-0569a0380121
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

{"items":[{"id":"led_6082e212-afe0-43e8-93c0-d738ae056aa2","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-09T15:03:18.076379284Z"},{"id":"led_6d80723a-c8aa-44a9-b2a5-d5be90dff97b","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_a7b44e3c-ef0b-4af4-9e18-9f0b19b601ac","createdAt":"2026-12-09T15:03:18.650868574Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6a4ba219-192e-4245-b31c-46b1be20bdd7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-71424c17b8344c1ab35d7beb2f993a4e
X-Correlation-Id: qa-6a4ba219-192e-4245-b31c-46b1be20bdd7
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a4ba219-192e-4245-b31c-46b1be20bdd7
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
Location: /v1/credits/purchases/pur_6e7eabc2-3182-47d0-8d6c-a87b93813bad
Content-Length: 144

{"id":"pur_6e7eabc2-3182-47d0-8d6c-a87b93813bad","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-09T15:03:18.805794465Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-72956804-e78d-4206-9d85-a6e9729c6423

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72956804-e78d-4206-9d85-a6e9729c6423
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72956804-e78d-4206-9d85-a6e9729c6423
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-72956804-e78d-4206-9d85-a6e9729c6423"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-180d808b-42e5-491d-bf11-281d447c54fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-180d808b-42e5-491d-bf11-281d447c54fd
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-180d808b-42e5-491d-bf11-281d447c54fd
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
correlation: qa-0fe72dfd-864a-4950-b99b-5b275e075abf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fe72dfd-864a-4950-b99b-5b275e075abf
Content-Type: application/json

--- request body ---
{"handle":"qa-6e7f99522284","password":"****"}

--- response: 401 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fe72dfd-864a-4950-b99b-5b275e075abf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0fe72dfd-864a-4950-b99b-5b275e075abf"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4d5fbe6-8835-4a81-95b6-591ebe3d9237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4d5fbe6-8835-4a81-95b6-591ebe3d9237
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4d5fbe6-8835-4a81-95b6-591ebe3d9237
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
correlation: qa-3ddc6e6f-471d-4761-b6cd-64fdc1aa738d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ddc6e6f-471d-4761-b6cd-64fdc1aa738d
Content-Type: application/json

--- request body ---
{"handle":"qa-4f6c03e39e67","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ddc6e6f-471d-4761-b6cd-64fdc1aa738d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ddc6e6f-471d-4761-b6cd-64fdc1aa738d"}
```
