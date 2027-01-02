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
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-ef61ab38-1f68-40db-9045-abcff52d629d` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-a5c3f781-92bc-4789-b013-2c11f461ec86` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-bda1ec4c-05c7-4a36-8d8a-838582d11a25` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-6d5664d0-3fae-402e-873f-4e5ce58e4fab` |
| 5 | `GET /v1/accounts/me` | 200 | 14 | `qa-4b089f2e-9993-45b8-825b-15bffaf66377` |
| 6 | `GET /v1/accounts/me` | 200 | 29 | `qa-e2647426-9ae1-4c9f-90bd-a89d328bdc65` |
| 7 | `GET /v1/accounts/me` | 200 | 24 | `qa-c48fb819-699c-4f03-b5cc-f82733108c61` |
| 8 | `GET /v1/accounts/me` | 200 | 41 | `qa-a0189b82-470a-46a9-a464-9d6f3485da61` |
| 9 | `GET /v1/accounts/me` | 200 | 28 | `qa-f6af18bd-6c6d-4893-b092-ef44626d0835` |
| 10 | `GET /v1/accounts/me` | 200 | 28 | `qa-f0811ed7-ec0d-482a-b3e7-2026a5386b61` |
| 11 | `GET /v1/accounts/me` | 200 | 27 | `qa-13fba0e3-32b0-48a5-bd9a-b6273eff99bf` |
| 12 | `GET /v1/accounts/me` | 200 | 22 | `qa-2d190e61-6dd3-4ed8-9895-78fedb0dfe46` |
| 13 | `GET /v1/accounts/me` | 200 | 23 | `qa-ca5cc542-e15f-4734-9664-b8eb0d82f8cd` |
| 14 | `GET /v1/accounts/me` | 200 | 18 | `qa-ed2eafd3-e6ba-4fe1-9a71-ea8d19dac865` |
| 15 | `GET /v1/accounts/me` | 200 | 30 | `qa-4b9f4b32-5abc-4eb7-90e4-8d34f7406498` |
| 16 | `GET /v1/accounts/me` | 200 | 23 | `qa-fa64ecad-ebfd-4619-83c8-866d8fcc9ca1` |
| 17 | `GET /v1/accounts/me` | 200 | 29 | `qa-9bc0c082-a085-419a-b0cb-71d6c941180c` |
| 18 | `GET /v1/accounts/me` | 200 | 21 | `qa-957e5956-06a5-4465-b7e7-01d57dc4999d` |
| 19 | `GET /v1/accounts/me` | 200 | 40 | `qa-346ecbb0-42c3-4d2a-a8f2-0852b9a210c2` |
| 20 | `GET /v1/accounts/me` | 200 | 9 | `qa-d1ced6cf-f0c0-4076-867c-dece0ff650f2` |
| 21 | `GET /v1/accounts/me` | 200 | 21 | `qa-21b6501a-94d2-4814-9edc-2ab8bdeec18c` |
| 22 | `GET /v1/accounts/me` | 200 | 13 | `qa-1b3b1800-3722-46e4-bbdf-2df2e85f1375` |
| 23 | `GET /v1/accounts/me` | 200 | 14 | `qa-dc82a363-204d-436c-ad50-bc5ca4152932` |
| 24 | `GET /v1/accounts/me` | 200 | 14 | `qa-75f18857-968c-44a0-8660-8ed65b3ca293` |
| 25 | `GET /v1/accounts/me` | 200 | 15 | `qa-df61b489-f0dd-43cc-962f-586bb48ee176` |
| 26 | `GET /v1/accounts/me` | 200 | 52 | `qa-0d1ef4ab-f524-4c56-b35e-d1811149c762` |
| 27 | `GET /v1/accounts/me` | 200 | 25 | `qa-2eb2d45b-1627-4221-96f5-973fcce0d595` |
| 28 | `GET /v1/accounts/me` | 200 | 26 | `qa-56703861-063f-4cf2-8de3-b7fb544953cb` |
| 29 | `GET /v1/accounts/me` | 200 | 46 | `qa-cd6e7214-0637-45d2-9d79-469342f9fb1b` |
| 30 | `GET /v1/accounts/me` | 200 | 37 | `qa-d5565fcb-99db-4e51-b5c2-c6fc04cce91d` |
| 31 | `GET /v1/accounts/me` | 200 | 29 | `qa-ef2b1548-be0b-4687-a9bd-c0e29bcc9cb3` |
| 32 | `GET /v1/accounts/me` | 200 | 25 | `qa-0153b3bf-a9ad-488e-9ed8-0f09c8d17cb8` |
| 33 | `GET /v1/accounts/me` | 200 | 13 | `qa-055e226a-e4ac-43da-b566-1fb05d43b1a3` |
| 34 | `GET /v1/accounts/me` | 200 | 9 | `qa-454934bc-f279-4b00-ad47-b6d2159175c0` |
| 35 | `GET /v1/accounts/me` | 200 | 10 | `qa-ce27f1f1-a3ac-4e40-9b44-d178cc61003f` |
| 36 | `GET /v1/accounts/me` | 200 | 15 | `qa-9710003f-5add-4175-94d1-9e310015a7f1` |
| 37 | `GET /v1/accounts/me` | 200 | 9 | `qa-f8e67568-035c-45cd-a5ea-62cb6bc7f3ab` |
| 38 | `GET /v1/accounts/me` | 200 | 58 | `qa-cbaabd47-e4d5-42e3-88e5-00b46d1335ea` |
| 39 | `GET /v1/accounts/me` | 200 | 13 | `qa-c2a8bb82-e91b-4053-9cc0-664fd3663380` |
| 40 | `GET /v1/accounts/me` | 200 | 20 | `qa-0e0b0abd-2c51-4e9c-b802-de06e0e015ff` |
| 41 | `GET /v1/accounts/me` | 200 | 17 | `qa-60ccbced-ceaa-43f0-9b3b-f674c7ccaa1e` |
| 42 | `GET /v1/accounts/me` | 200 | 15 | `qa-fdc4f97d-e5d8-4ccd-8f08-c451bfb7fe58` |
| 43 | `GET /v1/accounts/me` | 200 | 10 | `qa-ebd96f27-5286-40be-a4c0-8136ed43cba2` |
| 44 | `GET /v1/accounts/me` | 200 | 25 | `qa-b4ac44b9-8c4a-45bb-92f4-0a0c62a502c0` |
| 45 | `GET /v1/accounts/me` | 200 | 14 | `qa-9abff8d6-9bf6-4d5f-9712-dbe98e403b18` |
| 46 | `GET /v1/accounts/me` | 200 | 19 | `qa-9cf29c64-7ae3-4106-a01e-f22919e7f8bc` |
| 47 | `GET /v1/accounts/me` | 200 | 7 | `qa-c4e5dfca-941a-40f6-9dbb-9e1627a5fdef` |
| 48 | `GET /v1/accounts/me` | 200 | 20 | `qa-71eb04b5-e96f-47ed-8256-b61c6febf10e` |
| 49 | `GET /v1/accounts/me` | 200 | 11 | `qa-4a23cd56-c857-4cf1-be24-348ab9c9ffbb` |
| 50 | `GET /v1/accounts/me` | 200 | 13 | `qa-d4ee4f25-4202-4833-ae8c-0d9579b77fcb` |
| 51 | `GET /v1/accounts/me` | 200 | 11 | `qa-96ff3396-51b3-4835-a649-000778051762` |
| 52 | `GET /v1/accounts/me` | 200 | 7 | `qa-912bdcac-d45f-42e6-a054-c7938a3f63b4` |
| 53 | `GET /v1/accounts/me` | 200 | 8 | `qa-ae50bce8-fca1-4570-9d9d-1a19a062f9a4` |
| 54 | `GET /v1/accounts/me` | 200 | 8 | `qa-a7b964a2-64bc-4ec2-9af3-95ff7bf33b39` |
| 55 | `GET /v1/accounts/me` | 200 | 37 | `qa-7610551d-ff03-4689-8f97-92093d217cbf` |
| 56 | `GET /v1/accounts/me` | 200 | 14 | `qa-0771bffa-3fbc-48f7-bc31-b46ec55a6388` |
| 57 | `GET /v1/accounts/me` | 200 | 10 | `qa-daa16597-2455-4122-ac5a-8a8379febfd0` |
| 58 | `GET /v1/accounts/me` | 200 | 6 | `qa-311c8cd5-5415-4283-8885-2d9a6cf40b2c` |
| 59 | `GET /v1/accounts/me` | 200 | 10 | `qa-daa93bb7-d081-4afa-aee6-23eb26819b51` |
| 60 | `GET /v1/accounts/me` | 200 | 7 | `qa-ec4a2e6f-38b4-4d6d-9667-48fcefb98dda` |
| 61 | `GET /v1/accounts/me` | 200 | 8 | `qa-da4a824d-5bcb-473a-bd2b-d62d9da04b6f` |
| 62 | `GET /v1/accounts/me` | 200 | 8 | `qa-96474550-339b-4132-8d7b-c4f556668b21` |
| 63 | `GET /v1/accounts/me` | 200 | 11 | `qa-d0fea0c8-f3c3-4874-b962-4140d71d780e` |
| 64 | `GET /v1/accounts/me` | 429 | 8 | `qa-af9ba61f-4919-4d4e-9482-612530dbe122` |
| 65 | `POST /v1/auth/token` | 429 | 7 | `qa-202a1ba3-8504-4115-bca6-82f8715efb08` |
| 66 | `POST /v1/accounts` | 429 | 13 | `qa-e1f19855-6ac9-4eb2-adfc-ac3d715ce82c` |
| 67 | `GET /v1/accounts/me` | 429 | 7 | `qa-612e36b7-e4d1-4251-aa17-a77fcc004ffe` |
| 68 | `PATCH /v1/accounts/me` | 429 | 4 | `qa-ba707823-5c8f-4938-ad11-e0c8779c2734` |
| 69 | `DELETE /v1/accounts/me` | 429 | 8 | `qa-1d35fb3b-c319-4685-b9e7-d8e9e36796b5` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 8 | `qa-fb671e8d-953f-47c9-8841-fff752e49518` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-31af0d56-7b90-4d4a-80f0-c31bf47825c1` |
| 72 | `GET /v1/conversations` | 429 | 12 | `qa-6bf4a784-c50f-49d7-99c7-ff2a1be2616c` |
| 73 | `GET /v1/conversations/{id}` | 429 | 6 | `qa-3e21ff88-b3ea-4997-998a-a5745eebcd88` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 8 | `qa-94e33a02-b857-44c7-924e-28fc7a5c0839` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-b5dbd5f3-b770-4eed-acca-fdb4580fecff` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-377c9697-a97c-4190-9945-3888af5e37c2` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-89522dc4-ea41-4321-ac83-45eb1c7fd588` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-2e22f39a-b226-4e8c-a548-5ced0799a70b` |
| 79 | `GET /v1/credits/ledger` | 429 | 5 | `qa-835d0ddc-14da-40ef-a883-3af905e7f7a9` |
| 80 | `POST /v1/credits/purchases` | 429 | 5 | `qa-b090aef2-227d-4b2e-8569-d44fc91fb213` |
| 81 | `GET /v1/admin/stats` | 429 | 5 | `qa-7828df92-cdd4-4a7a-bc2f-546cd56ea1a6` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-124cbc26-ee3e-49db-b715-2634c8b45d04` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-8d3a8659-cd58-4450-8683-4d8f9d98fd35` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-6fa92000-6e50-46cb-8e94-9c2752ca2b2d` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-0a5b147f-64e0-4006-ba2f-69ca8083aec9` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-e3a69c54-55e5-45ca-a6b0-8ec418833d0b` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-fb892ba6-d401-4cc0-8408-ccd571bb9253` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-297407c9-ed76-4f58-9210-148372e0a997` |
| 89 | `GET /v1/accounts/me` | 429 | 4 | `qa-3543dae7-8a58-43a8-8c0c-0f1f20ec4de1` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-d968fc65-27eb-4dd5-b989-1c08625e65a1` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-f4a54ef7-f7b7-4e7b-a670-0f0fcf6f88d8` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-90c97de0-bb87-4007-a265-256749b4fe58` |
| 93 | `GET /v1/accounts/me` | 429 | 3 | `qa-818a3328-9be2-43b7-9ac7-16bbcb8fb23a` |
| 94 | `GET /v1/accounts/me` | 429 | 3 | `qa-bd22cffe-3491-40d3-824d-e84c5639befd` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-9545713a-4af7-4c96-a8bb-95cb3391ff05` |
| 96 | `GET /v1/accounts/me` | 200 | 5 | `qa-838a6a2c-13ce-46f9-afe3-a1e10d5ca7a0` |
| 97 | `POST /v1/auth/token` | 200 | 9 | `qa-1d7c49e8-d5e3-4dd8-a5b4-1b17474d88f2` |
| 98 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-41aa8036-2a70-4528-af9d-af5084a739e6` |
| 99 | `POST /v1/auth/token` | 401 | 5 | `qa-90707b3f-e129-4c13-97c7-471e30ac61ab` |
| 100 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-165768b1-d5c9-4f9d-8066-51bdf5bde1ab` |
| 101 | `POST /v1/auth/token` | 401 | 3 | `qa-936d43a2-91f2-4a65-a8ff-0d5940c71168` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef61ab38-1f68-40db-9045-abcff52d629d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef61ab38-1f68-40db-9045-abcff52d629d
Content-Type: application/json

