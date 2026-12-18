# Transcript: Past its rate limit, a token gets a 429 problem from every operation

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#pastTheLimitEveryOperationIsA429` |
| Features | FEAT-RATE-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 103 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-64c73a05-93b3-4dd3-8b06-98a14625dc72` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-1b35b3fc-2f1a-4c2a-bce0-e91de28e4de8` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-3fcfe921-b28c-42cc-8045-0294724e0278` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-6d83617e-7a9c-40e1-a451-2064a1331311` |
| 5 | `GET /v1/accounts/me` | 200 | 17 | `qa-8adcc8c3-ffcc-437a-8795-e07ec2139a92` |
| 6 | `GET /v1/accounts/me` | 200 | 23 | `qa-1b56044e-77b8-447f-83d6-62272134fac6` |
| 7 | `GET /v1/accounts/me` | 200 | 12 | `qa-3706e54c-62ec-4758-8ccf-59983950c564` |
| 8 | `GET /v1/accounts/me` | 200 | 25 | `qa-73457b9f-3fcd-4a74-8294-b15c8545bc79` |
| 9 | `GET /v1/accounts/me` | 200 | 13 | `qa-cbba4543-33aa-4ec9-99e4-e31b7512c5ff` |
| 10 | `GET /v1/accounts/me` | 200 | 9 | `qa-7489831f-bc99-4131-84ad-bd25d8073959` |
| 11 | `GET /v1/accounts/me` | 200 | 13 | `qa-711fd6a4-2b02-4533-9376-48e128996eb8` |
| 12 | `GET /v1/accounts/me` | 200 | 9 | `qa-5e4529d3-389f-4956-b8f6-5f2732fd2fec` |
| 13 | `GET /v1/accounts/me` | 200 | 17 | `qa-50351fea-7729-404a-a2e2-220d125a2718` |
| 14 | `GET /v1/accounts/me` | 200 | 16 | `qa-80b6b4d9-dd5a-4e39-8d85-2e5f7054f4dd` |
| 15 | `GET /v1/accounts/me` | 200 | 19 | `qa-c25972f6-d039-49b4-a86c-75614c663e60` |
| 16 | `GET /v1/accounts/me` | 200 | 18 | `qa-61001c37-44a6-41ad-9740-6c9b2b953b91` |
| 17 | `GET /v1/accounts/me` | 200 | 19 | `qa-b987995a-27c4-45bb-a2af-0dc3c39dbcab` |
| 18 | `GET /v1/accounts/me` | 200 | 14 | `qa-8def738d-aa89-4be2-8b3d-71b0fb3d104c` |
| 19 | `GET /v1/accounts/me` | 200 | 37 | `qa-207aa3b5-3fb2-4f74-b1b2-c193b1911d10` |
| 20 | `GET /v1/accounts/me` | 200 | 14 | `qa-0ca89959-665e-4fa4-9307-26c2608a2520` |
| 21 | `GET /v1/accounts/me` | 200 | 6 | `qa-e534df80-5937-4ee4-ac8e-39424972899e` |
| 22 | `GET /v1/accounts/me` | 200 | 11 | `qa-9a781b8d-4588-4f31-a346-667ecef2d516` |
| 23 | `GET /v1/accounts/me` | 200 | 15 | `qa-e30b54cd-396d-4794-a24f-03edd01aaa03` |
| 24 | `GET /v1/accounts/me` | 200 | 10 | `qa-6ba1cb81-0799-4432-bfbf-141f2c555c86` |
| 25 | `GET /v1/accounts/me` | 200 | 16 | `qa-ea347dc4-bd50-47aa-9c35-7147fe0aa451` |
| 26 | `GET /v1/accounts/me` | 200 | 12 | `qa-c52527cc-575f-491f-aeca-075cb10e71cb` |
| 27 | `GET /v1/accounts/me` | 200 | 16 | `qa-60a61089-cf3f-4ea6-9644-361278da839e` |
| 28 | `GET /v1/accounts/me` | 200 | 13 | `qa-1d055b9f-151e-4c69-b9dd-0b5b7ad6d248` |
| 29 | `GET /v1/accounts/me` | 200 | 9 | `qa-a1e810bb-d413-40df-a382-b75a32c84aaa` |
| 30 | `GET /v1/accounts/me` | 200 | 15 | `qa-09c8943c-2eca-4dd0-9830-90df54b45273` |
| 31 | `GET /v1/accounts/me` | 200 | 32 | `qa-8cdcba81-a33d-4300-ab31-df386717dd4b` |
| 32 | `GET /v1/accounts/me` | 200 | 22 | `qa-f2e342f0-5482-4cd8-bafd-efa52cb24cc4` |
| 33 | `GET /v1/accounts/me` | 200 | 24 | `qa-410c307c-ec86-45ff-b30d-5c7f9d594bc5` |
| 34 | `GET /v1/accounts/me` | 200 | 34 | `qa-31e0194e-1366-4e2b-9097-31c8104dd004` |
| 35 | `GET /v1/accounts/me` | 200 | 14 | `qa-dcb6e139-78e4-47ac-ab9f-5ece1e53dec4` |
| 36 | `GET /v1/accounts/me` | 200 | 16 | `qa-c988179b-dcab-4d3a-93f7-8c4eefc8ed1d` |
| 37 | `GET /v1/accounts/me` | 200 | 8 | `qa-2ecfdd5d-ebe4-47d2-abc1-10c24b365e77` |
| 38 | `GET /v1/accounts/me` | 200 | 24 | `qa-6928ea56-9140-44e2-908d-697eed3d1049` |
| 39 | `GET /v1/accounts/me` | 200 | 20 | `qa-2bea0647-d557-4fb5-9c3c-51a791c1b943` |
| 40 | `GET /v1/accounts/me` | 200 | 17 | `qa-34e70de6-aaa5-4389-a5a9-9f954f9d9c5f` |
| 41 | `GET /v1/accounts/me` | 200 | 13 | `qa-f24bf415-04e2-4064-9d63-a8cb5dc9f2bf` |
| 42 | `GET /v1/accounts/me` | 200 | 18 | `qa-478da07d-cfb9-42d6-b234-ee24700209ba` |
| 43 | `GET /v1/accounts/me` | 200 | 13 | `qa-003c64fd-c713-481b-b575-6bc5ba21a56e` |
| 44 | `GET /v1/accounts/me` | 200 | 18 | `qa-a2830674-cbcd-455c-a0ab-8912d47eb83a` |
| 45 | `GET /v1/accounts/me` | 200 | 3 | `qa-cfe3e4fa-0d2f-4c64-bc5b-dddd45da435c` |
| 46 | `GET /v1/accounts/me` | 200 | 6 | `qa-0d05473b-5b2d-448f-8d58-b7db329eac1e` |
| 47 | `GET /v1/accounts/me` | 200 | 14 | `qa-04e6b6a0-57db-4e26-af9b-a230f3ab9337` |
| 48 | `GET /v1/accounts/me` | 200 | 9 | `qa-2c4c769b-8ff8-43df-ab11-345592a8cb7c` |
| 49 | `GET /v1/accounts/me` | 200 | 22 | `qa-d6d27a55-2aa5-4f9c-917d-144ba435cccc` |
| 50 | `GET /v1/accounts/me` | 200 | 11 | `qa-ba593f14-aa58-46dd-a656-9365a77c210a` |
| 51 | `GET /v1/accounts/me` | 200 | 14 | `qa-2d5bc583-acb4-4cbd-aa82-7427a0d08ab4` |
| 52 | `GET /v1/accounts/me` | 200 | 15 | `qa-c36cf9f0-3865-4f08-8f37-aaa35e7353f3` |
| 53 | `GET /v1/accounts/me` | 200 | 8 | `qa-6a8a2af6-cf8a-46ae-b7e2-55b72395792f` |
| 54 | `GET /v1/accounts/me` | 200 | 8 | `qa-10578449-add1-4b96-b46e-7e52a61be69e` |
| 55 | `GET /v1/accounts/me` | 200 | 3 | `qa-816414e8-a8ad-451c-b224-f9f01459df80` |
| 56 | `GET /v1/accounts/me` | 200 | 8 | `qa-0bc922b9-ab0a-440e-891c-6ed00f32c608` |
| 57 | `GET /v1/accounts/me` | 200 | 7 | `qa-202a208d-c042-4b08-b1a1-d4d65522c7f9` |
| 58 | `GET /v1/accounts/me` | 200 | 5 | `qa-6e6b5bab-2281-4fe0-99be-3af9d007947e` |
| 59 | `GET /v1/accounts/me` | 200 | 5 | `qa-4cdae446-f784-4b4e-a543-1a4b782a13de` |
| 60 | `GET /v1/accounts/me` | 200 | 6 | `qa-a1a87348-e4e9-4c56-b728-52df1b8712b3` |
| 61 | `GET /v1/accounts/me` | 200 | 7 | `qa-d037b393-0933-47c5-b210-be7af3d3a361` |
| 62 | `GET /v1/accounts/me` | 200 | 3 | `qa-04c0b24f-10cf-452e-bf6d-89a300773311` |
| 63 | `GET /v1/accounts/me` | 200 | 2 | `qa-665ad691-623d-4591-9607-9a986ec78cf3` |
| 64 | `GET /v1/accounts/me` | 429 | 6 | `qa-6ad2844a-19cc-4cf5-beeb-7abc52e6bb40` |
| 65 | `POST /v1/auth/token` | 429 | 3 | `qa-c9f41d8a-4639-4a10-a1b4-07a34622e329` |
| 66 | `POST /v1/accounts` | 429 | 2 | `qa-698381e0-4ce5-48bc-a352-19ab46edd721` |
| 67 | `GET /v1/accounts/me` | 429 | 3 | `qa-63a98557-b300-4f75-9475-ad4fa1905ad5` |
| 68 | `PATCH /v1/accounts/me` | 429 | 2 | `qa-e7bc403b-e97f-432e-915c-9099321da8a7` |
| 69 | `DELETE /v1/accounts/me` | 429 | 4 | `qa-6d702bd2-ea46-4e61-a582-9efdad8f01e7` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 2 | `qa-3eb2547d-e5a9-4d54-a627-1e9c554b8f7f` |
| 71 | `POST /v1/conversations` | 429 | 3 | `qa-e8edfd16-a22a-4f0a-88ed-698f7b30f92c` |
| 72 | `GET /v1/conversations` | 429 | 2 | `qa-93ac81cd-cc60-4220-a7d6-ccc69976948a` |
| 73 | `GET /v1/conversations/{id}` | 429 | 2 | `qa-1e537f25-9aeb-4e2f-831a-6a0bf0afdafe` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 2 | `qa-609faa6e-b899-49d2-9a9f-ea7d4d5b5955` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-c1c1317c-bed7-4cfd-a103-1d73232fccce` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-18a6d25f-fe2c-4c7a-8605-6270ae84f638` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 18 | `qa-061aedbb-2d8a-4850-b5e9-c1b6cc9777d3` |
| 78 | `GET /v1/credits/balance` | 429 | 3 | `qa-b5dd83a7-3fc6-41d8-8e7c-dd54bfe169b7` |
| 79 | `GET /v1/credits/ledger` | 429 | 2 | `qa-d42825bf-5c7a-4eec-9e09-36e952cf3adf` |
| 80 | `POST /v1/credits/purchases` | 429 | 2 | `qa-3cc74dcd-c318-4d38-bf64-a791e56e4523` |
| 81 | `GET /v1/admin/stats` | 429 | 1 | `qa-bfaa931e-e117-4492-8119-f748ad53214c` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-03e615df-6dd6-47cc-b035-86aa0091c066` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-97c23507-eaf9-4293-9d66-2519c199d91a` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-b6a0964c-5d36-48a9-8165-8b6630a822ad` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-36bd3fc4-53cd-4bbb-baaf-4458e5515166` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-d22a6cf0-75bf-4c6b-92fd-d3ab85114860` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-5125eae4-ba9f-4513-94c0-0d3939be08e6` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-22f5d202-eef4-4aad-a5c0-1cb9be815d17` |
| 89 | `GET /v1/accounts/me` | 429 | 4 | `qa-e803ab97-8c71-434a-8cf5-a1040692b78b` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-9e6ba9bc-4c09-4fee-8caa-a7b1d2e252b8` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-ab9786f6-ecbc-4cd2-8900-c77d3d959d6c` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-a6ceddce-2606-492d-ab40-ff09852abf44` |
| 93 | `GET /v1/accounts/me` | 429 | 6 | `qa-5b5f5ca1-bb04-4982-ac02-7d490124a92e` |
| 94 | `GET /v1/accounts/me` | 429 | 5 | `qa-60f410b3-1f62-4d8f-8e21-bd112523f0d6` |
| 95 | `GET /v1/accounts/me` | 429 | 5 | `qa-757fcdd4-8900-4323-add1-8483ecb9a459` |
| 96 | `GET /v1/accounts/me` | 429 | 6 | `qa-8a95ae86-db1b-440c-89e6-44a47fc807ae` |
| 97 | `GET /v1/accounts/me` | 429 | 4 | `qa-d4ca11b7-4900-4236-be13-679cbb5c0056` |
| 98 | `GET /v1/accounts/me` | 200 | 3 | `qa-ccc8ec7f-5dd5-4981-9768-d7fd2b6d7f9a` |
| 99 | `POST /v1/auth/token` | 200 | 9 | `qa-73235a49-c85f-4bbc-b4fc-d42966dd439c` |
| 100 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-b969e85c-8aae-44d3-9c5c-aab4ffac4d43` |
| 101 | `POST /v1/auth/token` | 401 | 4 | `qa-037927fe-2686-494e-87fb-31c12324ae50` |
| 102 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-1e844c93-e1ea-42ef-92d4-071f5b3fb6dd` |
| 103 | `POST /v1/auth/token` | 401 | 2 | `qa-ba4e40b5-a08e-4fb9-9034-afc903107f9b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-64c73a05-93b3-4dd3-8b06-98a14625dc72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64c73a05-93b3-4dd3-8b06-98a14625dc72
Content-Type: application/json

--- request body ---
{"handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-64c73a05-93b3-4dd3-8b06-98a14625dc72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Location: /v1/accounts/qa-2f088c5df3d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1b35b3fc-2f1a-4c2a-bce0-e91de28e4de8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b35b3fc-2f1a-4c2a-bce0-e91de28e4de8
Content-Type: application/json

--- request body ---
{"handle":"qa-8b0107ca170d","displayName":"QA 8b0107ca170d","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b35b3fc-2f1a-4c2a-bce0-e91de28e4de8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Location: /v1/accounts/qa-8b0107ca170d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb5079b3-26e1-4a7f-a542-caf511cda64f","handle":"qa-8b0107ca170d","displayName":"QA 8b0107ca170d","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.106841455Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3fcfe921-b28c-42cc-8045-0294724e0278

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fcfe921-b28c-42cc-8045-0294724e0278
Content-Type: application/json

--- request body ---
{"handle":"qa-2f088c5df3d4","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fcfe921-b28c-42cc-8045-0294724e0278
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6d83617e-7a9c-40e1-a451-2064a1331311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d83617e-7a9c-40e1-a451-2064a1331311
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8b0107ca170d","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d83617e-7a9c-40e1-a451-2064a1331311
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
Location: /v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1238127d-c710-46ea-a7bd-30513b2439e5","subject":"Error contract","status":"open","region":"eu","participants":["qa-2f088c5df3d4","qa-8b0107ca170d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.211493511Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-8adcc8c3-ffcc-437a-8795-e07ec2139a92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8adcc8c3-ffcc-437a-8795-e07ec2139a92
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8adcc8c3-ffcc-437a-8795-e07ec2139a92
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-1b56044e-77b8-447f-83d6-62272134fac6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b56044e-77b8-447f-83d6-62272134fac6
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b56044e-77b8-447f-83d6-62272134fac6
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-3706e54c-62ec-4758-8ccf-59983950c564

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3706e54c-62ec-4758-8ccf-59983950c564
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-3706e54c-62ec-4758-8ccf-59983950c564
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-73457b9f-3fcd-4a74-8294-b15c8545bc79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73457b9f-3fcd-4a74-8294-b15c8545bc79
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-73457b9f-3fcd-4a74-8294-b15c8545bc79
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-cbba4543-33aa-4ec9-99e4-e31b7512c5ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbba4543-33aa-4ec9-99e4-e31b7512c5ff
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbba4543-33aa-4ec9-99e4-e31b7512c5ff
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-7489831f-bc99-4131-84ad-bd25d8073959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7489831f-bc99-4131-84ad-bd25d8073959
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-7489831f-bc99-4131-84ad-bd25d8073959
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-711fd6a4-2b02-4533-9376-48e128996eb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-711fd6a4-2b02-4533-9376-48e128996eb8
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-711fd6a4-2b02-4533-9376-48e128996eb8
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-5e4529d3-389f-4956-b8f6-5f2732fd2fec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e4529d3-389f-4956-b8f6-5f2732fd2fec
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e4529d3-389f-4956-b8f6-5f2732fd2fec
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-50351fea-7729-404a-a2e2-220d125a2718

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50351fea-7729-404a-a2e2-220d125a2718
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-50351fea-7729-404a-a2e2-220d125a2718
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-80b6b4d9-dd5a-4e39-8d85-2e5f7054f4dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80b6b4d9-dd5a-4e39-8d85-2e5f7054f4dd
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-80b6b4d9-dd5a-4e39-8d85-2e5f7054f4dd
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-c25972f6-d039-49b4-a86c-75614c663e60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c25972f6-d039-49b4-a86c-75614c663e60
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c25972f6-d039-49b4-a86c-75614c663e60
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-61001c37-44a6-41ad-9740-6c9b2b953b91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61001c37-44a6-41ad-9740-6c9b2b953b91
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-61001c37-44a6-41ad-9740-6c9b2b953b91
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-b987995a-27c4-45bb-a2af-0dc3c39dbcab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b987995a-27c4-45bb-a2af-0dc3c39dbcab
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-b987995a-27c4-45bb-a2af-0dc3c39dbcab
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-8def738d-aa89-4be2-8b3d-71b0fb3d104c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8def738d-aa89-4be2-8b3d-71b0fb3d104c
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8def738d-aa89-4be2-8b3d-71b0fb3d104c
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-207aa3b5-3fb2-4f74-b1b2-c193b1911d10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-207aa3b5-3fb2-4f74-b1b2-c193b1911d10
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-207aa3b5-3fb2-4f74-b1b2-c193b1911d10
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-0ca89959-665e-4fa4-9307-26c2608a2520

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ca89959-665e-4fa4-9307-26c2608a2520
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ca89959-665e-4fa4-9307-26c2608a2520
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-e534df80-5937-4ee4-ac8e-39424972899e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e534df80-5937-4ee4-ac8e-39424972899e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e534df80-5937-4ee4-ac8e-39424972899e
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a781b8d-4588-4f31-a346-667ecef2d516

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a781b8d-4588-4f31-a346-667ecef2d516
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a781b8d-4588-4f31-a346-667ecef2d516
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-e30b54cd-396d-4794-a24f-03edd01aaa03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e30b54cd-396d-4794-a24f-03edd01aaa03
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e30b54cd-396d-4794-a24f-03edd01aaa03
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ba1cb81-0799-4432-bfbf-141f2c555c86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ba1cb81-0799-4432-bfbf-141f2c555c86
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ba1cb81-0799-4432-bfbf-141f2c555c86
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea347dc4-bd50-47aa-9c35-7147fe0aa451

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea347dc4-bd50-47aa-9c35-7147fe0aa451
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea347dc4-bd50-47aa-9c35-7147fe0aa451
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-c52527cc-575f-491f-aeca-075cb10e71cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c52527cc-575f-491f-aeca-075cb10e71cb
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c52527cc-575f-491f-aeca-075cb10e71cb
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-60a61089-cf3f-4ea6-9644-361278da839e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60a61089-cf3f-4ea6-9644-361278da839e
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-60a61089-cf3f-4ea6-9644-361278da839e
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d055b9f-151e-4c69-b9dd-0b5b7ad6d248

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d055b9f-151e-4c69-b9dd-0b5b7ad6d248
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d055b9f-151e-4c69-b9dd-0b5b7ad6d248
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1e810bb-d413-40df-a382-b75a32c84aaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1e810bb-d413-40df-a382-b75a32c84aaa
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1e810bb-d413-40df-a382-b75a32c84aaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 34
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-09c8943c-2eca-4dd0-9830-90df54b45273

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09c8943c-2eca-4dd0-9830-90df54b45273
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-09c8943c-2eca-4dd0-9830-90df54b45273
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 33
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-8cdcba81-a33d-4300-ab31-df386717dd4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cdcba81-a33d-4300-ab31-df386717dd4b
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cdcba81-a33d-4300-ab31-df386717dd4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 32
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-f2e342f0-5482-4cd8-bafd-efa52cb24cc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2e342f0-5482-4cd8-bafd-efa52cb24cc4
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2e342f0-5482-4cd8-bafd-efa52cb24cc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 31
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-410c307c-ec86-45ff-b30d-5c7f9d594bc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-410c307c-ec86-45ff-b30d-5c7f9d594bc5
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-410c307c-ec86-45ff-b30d-5c7f9d594bc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 30
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-31e0194e-1366-4e2b-9097-31c8104dd004

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31e0194e-1366-4e2b-9097-31c8104dd004
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-31e0194e-1366-4e2b-9097-31c8104dd004
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 29
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-dcb6e139-78e4-47ac-ab9f-5ece1e53dec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcb6e139-78e4-47ac-ab9f-5ece1e53dec4
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcb6e139-78e4-47ac-ab9f-5ece1e53dec4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 28
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-c988179b-dcab-4d3a-93f7-8c4eefc8ed1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c988179b-dcab-4d3a-93f7-8c4eefc8ed1d
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c988179b-dcab-4d3a-93f7-8c4eefc8ed1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 27
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ecfdd5d-ebe4-47d2-abc1-10c24b365e77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ecfdd5d-ebe4-47d2-abc1-10c24b365e77
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ecfdd5d-ebe4-47d2-abc1-10c24b365e77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 26
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-6928ea56-9140-44e2-908d-697eed3d1049

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6928ea56-9140-44e2-908d-697eed3d1049
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6928ea56-9140-44e2-908d-697eed3d1049
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 25
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-2bea0647-d557-4fb5-9c3c-51a791c1b943

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bea0647-d557-4fb5-9c3c-51a791c1b943
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bea0647-d557-4fb5-9c3c-51a791c1b943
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-34e70de6-aaa5-4389-a5a9-9f954f9d9c5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34e70de6-aaa5-4389-a5a9-9f954f9d9c5f
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-34e70de6-aaa5-4389-a5a9-9f954f9d9c5f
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-f24bf415-04e2-4064-9d63-a8cb5dc9f2bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f24bf415-04e2-4064-9d63-a8cb5dc9f2bf
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f24bf415-04e2-4064-9d63-a8cb5dc9f2bf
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-478da07d-cfb9-42d6-b234-ee24700209ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-478da07d-cfb9-42d6-b234-ee24700209ba
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-478da07d-cfb9-42d6-b234-ee24700209ba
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-003c64fd-c713-481b-b575-6bc5ba21a56e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-003c64fd-c713-481b-b575-6bc5ba21a56e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-003c64fd-c713-481b-b575-6bc5ba21a56e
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-a2830674-cbcd-455c-a0ab-8912d47eb83a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2830674-cbcd-455c-a0ab-8912d47eb83a
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2830674-cbcd-455c-a0ab-8912d47eb83a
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-cfe3e4fa-0d2f-4c64-bc5b-dddd45da435c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfe3e4fa-0d2f-4c64-bc5b-dddd45da435c
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfe3e4fa-0d2f-4c64-bc5b-dddd45da435c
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d05473b-5b2d-448f-8d58-b7db329eac1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d05473b-5b2d-448f-8d58-b7db329eac1e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d05473b-5b2d-448f-8d58-b7db329eac1e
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-04e6b6a0-57db-4e26-af9b-a230f3ab9337

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04e6b6a0-57db-4e26-af9b-a230f3ab9337
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-04e6b6a0-57db-4e26-af9b-a230f3ab9337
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c4c769b-8ff8-43df-ab11-345592a8cb7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c4c769b-8ff8-43df-ab11-345592a8cb7c
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c4c769b-8ff8-43df-ab11-345592a8cb7c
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6d27a55-2aa5-4f9c-917d-144ba435cccc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6d27a55-2aa5-4f9c-917d-144ba435cccc
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6d27a55-2aa5-4f9c-917d-144ba435cccc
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba593f14-aa58-46dd-a656-9365a77c210a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba593f14-aa58-46dd-a656-9365a77c210a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba593f14-aa58-46dd-a656-9365a77c210a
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d5bc583-acb4-4cbd-aa82-7427a0d08ab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d5bc583-acb4-4cbd-aa82-7427a0d08ab4
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d5bc583-acb4-4cbd-aa82-7427a0d08ab4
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-c36cf9f0-3865-4f08-8f37-aaa35e7353f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c36cf9f0-3865-4f08-8f37-aaa35e7353f3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c36cf9f0-3865-4f08-8f37-aaa35e7353f3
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a8a2af6-cf8a-46ae-b7e2-55b72395792f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a8a2af6-cf8a-46ae-b7e2-55b72395792f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a8a2af6-cf8a-46ae-b7e2-55b72395792f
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-10578449-add1-4b96-b46e-7e52a61be69e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10578449-add1-4b96-b46e-7e52a61be69e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-10578449-add1-4b96-b46e-7e52a61be69e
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-816414e8-a8ad-451c-b224-f9f01459df80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-816414e8-a8ad-451c-b224-f9f01459df80
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-816414e8-a8ad-451c-b224-f9f01459df80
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-0bc922b9-ab0a-440e-891c-6ed00f32c608

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bc922b9-ab0a-440e-891c-6ed00f32c608
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bc922b9-ab0a-440e-891c-6ed00f32c608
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-202a208d-c042-4b08-b1a1-d4d65522c7f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-202a208d-c042-4b08-b1a1-d4d65522c7f9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-202a208d-c042-4b08-b1a1-d4d65522c7f9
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e6b5bab-2281-4fe0-99be-3af9d007947e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e6b5bab-2281-4fe0-99be-3af9d007947e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e6b5bab-2281-4fe0-99be-3af9d007947e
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-4cdae446-f784-4b4e-a543-1a4b782a13de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cdae446-f784-4b4e-a543-1a4b782a13de
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cdae446-f784-4b4e-a543-1a4b782a13de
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1a87348-e4e9-4c56-b728-52df1b8712b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1a87348-e4e9-4c56-b728-52df1b8712b3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1a87348-e4e9-4c56-b728-52df1b8712b3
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-d037b393-0933-47c5-b210-be7af3d3a361

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d037b393-0933-47c5-b210-be7af3d3a361
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-d037b393-0933-47c5-b210-be7af3d3a361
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-04c0b24f-10cf-452e-bf6d-89a300773311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04c0b24f-10cf-452e-bf6d-89a300773311
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-04c0b24f-10cf-452e-bf6d-89a300773311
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-665ad691-623d-4591-9607-9a986ec78cf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-665ad691-623d-4591-9607-9a986ec78cf3
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-665ad691-623d-4591-9607-9a986ec78cf3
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ad2844a-19cc-4cf5-beeb-7abc52e6bb40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ad2844a-19cc-4cf5-beeb-7abc52e6bb40
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ad2844a-19cc-4cf5-beeb-7abc52e6bb40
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6ad2844a-19cc-4cf5-beeb-7abc52e6bb40"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-c9f41d8a-4639-4a10-a1b4-07a34622e329

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9f41d8a-4639-4a10-a1b4-07a34622e329
Content-Type: application/json

--- request body ---
{"handle":"qa-2f088c5df3d4","password":"****"}

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9f41d8a-4639-4a10-a1b4-07a34622e329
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
Content-Length: 240

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-c9f41d8a-4639-4a10-a1b4-07a34622e329"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-698381e0-4ce5-48bc-a352-19ab46edd721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-698381e0-4ce5-48bc-a352-19ab46edd721
Content-Type: application/json

--- request body ---
{"handle":"qa-e72db7fa09c2","displayName":"QA e72db7fa09c2","password":"****","region":"eu"}

--- response: 429 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-698381e0-4ce5-48bc-a352-19ab46edd721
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
Content-Length: 238

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-698381e0-4ce5-48bc-a352-19ab46edd721"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-63a98557-b300-4f75-9475-ad4fa1905ad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63a98557-b300-4f75-9475-ad4fa1905ad5
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63a98557-b300-4f75-9475-ad4fa1905ad5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-63a98557-b300-4f75-9475-ad4fa1905ad5"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-e7bc403b-e97f-432e-915c-9099321da8a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7bc403b-e97f-432e-915c-9099321da8a7
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7bc403b-e97f-432e-915c-9099321da8a7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e7bc403b-e97f-432e-915c-9099321da8a7"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d702bd2-ea46-4e61-a582-9efdad8f01e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d702bd2-ea46-4e61-a582-9efdad8f01e7
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d702bd2-ea46-4e61-a582-9efdad8f01e7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6d702bd2-ea46-4e61-a582-9efdad8f01e7"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-2f088c5df3d4
correlation: qa-3eb2547d-e5a9-4d54-a627-1e9c554b8f7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eb2547d-e5a9-4d54-a627-1e9c554b8f7f
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3eb2547d-e5a9-4d54-a627-1e9c554b8f7f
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
Content-Length: 254

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-2f088c5df3d4","correlationId":"qa-3eb2547d-e5a9-4d54-a627-1e9c554b8f7f"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-e8edfd16-a22a-4f0a-88ed-698f7b30f92c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8edfd16-a22a-4f0a-88ed-698f7b30f92c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2f088c5df3d4","subject":"Probe","message":"Hi"}

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8edfd16-a22a-4f0a-88ed-698f7b30f92c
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
Content-Length: 243

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-e8edfd16-a22a-4f0a-88ed-698f7b30f92c"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-93ac81cd-cc60-4220-a7d6-ccc69976948a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93ac81cd-cc60-4220-a7d6-ccc69976948a
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93ac81cd-cc60-4220-a7d6-ccc69976948a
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
Content-Length: 243

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-93ac81cd-cc60-4220-a7d6-ccc69976948a"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5
correlation: qa-1e537f25-9aeb-4e2f-831a-6a0bf0afdafe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e537f25-9aeb-4e2f-831a-6a0bf0afdafe
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e537f25-9aeb-4e2f-831a-6a0bf0afdafe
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
Content-Length: 284

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5","correlationId":"qa-1e537f25-9aeb-4e2f-831a-6a0bf0afdafe"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5/messages
correlation: qa-609faa6e-b899-49d2-9a9f-ea7d4d5b5955

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-609faa6e-b899-49d2-9a9f-ea7d4d5b5955
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-609faa6e-b899-49d2-9a9f-ea7d4d5b5955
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
Content-Length: 293

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5/messages","correlationId":"qa-609faa6e-b899-49d2-9a9f-ea7d4d5b5955"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5/messages
correlation: qa-c1c1317c-bed7-4cfd-a103-1d73232fccce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1c1317c-bed7-4cfd-a103-1d73232fccce
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1c1317c-bed7-4cfd-a103-1d73232fccce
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
Content-Length: 293

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5/messages","correlationId":"qa-c1c1317c-bed7-4cfd-a103-1d73232fccce"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5/read
correlation: qa-18a6d25f-fe2c-4c7a-8605-6270ae84f638

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18a6d25f-fe2c-4c7a-8605-6270ae84f638
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18a6d25f-fe2c-4c7a-8605-6270ae84f638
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
Content-Length: 289

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5/read","correlationId":"qa-18a6d25f-fe2c-4c7a-8605-6270ae84f638"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5/close
correlation: qa-061aedbb-2d8a-4850-b5e9-c1b6cc9777d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-061aedbb-2d8a-4850-b5e9-c1b6cc9777d3
Content-Type: application/json

--- response: 429 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-061aedbb-2d8a-4850-b5e9-c1b6cc9777d3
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
Content-Length: 290

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_1238127d-c710-46ea-a7bd-30513b2439e5/close","correlationId":"qa-061aedbb-2d8a-4850-b5e9-c1b6cc9777d3"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-b5dd83a7-3fc6-41d8-8e7c-dd54bfe169b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5dd83a7-3fc6-41d8-8e7c-dd54bfe169b7
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5dd83a7-3fc6-41d8-8e7c-dd54bfe169b7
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
Content-Length: 245

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-b5dd83a7-3fc6-41d8-8e7c-dd54bfe169b7"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d42825bf-5c7a-4eec-9e09-36e952cf3adf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d42825bf-5c7a-4eec-9e09-36e952cf3adf
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d42825bf-5c7a-4eec-9e09-36e952cf3adf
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
Content-Length: 244

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-d42825bf-5c7a-4eec-9e09-36e952cf3adf"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3cc74dcd-c318-4d38-bf64-a791e56e4523

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2cd41766e55444b4835664c3a35e51b9
X-Correlation-Id: qa-3cc74dcd-c318-4d38-bf64-a791e56e4523
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3cc74dcd-c318-4d38-bf64-a791e56e4523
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
Content-Length: 247

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-3cc74dcd-c318-4d38-bf64-a791e56e4523"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-bfaa931e-e117-4492-8119-f748ad53214c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfaa931e-e117-4492-8119-f748ad53214c
Content-Type: application/json

--- response: 429 in 1 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfaa931e-e117-4492-8119-f748ad53214c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-bfaa931e-e117-4492-8119-f748ad53214c"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-03e615df-6dd6-47cc-b035-86aa0091c066

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03e615df-6dd6-47cc-b035-86aa0091c066
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03e615df-6dd6-47cc-b035-86aa0091c066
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-03e615df-6dd6-47cc-b035-86aa0091c066"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-97c23507-eaf9-4293-9d66-2519c199d91a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c23507-eaf9-4293-9d66-2519c199d91a
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97c23507-eaf9-4293-9d66-2519c199d91a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-97c23507-eaf9-4293-9d66-2519c199d91a"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6a0964c-5d36-48a9-8165-8b6630a822ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6a0964c-5d36-48a9-8165-8b6630a822ad
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6a0964c-5d36-48a9-8165-8b6630a822ad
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b6a0964c-5d36-48a9-8165-8b6630a822ad"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-36bd3fc4-53cd-4bbb-baaf-4458e5515166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36bd3fc4-53cd-4bbb-baaf-4458e5515166
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36bd3fc4-53cd-4bbb-baaf-4458e5515166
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-36bd3fc4-53cd-4bbb-baaf-4458e5515166"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-d22a6cf0-75bf-4c6b-92fd-d3ab85114860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d22a6cf0-75bf-4c6b-92fd-d3ab85114860
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d22a6cf0-75bf-4c6b-92fd-d3ab85114860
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d22a6cf0-75bf-4c6b-92fd-d3ab85114860"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-5125eae4-ba9f-4513-94c0-0d3939be08e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5125eae4-ba9f-4513-94c0-0d3939be08e6
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5125eae4-ba9f-4513-94c0-0d3939be08e6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5125eae4-ba9f-4513-94c0-0d3939be08e6"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-22f5d202-eef4-4aad-a5c0-1cb9be815d17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22f5d202-eef4-4aad-a5c0-1cb9be815d17
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22f5d202-eef4-4aad-a5c0-1cb9be815d17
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-22f5d202-eef4-4aad-a5c0-1cb9be815d17"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-e803ab97-8c71-434a-8cf5-a1040692b78b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e803ab97-8c71-434a-8cf5-a1040692b78b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e803ab97-8c71-434a-8cf5-a1040692b78b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e803ab97-8c71-434a-8cf5-a1040692b78b"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e6ba9bc-4c09-4fee-8caa-a7b1d2e252b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e6ba9bc-4c09-4fee-8caa-a7b1d2e252b8
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e6ba9bc-4c09-4fee-8caa-a7b1d2e252b8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9e6ba9bc-4c09-4fee-8caa-a7b1d2e252b8"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-ab9786f6-ecbc-4cd2-8900-c77d3d959d6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab9786f6-ecbc-4cd2-8900-c77d3d959d6c
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab9786f6-ecbc-4cd2-8900-c77d3d959d6c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ab9786f6-ecbc-4cd2-8900-c77d3d959d6c"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6ceddce-2606-492d-ab40-ff09852abf44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6ceddce-2606-492d-ab40-ff09852abf44
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6ceddce-2606-492d-ab40-ff09852abf44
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a6ceddce-2606-492d-ab40-ff09852abf44"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b5f5ca1-bb04-4982-ac02-7d490124a92e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b5f5ca1-bb04-4982-ac02-7d490124a92e
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b5f5ca1-bb04-4982-ac02-7d490124a92e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5b5f5ca1-bb04-4982-ac02-7d490124a92e"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-60f410b3-1f62-4d8f-8e21-bd112523f0d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60f410b3-1f62-4d8f-8e21-bd112523f0d6
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60f410b3-1f62-4d8f-8e21-bd112523f0d6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-60f410b3-1f62-4d8f-8e21-bd112523f0d6"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-757fcdd4-8900-4323-add1-8483ecb9a459

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-757fcdd4-8900-4323-add1-8483ecb9a459
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-757fcdd4-8900-4323-add1-8483ecb9a459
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-757fcdd4-8900-4323-add1-8483ecb9a459"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a95ae86-db1b-440c-89e6-44a47fc807ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a95ae86-db1b-440c-89e6-44a47fc807ae
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a95ae86-db1b-440c-89e6-44a47fc807ae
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8a95ae86-db1b-440c-89e6-44a47fc807ae"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4ca11b7-4900-4236-be13-679cbb5c0056

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4ca11b7-4900-4236-be13-679cbb5c0056
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4ca11b7-4900-4236-be13-679cbb5c0056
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d4ca11b7-4900-4236-be13-679cbb5c0056"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-ccc8ec7f-5dd5-4981-9768-d7fd2b6d7f9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccc8ec7f-5dd5-4981-9768-d7fd2b6d7f9a
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccc8ec7f-5dd5-4981-9768-d7fd2b6d7f9a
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

{"id":"acc_b1b9b251-d162-49e2-a0f1-3024bdb18b5d","handle":"qa-2f088c5df3d4","displayName":"QA 2f088c5df3d4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.080564981Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-73235a49-c85f-4bbc-b4fc-d42966dd439c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73235a49-c85f-4bbc-b4fc-d42966dd439c
Content-Type: application/json

--- request body ---
{"handle":"qa-8b0107ca170d","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-73235a49-c85f-4bbc-b4fc-d42966dd439c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb5079b3-26e1-4a7f-a542-caf511cda64f"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b969e85c-8aae-44d3-9c5c-aab4ffac4d43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b969e85c-8aae-44d3-9c5c-aab4ffac4d43
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b969e85c-8aae-44d3-9c5c-aab4ffac4d43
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

## 101. POST /v1/auth/token

```text
#101 POST http://localhost:7070/v1/auth/token
correlation: qa-037927fe-2686-494e-87fb-31c12324ae50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-037927fe-2686-494e-87fb-31c12324ae50
Content-Type: application/json

--- request body ---
{"handle":"qa-8b0107ca170d","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-037927fe-2686-494e-87fb-31c12324ae50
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-037927fe-2686-494e-87fb-31c12324ae50"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e844c93-e1ea-42ef-92d4-071f5b3fb6dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e844c93-e1ea-42ef-92d4-071f5b3fb6dd
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e844c93-e1ea-42ef-92d4-071f5b3fb6dd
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

## 103. POST /v1/auth/token

```text
#103 POST http://localhost:7070/v1/auth/token
correlation: qa-ba4e40b5-a08e-4fb9-9034-afc903107f9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba4e40b5-a08e-4fb9-9034-afc903107f9b
Content-Type: application/json

--- request body ---
{"handle":"qa-2f088c5df3d4","password":"****"}

--- response: 401 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba4e40b5-a08e-4fb9-9034-afc903107f9b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba4e40b5-a08e-4fb9-9034-afc903107f9b"}
```
