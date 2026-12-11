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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-d947198b-6f38-4be7-8371-c16984aa4cad` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-f06f29a4-f4d9-4eb7-85d3-ee890dc796e9` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-e5b19f0f-68d0-4868-84e3-e5703e0a0ab0` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-6ca94e66-49ff-4aaa-ae3d-b57723dd1d29` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-4801af45-ecf4-4edc-8741-5a0ce8e39b1f` |
| 6 | `GET /v1/accounts/me` | 200 | 8 | `qa-9ab93885-4b71-4b9e-b20d-1ed9c132a10b` |
| 7 | `GET /v1/accounts/me` | 200 | 35 | `qa-9ff26f95-4067-431f-883d-46fdf56f0746` |
| 8 | `GET /v1/accounts/me` | 200 | 22 | `qa-5f16fe10-235e-4624-a592-afffd96951d0` |
| 9 | `GET /v1/accounts/me` | 200 | 21 | `qa-6cfb5665-28b5-47c9-a2a6-0ffec5ca9934` |
| 10 | `GET /v1/accounts/me` | 200 | 23 | `qa-ba005695-51ea-49ff-bf4e-fbe00b368674` |
| 11 | `GET /v1/accounts/me` | 200 | 13 | `qa-3cc8a746-9f1d-45e1-be15-1d8576d66590` |
| 12 | `GET /v1/accounts/me` | 200 | 8 | `qa-b32388d9-cb36-4d0b-8e27-98459c77527e` |
| 13 | `GET /v1/accounts/me` | 200 | 15 | `qa-c96b5167-19e3-4c7f-9006-c3ee3fac2c05` |
| 14 | `GET /v1/accounts/me` | 200 | 19 | `qa-33617aa5-b1f6-4521-aa16-8c91d12506fe` |
| 15 | `GET /v1/accounts/me` | 200 | 11 | `qa-34609a10-69a8-40e1-8680-a1d629b4b6e1` |
| 16 | `GET /v1/accounts/me` | 200 | 25 | `qa-607f31d2-8546-4add-bc6b-6706ddf07704` |
| 17 | `GET /v1/accounts/me` | 200 | 8 | `qa-b992802d-1924-4867-bedd-ef921c292a6b` |
| 18 | `GET /v1/accounts/me` | 200 | 5 | `qa-557aa7cd-b858-4a82-ae9d-3463330724ed` |
| 19 | `GET /v1/accounts/me` | 200 | 11 | `qa-a7cc7274-0837-4c81-abbb-4aad6fa3ee8a` |
| 20 | `GET /v1/accounts/me` | 200 | 12 | `qa-54a5fad6-fccd-42ba-b366-12118425bd17` |
| 21 | `GET /v1/accounts/me` | 200 | 9 | `qa-e853e397-42cb-4344-b20a-314399e444c1` |
| 22 | `GET /v1/accounts/me` | 200 | 40 | `qa-e738e1e5-d4e4-459c-aa35-f0829d8caf82` |
| 23 | `GET /v1/accounts/me` | 200 | 10 | `qa-146dff12-8ede-499f-b3ef-e706ee8597f5` |
| 24 | `GET /v1/accounts/me` | 200 | 30 | `qa-55a9e32a-7368-4740-9125-c8310aa72bab` |
| 25 | `GET /v1/accounts/me` | 200 | 30 | `qa-460d3bd0-6987-4db3-89d9-5c5b507a63d6` |
| 26 | `GET /v1/accounts/me` | 200 | 16 | `qa-be3d86d7-9921-4ea6-8abd-685109feecca` |
| 27 | `GET /v1/accounts/me` | 200 | 14 | `qa-0ce79d32-26f7-4bd8-9db9-ecc5e734854e` |
| 28 | `GET /v1/accounts/me` | 200 | 6 | `qa-e8511dd1-6bc5-49fc-b1e7-0534a0ecdc22` |
| 29 | `GET /v1/accounts/me` | 200 | 8 | `qa-54e2dfe4-e8b5-4a09-8409-c2190f2119b3` |
| 30 | `GET /v1/accounts/me` | 200 | 10 | `qa-de13aee9-a9c8-4360-af82-ea066082ac48` |
| 31 | `GET /v1/accounts/me` | 200 | 16 | `qa-764afdc6-21b3-441d-826a-18f1586dd101` |
| 32 | `GET /v1/accounts/me` | 200 | 21 | `qa-89cc2c10-f0d5-4265-b7d1-67b692d88203` |
| 33 | `GET /v1/accounts/me` | 200 | 14 | `qa-f9979310-74ec-49eb-a60e-127a85ee12b8` |
| 34 | `GET /v1/accounts/me` | 200 | 9 | `qa-d48bbb5a-cc8b-48e8-a6a2-6677cac29db5` |
| 35 | `GET /v1/accounts/me` | 200 | 3 | `qa-66eb971d-87db-4e1d-82e0-45531e34f8ca` |
| 36 | `GET /v1/accounts/me` | 200 | 27 | `qa-9b84a8fe-6dc5-4e40-9075-2485ca36376c` |
| 37 | `GET /v1/accounts/me` | 200 | 11 | `qa-0f8a10f9-b4b9-4ad5-aa1a-aed4afa85b35` |
| 38 | `GET /v1/accounts/me` | 200 | 6 | `qa-e187f199-7f7d-453d-ba60-8a0644c77a40` |
| 39 | `GET /v1/accounts/me` | 200 | 5 | `qa-41363fd0-12b8-4cf0-a0d4-c4cb3cf9d923` |
| 40 | `GET /v1/accounts/me` | 200 | 10 | `qa-9ff0c422-56db-46e6-9c6b-6527c1f1df47` |
| 41 | `GET /v1/accounts/me` | 200 | 15 | `qa-59663374-6879-41bd-aa3a-5f1ce6a1e20a` |
| 42 | `GET /v1/accounts/me` | 200 | 13 | `qa-fdf35b46-7925-4d6d-8f47-792a3cd6d5a3` |
| 43 | `GET /v1/accounts/me` | 200 | 12 | `qa-edc1ff45-17a0-4717-95c1-a680348cd25e` |
| 44 | `GET /v1/accounts/me` | 200 | 10 | `qa-32d0ee58-d5ad-48e2-90c2-e3fd698a607f` |
| 45 | `GET /v1/accounts/me` | 200 | 13 | `qa-117d9269-2fa2-49e5-a1e0-8995cdb8020b` |
| 46 | `GET /v1/accounts/me` | 200 | 12 | `qa-c20398dd-b89b-4f67-89a5-39b650c7a0ba` |
| 47 | `GET /v1/accounts/me` | 200 | 7 | `qa-da33eaef-97b9-4230-b2f2-1be21d015477` |
| 48 | `GET /v1/accounts/me` | 200 | 8 | `qa-e04d1426-37e3-4cec-a740-bcefaede9492` |
| 49 | `GET /v1/accounts/me` | 200 | 5 | `qa-966e1566-d471-4862-9f63-6cac225030fa` |
| 50 | `GET /v1/accounts/me` | 200 | 9 | `qa-6352954a-b4b6-4278-bdeb-409a9e0f656b` |
| 51 | `GET /v1/accounts/me` | 200 | 2 | `qa-8de02a66-d1b9-4687-b440-a084af9c033b` |
| 52 | `GET /v1/accounts/me` | 200 | 4 | `qa-e309666f-2e4a-4c56-a9b3-98e59fd2e0cc` |
| 53 | `GET /v1/accounts/me` | 200 | 3 | `qa-130b4717-3d7a-4bf7-824b-0a293a26667f` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-5ba51d20-f899-40c8-8d10-4c16d40c104c` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-bc0542b1-c354-4611-8654-e00af3e27b66` |
| 56 | `GET /v1/accounts/me` | 200 | 3 | `qa-179d2dbd-af1d-4ee4-b4e6-5e568d3a28c0` |
| 57 | `GET /v1/accounts/me` | 200 | 5 | `qa-b66091e1-af64-4f20-b760-d364a919bc84` |
| 58 | `GET /v1/accounts/me` | 200 | 7 | `qa-5e7b1572-0a2c-4885-bc1b-f4b889dc7095` |
| 59 | `GET /v1/accounts/me` | 200 | 18 | `qa-b6715386-f5df-4b9f-bc7e-6a6b2bd02b98` |
| 60 | `GET /v1/accounts/me` | 200 | 12 | `qa-210fc5af-fb91-4a26-b9e2-33347eeccdc9` |
| 61 | `GET /v1/accounts/me` | 200 | 28 | `qa-d6265e21-a8c9-4a29-83c8-c977716f9bee` |
| 62 | `GET /v1/accounts/me` | 200 | 6 | `qa-9dfb5927-8935-42be-b248-28a2ca55d2af` |
| 63 | `GET /v1/accounts/me` | 200 | 14 | `qa-7d17a1b8-30a1-452c-a8e0-5f2570bacecb` |
| 64 | `GET /v1/accounts/me` | 429 | 11 | `qa-015496ee-904f-4960-bb57-8f7b94530e6e` |
| 65 | `POST /v1/auth/token` | 429 | 3 | `qa-8b61f6d2-950d-4a27-94c5-b1d305fe7e3e` |
| 66 | `POST /v1/accounts` | 429 | 3 | `qa-369acea4-f516-4937-8949-5dae5eb854cd` |
| 67 | `GET /v1/accounts/me` | 429 | 2 | `qa-6d8b887f-87da-477a-8d47-8b9716259eec` |
| 68 | `PATCH /v1/accounts/me` | 429 | 4 | `qa-651b1859-3206-428b-bc7b-fb25c9580591` |
| 69 | `DELETE /v1/accounts/me` | 429 | 3 | `qa-661eec85-55e9-4758-b247-5af9f22c97c5` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 3 | `qa-9b21b50c-473a-494b-a237-119639e4c734` |
| 71 | `POST /v1/conversations` | 429 | 3 | `qa-74b4bba2-ae11-4a71-a093-526756980717` |
| 72 | `GET /v1/conversations` | 429 | 3 | `qa-4128390a-dabc-4b57-9376-34e05f21e3e0` |
| 73 | `GET /v1/conversations/{id}` | 429 | 2 | `qa-b3560f50-c4fb-49c1-9174-9f739d98d000` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 5 | `qa-fad1d4ba-230f-4f5f-9c07-26cf745acab0` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 3 | `qa-2891717e-f155-432c-9c89-3620d8c173c8` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 3 | `qa-5256f215-1cf8-406a-91c7-9b94fd00931a` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 3 | `qa-586a0b74-b760-41dd-ba35-bc0f09820d0f` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-a232d571-146b-4c65-a6dd-2fd5ca0a06e6` |
| 79 | `GET /v1/credits/ledger` | 429 | 3 | `qa-0a19ee13-d82f-4c03-8172-f37f16a8475c` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-7a8535ac-f825-42c4-a454-8509a27babd7` |
| 81 | `GET /v1/admin/stats` | 429 | 2 | `qa-a90473b8-ed01-456f-b48d-2f369cdba826` |
| 82 | `GET /v1/accounts/me` | 429 | 5 | `qa-b9303e64-c7c5-4235-a9ee-eb3dd51dceb9` |
| 83 | `GET /v1/accounts/me` | 429 | 5 | `qa-343f2ef6-c28d-4c82-933d-85ec0a6d96b1` |
| 84 | `GET /v1/accounts/me` | 429 | 7 | `qa-92e118a6-cd09-46a3-b3e4-f62433f3ddd6` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-164d6eab-c0b0-4e49-9776-d0cb8386db57` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-4758733f-b5a0-441c-949d-3b934dd76d41` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-7a81aa3c-7c9d-4a90-b925-16c079a699a5` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-bf9139ed-74d4-4aca-aa83-2b9a3e479b9f` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-df278128-3edb-4d1a-ac40-f6013fc84e9c` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-b47617ab-dd39-4ce7-9951-480796b6ba8a` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-f8c37be0-ddec-4791-bbd3-035a0627d0a1` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-ff29703b-7aae-429c-b268-24217a50d2b5` |
| 93 | `GET /v1/accounts/me` | 429 | 5 | `qa-1e9b4d6c-0635-4fd7-b52a-cca4407869a9` |
| 94 | `GET /v1/accounts/me` | 429 | 8 | `qa-c429fcb1-e7af-40d9-bb3b-3100ff1ebe7e` |
| 95 | `GET /v1/accounts/me` | 429 | 5 | `qa-6d1abab4-a363-4043-90ac-7f8d5c2c94e9` |
| 96 | `GET /v1/accounts/me` | 429 | 9 | `qa-65d818fd-7702-438b-a9db-725c0eab53a7` |
| 97 | `GET /v1/accounts/me` | 429 | 5 | `qa-3aa300e7-c8b9-4cd7-971b-c06e76d69471` |
| 98 | `GET /v1/accounts/me` | 200 | 6 | `qa-fc70c3a2-e8ac-49dc-a76b-c38b5c64e61c` |
| 99 | `POST /v1/auth/token` | 200 | 14 | `qa-aa8ce4cd-d0d6-4f60-8df6-971ef201d598` |
| 100 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-02c9a167-9102-4b33-9ae3-df5c62c2be97` |
| 101 | `POST /v1/auth/token` | 401 | 6 | `qa-9ad25132-f380-41c0-a9c9-22a2d25075b0` |
| 102 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-024c1c46-ab5b-47a6-9d80-186de67a729a` |
| 103 | `POST /v1/auth/token` | 401 | 4 | `qa-ce4088a5-014d-42a3-a267-396af1fc24b6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d947198b-6f38-4be7-8371-c16984aa4cad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d947198b-6f38-4be7-8371-c16984aa4cad
Content-Type: application/json

