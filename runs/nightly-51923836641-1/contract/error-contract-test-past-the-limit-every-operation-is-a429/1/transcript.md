# Transcript: Past its rate limit, a token gets a 429 problem from every operation

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#pastTheLimitEveryOperationIsA429` |
| Features | FEAT-RATE-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 102 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-6c836292-c072-4841-96fc-0c49dce9d4f2` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-f7e0eb50-24bb-4ea3-b4aa-7d6eb809d000` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-7ed34f97-2ab2-46b9-9447-3d257a824025` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-af825a44-fe2d-482a-a277-441dfbec46cf` |
| 5 | `GET /v1/accounts/me` | 200 | 10 | `qa-ccfca41c-102d-41d7-b56f-4ab2514da816` |
| 6 | `GET /v1/accounts/me` | 200 | 19 | `qa-92e61d1f-607c-4de0-9de8-ec75a104d1de` |
| 7 | `GET /v1/accounts/me` | 200 | 14 | `qa-f7548929-7d85-4810-a1e3-f07c40591197` |
| 8 | `GET /v1/accounts/me` | 200 | 14 | `qa-a1ce0dc4-4b0f-4bf8-a7f0-10fb86478e13` |
| 9 | `GET /v1/accounts/me` | 200 | 24 | `qa-01b581f6-57c8-4ab4-b87a-2ed2c782a1c3` |
| 10 | `GET /v1/accounts/me` | 200 | 14 | `qa-19362757-9ce4-4bf0-b738-49877772c257` |
| 11 | `GET /v1/accounts/me` | 200 | 13 | `qa-3f9fc4a2-dcec-4446-b831-bb7ee370203d` |
| 12 | `GET /v1/accounts/me` | 200 | 33 | `qa-b920491d-a75b-4486-9613-31d7710a7d10` |
| 13 | `GET /v1/accounts/me` | 200 | 21 | `qa-046490de-b16e-4cda-af42-e76c95c11a3f` |
| 14 | `GET /v1/accounts/me` | 200 | 11 | `qa-f4376ca5-eef5-401a-83e3-c728049feb21` |
| 15 | `GET /v1/accounts/me` | 200 | 24 | `qa-979df83f-7620-44da-bceb-a6bcf4b36fa3` |
| 16 | `GET /v1/accounts/me` | 200 | 9 | `qa-ac9c6b42-29e3-4d38-9de9-fd9f30162293` |
| 17 | `GET /v1/accounts/me` | 200 | 14 | `qa-236cbd3b-7b5f-499a-8db4-07177fd94c7b` |
| 18 | `GET /v1/accounts/me` | 200 | 20 | `qa-5b551d34-2cd0-4356-89f0-86e6905fc5bc` |
| 19 | `GET /v1/accounts/me` | 200 | 19 | `qa-7e19a865-29aa-4cf2-992d-c8a17cdbb345` |
| 20 | `GET /v1/accounts/me` | 200 | 21 | `qa-87ca2808-42e6-4268-8c04-4a5035e576b8` |
| 21 | `GET /v1/accounts/me` | 200 | 10 | `qa-c1777e39-20a4-4145-8231-03d0d0bf3449` |
| 22 | `GET /v1/accounts/me` | 200 | 14 | `qa-8b9d1b29-5b7f-4ae0-a562-ed65130c9bb0` |
| 23 | `GET /v1/accounts/me` | 200 | 18 | `qa-16a483cd-0b2f-4b90-936b-da39fb870f8e` |
| 24 | `GET /v1/accounts/me` | 200 | 14 | `qa-f3eac7b6-fe56-4e95-bf1f-45c4fff38590` |
| 25 | `GET /v1/accounts/me` | 200 | 17 | `qa-783dd023-85ff-43b1-a017-23d937336ee1` |
| 26 | `GET /v1/accounts/me` | 200 | 13 | `qa-29f08665-3d15-4e41-b448-719dc92fc5d3` |
| 27 | `GET /v1/accounts/me` | 200 | 16 | `qa-f2952017-1f08-430d-bb77-fa9291d5584c` |
| 28 | `GET /v1/accounts/me` | 200 | 14 | `qa-7213fa96-4b44-4916-9ccd-d227ac88787c` |
| 29 | `GET /v1/accounts/me` | 200 | 27 | `qa-d7cb1dc8-91c2-40e0-971b-1b14837b8a7e` |
| 30 | `GET /v1/accounts/me` | 200 | 28 | `qa-7a4a71d7-deb8-4182-9ece-293fd5574f70` |
| 31 | `GET /v1/accounts/me` | 200 | 21 | `qa-8be57dd7-4da9-4368-b2d6-4c0880396efb` |
| 32 | `GET /v1/accounts/me` | 200 | 20 | `qa-6ae19dd4-9ab9-4318-bab5-0aa51dea27dc` |
| 33 | `GET /v1/accounts/me` | 200 | 16 | `qa-ddd01ae8-834e-43f7-aeec-2048bc23cb5a` |
| 34 | `GET /v1/accounts/me` | 200 | 19 | `qa-d7a01e20-005d-4b27-abd4-7d63430e08ce` |
| 35 | `GET /v1/accounts/me` | 200 | 21 | `qa-e936ef94-bc46-4d5e-8cb2-fdb8cf3efed7` |
| 36 | `GET /v1/accounts/me` | 200 | 5 | `qa-637a6a4e-b644-459b-87c4-8b6b344b16cc` |
| 37 | `GET /v1/accounts/me` | 200 | 18 | `qa-a50ca5aa-a1cf-4e97-899a-f6c7f3b52ac3` |
| 38 | `GET /v1/accounts/me` | 200 | 10 | `qa-551f21cf-d56d-42e3-b42a-f976a4f7275b` |
| 39 | `GET /v1/accounts/me` | 200 | 6 | `qa-2c1ba1fa-572b-42b7-b452-6062e964370f` |
| 40 | `GET /v1/accounts/me` | 200 | 22 | `qa-fc0afc87-d362-42a5-b7f2-43ec611c8787` |
| 41 | `GET /v1/accounts/me` | 200 | 9 | `qa-29ffcd19-e59d-4f70-a48d-feebbc61ed00` |
| 42 | `GET /v1/accounts/me` | 200 | 8 | `qa-23bdd14f-e294-4bb2-bb47-358e49760d5a` |
| 43 | `GET /v1/accounts/me` | 200 | 8 | `qa-12ff4a91-2c03-4751-b9e3-fc7621e12262` |
| 44 | `GET /v1/accounts/me` | 200 | 21 | `qa-01e50525-fb0e-444c-92a0-c1786064cca8` |
| 45 | `GET /v1/accounts/me` | 200 | 21 | `qa-02b3fea6-3ac9-420d-a11c-54d1e8d3ac93` |
| 46 | `GET /v1/accounts/me` | 200 | 7 | `qa-0f00fae6-0fe3-48e0-8776-79ec5177b979` |
| 47 | `GET /v1/accounts/me` | 200 | 6 | `qa-2c799900-d5cf-4e19-b512-e9075438ae58` |
| 48 | `GET /v1/accounts/me` | 200 | 9 | `qa-bd4fc84c-fda4-4750-8c69-fafbcf8fbbdb` |
| 49 | `GET /v1/accounts/me` | 200 | 8 | `qa-5ba69c5e-89c5-40ec-a0ba-dd7070f8dad6` |
| 50 | `GET /v1/accounts/me` | 200 | 6 | `qa-0bd5e699-7347-40c1-8d7c-2b4dee8e1a2d` |
| 51 | `GET /v1/accounts/me` | 200 | 11 | `qa-208a53a1-c78d-4183-9d90-0e5e1d3c261b` |
| 52 | `GET /v1/accounts/me` | 200 | 7 | `qa-9e068424-555c-421b-854e-01eb5ee5fe30` |
| 53 | `GET /v1/accounts/me` | 200 | 10 | `qa-1d1af323-2317-4e37-bd37-55e1e639e01d` |
| 54 | `GET /v1/accounts/me` | 200 | 8 | `qa-7855e007-e08f-4b1f-b68e-bfc82b43ee20` |
| 55 | `GET /v1/accounts/me` | 200 | 10 | `qa-c6f11dc8-dfe1-4ccc-8563-52a7b9067deb` |
| 56 | `GET /v1/accounts/me` | 200 | 14 | `qa-f5ff3766-1022-40e8-8a52-5bcb77f8ef78` |
| 57 | `GET /v1/accounts/me` | 200 | 14 | `qa-829ecbd5-d275-466a-99a6-8e03d9b38a1f` |
| 58 | `GET /v1/accounts/me` | 200 | 7 | `qa-62db5513-c92b-41dc-bd9c-477d7da0293c` |
| 59 | `GET /v1/accounts/me` | 200 | 36 | `qa-31144b47-68fd-449d-8398-1d5b752a1d03` |
| 60 | `GET /v1/accounts/me` | 200 | 5 | `qa-8eacc178-ce51-4fd2-8ab1-b1d34ec08356` |
| 61 | `GET /v1/accounts/me` | 200 | 10 | `qa-254b4d48-82c0-4947-ac3b-e9098d659de8` |
| 62 | `GET /v1/accounts/me` | 200 | 21 | `qa-fa161864-6659-45ac-8079-44e3462f3915` |
| 63 | `GET /v1/accounts/me` | 200 | 10 | `qa-e08535c0-95c7-4192-baec-b261868d9cbe` |
| 64 | `GET /v1/accounts/me` | 429 | 4 | `qa-94dc2c34-332c-47e9-9430-308fe6fa4563` |
| 65 | `POST /v1/auth/token` | 429 | 8 | `qa-ee6bd874-8e44-4259-b5a1-5113b5c70b61` |
| 66 | `POST /v1/accounts` | 429 | 8 | `qa-2b5522ad-799a-4a2c-9f1e-b6a6097082a3` |
| 67 | `GET /v1/accounts/me` | 429 | 10 | `qa-14f8ce58-ca41-4722-b8af-8f17aa4460b0` |
| 68 | `PATCH /v1/accounts/me` | 429 | 4 | `qa-da61aedf-fb34-4611-9433-da8c09ba6b63` |
| 69 | `DELETE /v1/accounts/me` | 429 | 6 | `qa-00c1553e-abb7-48b1-891d-cafb1d6f1ae5` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 3 | `qa-3769f07b-374a-4c5e-92d6-a48361600713` |
| 71 | `POST /v1/conversations` | 429 | 10 | `qa-84c6efe8-e2df-415c-8a7b-8a7a4bd429f8` |
| 72 | `GET /v1/conversations` | 429 | 16 | `qa-daf5bfbe-dd74-419a-865d-f7dfd7585f3a` |
| 73 | `GET /v1/conversations/{id}` | 429 | 11 | `qa-7e51adf0-5874-48d5-b5da-c190462ed428` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-1af5f0db-08c7-48a6-b5c6-1175f35d615c` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 3 | `qa-04ab490f-6209-45db-a2fa-cfe0bcf90851` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-4f532106-a67b-49d5-b1f0-7196daed10eb` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-3072bfca-f5f2-48ed-8b2b-9fb842d4e9b0` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-9fa2456d-e0af-4abf-90d2-4f9e2627f582` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-a8de3768-0bfa-46a3-ac9a-13e4e58a6255` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-c26a36c7-d393-4e05-a8cc-1a40f5c75b54` |
| 81 | `GET /v1/admin/stats` | 429 | 6 | `qa-0a2c9462-2781-4590-9f96-b765d88716bd` |
| 82 | `GET /v1/accounts/me` | 429 | 5 | `qa-135e6f63-1a1c-4bb9-85f4-d736ca739aa2` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-ca0fdba4-6a09-47a9-a26e-aad62189d39b` |
| 84 | `GET /v1/accounts/me` | 429 | 4 | `qa-b39e5033-9438-4181-bb1c-a13e23e19d8a` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-3dbaa8db-2d13-43ef-9ece-565dc9f6f864` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-3a27db7a-4792-46a1-9445-58c49ef32ada` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-e8f4c0e1-dfbd-4ca8-9b9b-3e70af12d7e1` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-23917fe9-d93a-4cf3-bd4d-f078bd4bf056` |
| 89 | `GET /v1/accounts/me` | 429 | 4 | `qa-dc227b78-2fdc-4ca0-afc9-54d29fe85256` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-dc9b361a-31c1-4b41-a47c-34f6d62c7e12` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-8d199a96-bccd-4778-8a6f-d662e60bdb7f` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-edd500be-f856-417a-8b3b-410d6203b65a` |
| 93 | `GET /v1/accounts/me` | 429 | 3 | `qa-d8d9f009-1600-4cfa-ac7c-1641977d6e7f` |
| 94 | `GET /v1/accounts/me` | 429 | 4 | `qa-e29eec28-2ac1-4560-8c59-cfd9e6b27cc6` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-5cc6059c-5457-4811-97da-1b4e3fa697a9` |
| 96 | `GET /v1/accounts/me` | 429 | 4 | `qa-23ed6c31-d35e-48a5-baed-594b55a42cb4` |
| 97 | `GET /v1/accounts/me` | 200 | 5 | `qa-39df1c85-e895-4119-95f8-b4ec6eebf2df` |
| 98 | `POST /v1/auth/token` | 200 | 8 | `qa-133cc18c-5281-4029-9c99-e22dbc4b23fd` |
| 99 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-9d9874c9-6fd0-42a3-a404-f41cc5bfa61a` |
| 100 | `POST /v1/auth/token` | 401 | 3 | `qa-21eb1341-da17-4e3c-a7e3-24b13fb21e17` |
| 101 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-05a57872-8a85-45ba-b8d3-81fd5d0e2b51` |
| 102 | `POST /v1/auth/token` | 401 | 3 | `qa-e578b79a-7dd2-40a8-933f-bdfd858e08a4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6c836292-c072-4841-96fc-0c49dce9d4f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c836292-c072-4841-96fc-0c49dce9d4f2
Content-Type: application/json

