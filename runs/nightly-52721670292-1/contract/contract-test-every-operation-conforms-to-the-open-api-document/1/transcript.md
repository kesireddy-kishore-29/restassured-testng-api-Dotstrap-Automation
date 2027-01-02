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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-2def3e58-391c-4453-81d0-6cd20a1c2fc5` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-0e64a77e-babc-4402-8ac6-e6feb14822d5` |
| 3 | `GET /health` | 200 | 7 | `qa-1238e972-f6e1-4b8e-8617-8f2025d11e8f` |
| 4 | `POST /v1/auth/token` | 200 | 15 | `qa-b55a9b6b-e126-4390-9454-6848385b2092` |
| 5 | `GET /v1/accounts/me` | 200 | 10 | `qa-07eb2bd0-8071-4002-9f53-6985c087622d` |
| 6 | `PATCH /v1/accounts/me` | 200 | 14 | `qa-f9af1005-a01a-499f-b093-2797e1854abb` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-a58d207f-000e-443a-bcd5-0c7d2fefccac` |
| 8 | `POST /v1/conversations` | 201 | 6 | `qa-f2256a06-abc7-4c01-83ad-9d781b96b66e` |
| 9 | `GET /v1/conversations` | 200 | 5 | `qa-adbf2279-2a12-4956-aca2-df54e40dcabb` |
| 10 | `POST /v1/auth/token` | 200 | 5 | `qa-52b66be2-5bee-40da-b382-c403ea2f816b` |
| 11 | `GET /v1/conversations/{id}` | 200 | 3 | `qa-2afb2af8-dd60-452d-bcde-4e4a7568174f` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-6b02846a-2c5b-48ff-a4ad-1b15a4636ec6` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 4 | `qa-ec62d8ab-dfd2-48e9-9552-0f3be725c306` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 3 | `qa-7bbb6e24-2e45-4913-a713-d6e1b0fe22d6` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 2 | `qa-4ed970c4-5cec-44a4-98c6-c6e9231ddd2d` |
| 16 | `GET /v1/credits/balance` | 200 | 4 | `qa-0f636374-2872-438f-b879-965fd71fa678` |
| 17 | `GET /v1/credits/ledger` | 200 | 8 | `qa-b05edd82-4b2d-46a9-8433-8425c1fed8d9` |
| 18 | `POST /v1/credits/purchases` | 201 | 7 | `qa-16d94111-661b-4141-9492-e39e00607fbc` |
| 19 | `GET /v1/admin/stats` | 403 | 3 | `qa-190042e1-2795-4a9d-a9f2-ee7cddd41207` |
| 20 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-840d1faa-eb40-4ee7-9d4a-0e720d2dc150` |
| 21 | `POST /v1/auth/token` | 401 | 7 | `qa-412d5e3e-7ac4-4f70-b44e-aafd27f42dde` |
| 22 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-b550d83e-36f0-4ca2-8160-d32e7158e569` |
| 23 | `POST /v1/auth/token` | 401 | 4 | `qa-86491c23-89b1-46ec-b124-c0e80fe7eea9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2def3e58-391c-4453-81d0-6cd20a1c2fc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2def3e58-391c-4453-81d0-6cd20a1c2fc5
Content-Type: application/json

--- request body ---
{"handle":"qa-ac62d2039b9f","displayName":"QA ac62d2039b9f","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2def3e58-391c-4453-81d0-6cd20a1c2fc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 7
Location: /v1/accounts/qa-ac62d2039b9f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7dc8d360-74fa-49be-9b69-521f746ea0f5","handle":"qa-ac62d2039b9f","displayName":"QA ac62d2039b9f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:20.033308551Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0e64a77e-babc-4402-8ac6-e6feb14822d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e64a77e-babc-4402-8ac6-e6feb14822d5
Content-Type: application/json

--- request body ---
{"handle":"qa-4482683eb51e","displayName":"QA 4482683eb51e","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e64a77e-babc-4402-8ac6-e6feb14822d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Location: /v1/accounts/qa-4482683eb51e
X-Served-Region: us
Content-Length: 181

{"id":"acc_7b27e7c2-5211-4cd0-b760-bd631f48753f","handle":"qa-4482683eb51e","displayName":"QA 4482683eb51e","region":"us","role":"user","createdAt":"2026-12-30T09:31:20.062879599Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-1238e972-f6e1-4b8e-8617-8f2025d11e8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1238e972-f6e1-4b8e-8617-8f2025d11e8f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1238e972-f6e1-4b8e-8617-8f2025d11e8f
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
correlation: qa-b55a9b6b-e126-4390-9454-6848385b2092

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b55a9b6b-e126-4390-9454-6848385b2092
Content-Type: application/json

--- request body ---
{"handle":"qa-ac62d2039b9f","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b55a9b6b-e126-4390-9454-6848385b2092
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7dc8d360-74fa-49be-9b69-521f746ea0f5"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-07eb2bd0-8071-4002-9f53-6985c087622d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07eb2bd0-8071-4002-9f53-6985c087622d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-07eb2bd0-8071-4002-9f53-6985c087622d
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

{"id":"acc_7dc8d360-74fa-49be-9b69-521f746ea0f5","handle":"qa-ac62d2039b9f","displayName":"QA ac62d2039b9f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:20.033308551Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-f9af1005-a01a-499f-b093-2797e1854abb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9af1005-a01a-499f-b093-2797e1854abb
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9af1005-a01a-499f-b093-2797e1854abb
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

{"id":"acc_7dc8d360-74fa-49be-9b69-521f746ea0f5","handle":"qa-ac62d2039b9f","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-30T09:31:20.033308551Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-4482683eb51e
correlation: qa-a58d207f-000e-443a-bcd5-0c7d2fefccac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a58d207f-000e-443a-bcd5-0c7d2fefccac
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a58d207f-000e-443a-bcd5-0c7d2fefccac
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

{"handle":"qa-4482683eb51e","displayName":"QA 4482683eb51e","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-f2256a06-abc7-4c01-83ad-9d781b96b66e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2256a06-abc7-4c01-83ad-9d781b96b66e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4482683eb51e","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2256a06-abc7-4c01-83ad-9d781b96b66e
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
Location: /v1/conversations/cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff
X-Data-Region: us
Content-Length: 238

{"id":"cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-ac62d2039b9f","qa-4482683eb51e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:20.164752705Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-adbf2279-2a12-4956-aca2-df54e40dcabb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adbf2279-2a12-4956-aca2-df54e40dcabb
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-adbf2279-2a12-4956-aca2-df54e40dcabb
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

{"items":[{"id":"cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-ac62d2039b9f","qa-4482683eb51e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:20.164752705Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-52b66be2-5bee-40da-b382-c403ea2f816b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52b66be2-5bee-40da-b382-c403ea2f816b
Content-Type: application/json

--- request body ---
{"handle":"qa-4482683eb51e","password":"****"}

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-52b66be2-5bee-40da-b382-c403ea2f816b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b27e7c2-5211-4cd0-b760-bd631f48753f"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff
correlation: qa-2afb2af8-dd60-452d-bcde-4e4a7568174f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2afb2af8-dd60-452d-bcde-4e4a7568174f
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2afb2af8-dd60-452d-bcde-4e4a7568174f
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

{"id":"cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-ac62d2039b9f","qa-4482683eb51e"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-30T09:31:20.164752705Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff/messages
correlation: qa-6b02846a-2c5b-48ff-a4ad-1b15a4636ec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b02846a-2c5b-48ff-a4ad-1b15a4636ec6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b02846a-2c5b-48ff-a4ad-1b15a4636ec6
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

{"items":[{"id":"msg_501c1560-d423-4acc-8829-87d082dcc82c","conversationId":"cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff","sender":"qa-ac62d2039b9f","body":"Hi","createdAt":"2026-12-30T09:31:20.164757232Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff/messages
correlation: qa-ec62d8ab-dfd2-48e9-9552-0f3be725c306

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec62d8ab-dfd2-48e9-9552-0f3be725c306
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec62d8ab-dfd2-48e9-9552-0f3be725c306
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

{"id":"msg_4fa8729c-85cc-41fe-a95f-18468f3b7203","conversationId":"cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff","sender":"qa-4482683eb51e","body":"Reply","createdAt":"2026-12-30T09:31:20.210221044Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff/read
correlation: qa-7bbb6e24-2e45-4913-a713-d6e1b0fe22d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bbb6e24-2e45-4913-a713-d6e1b0fe22d6
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bbb6e24-2e45-4913-a713-d6e1b0fe22d6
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

{"conversationId":"cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff/close
correlation: qa-4ed970c4-5cec-44a4-98c6-c6e9231ddd2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ed970c4-5cec-44a4-98c6-c6e9231ddd2d
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ed970c4-5cec-44a4-98c6-c6e9231ddd2d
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

{"id":"cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-ac62d2039b9f","qa-4482683eb51e"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-30T09:31:20.164752705Z","closedAt":"2026-12-30T09:31:20.222273274Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-0f636374-2872-438f-b879-965fd71fa678

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f636374-2872-438f-b879-965fd71fa678
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f636374-2872-438f-b879-965fd71fa678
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

{"balance":4,"currency":"credits","accountId":"acc_7dc8d360-74fa-49be-9b69-521f746ea0f5"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b05edd82-4b2d-46a9-8433-8425c1fed8d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b05edd82-4b2d-46a9-8433-8425c1fed8d9
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b05edd82-4b2d-46a9-8433-8425c1fed8d9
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

{"items":[{"id":"led_9a3c0b46-fa03-4384-a3a4-b44b7660fbef","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-30T09:31:20.033315131Z"},{"id":"led_5f009bec-66c7-4e7e-a3b3-411c8fe0c9d5","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_654f9e8d-6c23-4c0b-9c3c-015e9b4285ff","createdAt":"2026-12-30T09:31:20.164744333Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-16d94111-661b-4141-9492-e39e00607fbc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-84ac6c8a0de14df899ccb8e3c15b9a3f
X-Correlation-Id: qa-16d94111-661b-4141-9492-e39e00607fbc
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-16d94111-661b-4141-9492-e39e00607fbc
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
Location: /v1/credits/purchases/pur_ae8aa94e-510e-492d-9f50-a4e37bee700a
Content-Length: 144

{"id":"pur_ae8aa94e-510e-492d-9f50-a4e37bee700a","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-30T09:31:20.246105353Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-190042e1-2795-4a9d-a9f2-ee7cddd41207

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-190042e1-2795-4a9d-a9f2-ee7cddd41207
Content-Type: application/json

--- response: 403 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-190042e1-2795-4a9d-a9f2-ee7cddd41207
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-190042e1-2795-4a9d-a9f2-ee7cddd41207"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-840d1faa-eb40-4ee7-9d4a-0e720d2dc150

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-840d1faa-eb40-4ee7-9d4a-0e720d2dc150
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-840d1faa-eb40-4ee7-9d4a-0e720d2dc150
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
correlation: qa-412d5e3e-7ac4-4f70-b44e-aafd27f42dde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-412d5e3e-7ac4-4f70-b44e-aafd27f42dde
Content-Type: application/json

--- request body ---
{"handle":"qa-4482683eb51e","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-412d5e3e-7ac4-4f70-b44e-aafd27f42dde
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-412d5e3e-7ac4-4f70-b44e-aafd27f42dde"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b550d83e-36f0-4ca2-8160-d32e7158e569

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b550d83e-36f0-4ca2-8160-d32e7158e569
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b550d83e-36f0-4ca2-8160-d32e7158e569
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
correlation: qa-86491c23-89b1-46ec-b124-c0e80fe7eea9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86491c23-89b1-46ec-b124-c0e80fe7eea9
Content-Type: application/json

--- request body ---
{"handle":"qa-ac62d2039b9f","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86491c23-89b1-46ec-b124-c0e80fe7eea9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-86491c23-89b1-46ec-b124-c0e80fe7eea9"}
```
