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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-6217ae31-c9fb-41ab-b69c-1e2bf7c0e290` |
| 2 | `POST /v1/accounts` | 201 | 7 | `qa-91791d00-a5bf-4458-b837-20c6c4b7b164` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-2569db1b-d213-481e-b626-d04b89861a02` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-46cdfffb-fd76-426e-9860-134e3b3a195c` |
| 5 | `GET /v1/accounts/me` | 200 | 12 | `qa-3c079425-8fb2-4a28-a46c-df5a75e3182b` |
| 6 | `GET /v1/accounts/me` | 200 | 8 | `qa-e514172b-2b82-46af-80c9-c15c2a37b587` |
| 7 | `GET /v1/accounts/me` | 200 | 20 | `qa-c856fd72-f10d-4aae-8437-35ff36bfe103` |
| 8 | `GET /v1/accounts/me` | 200 | 22 | `qa-cceebe0a-917a-4268-ad80-ef9e8e425d99` |
| 9 | `GET /v1/accounts/me` | 200 | 12 | `qa-448019bf-d98f-4203-bfca-f9520de40656` |
| 10 | `GET /v1/accounts/me` | 200 | 9 | `qa-98f15d4f-ee91-4bae-850c-7dcc9f873502` |
| 11 | `GET /v1/accounts/me` | 200 | 7 | `qa-fc06ab47-3a39-4ec0-badb-e4292e1936aa` |
| 12 | `GET /v1/accounts/me` | 200 | 9 | `qa-3d9de16b-1b12-4427-8451-7ab743b48eca` |
| 13 | `GET /v1/accounts/me` | 200 | 13 | `qa-f497136f-e537-4e22-9a22-326284909e20` |
| 14 | `GET /v1/accounts/me` | 200 | 20 | `qa-33deb535-9396-457f-85a2-6d03b880c5ad` |
| 15 | `GET /v1/accounts/me` | 200 | 12 | `qa-5a2c92bc-0a93-48fb-a542-a3999ab81510` |
| 16 | `GET /v1/accounts/me` | 200 | 4 | `qa-81a0d4bd-cc63-4ab0-ad93-f05e3e9ed2d6` |
| 17 | `GET /v1/accounts/me` | 200 | 21 | `qa-6fc679d2-916e-4d33-a2cb-e3d1928fc429` |
| 18 | `GET /v1/accounts/me` | 200 | 5 | `qa-07ed0761-8a2e-4769-9806-51fe54f061bc` |
| 19 | `GET /v1/accounts/me` | 200 | 7 | `qa-b6056b48-d924-446a-a095-52cd0867326a` |
| 20 | `GET /v1/accounts/me` | 200 | 12 | `qa-b69b8161-2336-4499-8737-ec0d7f6115a6` |
| 21 | `GET /v1/accounts/me` | 200 | 15 | `qa-427d483c-87c1-4366-8290-3809ba9b91b5` |
| 22 | `GET /v1/accounts/me` | 200 | 27 | `qa-4bc9074a-d939-440f-ab0a-49a85a079fd9` |
| 23 | `GET /v1/accounts/me` | 200 | 18 | `qa-0eabaa8c-595d-42e2-9306-46da743bab68` |
| 24 | `GET /v1/accounts/me` | 200 | 25 | `qa-ca647be6-9931-463c-b340-b98e984284ae` |
| 25 | `GET /v1/accounts/me` | 200 | 22 | `qa-dddcd18c-e32b-4808-9cc8-8296f3079380` |
| 26 | `GET /v1/accounts/me` | 200 | 12 | `qa-c5db9b37-469b-40f2-a4c6-90ee87aab4d9` |
| 27 | `GET /v1/accounts/me` | 200 | 9 | `qa-8ab15cb4-195f-4053-bacc-95d190f9bc67` |
| 28 | `GET /v1/accounts/me` | 200 | 14 | `qa-faaa1c24-5608-4d5a-a4c0-779fca141971` |
| 29 | `GET /v1/accounts/me` | 200 | 12 | `qa-9138bef7-3925-4046-b4fc-3c91bf4c82b6` |
| 30 | `GET /v1/accounts/me` | 200 | 6 | `qa-7711aa0b-333e-4522-af41-948d1d4c052f` |
| 31 | `GET /v1/accounts/me` | 200 | 9 | `qa-42f19511-1210-45a0-b11a-b00a23943787` |
| 32 | `GET /v1/accounts/me` | 200 | 18 | `qa-cc20346e-1226-46f3-9ce1-e4e1f8f2b64b` |
| 33 | `GET /v1/accounts/me` | 200 | 17 | `qa-f4db5b0c-19e0-42c3-a918-c3e175fde391` |
| 34 | `GET /v1/accounts/me` | 200 | 11 | `qa-9d4c4d69-d6eb-488a-81ca-76d44a6c5e50` |
| 35 | `GET /v1/accounts/me` | 200 | 5 | `qa-a9b755c4-7d6f-4705-beeb-e29d2c5f32dc` |
| 36 | `GET /v1/accounts/me` | 200 | 11 | `qa-1bdd6045-f74f-40a9-8813-f5dfd0093598` |
| 37 | `GET /v1/accounts/me` | 200 | 16 | `qa-ccd1c3f1-6795-496e-92fe-81ea54565929` |
| 38 | `GET /v1/accounts/me` | 200 | 8 | `qa-d41b8aab-e62f-4bf7-baf6-5bc10ab4b570` |
| 39 | `GET /v1/accounts/me` | 200 | 4 | `qa-b5ed4dae-930d-49ce-bba5-516b8f446014` |
| 40 | `GET /v1/accounts/me` | 200 | 7 | `qa-5dbae5c9-1400-4fff-9e0d-9ae4400dfa36` |
| 41 | `GET /v1/accounts/me` | 200 | 5 | `qa-04214a1c-f3a3-4266-a262-c9e4fa28f85f` |
| 42 | `GET /v1/accounts/me` | 200 | 6 | `qa-b6f1f1ee-4a4a-447a-9be3-0cd2887fc383` |
| 43 | `GET /v1/accounts/me` | 200 | 8 | `qa-c0d96228-4ef9-4176-a42c-181619648bf3` |
| 44 | `GET /v1/accounts/me` | 200 | 24 | `qa-b037d77b-9909-49dc-b387-8fe7952b2e94` |
| 45 | `GET /v1/accounts/me` | 200 | 11 | `qa-7f96a9d2-9ac8-4a40-8700-28dddc3e2a91` |
| 46 | `GET /v1/accounts/me` | 200 | 36 | `qa-84e62b07-e9b7-415c-a313-84fdeda253bc` |
| 47 | `GET /v1/accounts/me` | 200 | 19 | `qa-fc742601-2cbd-43e0-aaa4-5a549cef9bae` |
| 48 | `GET /v1/accounts/me` | 200 | 8 | `qa-345de093-70ab-480d-a84b-c0c2ef782558` |
| 49 | `GET /v1/accounts/me` | 200 | 9 | `qa-be13e4c8-3cae-4029-b01f-8d3c382d4ce0` |
| 50 | `GET /v1/accounts/me` | 200 | 18 | `qa-68873d27-5f6d-4cce-8340-b0c0554f4d15` |
| 51 | `GET /v1/accounts/me` | 200 | 10 | `qa-a9e43d8a-e642-4d59-ada4-9ae62ade5eca` |
| 52 | `GET /v1/accounts/me` | 200 | 7 | `qa-0df57ced-3812-4263-8dbd-cd8e9f880ba4` |
| 53 | `GET /v1/accounts/me` | 200 | 9 | `qa-957fe5ec-39d1-4233-8fa2-f86246d28156` |
| 54 | `GET /v1/accounts/me` | 200 | 9 | `qa-95172bd7-ef63-4ba5-a6c5-0c8d72396fec` |
| 55 | `GET /v1/accounts/me` | 200 | 6 | `qa-b58109c0-2d80-48f1-9123-9b2d2b2266e5` |
| 56 | `GET /v1/accounts/me` | 200 | 6 | `qa-3bd579bb-bbcb-4df6-94b5-9f858f06f54f` |
| 57 | `GET /v1/accounts/me` | 200 | 11 | `qa-ba0e54cf-6815-4f69-a2e9-2cda20f95bc7` |
| 58 | `GET /v1/accounts/me` | 200 | 5 | `qa-15e2357f-c991-455a-b3d8-878cccd44d2a` |
| 59 | `GET /v1/accounts/me` | 200 | 7 | `qa-8504ac60-c07a-4f51-abf2-d1e45ff18efb` |
| 60 | `GET /v1/accounts/me` | 200 | 11 | `qa-72b11114-1f8f-4ff2-8227-c583b173d8e5` |
| 61 | `GET /v1/accounts/me` | 200 | 12 | `qa-f0a18c11-98aa-4c86-8ebc-adf11c280e79` |
| 62 | `GET /v1/accounts/me` | 200 | 7 | `qa-f156fc35-2cfb-4823-a41b-2001a6634832` |
| 63 | `GET /v1/accounts/me` | 200 | 2 | `qa-8371a9cf-a496-413c-a4f1-9c2bd6460eae` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-7f28dfaa-ff2f-4b65-83a8-42dcb0503a3c` |
| 65 | `POST /v1/auth/token` | 429 | 2 | `qa-cd5f28b1-78b5-4d93-8b13-7bd1b63bf399` |
| 66 | `POST /v1/accounts` | 429 | 3 | `qa-a4ecb5ad-04e6-4b97-8e71-357610530943` |
| 67 | `GET /v1/accounts/me` | 429 | 8 | `qa-76f016a9-96ec-4f6b-949a-4893c933d173` |
| 68 | `PATCH /v1/accounts/me` | 429 | 7 | `qa-be920d8d-da0a-4798-8885-61ce0fb1b359` |
| 69 | `DELETE /v1/accounts/me` | 429 | 7 | `qa-60521892-3c69-49b4-889d-f1886677d04f` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 4 | `qa-d7bf20f5-ed40-45ad-9c14-f27ae17658bd` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-5b28634c-ccf3-44f9-98aa-e635f40cb454` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-b2d5875f-a5f2-4d83-8047-1205f8644704` |
| 73 | `GET /v1/conversations/{id}` | 429 | 9 | `qa-b6e7bb61-734e-4e60-8016-aabd0cee5d6e` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 6 | `qa-54ed0582-8586-4c31-9492-e402c5fae7c4` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 6 | `qa-33f5a782-f822-41f7-8f1e-d1964ead0c3a` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 25 | `qa-98f342a0-10f8-4243-a7df-199b7f0bc235` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 5 | `qa-87f4f31c-24f1-4cca-8f95-0f7f97340cd7` |
| 78 | `GET /v1/credits/balance` | 429 | 9 | `qa-fb8b4265-ef81-448c-b41c-e5f1f9ba5bfa` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-4e16ed05-0ff2-4af3-af83-bb4d8602b206` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-d53dc092-2be3-4ad7-a54a-1e005d06f6ea` |
| 81 | `GET /v1/admin/stats` | 429 | 3 | `qa-9b52cf47-a00d-4d28-9f4d-4031a07a6881` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-6d7b475f-7eb0-4bff-91c0-9533495cd5ba` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-ed206264-fa58-4f65-97c2-7abb76b0424e` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-a553d143-d4df-48bb-bb75-15f144c1063f` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-f5567fd0-ee3f-491c-af37-13bb674c34d7` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-32efcf78-3146-49dc-ae66-31f099e26115` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-dd986400-907e-47e0-b964-011be9a831f0` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-e031410e-4628-473a-8315-ef27d0aabf56` |
| 89 | `GET /v1/accounts/me` | 429 | 5 | `qa-e065f8c4-80f1-4f1c-ab75-57ce8c4e6090` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-a97799ba-9a4e-4bad-b918-e07e7cd38d25` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-4b56f173-5461-45f1-9aed-dff9ab194861` |
| 92 | `GET /v1/accounts/me` | 429 | 5 | `qa-f4d81539-9a7b-42b7-a10c-eb10912691d2` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-340cbc09-8715-458b-93aa-7b19853422db` |
| 94 | `GET /v1/accounts/me` | 429 | 5 | `qa-a6957441-e313-4a5a-86af-6529df19f1bc` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-a9535dbc-be10-46c7-b644-5ceedd94740b` |
| 96 | `GET /v1/accounts/me` | 429 | 4 | `qa-8cd44625-1b4e-44dd-8278-da32f1b8a053` |
| 97 | `GET /v1/accounts/me` | 429 | 5 | `qa-32b20e95-58a6-4908-aaa6-9cc943fe8a3f` |
| 98 | `GET /v1/accounts/me` | 200 | 7 | `qa-b283db2a-574b-4ad8-8e18-cd1525867c97` |
| 99 | `POST /v1/auth/token` | 200 | 12 | `qa-f2d775a2-5175-4739-a1d0-9cbda3faa7af` |
| 100 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-d2385c2e-7d99-499f-939a-3c776b88efb1` |
| 101 | `POST /v1/auth/token` | 401 | 5 | `qa-4a921f52-015f-4c39-8d46-5cb7e113766a` |
| 102 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-23041055-4b51-47a4-a3f8-aebd59064393` |
| 103 | `POST /v1/auth/token` | 401 | 3 | `qa-06aad5ad-7b07-4161-bd1c-dabc0a844a76` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6217ae31-c9fb-41ab-b69c-1e2bf7c0e290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6217ae31-c9fb-41ab-b69c-1e2bf7c0e290
Content-Type: application/json

--- request body ---
{"handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-6217ae31-c9fb-41ab-b69c-1e2bf7c0e290
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Location: /v1/accounts/qa-a2cd2c3939cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-91791d00-a5bf-4458-b837-20c6c4b7b164

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91791d00-a5bf-4458-b837-20c6c4b7b164
Content-Type: application/json

--- request body ---
{"handle":"qa-5a9af68a448a","displayName":"QA 5a9af68a448a","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-91791d00-a5bf-4458-b837-20c6c4b7b164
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
Location: /v1/accounts/qa-5a9af68a448a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_07e82e9d-2caa-40a0-8e2c-83356db78649","handle":"qa-5a9af68a448a","displayName":"QA 5a9af68a448a","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.566009600Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2569db1b-d213-481e-b626-d04b89861a02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2569db1b-d213-481e-b626-d04b89861a02
Content-Type: application/json

--- request body ---
{"handle":"qa-a2cd2c3939cc","password":"****"}

--- response: 200 in 30 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-2569db1b-d213-481e-b626-d04b89861a02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-46cdfffb-fd76-426e-9860-134e3b3a195c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46cdfffb-fd76-426e-9860-134e3b3a195c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5a9af68a448a","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-46cdfffb-fd76-426e-9860-134e3b3a195c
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
Location: /v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec","subject":"Error contract","status":"open","region":"eu","participants":["qa-a2cd2c3939cc","qa-5a9af68a448a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.638462345Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c079425-8fb2-4a28-a46c-df5a75e3182b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c079425-8fb2-4a28-a46c-df5a75e3182b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c079425-8fb2-4a28-a46c-df5a75e3182b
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-e514172b-2b82-46af-80c9-c15c2a37b587

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e514172b-2b82-46af-80c9-c15c2a37b587
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-e514172b-2b82-46af-80c9-c15c2a37b587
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-c856fd72-f10d-4aae-8437-35ff36bfe103

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c856fd72-f10d-4aae-8437-35ff36bfe103
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-c856fd72-f10d-4aae-8437-35ff36bfe103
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-cceebe0a-917a-4268-ad80-ef9e8e425d99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cceebe0a-917a-4268-ad80-ef9e8e425d99
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-cceebe0a-917a-4268-ad80-ef9e8e425d99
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-448019bf-d98f-4203-bfca-f9520de40656

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-448019bf-d98f-4203-bfca-f9520de40656
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-448019bf-d98f-4203-bfca-f9520de40656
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-98f15d4f-ee91-4bae-850c-7dcc9f873502

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98f15d4f-ee91-4bae-850c-7dcc9f873502
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-98f15d4f-ee91-4bae-850c-7dcc9f873502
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc06ab47-3a39-4ec0-badb-e4292e1936aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc06ab47-3a39-4ec0-badb-e4292e1936aa
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc06ab47-3a39-4ec0-badb-e4292e1936aa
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-3d9de16b-1b12-4427-8451-7ab743b48eca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9de16b-1b12-4427-8451-7ab743b48eca
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d9de16b-1b12-4427-8451-7ab743b48eca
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-f497136f-e537-4e22-9a22-326284909e20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f497136f-e537-4e22-9a22-326284909e20
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-f497136f-e537-4e22-9a22-326284909e20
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-33deb535-9396-457f-85a2-6d03b880c5ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33deb535-9396-457f-85a2-6d03b880c5ad
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-33deb535-9396-457f-85a2-6d03b880c5ad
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a2c92bc-0a93-48fb-a542-a3999ab81510

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a2c92bc-0a93-48fb-a542-a3999ab81510
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a2c92bc-0a93-48fb-a542-a3999ab81510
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-81a0d4bd-cc63-4ab0-ad93-f05e3e9ed2d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81a0d4bd-cc63-4ab0-ad93-f05e3e9ed2d6
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-81a0d4bd-cc63-4ab0-ad93-f05e3e9ed2d6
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-6fc679d2-916e-4d33-a2cb-e3d1928fc429

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fc679d2-916e-4d33-a2cb-e3d1928fc429
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fc679d2-916e-4d33-a2cb-e3d1928fc429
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-07ed0761-8a2e-4769-9806-51fe54f061bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07ed0761-8a2e-4769-9806-51fe54f061bc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-07ed0761-8a2e-4769-9806-51fe54f061bc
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6056b48-d924-446a-a095-52cd0867326a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6056b48-d924-446a-a095-52cd0867326a
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6056b48-d924-446a-a095-52cd0867326a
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-b69b8161-2336-4499-8737-ec0d7f6115a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b69b8161-2336-4499-8737-ec0d7f6115a6
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b69b8161-2336-4499-8737-ec0d7f6115a6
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-427d483c-87c1-4366-8290-3809ba9b91b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-427d483c-87c1-4366-8290-3809ba9b91b5
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-427d483c-87c1-4366-8290-3809ba9b91b5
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-4bc9074a-d939-440f-ab0a-49a85a079fd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bc9074a-d939-440f-ab0a-49a85a079fd9
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bc9074a-d939-440f-ab0a-49a85a079fd9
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-0eabaa8c-595d-42e2-9306-46da743bab68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eabaa8c-595d-42e2-9306-46da743bab68
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-0eabaa8c-595d-42e2-9306-46da743bab68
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca647be6-9931-463c-b340-b98e984284ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca647be6-9931-463c-b340-b98e984284ae
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca647be6-9931-463c-b340-b98e984284ae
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-dddcd18c-e32b-4808-9cc8-8296f3079380

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dddcd18c-e32b-4808-9cc8-8296f3079380
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-dddcd18c-e32b-4808-9cc8-8296f3079380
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-c5db9b37-469b-40f2-a4c6-90ee87aab4d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5db9b37-469b-40f2-a4c6-90ee87aab4d9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5db9b37-469b-40f2-a4c6-90ee87aab4d9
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ab15cb4-195f-4053-bacc-95d190f9bc67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ab15cb4-195f-4053-bacc-95d190f9bc67
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ab15cb4-195f-4053-bacc-95d190f9bc67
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-faaa1c24-5608-4d5a-a4c0-779fca141971

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faaa1c24-5608-4d5a-a4c0-779fca141971
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-faaa1c24-5608-4d5a-a4c0-779fca141971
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-9138bef7-3925-4046-b4fc-3c91bf4c82b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9138bef7-3925-4046-b4fc-3c91bf4c82b6
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-9138bef7-3925-4046-b4fc-3c91bf4c82b6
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-7711aa0b-333e-4522-af41-948d1d4c052f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7711aa0b-333e-4522-af41-948d1d4c052f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-7711aa0b-333e-4522-af41-948d1d4c052f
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-42f19511-1210-45a0-b11a-b00a23943787

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42f19511-1210-45a0-b11a-b00a23943787
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-42f19511-1210-45a0-b11a-b00a23943787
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc20346e-1226-46f3-9ce1-e4e1f8f2b64b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc20346e-1226-46f3-9ce1-e4e1f8f2b64b
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc20346e-1226-46f3-9ce1-e4e1f8f2b64b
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4db5b0c-19e0-42c3-a918-c3e175fde391

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4db5b0c-19e0-42c3-a918-c3e175fde391
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4db5b0c-19e0-42c3-a918-c3e175fde391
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-9d4c4d69-d6eb-488a-81ca-76d44a6c5e50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d4c4d69-d6eb-488a-81ca-76d44a6c5e50
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d4c4d69-d6eb-488a-81ca-76d44a6c5e50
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-a9b755c4-7d6f-4705-beeb-e29d2c5f32dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9b755c4-7d6f-4705-beeb-e29d2c5f32dc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9b755c4-7d6f-4705-beeb-e29d2c5f32dc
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-1bdd6045-f74f-40a9-8813-f5dfd0093598

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bdd6045-f74f-40a9-8813-f5dfd0093598
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bdd6045-f74f-40a9-8813-f5dfd0093598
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-ccd1c3f1-6795-496e-92fe-81ea54565929

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccd1c3f1-6795-496e-92fe-81ea54565929
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccd1c3f1-6795-496e-92fe-81ea54565929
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-d41b8aab-e62f-4bf7-baf6-5bc10ab4b570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d41b8aab-e62f-4bf7-baf6-5bc10ab4b570
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-d41b8aab-e62f-4bf7-baf6-5bc10ab4b570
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-b5ed4dae-930d-49ce-bba5-516b8f446014

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5ed4dae-930d-49ce-bba5-516b8f446014
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5ed4dae-930d-49ce-bba5-516b8f446014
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-5dbae5c9-1400-4fff-9e0d-9ae4400dfa36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dbae5c9-1400-4fff-9e0d-9ae4400dfa36
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dbae5c9-1400-4fff-9e0d-9ae4400dfa36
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-04214a1c-f3a3-4266-a262-c9e4fa28f85f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04214a1c-f3a3-4266-a262-c9e4fa28f85f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-04214a1c-f3a3-4266-a262-c9e4fa28f85f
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6f1f1ee-4a4a-447a-9be3-0cd2887fc383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6f1f1ee-4a4a-447a-9be3-0cd2887fc383
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6f1f1ee-4a4a-447a-9be3-0cd2887fc383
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-c0d96228-4ef9-4176-a42c-181619648bf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0d96228-4ef9-4176-a42c-181619648bf3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0d96228-4ef9-4176-a42c-181619648bf3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 20
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-b037d77b-9909-49dc-b387-8fe7952b2e94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b037d77b-9909-49dc-b387-8fe7952b2e94
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b037d77b-9909-49dc-b387-8fe7952b2e94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 19
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f96a9d2-9ac8-4a40-8700-28dddc3e2a91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f96a9d2-9ac8-4a40-8700-28dddc3e2a91
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f96a9d2-9ac8-4a40-8700-28dddc3e2a91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 18
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-84e62b07-e9b7-415c-a313-84fdeda253bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84e62b07-e9b7-415c-a313-84fdeda253bc
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-84e62b07-e9b7-415c-a313-84fdeda253bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 17
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc742601-2cbd-43e0-aaa4-5a549cef9bae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc742601-2cbd-43e0-aaa4-5a549cef9bae
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc742601-2cbd-43e0-aaa4-5a549cef9bae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 16
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-345de093-70ab-480d-a84b-c0c2ef782558

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-345de093-70ab-480d-a84b-c0c2ef782558
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-345de093-70ab-480d-a84b-c0c2ef782558
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-be13e4c8-3cae-4029-b01f-8d3c382d4ce0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be13e4c8-3cae-4029-b01f-8d3c382d4ce0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-be13e4c8-3cae-4029-b01f-8d3c382d4ce0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-68873d27-5f6d-4cce-8340-b0c0554f4d15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68873d27-5f6d-4cce-8340-b0c0554f4d15
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-68873d27-5f6d-4cce-8340-b0c0554f4d15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-a9e43d8a-e642-4d59-ada4-9ae62ade5eca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9e43d8a-e642-4d59-ada4-9ae62ade5eca
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9e43d8a-e642-4d59-ada4-9ae62ade5eca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-0df57ced-3812-4263-8dbd-cd8e9f880ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df57ced-3812-4263-8dbd-cd8e9f880ba4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-0df57ced-3812-4263-8dbd-cd8e9f880ba4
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-957fe5ec-39d1-4233-8fa2-f86246d28156

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-957fe5ec-39d1-4233-8fa2-f86246d28156
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-957fe5ec-39d1-4233-8fa2-f86246d28156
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-95172bd7-ef63-4ba5-a6c5-0c8d72396fec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95172bd7-ef63-4ba5-a6c5-0c8d72396fec
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-95172bd7-ef63-4ba5-a6c5-0c8d72396fec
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-b58109c0-2d80-48f1-9123-9b2d2b2266e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b58109c0-2d80-48f1-9123-9b2d2b2266e5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b58109c0-2d80-48f1-9123-9b2d2b2266e5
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-3bd579bb-bbcb-4df6-94b5-9f858f06f54f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bd579bb-bbcb-4df6-94b5-9f858f06f54f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bd579bb-bbcb-4df6-94b5-9f858f06f54f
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba0e54cf-6815-4f69-a2e9-2cda20f95bc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba0e54cf-6815-4f69-a2e9-2cda20f95bc7
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba0e54cf-6815-4f69-a2e9-2cda20f95bc7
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-15e2357f-c991-455a-b3d8-878cccd44d2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15e2357f-c991-455a-b3d8-878cccd44d2a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-15e2357f-c991-455a-b3d8-878cccd44d2a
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-8504ac60-c07a-4f51-abf2-d1e45ff18efb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8504ac60-c07a-4f51-abf2-d1e45ff18efb
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-8504ac60-c07a-4f51-abf2-d1e45ff18efb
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-72b11114-1f8f-4ff2-8227-c583b173d8e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72b11114-1f8f-4ff2-8227-c583b173d8e5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-72b11114-1f8f-4ff2-8227-c583b173d8e5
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0a18c11-98aa-4c86-8ebc-adf11c280e79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0a18c11-98aa-4c86-8ebc-adf11c280e79
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0a18c11-98aa-4c86-8ebc-adf11c280e79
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-f156fc35-2cfb-4823-a41b-2001a6634832

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f156fc35-2cfb-4823-a41b-2001a6634832
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-f156fc35-2cfb-4823-a41b-2001a6634832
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-8371a9cf-a496-413c-a4f1-9c2bd6460eae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8371a9cf-a496-413c-a4f1-9c2bd6460eae
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-8371a9cf-a496-413c-a4f1-9c2bd6460eae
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f28dfaa-ff2f-4b65-83a8-42dcb0503a3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f28dfaa-ff2f-4b65-83a8-42dcb0503a3c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f28dfaa-ff2f-4b65-83a8-42dcb0503a3c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7f28dfaa-ff2f-4b65-83a8-42dcb0503a3c"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-cd5f28b1-78b5-4d93-8b13-7bd1b63bf399

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd5f28b1-78b5-4d93-8b13-7bd1b63bf399
Content-Type: application/json

--- request body ---
{"handle":"qa-a2cd2c3939cc","password":"****"}

--- response: 429 in 2 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd5f28b1-78b5-4d93-8b13-7bd1b63bf399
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-cd5f28b1-78b5-4d93-8b13-7bd1b63bf399"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-a4ecb5ad-04e6-4b97-8e71-357610530943

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4ecb5ad-04e6-4b97-8e71-357610530943
Content-Type: application/json

--- request body ---
{"handle":"qa-c6b3358075a4","displayName":"QA c6b3358075a4","password":"****","region":"eu"}

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4ecb5ad-04e6-4b97-8e71-357610530943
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-a4ecb5ad-04e6-4b97-8e71-357610530943"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-76f016a9-96ec-4f6b-949a-4893c933d173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76f016a9-96ec-4f6b-949a-4893c933d173
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76f016a9-96ec-4f6b-949a-4893c933d173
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-76f016a9-96ec-4f6b-949a-4893c933d173"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-be920d8d-da0a-4798-8885-61ce0fb1b359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be920d8d-da0a-4798-8885-61ce0fb1b359
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be920d8d-da0a-4798-8885-61ce0fb1b359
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-be920d8d-da0a-4798-8885-61ce0fb1b359"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-60521892-3c69-49b4-889d-f1886677d04f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60521892-3c69-49b4-889d-f1886677d04f
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60521892-3c69-49b4-889d-f1886677d04f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-60521892-3c69-49b4-889d-f1886677d04f"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-a2cd2c3939cc
correlation: qa-d7bf20f5-ed40-45ad-9c14-f27ae17658bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7bf20f5-ed40-45ad-9c14-f27ae17658bd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7bf20f5-ed40-45ad-9c14-f27ae17658bd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-a2cd2c3939cc","correlationId":"qa-d7bf20f5-ed40-45ad-9c14-f27ae17658bd"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-5b28634c-ccf3-44f9-98aa-e635f40cb454

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b28634c-ccf3-44f9-98aa-e635f40cb454
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a2cd2c3939cc","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b28634c-ccf3-44f9-98aa-e635f40cb454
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-5b28634c-ccf3-44f9-98aa-e635f40cb454"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-b2d5875f-a5f2-4d83-8047-1205f8644704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d5875f-a5f2-4d83-8047-1205f8644704
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2d5875f-a5f2-4d83-8047-1205f8644704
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-b2d5875f-a5f2-4d83-8047-1205f8644704"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec
correlation: qa-b6e7bb61-734e-4e60-8016-aabd0cee5d6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6e7bb61-734e-4e60-8016-aabd0cee5d6e
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6e7bb61-734e-4e60-8016-aabd0cee5d6e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec","correlationId":"qa-b6e7bb61-734e-4e60-8016-aabd0cee5d6e"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec/messages
correlation: qa-54ed0582-8586-4c31-9492-e402c5fae7c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54ed0582-8586-4c31-9492-e402c5fae7c4
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54ed0582-8586-4c31-9492-e402c5fae7c4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec/messages","correlationId":"qa-54ed0582-8586-4c31-9492-e402c5fae7c4"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec/messages
correlation: qa-33f5a782-f822-41f7-8f1e-d1964ead0c3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33f5a782-f822-41f7-8f1e-d1964ead0c3a
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33f5a782-f822-41f7-8f1e-d1964ead0c3a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec/messages","correlationId":"qa-33f5a782-f822-41f7-8f1e-d1964ead0c3a"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec/read
correlation: qa-98f342a0-10f8-4243-a7df-199b7f0bc235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98f342a0-10f8-4243-a7df-199b7f0bc235
Content-Type: application/json

--- response: 429 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-98f342a0-10f8-4243-a7df-199b7f0bc235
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec/read","correlationId":"qa-98f342a0-10f8-4243-a7df-199b7f0bc235"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec/close
correlation: qa-87f4f31c-24f1-4cca-8f95-0f7f97340cd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87f4f31c-24f1-4cca-8f95-0f7f97340cd7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87f4f31c-24f1-4cca-8f95-0f7f97340cd7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2518c844-8c8a-471b-8c83-53633bf0c7ec/close","correlationId":"qa-87f4f31c-24f1-4cca-8f95-0f7f97340cd7"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-fb8b4265-ef81-448c-b41c-e5f1f9ba5bfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb8b4265-ef81-448c-b41c-e5f1f9ba5bfa
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb8b4265-ef81-448c-b41c-e5f1f9ba5bfa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-fb8b4265-ef81-448c-b41c-e5f1f9ba5bfa"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4e16ed05-0ff2-4af3-af83-bb4d8602b206

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e16ed05-0ff2-4af3-af83-bb4d8602b206
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e16ed05-0ff2-4af3-af83-bb4d8602b206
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-4e16ed05-0ff2-4af3-af83-bb4d8602b206"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d53dc092-2be3-4ad7-a54a-1e005d06f6ea

--- request headers ---
Accept: application/json
Idempotency-Key: qa-72c0b73450ac40508181753b8df17824
X-Correlation-Id: qa-d53dc092-2be3-4ad7-a54a-1e005d06f6ea
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d53dc092-2be3-4ad7-a54a-1e005d06f6ea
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-d53dc092-2be3-4ad7-a54a-1e005d06f6ea"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-9b52cf47-a00d-4d28-9f4d-4031a07a6881

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b52cf47-a00d-4d28-9f4d-4031a07a6881
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b52cf47-a00d-4d28-9f4d-4031a07a6881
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-9b52cf47-a00d-4d28-9f4d-4031a07a6881"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d7b475f-7eb0-4bff-91c0-9533495cd5ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d7b475f-7eb0-4bff-91c0-9533495cd5ba
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d7b475f-7eb0-4bff-91c0-9533495cd5ba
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6d7b475f-7eb0-4bff-91c0-9533495cd5ba"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed206264-fa58-4f65-97c2-7abb76b0424e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed206264-fa58-4f65-97c2-7abb76b0424e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed206264-fa58-4f65-97c2-7abb76b0424e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ed206264-fa58-4f65-97c2-7abb76b0424e"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-a553d143-d4df-48bb-bb75-15f144c1063f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a553d143-d4df-48bb-bb75-15f144c1063f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a553d143-d4df-48bb-bb75-15f144c1063f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a553d143-d4df-48bb-bb75-15f144c1063f"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5567fd0-ee3f-491c-af37-13bb674c34d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5567fd0-ee3f-491c-af37-13bb674c34d7
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5567fd0-ee3f-491c-af37-13bb674c34d7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f5567fd0-ee3f-491c-af37-13bb674c34d7"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-32efcf78-3146-49dc-ae66-31f099e26115

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32efcf78-3146-49dc-ae66-31f099e26115
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-32efcf78-3146-49dc-ae66-31f099e26115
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-32efcf78-3146-49dc-ae66-31f099e26115"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd986400-907e-47e0-b964-011be9a831f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd986400-907e-47e0-b964-011be9a831f0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd986400-907e-47e0-b964-011be9a831f0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dd986400-907e-47e0-b964-011be9a831f0"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-e031410e-4628-473a-8315-ef27d0aabf56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e031410e-4628-473a-8315-ef27d0aabf56
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e031410e-4628-473a-8315-ef27d0aabf56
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e031410e-4628-473a-8315-ef27d0aabf56"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-e065f8c4-80f1-4f1c-ab75-57ce8c4e6090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e065f8c4-80f1-4f1c-ab75-57ce8c4e6090
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e065f8c4-80f1-4f1c-ab75-57ce8c4e6090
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e065f8c4-80f1-4f1c-ab75-57ce8c4e6090"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-a97799ba-9a4e-4bad-b918-e07e7cd38d25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a97799ba-9a4e-4bad-b918-e07e7cd38d25
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a97799ba-9a4e-4bad-b918-e07e7cd38d25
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a97799ba-9a4e-4bad-b918-e07e7cd38d25"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b56f173-5461-45f1-9aed-dff9ab194861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b56f173-5461-45f1-9aed-dff9ab194861
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b56f173-5461-45f1-9aed-dff9ab194861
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4b56f173-5461-45f1-9aed-dff9ab194861"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4d81539-9a7b-42b7-a10c-eb10912691d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4d81539-9a7b-42b7-a10c-eb10912691d2
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4d81539-9a7b-42b7-a10c-eb10912691d2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f4d81539-9a7b-42b7-a10c-eb10912691d2"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-340cbc09-8715-458b-93aa-7b19853422db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-340cbc09-8715-458b-93aa-7b19853422db
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-340cbc09-8715-458b-93aa-7b19853422db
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-340cbc09-8715-458b-93aa-7b19853422db"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6957441-e313-4a5a-86af-6529df19f1bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6957441-e313-4a5a-86af-6529df19f1bc
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6957441-e313-4a5a-86af-6529df19f1bc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a6957441-e313-4a5a-86af-6529df19f1bc"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-a9535dbc-be10-46c7-b644-5ceedd94740b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9535dbc-be10-46c7-b644-5ceedd94740b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9535dbc-be10-46c7-b644-5ceedd94740b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a9535dbc-be10-46c7-b644-5ceedd94740b"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-8cd44625-1b4e-44dd-8278-da32f1b8a053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cd44625-1b4e-44dd-8278-da32f1b8a053
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8cd44625-1b4e-44dd-8278-da32f1b8a053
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8cd44625-1b4e-44dd-8278-da32f1b8a053"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-32b20e95-58a6-4908-aaa6-9cc943fe8a3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32b20e95-58a6-4908-aaa6-9cc943fe8a3f
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-32b20e95-58a6-4908-aaa6-9cc943fe8a3f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-32b20e95-58a6-4908-aaa6-9cc943fe8a3f"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-b283db2a-574b-4ad8-8e18-cd1525867c97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b283db2a-574b-4ad8-8e18-cd1525867c97
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b283db2a-574b-4ad8-8e18-cd1525867c97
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

{"id":"acc_510ec93d-b18e-4d78-93c8-457e76591e2c","handle":"qa-a2cd2c3939cc","displayName":"QA a2cd2c3939cc","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.540591489Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-f2d775a2-5175-4739-a1d0-9cbda3faa7af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2d775a2-5175-4739-a1d0-9cbda3faa7af
Content-Type: application/json

--- request body ---
{"handle":"qa-5a9af68a448a","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2d775a2-5175-4739-a1d0-9cbda3faa7af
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_07e82e9d-2caa-40a0-8e2c-83356db78649"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d2385c2e-7d99-499f-939a-3c776b88efb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2385c2e-7d99-499f-939a-3c776b88efb1
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d2385c2e-7d99-499f-939a-3c776b88efb1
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
correlation: qa-4a921f52-015f-4c39-8d46-5cb7e113766a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a921f52-015f-4c39-8d46-5cb7e113766a
Content-Type: application/json

--- request body ---
{"handle":"qa-5a9af68a448a","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a921f52-015f-4c39-8d46-5cb7e113766a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4a921f52-015f-4c39-8d46-5cb7e113766a"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23041055-4b51-47a4-a3f8-aebd59064393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23041055-4b51-47a4-a3f8-aebd59064393
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23041055-4b51-47a4-a3f8-aebd59064393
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
correlation: qa-06aad5ad-7b07-4161-bd1c-dabc0a844a76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06aad5ad-7b07-4161-bd1c-dabc0a844a76
Content-Type: application/json

--- request body ---
{"handle":"qa-a2cd2c3939cc","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06aad5ad-7b07-4161-bd1c-dabc0a844a76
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06aad5ad-7b07-4161-bd1c-dabc0a844a76"}
```