--- request body ---
{"handle":"qa-504f7e592351","displayName":"QA 504f7e592351","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef61ab38-1f68-40db-9045-abcff52d629d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Location: /v1/accounts/qa-504f7e592351
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a5c3f781-92bc-4789-b013-2c11f461ec86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5c3f781-92bc-4789-b013-2c11f461ec86
Content-Type: application/json

--- request body ---
{"handle":"qa-7a0454c66c83","displayName":"QA 7a0454c66c83","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5c3f781-92bc-4789-b013-2c11f461ec86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Location: /v1/accounts/qa-7a0454c66c83
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7f5c9cd-ed23-4439-87c2-3b68bfd3c5d7","handle":"qa-7a0454c66c83","displayName":"QA 7a0454c66c83","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.489839540Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bda1ec4c-05c7-4a36-8d8a-838582d11a25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bda1ec4c-05c7-4a36-8d8a-838582d11a25
Content-Type: application/json

--- request body ---
{"handle":"qa-504f7e592351","password":"****"}

--- response: 200 in 56 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-bda1ec4c-05c7-4a36-8d8a-838582d11a25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6d5664d0-3fae-402e-873f-4e5ce58e4fab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d5664d0-3fae-402e-873f-4e5ce58e4fab
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7a0454c66c83","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d5664d0-3fae-402e-873f-4e5ce58e4fab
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
Location: /v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_72f71392-c463-417e-bad4-592615294980","subject":"Error contract","status":"open","region":"eu","participants":["qa-504f7e592351","qa-7a0454c66c83"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.596955424Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b089f2e-9993-45b8-825b-15bffaf66377

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b089f2e-9993-45b8-825b-15bffaf66377
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b089f2e-9993-45b8-825b-15bffaf66377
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2647426-9ae1-4c9f-90bd-a89d328bdc65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2647426-9ae1-4c9f-90bd-a89d328bdc65
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2647426-9ae1-4c9f-90bd-a89d328bdc65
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-c48fb819-699c-4f03-b5cc-f82733108c61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c48fb819-699c-4f03-b5cc-f82733108c61
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c48fb819-699c-4f03-b5cc-f82733108c61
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-a0189b82-470a-46a9-a464-9d6f3485da61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0189b82-470a-46a9-a464-9d6f3485da61
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0189b82-470a-46a9-a464-9d6f3485da61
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-f6af18bd-6c6d-4893-b092-ef44626d0835

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6af18bd-6c6d-4893-b092-ef44626d0835
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6af18bd-6c6d-4893-b092-ef44626d0835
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0811ed7-ec0d-482a-b3e7-2026a5386b61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0811ed7-ec0d-482a-b3e7-2026a5386b61
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0811ed7-ec0d-482a-b3e7-2026a5386b61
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-13fba0e3-32b0-48a5-bd9a-b6273eff99bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13fba0e3-32b0-48a5-bd9a-b6273eff99bf
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-13fba0e3-32b0-48a5-bd9a-b6273eff99bf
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d190e61-6dd3-4ed8-9895-78fedb0dfe46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d190e61-6dd3-4ed8-9895-78fedb0dfe46
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d190e61-6dd3-4ed8-9895-78fedb0dfe46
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca5cc542-e15f-4734-9664-b8eb0d82f8cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca5cc542-e15f-4734-9664-b8eb0d82f8cd
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca5cc542-e15f-4734-9664-b8eb0d82f8cd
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed2eafd3-e6ba-4fe1-9a71-ea8d19dac865

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed2eafd3-e6ba-4fe1-9a71-ea8d19dac865
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed2eafd3-e6ba-4fe1-9a71-ea8d19dac865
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b9f4b32-5abc-4eb7-90e4-8d34f7406498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b9f4b32-5abc-4eb7-90e4-8d34f7406498
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b9f4b32-5abc-4eb7-90e4-8d34f7406498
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa64ecad-ebfd-4619-83c8-866d8fcc9ca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa64ecad-ebfd-4619-83c8-866d8fcc9ca1
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa64ecad-ebfd-4619-83c8-866d8fcc9ca1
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-9bc0c082-a085-419a-b0cb-71d6c941180c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bc0c082-a085-419a-b0cb-71d6c941180c
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bc0c082-a085-419a-b0cb-71d6c941180c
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-957e5956-06a5-4465-b7e7-01d57dc4999d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-957e5956-06a5-4465-b7e7-01d57dc4999d
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-957e5956-06a5-4465-b7e7-01d57dc4999d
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-346ecbb0-42c3-4d2a-a8f2-0852b9a210c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-346ecbb0-42c3-4d2a-a8f2-0852b9a210c2
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-346ecbb0-42c3-4d2a-a8f2-0852b9a210c2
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1ced6cf-f0c0-4076-867c-dece0ff650f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1ced6cf-f0c0-4076-867c-dece0ff650f2
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1ced6cf-f0c0-4076-867c-dece0ff650f2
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-21b6501a-94d2-4814-9edc-2ab8bdeec18c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21b6501a-94d2-4814-9edc-2ab8bdeec18c
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-21b6501a-94d2-4814-9edc-2ab8bdeec18c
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-1b3b1800-3722-46e4-bbdf-2df2e85f1375

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b3b1800-3722-46e4-bbdf-2df2e85f1375
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b3b1800-3722-46e4-bbdf-2df2e85f1375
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc82a363-204d-436c-ad50-bc5ca4152932

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc82a363-204d-436c-ad50-bc5ca4152932
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc82a363-204d-436c-ad50-bc5ca4152932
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-75f18857-968c-44a0-8660-8ed65b3ca293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75f18857-968c-44a0-8660-8ed65b3ca293
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-75f18857-968c-44a0-8660-8ed65b3ca293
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-df61b489-f0dd-43cc-962f-586bb48ee176

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df61b489-f0dd-43cc-962f-586bb48ee176
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-df61b489-f0dd-43cc-962f-586bb48ee176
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d1ef4ab-f524-4c56-b35e-d1811149c762

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d1ef4ab-f524-4c56-b35e-d1811149c762
Content-Type: application/json

--- response: 200 in 52 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d1ef4ab-f524-4c56-b35e-d1811149c762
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-2eb2d45b-1627-4221-96f5-973fcce0d595

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2eb2d45b-1627-4221-96f5-973fcce0d595
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2eb2d45b-1627-4221-96f5-973fcce0d595
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 36
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-56703861-063f-4cf2-8de3-b7fb544953cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56703861-063f-4cf2-8de3-b7fb544953cb
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-56703861-063f-4cf2-8de3-b7fb544953cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 35
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd6e7214-0637-45d2-9d79-469342f9fb1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd6e7214-0637-45d2-9d79-469342f9fb1b
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd6e7214-0637-45d2-9d79-469342f9fb1b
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-d5565fcb-99db-4e51-b5c2-c6fc04cce91d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5565fcb-99db-4e51-b5c2-c6fc04cce91d
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5565fcb-99db-4e51-b5c2-c6fc04cce91d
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef2b1548-be0b-4687-a9bd-c0e29bcc9cb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef2b1548-be0b-4687-a9bd-c0e29bcc9cb3
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef2b1548-be0b-4687-a9bd-c0e29bcc9cb3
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-0153b3bf-a9ad-488e-9ed8-0f09c8d17cb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0153b3bf-a9ad-488e-9ed8-0f09c8d17cb8
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0153b3bf-a9ad-488e-9ed8-0f09c8d17cb8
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-055e226a-e4ac-43da-b566-1fb05d43b1a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-055e226a-e4ac-43da-b566-1fb05d43b1a3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-055e226a-e4ac-43da-b566-1fb05d43b1a3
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-454934bc-f279-4b00-ad47-b6d2159175c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-454934bc-f279-4b00-ad47-b6d2159175c0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-454934bc-f279-4b00-ad47-b6d2159175c0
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce27f1f1-a3ac-4e40-9b44-d178cc61003f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce27f1f1-a3ac-4e40-9b44-d178cc61003f
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce27f1f1-a3ac-4e40-9b44-d178cc61003f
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-9710003f-5add-4175-94d1-9e310015a7f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9710003f-5add-4175-94d1-9e310015a7f1
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-9710003f-5add-4175-94d1-9e310015a7f1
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-f8e67568-035c-45cd-a5ea-62cb6bc7f3ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8e67568-035c-45cd-a5ea-62cb6bc7f3ab
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8e67568-035c-45cd-a5ea-62cb6bc7f3ab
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-cbaabd47-e4d5-42e3-88e5-00b46d1335ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbaabd47-e4d5-42e3-88e5-00b46d1335ea
Content-Type: application/json

--- response: 200 in 58 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbaabd47-e4d5-42e3-88e5-00b46d1335ea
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-c2a8bb82-e91b-4053-9cc0-664fd3663380

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2a8bb82-e91b-4053-9cc0-664fd3663380
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2a8bb82-e91b-4053-9cc0-664fd3663380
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e0b0abd-2c51-4e9c-b802-de06e0e015ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e0b0abd-2c51-4e9c-b802-de06e0e015ff
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e0b0abd-2c51-4e9c-b802-de06e0e015ff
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-60ccbced-ceaa-43f0-9b3b-f674c7ccaa1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60ccbced-ceaa-43f0-9b3b-f674c7ccaa1e
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-60ccbced-ceaa-43f0-9b3b-f674c7ccaa1e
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdc4f97d-e5d8-4ccd-8f08-c451bfb7fe58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdc4f97d-e5d8-4ccd-8f08-c451bfb7fe58
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdc4f97d-e5d8-4ccd-8f08-c451bfb7fe58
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-ebd96f27-5286-40be-a4c0-8136ed43cba2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebd96f27-5286-40be-a4c0-8136ed43cba2
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebd96f27-5286-40be-a4c0-8136ed43cba2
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4ac44b9-8c4a-45bb-92f4-0a0c62a502c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ac44b9-8c4a-45bb-92f4-0a0c62a502c0
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4ac44b9-8c4a-45bb-92f4-0a0c62a502c0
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-9abff8d6-9bf6-4d5f-9712-dbe98e403b18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9abff8d6-9bf6-4d5f-9712-dbe98e403b18
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-9abff8d6-9bf6-4d5f-9712-dbe98e403b18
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-9cf29c64-7ae3-4106-a01e-f22919e7f8bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cf29c64-7ae3-4106-a01e-f22919e7f8bc
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cf29c64-7ae3-4106-a01e-f22919e7f8bc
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-c4e5dfca-941a-40f6-9dbb-9e1627a5fdef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4e5dfca-941a-40f6-9dbb-9e1627a5fdef
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4e5dfca-941a-40f6-9dbb-9e1627a5fdef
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-71eb04b5-e96f-47ed-8256-b61c6febf10e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71eb04b5-e96f-47ed-8256-b61c6febf10e
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-71eb04b5-e96f-47ed-8256-b61c6febf10e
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a23cd56-c857-4cf1-be24-348ab9c9ffbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a23cd56-c857-4cf1-be24-348ab9c9ffbb
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a23cd56-c857-4cf1-be24-348ab9c9ffbb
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4ee4f25-4202-4833-ae8c-0d9579b77fcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4ee4f25-4202-4833-ae8c-0d9579b77fcb
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4ee4f25-4202-4833-ae8c-0d9579b77fcb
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-96ff3396-51b3-4835-a649-000778051762

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96ff3396-51b3-4835-a649-000778051762
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-96ff3396-51b3-4835-a649-000778051762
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-912bdcac-d45f-42e6-a054-c7938a3f63b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-912bdcac-d45f-42e6-a054-c7938a3f63b4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-912bdcac-d45f-42e6-a054-c7938a3f63b4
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae50bce8-fca1-4570-9d9d-1a19a062f9a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae50bce8-fca1-4570-9d9d-1a19a062f9a4
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae50bce8-fca1-4570-9d9d-1a19a062f9a4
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7b964a2-64bc-4ec2-9af3-95ff7bf33b39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7b964a2-64bc-4ec2-9af3-95ff7bf33b39
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7b964a2-64bc-4ec2-9af3-95ff7bf33b39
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-7610551d-ff03-4689-8f97-92093d217cbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7610551d-ff03-4689-8f97-92093d217cbf
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-7610551d-ff03-4689-8f97-92093d217cbf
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-0771bffa-3fbc-48f7-bc31-b46ec55a6388

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0771bffa-3fbc-48f7-bc31-b46ec55a6388
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-0771bffa-3fbc-48f7-bc31-b46ec55a6388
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-daa16597-2455-4122-ac5a-8a8379febfd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daa16597-2455-4122-ac5a-8a8379febfd0
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-daa16597-2455-4122-ac5a-8a8379febfd0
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-311c8cd5-5415-4283-8885-2d9a6cf40b2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-311c8cd5-5415-4283-8885-2d9a6cf40b2c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-311c8cd5-5415-4283-8885-2d9a6cf40b2c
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-daa93bb7-d081-4afa-aee6-23eb26819b51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daa93bb7-d081-4afa-aee6-23eb26819b51
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-daa93bb7-d081-4afa-aee6-23eb26819b51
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec4a2e6f-38b4-4d6d-9667-48fcefb98dda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec4a2e6f-38b4-4d6d-9667-48fcefb98dda
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec4a2e6f-38b4-4d6d-9667-48fcefb98dda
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-da4a824d-5bcb-473a-bd2b-d62d9da04b6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da4a824d-5bcb-473a-bd2b-d62d9da04b6f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-da4a824d-5bcb-473a-bd2b-d62d9da04b6f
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-96474550-339b-4132-8d7b-c4f556668b21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96474550-339b-4132-8d7b-c4f556668b21
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-96474550-339b-4132-8d7b-c4f556668b21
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0fea0c8-f3c3-4874-b962-4140d71d780e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0fea0c8-f3c3-4874-b962-4140d71d780e
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0fea0c8-f3c3-4874-b962-4140d71d780e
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-af9ba61f-4919-4d4e-9482-612530dbe122

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af9ba61f-4919-4d4e-9482-612530dbe122
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af9ba61f-4919-4d4e-9482-612530dbe122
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-af9ba61f-4919-4d4e-9482-612530dbe122"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-202a1ba3-8504-4115-bca6-82f8715efb08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-202a1ba3-8504-4115-bca6-82f8715efb08
Content-Type: application/json

--- request body ---
{"handle":"qa-504f7e592351","password":"****"}

--- response: 429 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-202a1ba3-8504-4115-bca6-82f8715efb08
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/auth/token","correlationId":"qa-202a1ba3-8504-4115-bca6-82f8715efb08"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-e1f19855-6ac9-4eb2-adfc-ac3d715ce82c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1f19855-6ac9-4eb2-adfc-ac3d715ce82c
Content-Type: application/json

--- request body ---
{"handle":"qa-c0de8b01c653","displayName":"QA c0de8b01c653","password":"****","region":"eu"}

--- response: 429 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1f19855-6ac9-4eb2-adfc-ac3d715ce82c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts","correlationId":"qa-e1f19855-6ac9-4eb2-adfc-ac3d715ce82c"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-612e36b7-e4d1-4251-aa17-a77fcc004ffe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-612e36b7-e4d1-4251-aa17-a77fcc004ffe
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-612e36b7-e4d1-4251-aa17-a77fcc004ffe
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-612e36b7-e4d1-4251-aa17-a77fcc004ffe"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ba707823-5c8f-4938-ad11-e0c8779c2734

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba707823-5c8f-4938-ad11-e0c8779c2734
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba707823-5c8f-4938-ad11-e0c8779c2734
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ba707823-5c8f-4938-ad11-e0c8779c2734"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1d35fb3b-c319-4685-b9e7-d8e9e36796b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d35fb3b-c319-4685-b9e7-d8e9e36796b5
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d35fb3b-c319-4685-b9e7-d8e9e36796b5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1d35fb3b-c319-4685-b9e7-d8e9e36796b5"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-504f7e592351
correlation: qa-fb671e8d-953f-47c9-8841-fff752e49518

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb671e8d-953f-47c9-8841-fff752e49518
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb671e8d-953f-47c9-8841-fff752e49518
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-504f7e592351","correlationId":"qa-fb671e8d-953f-47c9-8841-fff752e49518"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-31af0d56-7b90-4d4a-80f0-c31bf47825c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31af0d56-7b90-4d4a-80f0-c31bf47825c1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-504f7e592351","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31af0d56-7b90-4d4a-80f0-c31bf47825c1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-31af0d56-7b90-4d4a-80f0-c31bf47825c1"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-6bf4a784-c50f-49d7-99c7-ff2a1be2616c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bf4a784-c50f-49d7-99c7-ff2a1be2616c
Content-Type: application/json

--- response: 429 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6bf4a784-c50f-49d7-99c7-ff2a1be2616c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-6bf4a784-c50f-49d7-99c7-ff2a1be2616c"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980
correlation: qa-3e21ff88-b3ea-4997-998a-a5745eebcd88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e21ff88-b3ea-4997-998a-a5745eebcd88
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e21ff88-b3ea-4997-998a-a5745eebcd88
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980","correlationId":"qa-3e21ff88-b3ea-4997-998a-a5745eebcd88"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980/messages
correlation: qa-94e33a02-b857-44c7-924e-28fc7a5c0839

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94e33a02-b857-44c7-924e-28fc7a5c0839
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94e33a02-b857-44c7-924e-28fc7a5c0839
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980/messages","correlationId":"qa-94e33a02-b857-44c7-924e-28fc7a5c0839"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980/messages
correlation: qa-b5dbd5f3-b770-4eed-acca-fdb4580fecff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5dbd5f3-b770-4eed-acca-fdb4580fecff
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5dbd5f3-b770-4eed-acca-fdb4580fecff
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980/messages","correlationId":"qa-b5dbd5f3-b770-4eed-acca-fdb4580fecff"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980/read
correlation: qa-377c9697-a97c-4190-9945-3888af5e37c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-377c9697-a97c-4190-9945-3888af5e37c2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-377c9697-a97c-4190-9945-3888af5e37c2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980/read","correlationId":"qa-377c9697-a97c-4190-9945-3888af5e37c2"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980/close
correlation: qa-89522dc4-ea41-4321-ac83-45eb1c7fd588

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89522dc4-ea41-4321-ac83-45eb1c7fd588
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89522dc4-ea41-4321-ac83-45eb1c7fd588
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_72f71392-c463-417e-bad4-592615294980/close","correlationId":"qa-89522dc4-ea41-4321-ac83-45eb1c7fd588"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-2e22f39a-b226-4e8c-a548-5ced0799a70b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e22f39a-b226-4e8c-a548-5ced0799a70b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e22f39a-b226-4e8c-a548-5ced0799a70b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-2e22f39a-b226-4e8c-a548-5ced0799a70b"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-835d0ddc-14da-40ef-a883-3af905e7f7a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-835d0ddc-14da-40ef-a883-3af905e7f7a9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-835d0ddc-14da-40ef-a883-3af905e7f7a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-835d0ddc-14da-40ef-a883-3af905e7f7a9"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b090aef2-227d-4b2e-8569-d44fc91fb213

--- request headers ---
Accept: application/json
Idempotency-Key: qa-254b59861bec4582b1b7e516cf5a9681
X-Correlation-Id: qa-b090aef2-227d-4b2e-8569-d44fc91fb213
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b090aef2-227d-4b2e-8569-d44fc91fb213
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-b090aef2-227d-4b2e-8569-d44fc91fb213"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-7828df92-cdd4-4a7a-bc2f-546cd56ea1a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7828df92-cdd4-4a7a-bc2f-546cd56ea1a6
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7828df92-cdd4-4a7a-bc2f-546cd56ea1a6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-7828df92-cdd4-4a7a-bc2f-546cd56ea1a6"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-124cbc26-ee3e-49db-b715-2634c8b45d04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-124cbc26-ee3e-49db-b715-2634c8b45d04
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-124cbc26-ee3e-49db-b715-2634c8b45d04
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-124cbc26-ee3e-49db-b715-2634c8b45d04"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d3a8659-cd58-4450-8683-4d8f9d98fd35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d3a8659-cd58-4450-8683-4d8f9d98fd35
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d3a8659-cd58-4450-8683-4d8f9d98fd35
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8d3a8659-cd58-4450-8683-4d8f9d98fd35"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-6fa92000-6e50-46cb-8e94-9c2752ca2b2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fa92000-6e50-46cb-8e94-9c2752ca2b2d
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6fa92000-6e50-46cb-8e94-9c2752ca2b2d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6fa92000-6e50-46cb-8e94-9c2752ca2b2d"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a5b147f-64e0-4006-ba2f-69ca8083aec9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a5b147f-64e0-4006-ba2f-69ca8083aec9
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a5b147f-64e0-4006-ba2f-69ca8083aec9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0a5b147f-64e0-4006-ba2f-69ca8083aec9"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-e3a69c54-55e5-45ca-a6b0-8ec418833d0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3a69c54-55e5-45ca-a6b0-8ec418833d0b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3a69c54-55e5-45ca-a6b0-8ec418833d0b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e3a69c54-55e5-45ca-a6b0-8ec418833d0b"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb892ba6-d401-4cc0-8408-ccd571bb9253

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb892ba6-d401-4cc0-8408-ccd571bb9253
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb892ba6-d401-4cc0-8408-ccd571bb9253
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fb892ba6-d401-4cc0-8408-ccd571bb9253"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-297407c9-ed76-4f58-9210-148372e0a997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-297407c9-ed76-4f58-9210-148372e0a997
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-297407c9-ed76-4f58-9210-148372e0a997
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-297407c9-ed76-4f58-9210-148372e0a997"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-3543dae7-8a58-43a8-8c0c-0f1f20ec4de1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3543dae7-8a58-43a8-8c0c-0f1f20ec4de1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3543dae7-8a58-43a8-8c0c-0f1f20ec4de1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3543dae7-8a58-43a8-8c0c-0f1f20ec4de1"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-d968fc65-27eb-4dd5-b989-1c08625e65a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d968fc65-27eb-4dd5-b989-1c08625e65a1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d968fc65-27eb-4dd5-b989-1c08625e65a1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d968fc65-27eb-4dd5-b989-1c08625e65a1"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4a54ef7-f7b7-4e7b-a670-0f0fcf6f88d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4a54ef7-f7b7-4e7b-a670-0f0fcf6f88d8
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4a54ef7-f7b7-4e7b-a670-0f0fcf6f88d8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f4a54ef7-f7b7-4e7b-a670-0f0fcf6f88d8"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-90c97de0-bb87-4007-a265-256749b4fe58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90c97de0-bb87-4007-a265-256749b4fe58
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90c97de0-bb87-4007-a265-256749b4fe58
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-90c97de0-bb87-4007-a265-256749b4fe58"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-818a3328-9be2-43b7-9ac7-16bbcb8fb23a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-818a3328-9be2-43b7-9ac7-16bbcb8fb23a
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-818a3328-9be2-43b7-9ac7-16bbcb8fb23a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-818a3328-9be2-43b7-9ac7-16bbcb8fb23a"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd22cffe-3491-40d3-824d-e84c5639befd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd22cffe-3491-40d3-824d-e84c5639befd
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd22cffe-3491-40d3-824d-e84c5639befd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bd22cffe-3491-40d3-824d-e84c5639befd"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-9545713a-4af7-4c96-a8bb-95cb3391ff05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9545713a-4af7-4c96-a8bb-95cb3391ff05
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9545713a-4af7-4c96-a8bb-95cb3391ff05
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9545713a-4af7-4c96-a8bb-95cb3391ff05"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-838a6a2c-13ce-46f9-afe3-a1e10d5ca7a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-838a6a2c-13ce-46f9-afe3-a1e10d5ca7a0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-838a6a2c-13ce-46f9-afe3-a1e10d5ca7a0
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

{"id":"acc_95ff9f1b-e6fb-4b64-b456-07b0595ecc59","handle":"qa-504f7e592351","displayName":"QA 504f7e592351","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.450950227Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-1d7c49e8-d5e3-4dd8-a5b4-1b17474d88f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d7c49e8-d5e3-4dd8-a5b4-1b17474d88f2
Content-Type: application/json

--- request body ---
{"handle":"qa-7a0454c66c83","password":"****"}

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d7c49e8-d5e3-4dd8-a5b4-1b17474d88f2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a7f5c9cd-ed23-4439-87c2-3b68bfd3c5d7"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-41aa8036-2a70-4528-af9d-af5084a739e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41aa8036-2a70-4528-af9d-af5084a739e6
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-41aa8036-2a70-4528-af9d-af5084a739e6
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
correlation: qa-90707b3f-e129-4c13-97c7-471e30ac61ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90707b3f-e129-4c13-97c7-471e30ac61ab
Content-Type: application/json

--- request body ---
{"handle":"qa-7a0454c66c83","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90707b3f-e129-4c13-97c7-471e30ac61ab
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-90707b3f-e129-4c13-97c7-471e30ac61ab"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-165768b1-d5c9-4f9d-8066-51bdf5bde1ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-165768b1-d5c9-4f9d-8066-51bdf5bde1ab
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-165768b1-d5c9-4f9d-8066-51bdf5bde1ab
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
correlation: qa-936d43a2-91f2-4a65-a8ff-0d5940c71168

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-936d43a2-91f2-4a65-a8ff-0d5940c71168
Content-Type: application/json

--- request body ---
{"handle":"qa-504f7e592351","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-936d43a2-91f2-4a65-a8ff-0d5940c71168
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-936d43a2-91f2-4a65-a8ff-0d5940c71168"}
```
