# Transcript: Past its rate limit, a token gets a 429 problem from every operation

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#pastTheLimitEveryOperationIsA429` |
| Features | FEAT-RATE-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 101 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-45f5a760-83d1-4ef4-b7dc-e586eeed7de4` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-561967af-9fdb-4932-bc26-e0e80bc699ae` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-963be1b1-7949-401f-8914-d8c4e8a550ba` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-8e13f114-320f-4858-948f-251cfc78012b` |
| 5 | `GET /v1/accounts/me` | 200 | 22 | `qa-51d11084-06dd-4d64-a70c-0cf9cf043391` |
| 6 | `GET /v1/accounts/me` | 200 | 40 | `qa-848317b6-9f97-496a-b82f-b321919470b0` |
| 7 | `GET /v1/accounts/me` | 200 | 27 | `qa-6f764d4a-c7c7-4311-b300-8949718051e9` |
| 8 | `GET /v1/accounts/me` | 200 | 40 | `qa-643097c1-d3cf-4233-b628-d95bb8a55b49` |
| 9 | `GET /v1/accounts/me` | 200 | 20 | `qa-1bc42222-dfbb-424b-b1c9-f20d95aed0f0` |
| 10 | `GET /v1/accounts/me` | 200 | 20 | `qa-d5725121-dbf4-4662-a03e-57b9ada5e3fb` |
| 11 | `GET /v1/accounts/me` | 200 | 22 | `qa-c5b658e6-d35d-4c4a-a50b-76d173dcba93` |
| 12 | `GET /v1/accounts/me` | 200 | 21 | `qa-c4cf417f-320e-4d8d-b353-88ec477b84f4` |
| 13 | `GET /v1/accounts/me` | 200 | 26 | `qa-e2b0ff0d-aef9-48dc-93a7-24a03c345803` |
| 14 | `GET /v1/accounts/me` | 200 | 16 | `qa-7b2249b1-9992-4ca3-b66e-9f796d47c74b` |
| 15 | `GET /v1/accounts/me` | 200 | 25 | `qa-6c9d4380-798a-4e10-b253-9261333d222c` |
| 16 | `GET /v1/accounts/me` | 200 | 20 | `qa-ee4ebb9c-9ca7-4509-8ce5-494d4cd7dadc` |
| 17 | `GET /v1/accounts/me` | 200 | 21 | `qa-e9d4012d-e5f3-47a1-8427-df300ba0fc9b` |
| 18 | `GET /v1/accounts/me` | 200 | 28 | `qa-8e013999-c67b-4fb9-aa4e-f9e88b601b2f` |
| 19 | `GET /v1/accounts/me` | 200 | 15 | `qa-943a0fa6-ffea-4d1e-b807-40bc587429c9` |
| 20 | `GET /v1/accounts/me` | 200 | 19 | `qa-50ebb784-5297-4e43-ae72-d7fab9a2ddc9` |
| 21 | `GET /v1/accounts/me` | 200 | 13 | `qa-4aa76798-5954-4952-81f3-cc5a7bc778c3` |
| 22 | `GET /v1/accounts/me` | 200 | 20 | `qa-3271c90f-6bd6-409a-a008-e5da6e1dbcea` |
| 23 | `GET /v1/accounts/me` | 200 | 22 | `qa-ea6cd29d-951c-4a92-9c6f-b87849cf034a` |
| 24 | `GET /v1/accounts/me` | 200 | 24 | `qa-362ccca4-9e95-48a9-977f-6ce3cf547820` |
| 25 | `GET /v1/accounts/me` | 200 | 45 | `qa-97122dba-2aef-461b-aeda-150887b3f46b` |
| 26 | `GET /v1/accounts/me` | 200 | 20 | `qa-5011c432-728b-4774-805b-2d64f5a8ed5b` |
| 27 | `GET /v1/accounts/me` | 200 | 29 | `qa-e7c25b51-9bc4-44d5-9940-a1d37f54de48` |
| 28 | `GET /v1/accounts/me` | 200 | 21 | `qa-4502c7c0-c63b-4dad-a9fc-045ccb41a6ce` |
| 29 | `GET /v1/accounts/me` | 200 | 15 | `qa-24202435-10e0-47b5-a5cf-42115fc215ad` |
| 30 | `GET /v1/accounts/me` | 200 | 20 | `qa-16ca84a6-70b8-4851-9884-7ef703a500d1` |
| 31 | `GET /v1/accounts/me` | 200 | 12 | `qa-116be4ed-a476-463a-a805-0c8fee20f636` |
| 32 | `GET /v1/accounts/me` | 200 | 42 | `qa-e9522567-8867-41f1-a035-11df22a48629` |
| 33 | `GET /v1/accounts/me` | 200 | 19 | `qa-632067d4-43ba-4d2a-8083-b773e4a85679` |
| 34 | `GET /v1/accounts/me` | 200 | 14 | `qa-de262571-d97d-415a-95b1-4639381c0061` |
| 35 | `GET /v1/accounts/me` | 200 | 10 | `qa-185e942b-ad7f-48fa-ace1-10b51b6dab57` |
| 36 | `GET /v1/accounts/me` | 200 | 20 | `qa-638c2205-ad30-4206-9cd1-09c27a4ec3c2` |
| 37 | `GET /v1/accounts/me` | 200 | 18 | `qa-8808b65e-b256-4cfb-ad86-2b42baee1c14` |
| 38 | `GET /v1/accounts/me` | 200 | 24 | `qa-add178b9-06d9-4ab6-a15c-74ab901c8369` |
| 39 | `GET /v1/accounts/me` | 200 | 34 | `qa-5efbddf7-e10e-4ac7-b499-77c671daef2e` |
| 40 | `GET /v1/accounts/me` | 200 | 13 | `qa-063e3862-10e7-4694-a58a-641a53f6d552` |
| 41 | `GET /v1/accounts/me` | 200 | 16 | `qa-97e7a17a-161d-4100-a039-9860df6432c6` |
| 42 | `GET /v1/accounts/me` | 200 | 20 | `qa-994b11d2-e3b8-4342-8a21-013d58a0ffc1` |
| 43 | `GET /v1/accounts/me` | 200 | 25 | `qa-58e84c0f-ee4b-477e-8bee-98ebbe1dfbbf` |
| 44 | `GET /v1/accounts/me` | 200 | 8 | `qa-3402af88-7ce6-416f-9b85-e365ec1cccf7` |
| 45 | `GET /v1/accounts/me` | 200 | 4 | `qa-d1cb1040-3e9b-4ded-aa91-6336db337429` |
| 46 | `GET /v1/accounts/me` | 200 | 7 | `qa-e02bc897-9135-4001-9b21-8a8ab427cf88` |
| 47 | `GET /v1/accounts/me` | 200 | 5 | `qa-04b8886e-ca04-45bd-9ad3-f147dbe332c3` |
| 48 | `GET /v1/accounts/me` | 200 | 8 | `qa-287489f2-b93a-4bbe-83f8-85dc3c9cdf07` |
| 49 | `GET /v1/accounts/me` | 200 | 12 | `qa-3d956276-5e68-4ed4-abdc-009ca32da03e` |
| 50 | `GET /v1/accounts/me` | 200 | 11 | `qa-d3842f49-8c57-4af6-a18a-32dc4706dfbb` |
| 51 | `GET /v1/accounts/me` | 200 | 17 | `qa-6cb9de54-a966-4090-9d7c-5769aa78c749` |
| 52 | `GET /v1/accounts/me` | 200 | 19 | `qa-d6db3f35-b143-48ac-851d-18ea6a8ef4a3` |
| 53 | `GET /v1/accounts/me` | 200 | 15 | `qa-edb9f040-b147-4343-90d6-6ea6d5b52109` |
| 54 | `GET /v1/accounts/me` | 200 | 15 | `qa-09240453-13b7-4598-b4c6-a0185a1b2580` |
| 55 | `GET /v1/accounts/me` | 200 | 9 | `qa-c3dfa396-a341-4dcf-88c3-0b674c1f168e` |
| 56 | `GET /v1/accounts/me` | 200 | 16 | `qa-1ccea560-7e71-49ed-98fa-a201461e40f5` |
| 57 | `GET /v1/accounts/me` | 200 | 7 | `qa-4968a955-40b1-4c6e-9944-8ace55903548` |
| 58 | `GET /v1/accounts/me` | 200 | 14 | `qa-07558ad3-8376-4d2a-81e5-d722256b4e62` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-b9e23e26-c0b5-4489-88dc-2bb77dfc8569` |
| 60 | `GET /v1/accounts/me` | 200 | 20 | `qa-8c5f2e7a-5667-4621-983f-92d377f9b965` |
| 61 | `GET /v1/accounts/me` | 200 | 24 | `qa-79cb6995-4182-44c3-950b-ca0665443f9e` |
| 62 | `GET /v1/accounts/me` | 200 | 11 | `qa-03566624-0ec9-406e-96f1-7574115ecfd4` |
| 63 | `GET /v1/accounts/me` | 200 | 10 | `qa-10d5e431-cab8-4719-ad79-b1c415532acd` |
| 64 | `GET /v1/accounts/me` | 429 | 12 | `qa-730ff8ea-0cbe-4693-ade1-09bfa7699314` |
| 65 | `POST /v1/auth/token` | 429 | 20 | `qa-b594cfec-5da7-43cc-bd6b-0d2dddc34251` |
| 66 | `POST /v1/accounts` | 429 | 12 | `qa-7023f0c6-708c-47dd-80eb-6172a455b064` |
| 67 | `GET /v1/accounts/me` | 429 | 11 | `qa-d16afe81-172d-4ddf-add8-866715601c47` |
| 68 | `PATCH /v1/accounts/me` | 429 | 13 | `qa-ec0c9a4a-d3f4-4cd9-9635-6718e48f6c8e` |
| 69 | `DELETE /v1/accounts/me` | 429 | 5 | `qa-dd63a8c5-900c-4c84-a8ff-1114db8aa4d5` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 7 | `qa-30d4364e-d018-43bd-81f0-7882c297d4cb` |
| 71 | `POST /v1/conversations` | 429 | 7 | `qa-4bb95b90-2fda-4c9f-9923-50ca3f94dbf3` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-4832937d-f054-475c-9d7a-b24f4ba4ed60` |
| 73 | `GET /v1/conversations/{id}` | 429 | 5 | `qa-d35d3166-332e-4e48-bf21-f6d76d6c1a47` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-91479996-b35d-46d8-bdc2-9ddba9bde245` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 5 | `qa-ae678cac-496d-4835-82af-d93d0d064c3a` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 7 | `qa-3216eb3b-ce3b-486d-a34b-cf03356c078a` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-ddb52802-8e13-472e-aea0-a472202bdbd8` |
| 78 | `GET /v1/credits/balance` | 429 | 7 | `qa-c457b65d-f995-4053-933b-8d1ab4cc398c` |
| 79 | `GET /v1/credits/ledger` | 429 | 5 | `qa-761f5357-6d95-45d4-bf58-6c97283d5378` |
| 80 | `POST /v1/credits/purchases` | 429 | 4 | `qa-fcba6f2e-59ea-44be-9e76-c46530cb36d7` |
| 81 | `GET /v1/admin/stats` | 429 | 3 | `qa-9db79fe3-16a4-430a-878d-bb44ecceafd4` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-e61360c8-d28e-49b3-8c19-3dfbd6e23302` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-4b337d94-adc3-481d-a6d2-33b246b4dda7` |
| 84 | `GET /v1/accounts/me` | 429 | 4 | `qa-09f85782-1d17-49e0-aab5-c3feda1dbba4` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-7df8c68b-e587-481e-ae9c-cfa3976bb7a7` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-1d8146be-8ec5-474b-9c39-985279c92b8e` |
| 87 | `GET /v1/accounts/me` | 429 | 5 | `qa-10bb1804-93cb-402c-8b1e-f5b09d196f14` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-35e29425-ef32-4589-a7c3-9bf6e633dda6` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-29430093-10cf-4ee1-8847-c3775f171bb6` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-83c6a42b-90c5-4b3e-ae25-007696676ff2` |
| 91 | `GET /v1/accounts/me` | 429 | 4 | `qa-cc879b9f-6dba-4fb4-a926-9be3ac604403` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-db1bda34-628f-40dc-b9af-0dbfe4f4b6c0` |
| 93 | `GET /v1/accounts/me` | 429 | 5 | `qa-12e2ebc7-cf81-4841-b9e1-a1322e85dda9` |
| 94 | `GET /v1/accounts/me` | 429 | 3 | `qa-b80e01dc-051d-4677-bab7-8320b438dc45` |
| 95 | `GET /v1/accounts/me` | 429 | 5 | `qa-09ff6fbb-3bb4-41bd-a8d9-233d3c85fd88` |
| 96 | `GET /v1/accounts/me` | 200 | 6 | `qa-e97551a2-932b-46c3-9fda-4407f3b46946` |
| 97 | `POST /v1/auth/token` | 200 | 10 | `qa-95a6aee0-c548-4e70-9f0b-16a0cb841fc7` |
| 98 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-da22ae3a-af47-461b-9e6a-191e458ac518` |
| 99 | `POST /v1/auth/token` | 401 | 6 | `qa-661b9d53-c281-407f-b196-b895384639f4` |
| 100 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-298c2d04-8365-403a-a0b2-79943a1e7f8b` |
| 101 | `POST /v1/auth/token` | 401 | 4 | `qa-e5fbb0df-d218-43c0-8f71-d932b9874d5c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-45f5a760-83d1-4ef4-b7dc-e586eeed7de4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45f5a760-83d1-4ef4-b7dc-e586eeed7de4
Content-Type: application/json

--- request body ---
{"handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-45f5a760-83d1-4ef4-b7dc-e586eeed7de4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 7
Location: /v1/accounts/qa-3e5eb80d7f60
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-561967af-9fdb-4932-bc26-e0e80bc699ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-561967af-9fdb-4932-bc26-e0e80bc699ae
Content-Type: application/json

--- request body ---
{"handle":"qa-b19088e9a215","displayName":"QA b19088e9a215","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-561967af-9fdb-4932-bc26-e0e80bc699ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 7
Location: /v1/accounts/qa-b19088e9a215
X-Served-Region: eu
Content-Length: 181

{"id":"acc_56f3d68c-c064-47a2-b353-e5508d2f539a","handle":"qa-b19088e9a215","displayName":"QA b19088e9a215","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.385468539Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-963be1b1-7949-401f-8914-d8c4e8a550ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-963be1b1-7949-401f-8914-d8c4e8a550ba
Content-Type: application/json

--- request body ---
{"handle":"qa-3e5eb80d7f60","password":"****"}

--- response: 200 in 50 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-963be1b1-7949-401f-8914-d8c4e8a550ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8e13f114-320f-4858-948f-251cfc78012b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e13f114-320f-4858-948f-251cfc78012b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b19088e9a215","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e13f114-320f-4858-948f-251cfc78012b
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
Location: /v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5","subject":"Error contract","status":"open","region":"eu","participants":["qa-3e5eb80d7f60","qa-b19088e9a215"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.523145847Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-51d11084-06dd-4d64-a70c-0cf9cf043391

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51d11084-06dd-4d64-a70c-0cf9cf043391
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-51d11084-06dd-4d64-a70c-0cf9cf043391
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-848317b6-9f97-496a-b82f-b321919470b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-848317b6-9f97-496a-b82f-b321919470b0
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-848317b6-9f97-496a-b82f-b321919470b0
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f764d4a-c7c7-4311-b300-8949718051e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f764d4a-c7c7-4311-b300-8949718051e9
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f764d4a-c7c7-4311-b300-8949718051e9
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-643097c1-d3cf-4233-b628-d95bb8a55b49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-643097c1-d3cf-4233-b628-d95bb8a55b49
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-643097c1-d3cf-4233-b628-d95bb8a55b49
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-1bc42222-dfbb-424b-b1c9-f20d95aed0f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bc42222-dfbb-424b-b1c9-f20d95aed0f0
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bc42222-dfbb-424b-b1c9-f20d95aed0f0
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-d5725121-dbf4-4662-a03e-57b9ada5e3fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5725121-dbf4-4662-a03e-57b9ada5e3fb
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5725121-dbf4-4662-a03e-57b9ada5e3fb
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-c5b658e6-d35d-4c4a-a50b-76d173dcba93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5b658e6-d35d-4c4a-a50b-76d173dcba93
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5b658e6-d35d-4c4a-a50b-76d173dcba93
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-c4cf417f-320e-4d8d-b353-88ec477b84f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4cf417f-320e-4d8d-b353-88ec477b84f4
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4cf417f-320e-4d8d-b353-88ec477b84f4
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2b0ff0d-aef9-48dc-93a7-24a03c345803

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2b0ff0d-aef9-48dc-93a7-24a03c345803
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2b0ff0d-aef9-48dc-93a7-24a03c345803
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b2249b1-9992-4ca3-b66e-9f796d47c74b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b2249b1-9992-4ca3-b66e-9f796d47c74b
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b2249b1-9992-4ca3-b66e-9f796d47c74b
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c9d4380-798a-4e10-b253-9261333d222c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c9d4380-798a-4e10-b253-9261333d222c
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c9d4380-798a-4e10-b253-9261333d222c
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
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-ee4ebb9c-9ca7-4509-8ce5-494d4cd7dadc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee4ebb9c-9ca7-4509-8ce5-494d4cd7dadc
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee4ebb9c-9ca7-4509-8ce5-494d4cd7dadc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 47
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9d4012d-e5f3-47a1-8427-df300ba0fc9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9d4012d-e5f3-47a1-8427-df300ba0fc9b
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9d4012d-e5f3-47a1-8427-df300ba0fc9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 46
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e013999-c67b-4fb9-aa4e-f9e88b601b2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e013999-c67b-4fb9-aa4e-f9e88b601b2f
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e013999-c67b-4fb9-aa4e-f9e88b601b2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 45
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-943a0fa6-ffea-4d1e-b807-40bc587429c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-943a0fa6-ffea-4d1e-b807-40bc587429c9
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-943a0fa6-ffea-4d1e-b807-40bc587429c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 44
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-50ebb784-5297-4e43-ae72-d7fab9a2ddc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50ebb784-5297-4e43-ae72-d7fab9a2ddc9
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-50ebb784-5297-4e43-ae72-d7fab9a2ddc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 43
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-4aa76798-5954-4952-81f3-cc5a7bc778c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aa76798-5954-4952-81f3-cc5a7bc778c3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4aa76798-5954-4952-81f3-cc5a7bc778c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 42
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-3271c90f-6bd6-409a-a008-e5da6e1dbcea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3271c90f-6bd6-409a-a008-e5da6e1dbcea
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3271c90f-6bd6-409a-a008-e5da6e1dbcea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 41
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea6cd29d-951c-4a92-9c6f-b87849cf034a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea6cd29d-951c-4a92-9c6f-b87849cf034a
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea6cd29d-951c-4a92-9c6f-b87849cf034a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 40
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-362ccca4-9e95-48a9-977f-6ce3cf547820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-362ccca4-9e95-48a9-977f-6ce3cf547820
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-362ccca4-9e95-48a9-977f-6ce3cf547820
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 39
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-97122dba-2aef-461b-aeda-150887b3f46b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97122dba-2aef-461b-aeda-150887b3f46b
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-97122dba-2aef-461b-aeda-150887b3f46b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 38
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-5011c432-728b-4774-805b-2d64f5a8ed5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5011c432-728b-4774-805b-2d64f5a8ed5b
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5011c432-728b-4774-805b-2d64f5a8ed5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 37
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7c25b51-9bc4-44d5-9940-a1d37f54de48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7c25b51-9bc4-44d5-9940-a1d37f54de48
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7c25b51-9bc4-44d5-9940-a1d37f54de48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 36
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-4502c7c0-c63b-4dad-a9fc-045ccb41a6ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4502c7c0-c63b-4dad-a9fc-045ccb41a6ce
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4502c7c0-c63b-4dad-a9fc-045ccb41a6ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 35
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-24202435-10e0-47b5-a5cf-42115fc215ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24202435-10e0-47b5-a5cf-42115fc215ad
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-24202435-10e0-47b5-a5cf-42115fc215ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 34
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-16ca84a6-70b8-4851-9884-7ef703a500d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16ca84a6-70b8-4851-9884-7ef703a500d1
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-16ca84a6-70b8-4851-9884-7ef703a500d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 33
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-116be4ed-a476-463a-a805-0c8fee20f636

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-116be4ed-a476-463a-a805-0c8fee20f636
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-116be4ed-a476-463a-a805-0c8fee20f636
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 32
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9522567-8867-41f1-a035-11df22a48629

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9522567-8867-41f1-a035-11df22a48629
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9522567-8867-41f1-a035-11df22a48629
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 31
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-632067d4-43ba-4d2a-8083-b773e4a85679

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-632067d4-43ba-4d2a-8083-b773e4a85679
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-632067d4-43ba-4d2a-8083-b773e4a85679
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 30
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-de262571-d97d-415a-95b1-4639381c0061

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de262571-d97d-415a-95b1-4639381c0061
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-de262571-d97d-415a-95b1-4639381c0061
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 29
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-185e942b-ad7f-48fa-ace1-10b51b6dab57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-185e942b-ad7f-48fa-ace1-10b51b6dab57
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-185e942b-ad7f-48fa-ace1-10b51b6dab57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 28
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-638c2205-ad30-4206-9cd1-09c27a4ec3c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-638c2205-ad30-4206-9cd1-09c27a4ec3c2
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-638c2205-ad30-4206-9cd1-09c27a4ec3c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 27
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-8808b65e-b256-4cfb-ad86-2b42baee1c14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8808b65e-b256-4cfb-ad86-2b42baee1c14
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8808b65e-b256-4cfb-ad86-2b42baee1c14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 26
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-add178b9-06d9-4ab6-a15c-74ab901c8369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-add178b9-06d9-4ab6-a15c-74ab901c8369
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-add178b9-06d9-4ab6-a15c-74ab901c8369
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 25
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-5efbddf7-e10e-4ac7-b499-77c671daef2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5efbddf7-e10e-4ac7-b499-77c671daef2e
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5efbddf7-e10e-4ac7-b499-77c671daef2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 24
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-063e3862-10e7-4694-a58a-641a53f6d552

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-063e3862-10e7-4694-a58a-641a53f6d552
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-063e3862-10e7-4694-a58a-641a53f6d552
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 23
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-97e7a17a-161d-4100-a039-9860df6432c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97e7a17a-161d-4100-a039-9860df6432c6
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-97e7a17a-161d-4100-a039-9860df6432c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 22
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-994b11d2-e3b8-4342-8a21-013d58a0ffc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-994b11d2-e3b8-4342-8a21-013d58a0ffc1
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-994b11d2-e3b8-4342-8a21-013d58a0ffc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 21
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-58e84c0f-ee4b-477e-8bee-98ebbe1dfbbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e84c0f-ee4b-477e-8bee-98ebbe1dfbbf
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-58e84c0f-ee4b-477e-8bee-98ebbe1dfbbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 20
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-3402af88-7ce6-416f-9b85-e365ec1cccf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3402af88-7ce6-416f-9b85-e365ec1cccf7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3402af88-7ce6-416f-9b85-e365ec1cccf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 19
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1cb1040-3e9b-4ded-aa91-6336db337429

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1cb1040-3e9b-4ded-aa91-6336db337429
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1cb1040-3e9b-4ded-aa91-6336db337429
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 18
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-e02bc897-9135-4001-9b21-8a8ab427cf88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e02bc897-9135-4001-9b21-8a8ab427cf88
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e02bc897-9135-4001-9b21-8a8ab427cf88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 17
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-04b8886e-ca04-45bd-9ad3-f147dbe332c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04b8886e-ca04-45bd-9ad3-f147dbe332c3
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-04b8886e-ca04-45bd-9ad3-f147dbe332c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 16
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-287489f2-b93a-4bbe-83f8-85dc3c9cdf07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-287489f2-b93a-4bbe-83f8-85dc3c9cdf07
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-287489f2-b93a-4bbe-83f8-85dc3c9cdf07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-3d956276-5e68-4ed4-abdc-009ca32da03e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d956276-5e68-4ed4-abdc-009ca32da03e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d956276-5e68-4ed4-abdc-009ca32da03e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3842f49-8c57-4af6-a18a-32dc4706dfbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3842f49-8c57-4af6-a18a-32dc4706dfbb
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3842f49-8c57-4af6-a18a-32dc4706dfbb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-6cb9de54-a966-4090-9d7c-5769aa78c749

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cb9de54-a966-4090-9d7c-5769aa78c749
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cb9de54-a966-4090-9d7c-5769aa78c749
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6db3f35-b143-48ac-851d-18ea6a8ef4a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6db3f35-b143-48ac-851d-18ea6a8ef4a3
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6db3f35-b143-48ac-851d-18ea6a8ef4a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-edb9f040-b147-4343-90d6-6ea6d5b52109

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edb9f040-b147-4343-90d6-6ea6d5b52109
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-edb9f040-b147-4343-90d6-6ea6d5b52109
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-09240453-13b7-4598-b4c6-a0185a1b2580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09240453-13b7-4598-b4c6-a0185a1b2580
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-09240453-13b7-4598-b4c6-a0185a1b2580
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3dfa396-a341-4dcf-88c3-0b674c1f168e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3dfa396-a341-4dcf-88c3-0b674c1f168e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3dfa396-a341-4dcf-88c3-0b674c1f168e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ccea560-7e71-49ed-98fa-a201461e40f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ccea560-7e71-49ed-98fa-a201461e40f5
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ccea560-7e71-49ed-98fa-a201461e40f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-4968a955-40b1-4c6e-9944-8ace55903548

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4968a955-40b1-4c6e-9944-8ace55903548
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4968a955-40b1-4c6e-9944-8ace55903548
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-07558ad3-8376-4d2a-81e5-d722256b4e62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07558ad3-8376-4d2a-81e5-d722256b4e62
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-07558ad3-8376-4d2a-81e5-d722256b4e62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9e23e26-c0b5-4489-88dc-2bb77dfc8569

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9e23e26-c0b5-4489-88dc-2bb77dfc8569
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9e23e26-c0b5-4489-88dc-2bb77dfc8569
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-8c5f2e7a-5667-4621-983f-92d377f9b965

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c5f2e7a-5667-4621-983f-92d377f9b965
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c5f2e7a-5667-4621-983f-92d377f9b965
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-79cb6995-4182-44c3-950b-ca0665443f9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79cb6995-4182-44c3-950b-ca0665443f9e
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-79cb6995-4182-44c3-950b-ca0665443f9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-03566624-0ec9-406e-96f1-7574115ecfd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03566624-0ec9-406e-96f1-7574115ecfd4
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-03566624-0ec9-406e-96f1-7574115ecfd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-10d5e431-cab8-4719-ad79-b1c415532acd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d5e431-cab8-4719-ad79-b1c415532acd
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-10d5e431-cab8-4719-ad79-b1c415532acd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-730ff8ea-0cbe-4693-ade1-09bfa7699314

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-730ff8ea-0cbe-4693-ade1-09bfa7699314
Content-Type: application/json

--- response: 429 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-730ff8ea-0cbe-4693-ade1-09bfa7699314
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-730ff8ea-0cbe-4693-ade1-09bfa7699314"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-b594cfec-5da7-43cc-bd6b-0d2dddc34251

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b594cfec-5da7-43cc-bd6b-0d2dddc34251
Content-Type: application/json

--- request body ---
{"handle":"qa-3e5eb80d7f60","password":"****"}

--- response: 429 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b594cfec-5da7-43cc-bd6b-0d2dddc34251
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 240

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/auth/token","correlationId":"qa-b594cfec-5da7-43cc-bd6b-0d2dddc34251"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-7023f0c6-708c-47dd-80eb-6172a455b064

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7023f0c6-708c-47dd-80eb-6172a455b064
Content-Type: application/json

--- request body ---
{"handle":"qa-e37015de0df8","displayName":"QA e37015de0df8","password":"****","region":"eu"}

--- response: 429 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7023f0c6-708c-47dd-80eb-6172a455b064
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 238

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts","correlationId":"qa-7023f0c6-708c-47dd-80eb-6172a455b064"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-d16afe81-172d-4ddf-add8-866715601c47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d16afe81-172d-4ddf-add8-866715601c47
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d16afe81-172d-4ddf-add8-866715601c47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d16afe81-172d-4ddf-add8-866715601c47"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ec0c9a4a-d3f4-4cd9-9635-6718e48f6c8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec0c9a4a-d3f4-4cd9-9635-6718e48f6c8e
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec0c9a4a-d3f4-4cd9-9635-6718e48f6c8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ec0c9a4a-d3f4-4cd9-9635-6718e48f6c8e"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd63a8c5-900c-4c84-a8ff-1114db8aa4d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd63a8c5-900c-4c84-a8ff-1114db8aa4d5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd63a8c5-900c-4c84-a8ff-1114db8aa4d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dd63a8c5-900c-4c84-a8ff-1114db8aa4d5"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-3e5eb80d7f60
correlation: qa-30d4364e-d018-43bd-81f0-7882c297d4cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30d4364e-d018-43bd-81f0-7882c297d4cb
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30d4364e-d018-43bd-81f0-7882c297d4cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 254

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-3e5eb80d7f60","correlationId":"qa-30d4364e-d018-43bd-81f0-7882c297d4cb"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-4bb95b90-2fda-4c9f-9923-50ca3f94dbf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bb95b90-2fda-4c9f-9923-50ca3f94dbf3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3e5eb80d7f60","subject":"Probe","message":"Hi"}

--- response: 429 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4bb95b90-2fda-4c9f-9923-50ca3f94dbf3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 243

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-4bb95b90-2fda-4c9f-9923-50ca3f94dbf3"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-4832937d-f054-475c-9d7a-b24f4ba4ed60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4832937d-f054-475c-9d7a-b24f4ba4ed60
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4832937d-f054-475c-9d7a-b24f4ba4ed60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 243

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-4832937d-f054-475c-9d7a-b24f4ba4ed60"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5
correlation: qa-d35d3166-332e-4e48-bf21-f6d76d6c1a47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d35d3166-332e-4e48-bf21-f6d76d6c1a47
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d35d3166-332e-4e48-bf21-f6d76d6c1a47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 284

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5","correlationId":"qa-d35d3166-332e-4e48-bf21-f6d76d6c1a47"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5/messages
correlation: qa-91479996-b35d-46d8-bdc2-9ddba9bde245

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91479996-b35d-46d8-bdc2-9ddba9bde245
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91479996-b35d-46d8-bdc2-9ddba9bde245
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 293

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5/messages","correlationId":"qa-91479996-b35d-46d8-bdc2-9ddba9bde245"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5/messages
correlation: qa-ae678cac-496d-4835-82af-d93d0d064c3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae678cac-496d-4835-82af-d93d0d064c3a
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae678cac-496d-4835-82af-d93d0d064c3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 293

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5/messages","correlationId":"qa-ae678cac-496d-4835-82af-d93d0d064c3a"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5/read
correlation: qa-3216eb3b-ce3b-486d-a34b-cf03356c078a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3216eb3b-ce3b-486d-a34b-cf03356c078a
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3216eb3b-ce3b-486d-a34b-cf03356c078a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 289

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5/read","correlationId":"qa-3216eb3b-ce3b-486d-a34b-cf03356c078a"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5/close
correlation: qa-ddb52802-8e13-472e-aea0-a472202bdbd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddb52802-8e13-472e-aea0-a472202bdbd8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ddb52802-8e13-472e-aea0-a472202bdbd8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 290

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_578b93bb-f50c-47d3-9ec5-510a8b6bbfc5/close","correlationId":"qa-ddb52802-8e13-472e-aea0-a472202bdbd8"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-c457b65d-f995-4053-933b-8d1ab4cc398c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c457b65d-f995-4053-933b-8d1ab4cc398c
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c457b65d-f995-4053-933b-8d1ab4cc398c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 245

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-c457b65d-f995-4053-933b-8d1ab4cc398c"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-761f5357-6d95-45d4-bf58-6c97283d5378

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-761f5357-6d95-45d4-bf58-6c97283d5378
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-761f5357-6d95-45d4-bf58-6c97283d5378
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 244

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-761f5357-6d95-45d4-bf58-6c97283d5378"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fcba6f2e-59ea-44be-9e76-c46530cb36d7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-498ee0fd84e24e6d8a993f92ed566875
X-Correlation-Id: qa-fcba6f2e-59ea-44be-9e76-c46530cb36d7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fcba6f2e-59ea-44be-9e76-c46530cb36d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 247

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-fcba6f2e-59ea-44be-9e76-c46530cb36d7"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-9db79fe3-16a4-430a-878d-bb44ecceafd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9db79fe3-16a4-430a-878d-bb44ecceafd4
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9db79fe3-16a4-430a-878d-bb44ecceafd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-9db79fe3-16a4-430a-878d-bb44ecceafd4"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-e61360c8-d28e-49b3-8c19-3dfbd6e23302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e61360c8-d28e-49b3-8c19-3dfbd6e23302
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e61360c8-d28e-49b3-8c19-3dfbd6e23302
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e61360c8-d28e-49b3-8c19-3dfbd6e23302"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b337d94-adc3-481d-a6d2-33b246b4dda7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b337d94-adc3-481d-a6d2-33b246b4dda7
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b337d94-adc3-481d-a6d2-33b246b4dda7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4b337d94-adc3-481d-a6d2-33b246b4dda7"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-09f85782-1d17-49e0-aab5-c3feda1dbba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09f85782-1d17-49e0-aab5-c3feda1dbba4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09f85782-1d17-49e0-aab5-c3feda1dbba4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-09f85782-1d17-49e0-aab5-c3feda1dbba4"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-7df8c68b-e587-481e-ae9c-cfa3976bb7a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7df8c68b-e587-481e-ae9c-cfa3976bb7a7
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7df8c68b-e587-481e-ae9c-cfa3976bb7a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7df8c68b-e587-481e-ae9c-cfa3976bb7a7"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d8146be-8ec5-474b-9c39-985279c92b8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d8146be-8ec5-474b-9c39-985279c92b8e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d8146be-8ec5-474b-9c39-985279c92b8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1d8146be-8ec5-474b-9c39-985279c92b8e"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-10bb1804-93cb-402c-8b1e-f5b09d196f14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10bb1804-93cb-402c-8b1e-f5b09d196f14
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10bb1804-93cb-402c-8b1e-f5b09d196f14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-10bb1804-93cb-402c-8b1e-f5b09d196f14"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-35e29425-ef32-4589-a7c3-9bf6e633dda6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35e29425-ef32-4589-a7c3-9bf6e633dda6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35e29425-ef32-4589-a7c3-9bf6e633dda6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-35e29425-ef32-4589-a7c3-9bf6e633dda6"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-29430093-10cf-4ee1-8847-c3775f171bb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29430093-10cf-4ee1-8847-c3775f171bb6
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29430093-10cf-4ee1-8847-c3775f171bb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-29430093-10cf-4ee1-8847-c3775f171bb6"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-83c6a42b-90c5-4b3e-ae25-007696676ff2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83c6a42b-90c5-4b3e-ae25-007696676ff2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83c6a42b-90c5-4b3e-ae25-007696676ff2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-83c6a42b-90c5-4b3e-ae25-007696676ff2"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc879b9f-6dba-4fb4-a926-9be3ac604403

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc879b9f-6dba-4fb4-a926-9be3ac604403
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc879b9f-6dba-4fb4-a926-9be3ac604403
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cc879b9f-6dba-4fb4-a926-9be3ac604403"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-db1bda34-628f-40dc-b9af-0dbfe4f4b6c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db1bda34-628f-40dc-b9af-0dbfe4f4b6c0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db1bda34-628f-40dc-b9af-0dbfe4f4b6c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-db1bda34-628f-40dc-b9af-0dbfe4f4b6c0"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-12e2ebc7-cf81-4841-b9e1-a1322e85dda9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12e2ebc7-cf81-4841-b9e1-a1322e85dda9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12e2ebc7-cf81-4841-b9e1-a1322e85dda9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-12e2ebc7-cf81-4841-b9e1-a1322e85dda9"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-b80e01dc-051d-4677-bab7-8320b438dc45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b80e01dc-051d-4677-bab7-8320b438dc45
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b80e01dc-051d-4677-bab7-8320b438dc45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b80e01dc-051d-4677-bab7-8320b438dc45"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-09ff6fbb-3bb4-41bd-a8d9-233d3c85fd88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09ff6fbb-3bb4-41bd-a8d9-233d3c85fd88
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09ff6fbb-3bb4-41bd-a8d9-233d3c85fd88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-09ff6fbb-3bb4-41bd-a8d9-233d3c85fd88"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-e97551a2-932b-46c3-9fda-4407f3b46946

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e97551a2-932b-46c3-9fda-4407f3b46946
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e97551a2-932b-46c3-9fda-4407f3b46946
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

{"id":"acc_5ea9c5a2-1509-413f-ada3-47be2eee41f7","handle":"qa-3e5eb80d7f60","displayName":"QA 3e5eb80d7f60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.328848803Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-95a6aee0-c548-4e70-9f0b-16a0cb841fc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95a6aee0-c548-4e70-9f0b-16a0cb841fc7
Content-Type: application/json

--- request body ---
{"handle":"qa-b19088e9a215","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-95a6aee0-c548-4e70-9f0b-16a0cb841fc7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56f3d68c-c064-47a2-b353-e5508d2f539a"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da22ae3a-af47-461b-9e6a-191e458ac518

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da22ae3a-af47-461b-9e6a-191e458ac518
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da22ae3a-af47-461b-9e6a-191e458ac518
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
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-661b9d53-c281-407f-b196-b895384639f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-661b9d53-c281-407f-b196-b895384639f4
Content-Type: application/json

--- request body ---
{"handle":"qa-b19088e9a215","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-661b9d53-c281-407f-b196-b895384639f4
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-661b9d53-c281-407f-b196-b895384639f4"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-298c2d04-8365-403a-a0b2-79943a1e7f8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-298c2d04-8365-403a-a0b2-79943a1e7f8b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-298c2d04-8365-403a-a0b2-79943a1e7f8b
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
```

## 101. POST /v1/auth/token

```text
#101 POST http://localhost:7070/v1/auth/token
correlation: qa-e5fbb0df-d218-43c0-8f71-d932b9874d5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5fbb0df-d218-43c0-8f71-d932b9874d5c
Content-Type: application/json

--- request body ---
{"handle":"qa-3e5eb80d7f60","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5fbb0df-d218-43c0-8f71-d932b9874d5c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5fbb0df-d218-43c0-8f71-d932b9874d5c"}
```