--- request body ---
{"handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d947198b-6f38-4be7-8371-c16984aa4cad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Location: /v1/accounts/qa-ae042fb4cf6b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f06f29a4-f4d9-4eb7-85d3-ee890dc796e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f06f29a4-f4d9-4eb7-85d3-ee890dc796e9
Content-Type: application/json

--- request body ---
{"handle":"qa-41ea1b25cc2f","displayName":"QA 41ea1b25cc2f","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f06f29a4-f4d9-4eb7-85d3-ee890dc796e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Location: /v1/accounts/qa-41ea1b25cc2f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_13117d87-e6b9-43e1-9fd5-66178b752bd4","handle":"qa-41ea1b25cc2f","displayName":"QA 41ea1b25cc2f","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.484590859Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e5b19f0f-68d0-4868-84e3-e5703e0a0ab0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5b19f0f-68d0-4868-84e3-e5703e0a0ab0
Content-Type: application/json

--- request body ---
{"handle":"qa-ae042fb4cf6b","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5b19f0f-68d0-4868-84e3-e5703e0a0ab0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6ca94e66-49ff-4aaa-ae3d-b57723dd1d29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ca94e66-49ff-4aaa-ae3d-b57723dd1d29
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-41ea1b25cc2f","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ca94e66-49ff-4aaa-ae3d-b57723dd1d29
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
Location: /v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ec5f3593-7407-454e-9453-58a0dfb614b5","subject":"Error contract","status":"open","region":"eu","participants":["qa-ae042fb4cf6b","qa-41ea1b25cc2f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.548796057Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-4801af45-ecf4-4edc-8741-5a0ce8e39b1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4801af45-ecf4-4edc-8741-5a0ce8e39b1f
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4801af45-ecf4-4edc-8741-5a0ce8e39b1f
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ab93885-4b71-4b9e-b20d-1ed9c132a10b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ab93885-4b71-4b9e-b20d-1ed9c132a10b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ab93885-4b71-4b9e-b20d-1ed9c132a10b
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ff26f95-4067-431f-883d-46fdf56f0746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ff26f95-4067-431f-883d-46fdf56f0746
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ff26f95-4067-431f-883d-46fdf56f0746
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f16fe10-235e-4624-a592-afffd96951d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f16fe10-235e-4624-a592-afffd96951d0
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f16fe10-235e-4624-a592-afffd96951d0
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-6cfb5665-28b5-47c9-a2a6-0ffec5ca9934

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cfb5665-28b5-47c9-a2a6-0ffec5ca9934
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cfb5665-28b5-47c9-a2a6-0ffec5ca9934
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba005695-51ea-49ff-bf4e-fbe00b368674

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba005695-51ea-49ff-bf4e-fbe00b368674
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba005695-51ea-49ff-bf4e-fbe00b368674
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-3cc8a746-9f1d-45e1-be15-1d8576d66590

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cc8a746-9f1d-45e1-be15-1d8576d66590
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cc8a746-9f1d-45e1-be15-1d8576d66590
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-b32388d9-cb36-4d0b-8e27-98459c77527e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b32388d9-cb36-4d0b-8e27-98459c77527e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b32388d9-cb36-4d0b-8e27-98459c77527e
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-c96b5167-19e3-4c7f-9006-c3ee3fac2c05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c96b5167-19e3-4c7f-9006-c3ee3fac2c05
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c96b5167-19e3-4c7f-9006-c3ee3fac2c05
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-33617aa5-b1f6-4521-aa16-8c91d12506fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33617aa5-b1f6-4521-aa16-8c91d12506fe
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-33617aa5-b1f6-4521-aa16-8c91d12506fe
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-34609a10-69a8-40e1-8680-a1d629b4b6e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34609a10-69a8-40e1-8680-a1d629b4b6e1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-34609a10-69a8-40e1-8680-a1d629b4b6e1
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-607f31d2-8546-4add-bc6b-6706ddf07704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-607f31d2-8546-4add-bc6b-6706ddf07704
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-607f31d2-8546-4add-bc6b-6706ddf07704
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-b992802d-1924-4867-bedd-ef921c292a6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b992802d-1924-4867-bedd-ef921c292a6b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b992802d-1924-4867-bedd-ef921c292a6b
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-557aa7cd-b858-4a82-ae9d-3463330724ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-557aa7cd-b858-4a82-ae9d-3463330724ed
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-557aa7cd-b858-4a82-ae9d-3463330724ed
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7cc7274-0837-4c81-abbb-4aad6fa3ee8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7cc7274-0837-4c81-abbb-4aad6fa3ee8a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7cc7274-0837-4c81-abbb-4aad6fa3ee8a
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-54a5fad6-fccd-42ba-b366-12118425bd17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54a5fad6-fccd-42ba-b366-12118425bd17
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-54a5fad6-fccd-42ba-b366-12118425bd17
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-e853e397-42cb-4344-b20a-314399e444c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e853e397-42cb-4344-b20a-314399e444c1
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e853e397-42cb-4344-b20a-314399e444c1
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-e738e1e5-d4e4-459c-aa35-f0829d8caf82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e738e1e5-d4e4-459c-aa35-f0829d8caf82
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e738e1e5-d4e4-459c-aa35-f0829d8caf82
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-146dff12-8ede-499f-b3ef-e706ee8597f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-146dff12-8ede-499f-b3ef-e706ee8597f5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-146dff12-8ede-499f-b3ef-e706ee8597f5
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-55a9e32a-7368-4740-9125-c8310aa72bab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55a9e32a-7368-4740-9125-c8310aa72bab
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-55a9e32a-7368-4740-9125-c8310aa72bab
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-460d3bd0-6987-4db3-89d9-5c5b507a63d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-460d3bd0-6987-4db3-89d9-5c5b507a63d6
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-460d3bd0-6987-4db3-89d9-5c5b507a63d6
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-be3d86d7-9921-4ea6-8abd-685109feecca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be3d86d7-9921-4ea6-8abd-685109feecca
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-be3d86d7-9921-4ea6-8abd-685109feecca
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-0ce79d32-26f7-4bd8-9db9-ecc5e734854e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ce79d32-26f7-4bd8-9db9-ecc5e734854e
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ce79d32-26f7-4bd8-9db9-ecc5e734854e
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-e8511dd1-6bc5-49fc-b1e7-0534a0ecdc22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8511dd1-6bc5-49fc-b1e7-0534a0ecdc22
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8511dd1-6bc5-49fc-b1e7-0534a0ecdc22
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-54e2dfe4-e8b5-4a09-8409-c2190f2119b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54e2dfe4-e8b5-4a09-8409-c2190f2119b3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-54e2dfe4-e8b5-4a09-8409-c2190f2119b3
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-de13aee9-a9c8-4360-af82-ea066082ac48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de13aee9-a9c8-4360-af82-ea066082ac48
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-de13aee9-a9c8-4360-af82-ea066082ac48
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-764afdc6-21b3-441d-826a-18f1586dd101

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-764afdc6-21b3-441d-826a-18f1586dd101
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-764afdc6-21b3-441d-826a-18f1586dd101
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-89cc2c10-f0d5-4265-b7d1-67b692d88203

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89cc2c10-f0d5-4265-b7d1-67b692d88203
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-89cc2c10-f0d5-4265-b7d1-67b692d88203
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-f9979310-74ec-49eb-a60e-127a85ee12b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9979310-74ec-49eb-a60e-127a85ee12b8
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9979310-74ec-49eb-a60e-127a85ee12b8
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-d48bbb5a-cc8b-48e8-a6a2-6677cac29db5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d48bbb5a-cc8b-48e8-a6a2-6677cac29db5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d48bbb5a-cc8b-48e8-a6a2-6677cac29db5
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-66eb971d-87db-4e1d-82e0-45531e34f8ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66eb971d-87db-4e1d-82e0-45531e34f8ca
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-66eb971d-87db-4e1d-82e0-45531e34f8ca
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b84a8fe-6dc5-4e40-9075-2485ca36376c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b84a8fe-6dc5-4e40-9075-2485ca36376c
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b84a8fe-6dc5-4e40-9075-2485ca36376c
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f8a10f9-b4b9-4ad5-aa1a-aed4afa85b35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f8a10f9-b4b9-4ad5-aa1a-aed4afa85b35
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f8a10f9-b4b9-4ad5-aa1a-aed4afa85b35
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-e187f199-7f7d-453d-ba60-8a0644c77a40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e187f199-7f7d-453d-ba60-8a0644c77a40
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e187f199-7f7d-453d-ba60-8a0644c77a40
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-41363fd0-12b8-4cf0-a0d4-c4cb3cf9d923

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41363fd0-12b8-4cf0-a0d4-c4cb3cf9d923
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-41363fd0-12b8-4cf0-a0d4-c4cb3cf9d923
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 24
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ff0c422-56db-46e6-9c6b-6527c1f1df47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ff0c422-56db-46e6-9c6b-6527c1f1df47
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ff0c422-56db-46e6-9c6b-6527c1f1df47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 23
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-59663374-6879-41bd-aa3a-5f1ce6a1e20a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59663374-6879-41bd-aa3a-5f1ce6a1e20a
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-59663374-6879-41bd-aa3a-5f1ce6a1e20a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 22
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdf35b46-7925-4d6d-8f47-792a3cd6d5a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdf35b46-7925-4d6d-8f47-792a3cd6d5a3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdf35b46-7925-4d6d-8f47-792a3cd6d5a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 21
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-edc1ff45-17a0-4717-95c1-a680348cd25e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edc1ff45-17a0-4717-95c1-a680348cd25e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-edc1ff45-17a0-4717-95c1-a680348cd25e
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-32d0ee58-d5ad-48e2-90c2-e3fd698a607f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32d0ee58-d5ad-48e2-90c2-e3fd698a607f
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-32d0ee58-d5ad-48e2-90c2-e3fd698a607f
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-117d9269-2fa2-49e5-a1e0-8995cdb8020b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-117d9269-2fa2-49e5-a1e0-8995cdb8020b
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-117d9269-2fa2-49e5-a1e0-8995cdb8020b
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-c20398dd-b89b-4f67-89a5-39b650c7a0ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c20398dd-b89b-4f67-89a5-39b650c7a0ba
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c20398dd-b89b-4f67-89a5-39b650c7a0ba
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-da33eaef-97b9-4230-b2f2-1be21d015477

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da33eaef-97b9-4230-b2f2-1be21d015477
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-da33eaef-97b9-4230-b2f2-1be21d015477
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-e04d1426-37e3-4cec-a740-bcefaede9492

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e04d1426-37e3-4cec-a740-bcefaede9492
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e04d1426-37e3-4cec-a740-bcefaede9492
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-966e1566-d471-4862-9f63-6cac225030fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-966e1566-d471-4862-9f63-6cac225030fa
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-966e1566-d471-4862-9f63-6cac225030fa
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-6352954a-b4b6-4278-bdeb-409a9e0f656b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6352954a-b4b6-4278-bdeb-409a9e0f656b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6352954a-b4b6-4278-bdeb-409a9e0f656b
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-8de02a66-d1b9-4687-b440-a084af9c033b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8de02a66-d1b9-4687-b440-a084af9c033b
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-8de02a66-d1b9-4687-b440-a084af9c033b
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-e309666f-2e4a-4c56-a9b3-98e59fd2e0cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e309666f-2e4a-4c56-a9b3-98e59fd2e0cc
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e309666f-2e4a-4c56-a9b3-98e59fd2e0cc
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-130b4717-3d7a-4bf7-824b-0a293a26667f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-130b4717-3d7a-4bf7-824b-0a293a26667f
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-130b4717-3d7a-4bf7-824b-0a293a26667f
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ba51d20-f899-40c8-8d10-4c16d40c104c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ba51d20-f899-40c8-8d10-4c16d40c104c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ba51d20-f899-40c8-8d10-4c16d40c104c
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc0542b1-c354-4611-8654-e00af3e27b66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc0542b1-c354-4611-8654-e00af3e27b66
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc0542b1-c354-4611-8654-e00af3e27b66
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-179d2dbd-af1d-4ee4-b4e6-5e568d3a28c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-179d2dbd-af1d-4ee4-b4e6-5e568d3a28c0
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-179d2dbd-af1d-4ee4-b4e6-5e568d3a28c0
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-b66091e1-af64-4f20-b760-d364a919bc84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b66091e1-af64-4f20-b760-d364a919bc84
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b66091e1-af64-4f20-b760-d364a919bc84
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-5e7b1572-0a2c-4885-bc1b-f4b889dc7095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e7b1572-0a2c-4885-bc1b-f4b889dc7095
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e7b1572-0a2c-4885-bc1b-f4b889dc7095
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6715386-f5df-4b9f-bc7e-6a6b2bd02b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6715386-f5df-4b9f-bc7e-6a6b2bd02b98
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6715386-f5df-4b9f-bc7e-6a6b2bd02b98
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-210fc5af-fb91-4a26-b9e2-33347eeccdc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-210fc5af-fb91-4a26-b9e2-33347eeccdc9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-210fc5af-fb91-4a26-b9e2-33347eeccdc9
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6265e21-a8c9-4a29-83c8-c977716f9bee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6265e21-a8c9-4a29-83c8-c977716f9bee
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6265e21-a8c9-4a29-83c8-c977716f9bee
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-9dfb5927-8935-42be-b248-28a2ca55d2af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dfb5927-8935-42be-b248-28a2ca55d2af
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9dfb5927-8935-42be-b248-28a2ca55d2af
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d17a1b8-30a1-452c-a8e0-5f2570bacecb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d17a1b8-30a1-452c-a8e0-5f2570bacecb
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d17a1b8-30a1-452c-a8e0-5f2570bacecb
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-015496ee-904f-4960-bb57-8f7b94530e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-015496ee-904f-4960-bb57-8f7b94530e6e
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-015496ee-904f-4960-bb57-8f7b94530e6e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-015496ee-904f-4960-bb57-8f7b94530e6e"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-8b61f6d2-950d-4a27-94c5-b1d305fe7e3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b61f6d2-950d-4a27-94c5-b1d305fe7e3e
Content-Type: application/json

--- request body ---
{"handle":"qa-ae042fb4cf6b","password":"****"}

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b61f6d2-950d-4a27-94c5-b1d305fe7e3e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-8b61f6d2-950d-4a27-94c5-b1d305fe7e3e"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-369acea4-f516-4937-8949-5dae5eb854cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-369acea4-f516-4937-8949-5dae5eb854cd
Content-Type: application/json

--- request body ---
{"handle":"qa-d2624ece950d","displayName":"QA d2624ece950d","password":"****","region":"eu"}

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-369acea4-f516-4937-8949-5dae5eb854cd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-369acea4-f516-4937-8949-5dae5eb854cd"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d8b887f-87da-477a-8d47-8b9716259eec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d8b887f-87da-477a-8d47-8b9716259eec
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d8b887f-87da-477a-8d47-8b9716259eec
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6d8b887f-87da-477a-8d47-8b9716259eec"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-651b1859-3206-428b-bc7b-fb25c9580591

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-651b1859-3206-428b-bc7b-fb25c9580591
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-651b1859-3206-428b-bc7b-fb25c9580591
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-651b1859-3206-428b-bc7b-fb25c9580591"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-661eec85-55e9-4758-b247-5af9f22c97c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-661eec85-55e9-4758-b247-5af9f22c97c5
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-661eec85-55e9-4758-b247-5af9f22c97c5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-661eec85-55e9-4758-b247-5af9f22c97c5"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-ae042fb4cf6b
correlation: qa-9b21b50c-473a-494b-a237-119639e4c734

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b21b50c-473a-494b-a237-119639e4c734
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b21b50c-473a-494b-a237-119639e4c734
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-ae042fb4cf6b","correlationId":"qa-9b21b50c-473a-494b-a237-119639e4c734"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-74b4bba2-ae11-4a71-a093-526756980717

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74b4bba2-ae11-4a71-a093-526756980717
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ae042fb4cf6b","subject":"Probe","message":"Hi"}

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74b4bba2-ae11-4a71-a093-526756980717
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-74b4bba2-ae11-4a71-a093-526756980717"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-4128390a-dabc-4b57-9376-34e05f21e3e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4128390a-dabc-4b57-9376-34e05f21e3e0
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4128390a-dabc-4b57-9376-34e05f21e3e0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-4128390a-dabc-4b57-9376-34e05f21e3e0"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5
correlation: qa-b3560f50-c4fb-49c1-9174-9f739d98d000

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3560f50-c4fb-49c1-9174-9f739d98d000
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3560f50-c4fb-49c1-9174-9f739d98d000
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5","correlationId":"qa-b3560f50-c4fb-49c1-9174-9f739d98d000"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5/messages
correlation: qa-fad1d4ba-230f-4f5f-9c07-26cf745acab0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fad1d4ba-230f-4f5f-9c07-26cf745acab0
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fad1d4ba-230f-4f5f-9c07-26cf745acab0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5/messages","correlationId":"qa-fad1d4ba-230f-4f5f-9c07-26cf745acab0"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5/messages
correlation: qa-2891717e-f155-432c-9c89-3620d8c173c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2891717e-f155-432c-9c89-3620d8c173c8
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2891717e-f155-432c-9c89-3620d8c173c8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5/messages","correlationId":"qa-2891717e-f155-432c-9c89-3620d8c173c8"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5/read
correlation: qa-5256f215-1cf8-406a-91c7-9b94fd00931a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5256f215-1cf8-406a-91c7-9b94fd00931a
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5256f215-1cf8-406a-91c7-9b94fd00931a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5/read","correlationId":"qa-5256f215-1cf8-406a-91c7-9b94fd00931a"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5/close
correlation: qa-586a0b74-b760-41dd-ba35-bc0f09820d0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-586a0b74-b760-41dd-ba35-bc0f09820d0f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-586a0b74-b760-41dd-ba35-bc0f09820d0f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_ec5f3593-7407-454e-9453-58a0dfb614b5/close","correlationId":"qa-586a0b74-b760-41dd-ba35-bc0f09820d0f"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-a232d571-146b-4c65-a6dd-2fd5ca0a06e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a232d571-146b-4c65-a6dd-2fd5ca0a06e6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a232d571-146b-4c65-a6dd-2fd5ca0a06e6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-a232d571-146b-4c65-a6dd-2fd5ca0a06e6"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-0a19ee13-d82f-4c03-8172-f37f16a8475c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a19ee13-d82f-4c03-8172-f37f16a8475c
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a19ee13-d82f-4c03-8172-f37f16a8475c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-0a19ee13-d82f-4c03-8172-f37f16a8475c"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7a8535ac-f825-42c4-a454-8509a27babd7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ffcd73f45a904e51b25492d4657416dc
X-Correlation-Id: qa-7a8535ac-f825-42c4-a454-8509a27babd7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a8535ac-f825-42c4-a454-8509a27babd7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-7a8535ac-f825-42c4-a454-8509a27babd7"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-a90473b8-ed01-456f-b48d-2f369cdba826

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90473b8-ed01-456f-b48d-2f369cdba826
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a90473b8-ed01-456f-b48d-2f369cdba826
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-a90473b8-ed01-456f-b48d-2f369cdba826"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9303e64-c7c5-4235-a9ee-eb3dd51dceb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9303e64-c7c5-4235-a9ee-eb3dd51dceb9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b9303e64-c7c5-4235-a9ee-eb3dd51dceb9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b9303e64-c7c5-4235-a9ee-eb3dd51dceb9"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-343f2ef6-c28d-4c82-933d-85ec0a6d96b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-343f2ef6-c28d-4c82-933d-85ec0a6d96b1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-343f2ef6-c28d-4c82-933d-85ec0a6d96b1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-343f2ef6-c28d-4c82-933d-85ec0a6d96b1"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-92e118a6-cd09-46a3-b3e4-f62433f3ddd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92e118a6-cd09-46a3-b3e4-f62433f3ddd6
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92e118a6-cd09-46a3-b3e4-f62433f3ddd6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-92e118a6-cd09-46a3-b3e4-f62433f3ddd6"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-164d6eab-c0b0-4e49-9776-d0cb8386db57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-164d6eab-c0b0-4e49-9776-d0cb8386db57
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-164d6eab-c0b0-4e49-9776-d0cb8386db57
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-164d6eab-c0b0-4e49-9776-d0cb8386db57"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-4758733f-b5a0-441c-949d-3b934dd76d41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4758733f-b5a0-441c-949d-3b934dd76d41
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4758733f-b5a0-441c-949d-3b934dd76d41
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4758733f-b5a0-441c-949d-3b934dd76d41"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a81aa3c-7c9d-4a90-b925-16c079a699a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a81aa3c-7c9d-4a90-b925-16c079a699a5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a81aa3c-7c9d-4a90-b925-16c079a699a5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7a81aa3c-7c9d-4a90-b925-16c079a699a5"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf9139ed-74d4-4aca-aa83-2b9a3e479b9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf9139ed-74d4-4aca-aa83-2b9a3e479b9f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf9139ed-74d4-4aca-aa83-2b9a3e479b9f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bf9139ed-74d4-4aca-aa83-2b9a3e479b9f"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-df278128-3edb-4d1a-ac40-f6013fc84e9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df278128-3edb-4d1a-ac40-f6013fc84e9c
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df278128-3edb-4d1a-ac40-f6013fc84e9c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-df278128-3edb-4d1a-ac40-f6013fc84e9c"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-b47617ab-dd39-4ce7-9951-480796b6ba8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b47617ab-dd39-4ce7-9951-480796b6ba8a
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b47617ab-dd39-4ce7-9951-480796b6ba8a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b47617ab-dd39-4ce7-9951-480796b6ba8a"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-f8c37be0-ddec-4791-bbd3-035a0627d0a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8c37be0-ddec-4791-bbd3-035a0627d0a1
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8c37be0-ddec-4791-bbd3-035a0627d0a1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f8c37be0-ddec-4791-bbd3-035a0627d0a1"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-ff29703b-7aae-429c-b268-24217a50d2b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff29703b-7aae-429c-b268-24217a50d2b5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff29703b-7aae-429c-b268-24217a50d2b5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ff29703b-7aae-429c-b268-24217a50d2b5"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e9b4d6c-0635-4fd7-b52a-cca4407869a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e9b4d6c-0635-4fd7-b52a-cca4407869a9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e9b4d6c-0635-4fd7-b52a-cca4407869a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1e9b4d6c-0635-4fd7-b52a-cca4407869a9"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-c429fcb1-e7af-40d9-bb3b-3100ff1ebe7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c429fcb1-e7af-40d9-bb3b-3100ff1ebe7e
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c429fcb1-e7af-40d9-bb3b-3100ff1ebe7e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c429fcb1-e7af-40d9-bb3b-3100ff1ebe7e"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d1abab4-a363-4043-90ac-7f8d5c2c94e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d1abab4-a363-4043-90ac-7f8d5c2c94e9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d1abab4-a363-4043-90ac-7f8d5c2c94e9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6d1abab4-a363-4043-90ac-7f8d5c2c94e9"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-65d818fd-7702-438b-a9db-725c0eab53a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65d818fd-7702-438b-a9db-725c0eab53a7
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65d818fd-7702-438b-a9db-725c0eab53a7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-65d818fd-7702-438b-a9db-725c0eab53a7"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-3aa300e7-c8b9-4cd7-971b-c06e76d69471

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aa300e7-c8b9-4cd7-971b-c06e76d69471
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3aa300e7-c8b9-4cd7-971b-c06e76d69471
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3aa300e7-c8b9-4cd7-971b-c06e76d69471"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc70c3a2-e8ac-49dc-a76b-c38b5c64e61c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc70c3a2-e8ac-49dc-a76b-c38b5c64e61c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc70c3a2-e8ac-49dc-a76b-c38b5c64e61c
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

{"id":"acc_263c4082-1a7b-4880-a589-30aea4d6dd51","handle":"qa-ae042fb4cf6b","displayName":"QA ae042fb4cf6b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.460641676Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-aa8ce4cd-d0d6-4f60-8df6-971ef201d598

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa8ce4cd-d0d6-4f60-8df6-971ef201d598
Content-Type: application/json

--- request body ---
{"handle":"qa-41ea1b25cc2f","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa8ce4cd-d0d6-4f60-8df6-971ef201d598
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13117d87-e6b9-43e1-9fd5-66178b752bd4"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-02c9a167-9102-4b33-9ae3-df5c62c2be97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02c9a167-9102-4b33-9ae3-df5c62c2be97
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-02c9a167-9102-4b33-9ae3-df5c62c2be97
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
correlation: qa-9ad25132-f380-41c0-a9c9-22a2d25075b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ad25132-f380-41c0-a9c9-22a2d25075b0
Content-Type: application/json

--- request body ---
{"handle":"qa-41ea1b25cc2f","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ad25132-f380-41c0-a9c9-22a2d25075b0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9ad25132-f380-41c0-a9c9-22a2d25075b0"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-024c1c46-ab5b-47a6-9d80-186de67a729a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-024c1c46-ab5b-47a6-9d80-186de67a729a
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-024c1c46-ab5b-47a6-9d80-186de67a729a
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
correlation: qa-ce4088a5-014d-42a3-a267-396af1fc24b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce4088a5-014d-42a3-a267-396af1fc24b6
Content-Type: application/json

--- request body ---
{"handle":"qa-ae042fb4cf6b","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce4088a5-014d-42a3-a267-396af1fc24b6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce4088a5-014d-42a3-a267-396af1fc24b6"}
```