--- request body ---
{"handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c836292-c072-4841-96fc-0c49dce9d4f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Location: /v1/accounts/qa-6b2e4cfbf067
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f7e0eb50-24bb-4ea3-b4aa-7d6eb809d000

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7e0eb50-24bb-4ea3-b4aa-7d6eb809d000
Content-Type: application/json

--- request body ---
{"handle":"qa-1cb8821cc118","displayName":"QA 1cb8821cc118","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7e0eb50-24bb-4ea3-b4aa-7d6eb809d000
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Location: /v1/accounts/qa-1cb8821cc118
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d14b38a3-b273-48a7-9369-bf07a4e6f92e","handle":"qa-1cb8821cc118","displayName":"QA 1cb8821cc118","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.335468846Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7ed34f97-2ab2-46b9-9447-3d257a824025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ed34f97-2ab2-46b9-9447-3d257a824025
Content-Type: application/json

--- request body ---
{"handle":"qa-6b2e4cfbf067","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ed34f97-2ab2-46b9-9447-3d257a824025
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf9f0639-872e-4543-80aa-3b3634e77746"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-af825a44-fe2d-482a-a277-441dfbec46cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af825a44-fe2d-482a-a277-441dfbec46cf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1cb8821cc118","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-af825a44-fe2d-482a-a277-441dfbec46cf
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
Location: /v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870","subject":"Error contract","status":"open","region":"eu","participants":["qa-6b2e4cfbf067","qa-1cb8821cc118"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.426482150Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-ccfca41c-102d-41d7-b56f-4ab2514da816

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccfca41c-102d-41d7-b56f-4ab2514da816
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccfca41c-102d-41d7-b56f-4ab2514da816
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-92e61d1f-607c-4de0-9de8-ec75a104d1de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92e61d1f-607c-4de0-9de8-ec75a104d1de
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-92e61d1f-607c-4de0-9de8-ec75a104d1de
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-f7548929-7d85-4810-a1e3-f07c40591197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7548929-7d85-4810-a1e3-f07c40591197
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7548929-7d85-4810-a1e3-f07c40591197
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1ce0dc4-4b0f-4bf8-a7f0-10fb86478e13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1ce0dc4-4b0f-4bf8-a7f0-10fb86478e13
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1ce0dc4-4b0f-4bf8-a7f0-10fb86478e13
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-01b581f6-57c8-4ab4-b87a-2ed2c782a1c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01b581f6-57c8-4ab4-b87a-2ed2c782a1c3
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-01b581f6-57c8-4ab4-b87a-2ed2c782a1c3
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-19362757-9ce4-4bf0-b738-49877772c257

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19362757-9ce4-4bf0-b738-49877772c257
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-19362757-9ce4-4bf0-b738-49877772c257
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f9fc4a2-dcec-4446-b831-bb7ee370203d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f9fc4a2-dcec-4446-b831-bb7ee370203d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f9fc4a2-dcec-4446-b831-bb7ee370203d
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-b920491d-a75b-4486-9613-31d7710a7d10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b920491d-a75b-4486-9613-31d7710a7d10
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-b920491d-a75b-4486-9613-31d7710a7d10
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-046490de-b16e-4cda-af42-e76c95c11a3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-046490de-b16e-4cda-af42-e76c95c11a3f
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-046490de-b16e-4cda-af42-e76c95c11a3f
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4376ca5-eef5-401a-83e3-c728049feb21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4376ca5-eef5-401a-83e3-c728049feb21
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4376ca5-eef5-401a-83e3-c728049feb21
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-979df83f-7620-44da-bceb-a6bcf4b36fa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-979df83f-7620-44da-bceb-a6bcf4b36fa3
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-979df83f-7620-44da-bceb-a6bcf4b36fa3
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac9c6b42-29e3-4d38-9de9-fd9f30162293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac9c6b42-29e3-4d38-9de9-fd9f30162293
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac9c6b42-29e3-4d38-9de9-fd9f30162293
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-236cbd3b-7b5f-499a-8db4-07177fd94c7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-236cbd3b-7b5f-499a-8db4-07177fd94c7b
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-236cbd3b-7b5f-499a-8db4-07177fd94c7b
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b551d34-2cd0-4356-89f0-86e6905fc5bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b551d34-2cd0-4356-89f0-86e6905fc5bc
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b551d34-2cd0-4356-89f0-86e6905fc5bc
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e19a865-29aa-4cf2-992d-c8a17cdbb345

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e19a865-29aa-4cf2-992d-c8a17cdbb345
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e19a865-29aa-4cf2-992d-c8a17cdbb345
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-87ca2808-42e6-4268-8c04-4a5035e576b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87ca2808-42e6-4268-8c04-4a5035e576b8
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-87ca2808-42e6-4268-8c04-4a5035e576b8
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1777e39-20a4-4145-8231-03d0d0bf3449

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1777e39-20a4-4145-8231-03d0d0bf3449
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1777e39-20a4-4145-8231-03d0d0bf3449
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b9d1b29-5b7f-4ae0-a562-ed65130c9bb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b9d1b29-5b7f-4ae0-a562-ed65130c9bb0
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b9d1b29-5b7f-4ae0-a562-ed65130c9bb0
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-16a483cd-0b2f-4b90-936b-da39fb870f8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16a483cd-0b2f-4b90-936b-da39fb870f8e
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-16a483cd-0b2f-4b90-936b-da39fb870f8e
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3eac7b6-fe56-4e95-bf1f-45c4fff38590

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3eac7b6-fe56-4e95-bf1f-45c4fff38590
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3eac7b6-fe56-4e95-bf1f-45c4fff38590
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-783dd023-85ff-43b1-a017-23d937336ee1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-783dd023-85ff-43b1-a017-23d937336ee1
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-783dd023-85ff-43b1-a017-23d937336ee1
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-29f08665-3d15-4e41-b448-719dc92fc5d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29f08665-3d15-4e41-b448-719dc92fc5d3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-29f08665-3d15-4e41-b448-719dc92fc5d3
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-f2952017-1f08-430d-bb77-fa9291d5584c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2952017-1f08-430d-bb77-fa9291d5584c
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2952017-1f08-430d-bb77-fa9291d5584c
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-7213fa96-4b44-4916-9ccd-d227ac88787c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7213fa96-4b44-4916-9ccd-d227ac88787c
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7213fa96-4b44-4916-9ccd-d227ac88787c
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7cb1dc8-91c2-40e0-971b-1b14837b8a7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7cb1dc8-91c2-40e0-971b-1b14837b8a7e
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7cb1dc8-91c2-40e0-971b-1b14837b8a7e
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a4a71d7-deb8-4182-9ece-293fd5574f70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a4a71d7-deb8-4182-9ece-293fd5574f70
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a4a71d7-deb8-4182-9ece-293fd5574f70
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-8be57dd7-4da9-4368-b2d6-4c0880396efb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8be57dd7-4da9-4368-b2d6-4c0880396efb
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-8be57dd7-4da9-4368-b2d6-4c0880396efb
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ae19dd4-9ab9-4318-bab5-0aa51dea27dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ae19dd4-9ab9-4318-bab5-0aa51dea27dc
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ae19dd4-9ab9-4318-bab5-0aa51dea27dc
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-ddd01ae8-834e-43f7-aeec-2048bc23cb5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddd01ae8-834e-43f7-aeec-2048bc23cb5a
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddd01ae8-834e-43f7-aeec-2048bc23cb5a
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7a01e20-005d-4b27-abd4-7d63430e08ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7a01e20-005d-4b27-abd4-7d63430e08ce
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7a01e20-005d-4b27-abd4-7d63430e08ce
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-e936ef94-bc46-4d5e-8cb2-fdb8cf3efed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e936ef94-bc46-4d5e-8cb2-fdb8cf3efed7
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e936ef94-bc46-4d5e-8cb2-fdb8cf3efed7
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-637a6a4e-b644-459b-87c4-8b6b344b16cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-637a6a4e-b644-459b-87c4-8b6b344b16cc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-637a6a4e-b644-459b-87c4-8b6b344b16cc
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-a50ca5aa-a1cf-4e97-899a-f6c7f3b52ac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a50ca5aa-a1cf-4e97-899a-f6c7f3b52ac3
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a50ca5aa-a1cf-4e97-899a-f6c7f3b52ac3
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-551f21cf-d56d-42e3-b42a-f976a4f7275b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-551f21cf-d56d-42e3-b42a-f976a4f7275b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-551f21cf-d56d-42e3-b42a-f976a4f7275b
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c1ba1fa-572b-42b7-b452-6062e964370f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c1ba1fa-572b-42b7-b452-6062e964370f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c1ba1fa-572b-42b7-b452-6062e964370f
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc0afc87-d362-42a5-b7f2-43ec611c8787

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc0afc87-d362-42a5-b7f2-43ec611c8787
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc0afc87-d362-42a5-b7f2-43ec611c8787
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-29ffcd19-e59d-4f70-a48d-feebbc61ed00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29ffcd19-e59d-4f70-a48d-feebbc61ed00
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-29ffcd19-e59d-4f70-a48d-feebbc61ed00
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-23bdd14f-e294-4bb2-bb47-358e49760d5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23bdd14f-e294-4bb2-bb47-358e49760d5a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-23bdd14f-e294-4bb2-bb47-358e49760d5a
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-12ff4a91-2c03-4751-b9e3-fc7621e12262

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12ff4a91-2c03-4751-b9e3-fc7621e12262
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-12ff4a91-2c03-4751-b9e3-fc7621e12262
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-01e50525-fb0e-444c-92a0-c1786064cca8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01e50525-fb0e-444c-92a0-c1786064cca8
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-01e50525-fb0e-444c-92a0-c1786064cca8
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-02b3fea6-3ac9-420d-a11c-54d1e8d3ac93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b3fea6-3ac9-420d-a11c-54d1e8d3ac93
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-02b3fea6-3ac9-420d-a11c-54d1e8d3ac93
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f00fae6-0fe3-48e0-8776-79ec5177b979

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f00fae6-0fe3-48e0-8776-79ec5177b979
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f00fae6-0fe3-48e0-8776-79ec5177b979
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c799900-d5cf-4e19-b512-e9075438ae58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c799900-d5cf-4e19-b512-e9075438ae58
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c799900-d5cf-4e19-b512-e9075438ae58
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd4fc84c-fda4-4750-8c69-fafbcf8fbbdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd4fc84c-fda4-4750-8c69-fafbcf8fbbdb
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd4fc84c-fda4-4750-8c69-fafbcf8fbbdb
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ba69c5e-89c5-40ec-a0ba-dd7070f8dad6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ba69c5e-89c5-40ec-a0ba-dd7070f8dad6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ba69c5e-89c5-40ec-a0ba-dd7070f8dad6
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-0bd5e699-7347-40c1-8d7c-2b4dee8e1a2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bd5e699-7347-40c1-8d7c-2b4dee8e1a2d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bd5e699-7347-40c1-8d7c-2b4dee8e1a2d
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-208a53a1-c78d-4183-9d90-0e5e1d3c261b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-208a53a1-c78d-4183-9d90-0e5e1d3c261b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-208a53a1-c78d-4183-9d90-0e5e1d3c261b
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e068424-555c-421b-854e-01eb5ee5fe30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e068424-555c-421b-854e-01eb5ee5fe30
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e068424-555c-421b-854e-01eb5ee5fe30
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d1af323-2317-4e37-bd37-55e1e639e01d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d1af323-2317-4e37-bd37-55e1e639e01d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d1af323-2317-4e37-bd37-55e1e639e01d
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-7855e007-e08f-4b1f-b68e-bfc82b43ee20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7855e007-e08f-4b1f-b68e-bfc82b43ee20
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7855e007-e08f-4b1f-b68e-bfc82b43ee20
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6f11dc8-dfe1-4ccc-8563-52a7b9067deb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6f11dc8-dfe1-4ccc-8563-52a7b9067deb
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6f11dc8-dfe1-4ccc-8563-52a7b9067deb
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5ff3766-1022-40e8-8a52-5bcb77f8ef78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5ff3766-1022-40e8-8a52-5bcb77f8ef78
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5ff3766-1022-40e8-8a52-5bcb77f8ef78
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-829ecbd5-d275-466a-99a6-8e03d9b38a1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-829ecbd5-d275-466a-99a6-8e03d9b38a1f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-829ecbd5-d275-466a-99a6-8e03d9b38a1f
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-62db5513-c92b-41dc-bd9c-477d7da0293c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62db5513-c92b-41dc-bd9c-477d7da0293c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-62db5513-c92b-41dc-bd9c-477d7da0293c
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-31144b47-68fd-449d-8398-1d5b752a1d03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31144b47-68fd-449d-8398-1d5b752a1d03
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-31144b47-68fd-449d-8398-1d5b752a1d03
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-8eacc178-ce51-4fd2-8ab1-b1d34ec08356

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eacc178-ce51-4fd2-8ab1-b1d34ec08356
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-8eacc178-ce51-4fd2-8ab1-b1d34ec08356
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-254b4d48-82c0-4947-ac3b-e9098d659de8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-254b4d48-82c0-4947-ac3b-e9098d659de8
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-254b4d48-82c0-4947-ac3b-e9098d659de8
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa161864-6659-45ac-8079-44e3462f3915

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa161864-6659-45ac-8079-44e3462f3915
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa161864-6659-45ac-8079-44e3462f3915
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-e08535c0-95c7-4192-baec-b261868d9cbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e08535c0-95c7-4192-baec-b261868d9cbe
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e08535c0-95c7-4192-baec-b261868d9cbe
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-94dc2c34-332c-47e9-9430-308fe6fa4563

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94dc2c34-332c-47e9-9430-308fe6fa4563
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94dc2c34-332c-47e9-9430-308fe6fa4563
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-94dc2c34-332c-47e9-9430-308fe6fa4563"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-ee6bd874-8e44-4259-b5a1-5113b5c70b61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee6bd874-8e44-4259-b5a1-5113b5c70b61
Content-Type: application/json

--- request body ---
{"handle":"qa-6b2e4cfbf067","password":"****"}

--- response: 429 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ee6bd874-8e44-4259-b5a1-5113b5c70b61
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-ee6bd874-8e44-4259-b5a1-5113b5c70b61"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-2b5522ad-799a-4a2c-9f1e-b6a6097082a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b5522ad-799a-4a2c-9f1e-b6a6097082a3
Content-Type: application/json

--- request body ---
{"handle":"qa-9bf1aedf3d85","displayName":"QA 9bf1aedf3d85","password":"****","region":"eu"}

--- response: 429 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b5522ad-799a-4a2c-9f1e-b6a6097082a3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-2b5522ad-799a-4a2c-9f1e-b6a6097082a3"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-14f8ce58-ca41-4722-b8af-8f17aa4460b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14f8ce58-ca41-4722-b8af-8f17aa4460b0
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14f8ce58-ca41-4722-b8af-8f17aa4460b0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-14f8ce58-ca41-4722-b8af-8f17aa4460b0"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-da61aedf-fb34-4611-9433-da8c09ba6b63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da61aedf-fb34-4611-9433-da8c09ba6b63
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da61aedf-fb34-4611-9433-da8c09ba6b63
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-da61aedf-fb34-4611-9433-da8c09ba6b63"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00c1553e-abb7-48b1-891d-cafb1d6f1ae5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00c1553e-abb7-48b1-891d-cafb1d6f1ae5
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00c1553e-abb7-48b1-891d-cafb1d6f1ae5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-00c1553e-abb7-48b1-891d-cafb1d6f1ae5"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-6b2e4cfbf067
correlation: qa-3769f07b-374a-4c5e-92d6-a48361600713

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3769f07b-374a-4c5e-92d6-a48361600713
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3769f07b-374a-4c5e-92d6-a48361600713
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-6b2e4cfbf067","correlationId":"qa-3769f07b-374a-4c5e-92d6-a48361600713"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-84c6efe8-e2df-415c-8a7b-8a7a4bd429f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84c6efe8-e2df-415c-8a7b-8a7a4bd429f8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6b2e4cfbf067","subject":"Probe","message":"Hi"}

--- response: 429 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84c6efe8-e2df-415c-8a7b-8a7a4bd429f8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-84c6efe8-e2df-415c-8a7b-8a7a4bd429f8"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-daf5bfbe-dd74-419a-865d-f7dfd7585f3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daf5bfbe-dd74-419a-865d-f7dfd7585f3a
Content-Type: application/json

--- response: 429 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-daf5bfbe-dd74-419a-865d-f7dfd7585f3a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-daf5bfbe-dd74-419a-865d-f7dfd7585f3a"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870
correlation: qa-7e51adf0-5874-48d5-b5da-c190462ed428

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e51adf0-5874-48d5-b5da-c190462ed428
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e51adf0-5874-48d5-b5da-c190462ed428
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870","correlationId":"qa-7e51adf0-5874-48d5-b5da-c190462ed428"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870/messages
correlation: qa-1af5f0db-08c7-48a6-b5c6-1175f35d615c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1af5f0db-08c7-48a6-b5c6-1175f35d615c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1af5f0db-08c7-48a6-b5c6-1175f35d615c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870/messages","correlationId":"qa-1af5f0db-08c7-48a6-b5c6-1175f35d615c"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870/messages
correlation: qa-04ab490f-6209-45db-a2fa-cfe0bcf90851

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04ab490f-6209-45db-a2fa-cfe0bcf90851
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04ab490f-6209-45db-a2fa-cfe0bcf90851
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870/messages","correlationId":"qa-04ab490f-6209-45db-a2fa-cfe0bcf90851"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870/read
correlation: qa-4f532106-a67b-49d5-b1f0-7196daed10eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f532106-a67b-49d5-b1f0-7196daed10eb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f532106-a67b-49d5-b1f0-7196daed10eb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870/read","correlationId":"qa-4f532106-a67b-49d5-b1f0-7196daed10eb"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870/close
correlation: qa-3072bfca-f5f2-48ed-8b2b-9fb842d4e9b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3072bfca-f5f2-48ed-8b2b-9fb842d4e9b0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3072bfca-f5f2-48ed-8b2b-9fb842d4e9b0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_5f1021b0-07de-4414-beb2-00bdbe8e5870/close","correlationId":"qa-3072bfca-f5f2-48ed-8b2b-9fb842d4e9b0"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-9fa2456d-e0af-4abf-90d2-4f9e2627f582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fa2456d-e0af-4abf-90d2-4f9e2627f582
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9fa2456d-e0af-4abf-90d2-4f9e2627f582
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-9fa2456d-e0af-4abf-90d2-4f9e2627f582"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a8de3768-0bfa-46a3-ac9a-13e4e58a6255

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8de3768-0bfa-46a3-ac9a-13e4e58a6255
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8de3768-0bfa-46a3-ac9a-13e4e58a6255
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-a8de3768-0bfa-46a3-ac9a-13e4e58a6255"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c26a36c7-d393-4e05-a8cc-1a40f5c75b54

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e29e6bca46834acf8eb47256f64de5c8
X-Correlation-Id: qa-c26a36c7-d393-4e05-a8cc-1a40f5c75b54
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c26a36c7-d393-4e05-a8cc-1a40f5c75b54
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-c26a36c7-d393-4e05-a8cc-1a40f5c75b54"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-0a2c9462-2781-4590-9f96-b765d88716bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a2c9462-2781-4590-9f96-b765d88716bd
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a2c9462-2781-4590-9f96-b765d88716bd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-0a2c9462-2781-4590-9f96-b765d88716bd"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-135e6f63-1a1c-4bb9-85f4-d736ca739aa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-135e6f63-1a1c-4bb9-85f4-d736ca739aa2
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-135e6f63-1a1c-4bb9-85f4-d736ca739aa2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-135e6f63-1a1c-4bb9-85f4-d736ca739aa2"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca0fdba4-6a09-47a9-a26e-aad62189d39b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca0fdba4-6a09-47a9-a26e-aad62189d39b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca0fdba4-6a09-47a9-a26e-aad62189d39b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ca0fdba4-6a09-47a9-a26e-aad62189d39b"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-b39e5033-9438-4181-bb1c-a13e23e19d8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b39e5033-9438-4181-bb1c-a13e23e19d8a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b39e5033-9438-4181-bb1c-a13e23e19d8a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b39e5033-9438-4181-bb1c-a13e23e19d8a"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-3dbaa8db-2d13-43ef-9ece-565dc9f6f864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dbaa8db-2d13-43ef-9ece-565dc9f6f864
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3dbaa8db-2d13-43ef-9ece-565dc9f6f864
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3dbaa8db-2d13-43ef-9ece-565dc9f6f864"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a27db7a-4792-46a1-9445-58c49ef32ada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a27db7a-4792-46a1-9445-58c49ef32ada
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a27db7a-4792-46a1-9445-58c49ef32ada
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3a27db7a-4792-46a1-9445-58c49ef32ada"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-e8f4c0e1-dfbd-4ca8-9b9b-3e70af12d7e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8f4c0e1-dfbd-4ca8-9b9b-3e70af12d7e1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8f4c0e1-dfbd-4ca8-9b9b-3e70af12d7e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e8f4c0e1-dfbd-4ca8-9b9b-3e70af12d7e1"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-23917fe9-d93a-4cf3-bd4d-f078bd4bf056

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23917fe9-d93a-4cf3-bd4d-f078bd4bf056
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23917fe9-d93a-4cf3-bd4d-f078bd4bf056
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-23917fe9-d93a-4cf3-bd4d-f078bd4bf056"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc227b78-2fdc-4ca0-afc9-54d29fe85256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc227b78-2fdc-4ca0-afc9-54d29fe85256
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc227b78-2fdc-4ca0-afc9-54d29fe85256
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dc227b78-2fdc-4ca0-afc9-54d29fe85256"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc9b361a-31c1-4b41-a47c-34f6d62c7e12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc9b361a-31c1-4b41-a47c-34f6d62c7e12
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc9b361a-31c1-4b41-a47c-34f6d62c7e12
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dc9b361a-31c1-4b41-a47c-34f6d62c7e12"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d199a96-bccd-4778-8a6f-d662e60bdb7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d199a96-bccd-4778-8a6f-d662e60bdb7f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d199a96-bccd-4778-8a6f-d662e60bdb7f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8d199a96-bccd-4778-8a6f-d662e60bdb7f"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-edd500be-f856-417a-8b3b-410d6203b65a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edd500be-f856-417a-8b3b-410d6203b65a
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edd500be-f856-417a-8b3b-410d6203b65a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-edd500be-f856-417a-8b3b-410d6203b65a"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-d8d9f009-1600-4cfa-ac7c-1641977d6e7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8d9f009-1600-4cfa-ac7c-1641977d6e7f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8d9f009-1600-4cfa-ac7c-1641977d6e7f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d8d9f009-1600-4cfa-ac7c-1641977d6e7f"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-e29eec28-2ac1-4560-8c59-cfd9e6b27cc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e29eec28-2ac1-4560-8c59-cfd9e6b27cc6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e29eec28-2ac1-4560-8c59-cfd9e6b27cc6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e29eec28-2ac1-4560-8c59-cfd9e6b27cc6"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-5cc6059c-5457-4811-97da-1b4e3fa697a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cc6059c-5457-4811-97da-1b4e3fa697a9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5cc6059c-5457-4811-97da-1b4e3fa697a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5cc6059c-5457-4811-97da-1b4e3fa697a9"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-23ed6c31-d35e-48a5-baed-594b55a42cb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23ed6c31-d35e-48a5-baed-594b55a42cb4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23ed6c31-d35e-48a5-baed-594b55a42cb4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-23ed6c31-d35e-48a5-baed-594b55a42cb4"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-39df1c85-e895-4119-95f8-b4ec6eebf2df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39df1c85-e895-4119-95f8-b4ec6eebf2df
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-39df1c85-e895-4119-95f8-b4ec6eebf2df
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

{"id":"acc_cf9f0639-872e-4543-80aa-3b3634e77746","handle":"qa-6b2e4cfbf067","displayName":"QA 6b2e4cfbf067","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.297944950Z"}
```

## 98. POST /v1/auth/token

```text
#98 POST http://localhost:7070/v1/auth/token
correlation: qa-133cc18c-5281-4029-9c99-e22dbc4b23fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-133cc18c-5281-4029-9c99-e22dbc4b23fd
Content-Type: application/json

--- request body ---
{"handle":"qa-1cb8821cc118","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:48:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-133cc18c-5281-4029-9c99-e22dbc4b23fd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d14b38a3-b273-48a7-9369-bf07a4e6f92e"}
```

## 99. DELETE /v1/accounts/me

```text
#99 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9d9874c9-6fd0-42a3-a404-f41cc5bfa61a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d9874c9-6fd0-42a3-a404-f41cc5bfa61a
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:05 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9d9874c9-6fd0-42a3-a404-f41cc5bfa61a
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

## 100. POST /v1/auth/token

```text
#100 POST http://localhost:7070/v1/auth/token
correlation: qa-21eb1341-da17-4e3c-a7e3-24b13fb21e17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21eb1341-da17-4e3c-a7e3-24b13fb21e17
Content-Type: application/json

--- request body ---
{"handle":"qa-1cb8821cc118","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21eb1341-da17-4e3c-a7e3-24b13fb21e17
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21eb1341-da17-4e3c-a7e3-24b13fb21e17"}
```

## 101. DELETE /v1/accounts/me

```text
#101 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05a57872-8a85-45ba-b8d3-81fd5d0e2b51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05a57872-8a85-45ba-b8d3-81fd5d0e2b51
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:05 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05a57872-8a85-45ba-b8d3-81fd5d0e2b51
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

## 102. POST /v1/auth/token

```text
#102 POST http://localhost:7070/v1/auth/token
correlation: qa-e578b79a-7dd2-40a8-933f-bdfd858e08a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e578b79a-7dd2-40a8-933f-bdfd858e08a4
Content-Type: application/json

--- request body ---
{"handle":"qa-6b2e4cfbf067","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e578b79a-7dd2-40a8-933f-bdfd858e08a4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e578b79a-7dd2-40a8-933f-bdfd858e08a4"}
```
