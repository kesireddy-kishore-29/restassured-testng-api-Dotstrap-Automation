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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-46528215-9aa5-4501-8d2f-78a944bc8fb4` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-86ac4430-c6b4-457f-be41-78cac87a1e93` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-bb82e5bc-67a4-4fda-85c3-1533de7ebe31` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-5ffe712e-bad0-422b-8852-e0954955fb92` |
| 5 | `GET /v1/accounts/me` | 200 | 8 | `qa-30b3eec3-ee53-478c-bec5-425b2704c620` |
| 6 | `GET /v1/accounts/me` | 200 | 8 | `qa-1780a008-1e1f-4644-9621-e8b09746f84e` |
| 7 | `GET /v1/accounts/me` | 200 | 31 | `qa-bbcf502d-b634-4103-92ce-9be7bdc675bc` |
| 8 | `GET /v1/accounts/me` | 200 | 5 | `qa-a711df9a-496a-4ee7-9ca7-a8bb8f6f173b` |
| 9 | `GET /v1/accounts/me` | 200 | 19 | `qa-b3aedc3c-5fd4-46ae-bc7c-c5b4d4de2b8c` |
| 10 | `GET /v1/accounts/me` | 200 | 11 | `qa-3aa654cc-a9ec-4806-8999-a734d444bb80` |
| 11 | `GET /v1/accounts/me` | 200 | 10 | `qa-90a2d0cc-8b94-463c-8077-0c4f05e02614` |
| 12 | `GET /v1/accounts/me` | 200 | 9 | `qa-d84c5582-ffb5-48a2-8a2c-4da83136c861` |
| 13 | `GET /v1/accounts/me` | 200 | 17 | `qa-17ba3302-30b5-4712-b1f9-91366a528970` |
| 14 | `GET /v1/accounts/me` | 200 | 18 | `qa-48d241aa-3bf8-415e-a34f-1ed21f1a73b8` |
| 15 | `GET /v1/accounts/me` | 200 | 11 | `qa-da3b2dfd-ef61-4100-b4ea-d4329f4f405f` |
| 16 | `GET /v1/accounts/me` | 200 | 11 | `qa-d50ddeb5-7067-42d6-a54c-ef0894c0695d` |
| 17 | `GET /v1/accounts/me` | 200 | 25 | `qa-a6c5ff90-5099-4488-a1c8-063c4bd318f4` |
| 18 | `GET /v1/accounts/me` | 200 | 10 | `qa-1319f391-6727-4a0f-9577-a1a1fed7365b` |
| 19 | `GET /v1/accounts/me` | 200 | 22 | `qa-06c528de-cb02-4b7b-b2d1-b014feeac5b0` |
| 20 | `GET /v1/accounts/me` | 200 | 18 | `qa-9c37dfda-62a3-40a9-9a64-03a3dcde94b2` |
| 21 | `GET /v1/accounts/me` | 200 | 9 | `qa-79ccf740-925e-4d6b-b18c-72902a5888fb` |
| 22 | `GET /v1/accounts/me` | 200 | 12 | `qa-570a8934-163a-4bfb-b73d-5418de844dcb` |
| 23 | `GET /v1/accounts/me` | 200 | 12 | `qa-16da27c2-19c2-4780-be60-a823096133dc` |
| 24 | `GET /v1/accounts/me` | 200 | 21 | `qa-02db0c81-d3fc-4123-a4af-d80eb0054df9` |
| 25 | `GET /v1/accounts/me` | 200 | 33 | `qa-60a73e00-b9fc-4de6-9dac-828ab5634898` |
| 26 | `GET /v1/accounts/me` | 200 | 13 | `qa-72f83386-42ed-4e42-89bc-b14a7e8f41da` |
| 27 | `GET /v1/accounts/me` | 200 | 7 | `qa-8ac4f65b-230b-43de-920e-367e540c1dca` |
| 28 | `GET /v1/accounts/me` | 200 | 23 | `qa-b1d2acca-e669-4d2c-ac6f-a3d96385faea` |
| 29 | `GET /v1/accounts/me` | 200 | 13 | `qa-3f2bc6c8-6543-4103-ae78-73fd73e28012` |
| 30 | `GET /v1/accounts/me` | 200 | 4 | `qa-d216672a-0f5c-4853-b31b-51d6e99b9138` |
| 31 | `GET /v1/accounts/me` | 200 | 12 | `qa-dafc8054-5722-4eef-997e-d57ccebb643d` |
| 32 | `GET /v1/accounts/me` | 200 | 13 | `qa-aacb9bd9-947c-4954-86d8-824550bd46d9` |
| 33 | `GET /v1/accounts/me` | 200 | 13 | `qa-479d1c1b-9792-48b9-b891-c5d07b4af910` |
| 34 | `GET /v1/accounts/me` | 200 | 14 | `qa-383bb7e4-356d-46c3-a7ee-ced7a00b5bd4` |
| 35 | `GET /v1/accounts/me` | 200 | 6 | `qa-ebb272e3-7f63-4bb5-8f02-128452a935f3` |
| 36 | `GET /v1/accounts/me` | 200 | 4 | `qa-d7a3e8a0-f3f7-4987-80d5-973d42a7eba7` |
| 37 | `GET /v1/accounts/me` | 200 | 23 | `qa-4124812d-af6e-44a8-ae21-ba60eab492dd` |
| 38 | `GET /v1/accounts/me` | 200 | 22 | `qa-ad4d3cc8-098b-4f17-a3c5-115f2d715a42` |
| 39 | `GET /v1/accounts/me` | 200 | 21 | `qa-50bc754f-2f9e-42fb-8129-6b39f5cfea45` |
| 40 | `GET /v1/accounts/me` | 200 | 13 | `qa-9f572a55-98f5-44b6-8b55-d87adaec35f4` |
| 41 | `GET /v1/accounts/me` | 200 | 13 | `qa-9e769be6-fbc9-4d65-94c2-88b4f2ffd6eb` |
| 42 | `GET /v1/accounts/me` | 200 | 2 | `qa-0eeff931-9225-409b-a9a7-175731e67316` |
| 43 | `GET /v1/accounts/me` | 200 | 6 | `qa-c47abccc-6138-410e-8176-c625db960004` |
| 44 | `GET /v1/accounts/me` | 200 | 5 | `qa-91796fcc-a966-4a43-85cb-e20f9c6c2f6d` |
| 45 | `GET /v1/accounts/me` | 200 | 10 | `qa-96e9bd40-5184-490b-8185-24db0feb72a2` |
| 46 | `GET /v1/accounts/me` | 200 | 4 | `qa-8c1c22b1-a8aa-4fa7-a9c2-1764aadf92b0` |
| 47 | `GET /v1/accounts/me` | 200 | 6 | `qa-b30cbbae-b819-4e65-8546-98be4db04dbb` |
| 48 | `GET /v1/accounts/me` | 200 | 8 | `qa-58444513-4958-45b0-884f-e823bb035829` |
| 49 | `GET /v1/accounts/me` | 200 | 10 | `qa-bf909049-c201-4d0b-a60b-8f8932dcc843` |
| 50 | `GET /v1/accounts/me` | 200 | 5 | `qa-5262c5a8-ddf8-4f9a-a943-9461f32433cf` |
| 51 | `GET /v1/accounts/me` | 200 | 8 | `qa-a38d5611-a4af-4e47-b7e1-7499a4aa7008` |
| 52 | `GET /v1/accounts/me` | 200 | 13 | `qa-92c672bf-6b99-4ffe-a627-f558a5ed3323` |
| 53 | `GET /v1/accounts/me` | 200 | 7 | `qa-dbb57a8c-be6c-439e-846b-65d66fa52c0b` |
| 54 | `GET /v1/accounts/me` | 200 | 7 | `qa-7d650e2e-38e7-411c-bb14-ecca99390098` |
| 55 | `GET /v1/accounts/me` | 200 | 2 | `qa-bef843a6-58c1-4067-86db-5c4040ead9b5` |
| 56 | `GET /v1/accounts/me` | 200 | 14 | `qa-6c3409a5-b430-4afe-ad2e-4f05b16784b8` |
| 57 | `GET /v1/accounts/me` | 200 | 11 | `qa-7b63106c-d83d-4938-a64d-7e96eb5d7867` |
| 58 | `GET /v1/accounts/me` | 200 | 7 | `qa-56ccdb18-5265-4740-b5cb-cad64fd99445` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-1ce98f0f-e845-4c4f-9732-8d1e523d55d0` |
| 60 | `GET /v1/accounts/me` | 200 | 6 | `qa-3fd2c462-b1c1-42dc-83a6-0883392efc0b` |
| 61 | `GET /v1/accounts/me` | 200 | 2 | `qa-75981e50-1d50-48ec-9779-71bccf89be2e` |
| 62 | `GET /v1/accounts/me` | 200 | 2 | `qa-8a0e3042-465c-48cb-ae73-4c43151ada99` |
| 63 | `GET /v1/accounts/me` | 200 | 3 | `qa-49520758-a87d-4494-9a6f-35804cb4a08e` |
| 64 | `GET /v1/accounts/me` | 429 | 8 | `qa-c5bc03d9-8abb-4514-8106-48a1e7a7652c` |
| 65 | `POST /v1/auth/token` | 429 | 7 | `qa-f56e720a-d2fe-4b43-a2b1-92f7659028fa` |
| 66 | `POST /v1/accounts` | 429 | 7 | `qa-067fb9dc-cf2b-4f62-b5ec-7b3d6d1342a2` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-f95ef1d9-9202-497e-b9c7-d32c26261c34` |
| 68 | `PATCH /v1/accounts/me` | 429 | 5 | `qa-3b8a8944-1922-4bc8-8017-864c3908b549` |
| 69 | `DELETE /v1/accounts/me` | 429 | 3 | `qa-6f5a3369-19a0-4796-8b9e-7dedaf61a193` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 6 | `qa-1272f874-ae42-49c7-866b-e479a561a295` |
| 71 | `POST /v1/conversations` | 429 | 3 | `qa-16c8caa7-2e22-4c07-93cb-a159e89c7b01` |
| 72 | `GET /v1/conversations` | 429 | 3 | `qa-581a3ba4-601b-4c36-97e8-bca835e664eb` |
| 73 | `GET /v1/conversations/{id}` | 429 | 5 | `qa-46a91732-f2d5-4c1e-a973-40d16ad3e680` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 3 | `qa-d33a003a-4fd0-4873-976f-4a922fabab9c` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 3 | `qa-6aa18c13-cfc7-4a8d-9912-62040a60bbf0` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 3 | `qa-8b1b486d-350f-4ebc-9bd5-e17d5251f3bd` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-69e6d323-10a5-472d-9fb5-85e4fc61bdb3` |
| 78 | `GET /v1/credits/balance` | 429 | 3 | `qa-04b85c5e-b513-48a8-b55e-b048d177cd7e` |
| 79 | `GET /v1/credits/ledger` | 429 | 3 | `qa-1fd92261-8f7f-46a5-abf2-252300e9d92b` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-016dcd40-1bc1-4c48-87b3-d7af2746f420` |
| 81 | `GET /v1/admin/stats` | 429 | 3 | `qa-5d914765-4ee0-4271-ad64-44fc2cfa05cb` |
| 82 | `GET /v1/accounts/me` | 429 | 3 | `qa-1e675bf7-abf2-44f5-88bc-3a4114e31e5f` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-72b9bb69-bdb7-4b48-8f77-7386537e01a5` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-51935dbd-d52a-4aaa-8d4f-e741d79d296c` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-7321f086-1d62-4b39-b635-f1508857b8c5` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-c1a8d09e-8cb7-4e26-a23d-36c75928e1e2` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-94005174-0f4e-4324-8413-7bb1455b4962` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-7cd1bae9-29f4-4ba2-9afe-70372d190ac3` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-190d58ee-1290-4de0-b914-ec25d9188a86` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-5d39d8d4-ae3d-4511-941f-107bd293f67f` |
| 91 | `GET /v1/accounts/me` | 429 | 5 | `qa-0cf6154f-8479-4400-8984-cbf75c131215` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-31a1e761-327f-46e0-98b0-4424b0efd8ad` |
| 93 | `GET /v1/accounts/me` | 429 | 3 | `qa-9282d87b-33a1-499f-b8c3-991e939a1fe7` |
| 94 | `GET /v1/accounts/me` | 429 | 6 | `qa-31d66b30-42ff-4392-92cf-5946ed1efa7a` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-985fcde0-0e42-4ab1-b404-0b3f6bdf2040` |
| 96 | `GET /v1/accounts/me` | 429 | 6 | `qa-29b4821d-daa6-4802-9868-1d6872749cc2` |
| 97 | `GET /v1/accounts/me` | 429 | 4 | `qa-070919ab-75eb-4463-995a-56c9ec357e23` |
| 98 | `GET /v1/accounts/me` | 200 | 5 | `qa-ce202e49-187f-402c-9be4-210f055f5d69` |
| 99 | `POST /v1/auth/token` | 200 | 7 | `qa-21a83876-6c88-49eb-b55b-6bb79ca0424e` |
| 100 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-ea25c612-ca60-4836-aba8-0a859cffc68a` |
| 101 | `POST /v1/auth/token` | 401 | 5 | `qa-b1115931-58e6-4803-8963-0a675943b84f` |
| 102 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-042a5828-d02b-439a-b282-0274513d6d82` |
| 103 | `POST /v1/auth/token` | 401 | 4 | `qa-9504384b-9efa-468f-bdc3-01a3230d3178` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-46528215-9aa5-4501-8d2f-78a944bc8fb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46528215-9aa5-4501-8d2f-78a944bc8fb4
Content-Type: application/json

--- request body ---
{"handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-46528215-9aa5-4501-8d2f-78a944bc8fb4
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
Location: /v1/accounts/qa-4174cac00dd1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-86ac4430-c6b4-457f-be41-78cac87a1e93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86ac4430-c6b4-457f-be41-78cac87a1e93
Content-Type: application/json

--- request body ---
{"handle":"qa-0b9f587896ca","displayName":"QA 0b9f587896ca","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-86ac4430-c6b4-457f-be41-78cac87a1e93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Location: /v1/accounts/qa-0b9f587896ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee1f27db-805f-4789-8e8e-741d797268ed","handle":"qa-0b9f587896ca","displayName":"QA 0b9f587896ca","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.296510594Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bb82e5bc-67a4-4fda-85c3-1533de7ebe31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb82e5bc-67a4-4fda-85c3-1533de7ebe31
Content-Type: application/json

--- request body ---
{"handle":"qa-4174cac00dd1","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb82e5bc-67a4-4fda-85c3-1533de7ebe31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5ffe712e-bad0-422b-8852-e0954955fb92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ffe712e-bad0-422b-8852-e0954955fb92
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0b9f587896ca","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ffe712e-bad0-422b-8852-e0954955fb92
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
Location: /v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705","subject":"Error contract","status":"open","region":"eu","participants":["qa-4174cac00dd1","qa-0b9f587896ca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.343737870Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-30b3eec3-ee53-478c-bec5-425b2704c620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30b3eec3-ee53-478c-bec5-425b2704c620
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-30b3eec3-ee53-478c-bec5-425b2704c620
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-1780a008-1e1f-4644-9621-e8b09746f84e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1780a008-1e1f-4644-9621-e8b09746f84e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1780a008-1e1f-4644-9621-e8b09746f84e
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbcf502d-b634-4103-92ce-9be7bdc675bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbcf502d-b634-4103-92ce-9be7bdc675bc
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbcf502d-b634-4103-92ce-9be7bdc675bc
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-a711df9a-496a-4ee7-9ca7-a8bb8f6f173b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a711df9a-496a-4ee7-9ca7-a8bb8f6f173b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a711df9a-496a-4ee7-9ca7-a8bb8f6f173b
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-b3aedc3c-5fd4-46ae-bc7c-c5b4d4de2b8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3aedc3c-5fd4-46ae-bc7c-c5b4d4de2b8c
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3aedc3c-5fd4-46ae-bc7c-c5b4d4de2b8c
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-3aa654cc-a9ec-4806-8999-a734d444bb80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aa654cc-a9ec-4806-8999-a734d444bb80
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3aa654cc-a9ec-4806-8999-a734d444bb80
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-90a2d0cc-8b94-463c-8077-0c4f05e02614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90a2d0cc-8b94-463c-8077-0c4f05e02614
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-90a2d0cc-8b94-463c-8077-0c4f05e02614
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-d84c5582-ffb5-48a2-8a2c-4da83136c861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d84c5582-ffb5-48a2-8a2c-4da83136c861
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d84c5582-ffb5-48a2-8a2c-4da83136c861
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-17ba3302-30b5-4712-b1f9-91366a528970

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17ba3302-30b5-4712-b1f9-91366a528970
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-17ba3302-30b5-4712-b1f9-91366a528970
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-48d241aa-3bf8-415e-a34f-1ed21f1a73b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48d241aa-3bf8-415e-a34f-1ed21f1a73b8
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-48d241aa-3bf8-415e-a34f-1ed21f1a73b8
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-da3b2dfd-ef61-4100-b4ea-d4329f4f405f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da3b2dfd-ef61-4100-b4ea-d4329f4f405f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-da3b2dfd-ef61-4100-b4ea-d4329f4f405f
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-d50ddeb5-7067-42d6-a54c-ef0894c0695d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d50ddeb5-7067-42d6-a54c-ef0894c0695d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d50ddeb5-7067-42d6-a54c-ef0894c0695d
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6c5ff90-5099-4488-a1c8-063c4bd318f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6c5ff90-5099-4488-a1c8-063c4bd318f4
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6c5ff90-5099-4488-a1c8-063c4bd318f4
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-1319f391-6727-4a0f-9577-a1a1fed7365b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1319f391-6727-4a0f-9577-a1a1fed7365b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1319f391-6727-4a0f-9577-a1a1fed7365b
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-06c528de-cb02-4b7b-b2d1-b014feeac5b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06c528de-cb02-4b7b-b2d1-b014feeac5b0
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-06c528de-cb02-4b7b-b2d1-b014feeac5b0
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c37dfda-62a3-40a9-9a64-03a3dcde94b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c37dfda-62a3-40a9-9a64-03a3dcde94b2
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c37dfda-62a3-40a9-9a64-03a3dcde94b2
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-79ccf740-925e-4d6b-b18c-72902a5888fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79ccf740-925e-4d6b-b18c-72902a5888fb
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-79ccf740-925e-4d6b-b18c-72902a5888fb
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-570a8934-163a-4bfb-b73d-5418de844dcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-570a8934-163a-4bfb-b73d-5418de844dcb
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-570a8934-163a-4bfb-b73d-5418de844dcb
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-16da27c2-19c2-4780-be60-a823096133dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16da27c2-19c2-4780-be60-a823096133dc
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-16da27c2-19c2-4780-be60-a823096133dc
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-02db0c81-d3fc-4123-a4af-d80eb0054df9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02db0c81-d3fc-4123-a4af-d80eb0054df9
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-02db0c81-d3fc-4123-a4af-d80eb0054df9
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-60a73e00-b9fc-4de6-9dac-828ab5634898

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60a73e00-b9fc-4de6-9dac-828ab5634898
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-60a73e00-b9fc-4de6-9dac-828ab5634898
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-72f83386-42ed-4e42-89bc-b14a7e8f41da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f83386-42ed-4e42-89bc-b14a7e8f41da
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-72f83386-42ed-4e42-89bc-b14a7e8f41da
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ac4f65b-230b-43de-920e-367e540c1dca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ac4f65b-230b-43de-920e-367e540c1dca
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ac4f65b-230b-43de-920e-367e540c1dca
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-b1d2acca-e669-4d2c-ac6f-a3d96385faea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1d2acca-e669-4d2c-ac6f-a3d96385faea
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1d2acca-e669-4d2c-ac6f-a3d96385faea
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f2bc6c8-6543-4103-ae78-73fd73e28012

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f2bc6c8-6543-4103-ae78-73fd73e28012
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f2bc6c8-6543-4103-ae78-73fd73e28012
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-d216672a-0f5c-4853-b31b-51d6e99b9138

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d216672a-0f5c-4853-b31b-51d6e99b9138
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d216672a-0f5c-4853-b31b-51d6e99b9138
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-dafc8054-5722-4eef-997e-d57ccebb643d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dafc8054-5722-4eef-997e-d57ccebb643d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-dafc8054-5722-4eef-997e-d57ccebb643d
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-aacb9bd9-947c-4954-86d8-824550bd46d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aacb9bd9-947c-4954-86d8-824550bd46d9
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-aacb9bd9-947c-4954-86d8-824550bd46d9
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-479d1c1b-9792-48b9-b891-c5d07b4af910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-479d1c1b-9792-48b9-b891-c5d07b4af910
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-479d1c1b-9792-48b9-b891-c5d07b4af910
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-383bb7e4-356d-46c3-a7ee-ced7a00b5bd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-383bb7e4-356d-46c3-a7ee-ced7a00b5bd4
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-383bb7e4-356d-46c3-a7ee-ced7a00b5bd4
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-ebb272e3-7f63-4bb5-8f02-128452a935f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebb272e3-7f63-4bb5-8f02-128452a935f3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebb272e3-7f63-4bb5-8f02-128452a935f3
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7a3e8a0-f3f7-4987-80d5-973d42a7eba7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7a3e8a0-f3f7-4987-80d5-973d42a7eba7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7a3e8a0-f3f7-4987-80d5-973d42a7eba7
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-4124812d-af6e-44a8-ae21-ba60eab492dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4124812d-af6e-44a8-ae21-ba60eab492dd
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4124812d-af6e-44a8-ae21-ba60eab492dd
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad4d3cc8-098b-4f17-a3c5-115f2d715a42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad4d3cc8-098b-4f17-a3c5-115f2d715a42
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad4d3cc8-098b-4f17-a3c5-115f2d715a42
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-50bc754f-2f9e-42fb-8129-6b39f5cfea45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50bc754f-2f9e-42fb-8129-6b39f5cfea45
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-50bc754f-2f9e-42fb-8129-6b39f5cfea45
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f572a55-98f5-44b6-8b55-d87adaec35f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f572a55-98f5-44b6-8b55-d87adaec35f4
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f572a55-98f5-44b6-8b55-d87adaec35f4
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e769be6-fbc9-4d65-94c2-88b4f2ffd6eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e769be6-fbc9-4d65-94c2-88b4f2ffd6eb
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e769be6-fbc9-4d65-94c2-88b4f2ffd6eb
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-0eeff931-9225-409b-a9a7-175731e67316

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eeff931-9225-409b-a9a7-175731e67316
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0eeff931-9225-409b-a9a7-175731e67316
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-c47abccc-6138-410e-8176-c625db960004

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c47abccc-6138-410e-8176-c625db960004
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c47abccc-6138-410e-8176-c625db960004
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-91796fcc-a966-4a43-85cb-e20f9c6c2f6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91796fcc-a966-4a43-85cb-e20f9c6c2f6d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-91796fcc-a966-4a43-85cb-e20f9c6c2f6d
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-96e9bd40-5184-490b-8185-24db0feb72a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96e9bd40-5184-490b-8185-24db0feb72a2
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-96e9bd40-5184-490b-8185-24db0feb72a2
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-8c1c22b1-a8aa-4fa7-a9c2-1764aadf92b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c1c22b1-a8aa-4fa7-a9c2-1764aadf92b0
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c1c22b1-a8aa-4fa7-a9c2-1764aadf92b0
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-b30cbbae-b819-4e65-8546-98be4db04dbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b30cbbae-b819-4e65-8546-98be4db04dbb
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b30cbbae-b819-4e65-8546-98be4db04dbb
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-58444513-4958-45b0-884f-e823bb035829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58444513-4958-45b0-884f-e823bb035829
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-58444513-4958-45b0-884f-e823bb035829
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf909049-c201-4d0b-a60b-8f8932dcc843

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf909049-c201-4d0b-a60b-8f8932dcc843
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf909049-c201-4d0b-a60b-8f8932dcc843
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-5262c5a8-ddf8-4f9a-a943-9461f32433cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5262c5a8-ddf8-4f9a-a943-9461f32433cf
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5262c5a8-ddf8-4f9a-a943-9461f32433cf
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-a38d5611-a4af-4e47-b7e1-7499a4aa7008

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a38d5611-a4af-4e47-b7e1-7499a4aa7008
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a38d5611-a4af-4e47-b7e1-7499a4aa7008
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-92c672bf-6b99-4ffe-a627-f558a5ed3323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92c672bf-6b99-4ffe-a627-f558a5ed3323
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-92c672bf-6b99-4ffe-a627-f558a5ed3323
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-dbb57a8c-be6c-439e-846b-65d66fa52c0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbb57a8c-be6c-439e-846b-65d66fa52c0b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbb57a8c-be6c-439e-846b-65d66fa52c0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d650e2e-38e7-411c-bb14-ecca99390098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d650e2e-38e7-411c-bb14-ecca99390098
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d650e2e-38e7-411c-bb14-ecca99390098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-bef843a6-58c1-4067-86db-5c4040ead9b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bef843a6-58c1-4067-86db-5c4040ead9b5
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bef843a6-58c1-4067-86db-5c4040ead9b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c3409a5-b430-4afe-ad2e-4f05b16784b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c3409a5-b430-4afe-ad2e-4f05b16784b8
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c3409a5-b430-4afe-ad2e-4f05b16784b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b63106c-d83d-4938-a64d-7e96eb5d7867

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b63106c-d83d-4938-a64d-7e96eb5d7867
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b63106c-d83d-4938-a64d-7e96eb5d7867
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-56ccdb18-5265-4740-b5cb-cad64fd99445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56ccdb18-5265-4740-b5cb-cad64fd99445
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-56ccdb18-5265-4740-b5cb-cad64fd99445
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ce98f0f-e845-4c4f-9732-8d1e523d55d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ce98f0f-e845-4c4f-9732-8d1e523d55d0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ce98f0f-e845-4c4f-9732-8d1e523d55d0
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-3fd2c462-b1c1-42dc-83a6-0883392efc0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fd2c462-b1c1-42dc-83a6-0883392efc0b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fd2c462-b1c1-42dc-83a6-0883392efc0b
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-75981e50-1d50-48ec-9779-71bccf89be2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75981e50-1d50-48ec-9779-71bccf89be2e
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-75981e50-1d50-48ec-9779-71bccf89be2e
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a0e3042-465c-48cb-ae73-4c43151ada99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a0e3042-465c-48cb-ae73-4c43151ada99
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a0e3042-465c-48cb-ae73-4c43151ada99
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-49520758-a87d-4494-9a6f-35804cb4a08e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49520758-a87d-4494-9a6f-35804cb4a08e
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-49520758-a87d-4494-9a6f-35804cb4a08e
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-c5bc03d9-8abb-4514-8106-48a1e7a7652c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5bc03d9-8abb-4514-8106-48a1e7a7652c
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5bc03d9-8abb-4514-8106-48a1e7a7652c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c5bc03d9-8abb-4514-8106-48a1e7a7652c"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-f56e720a-d2fe-4b43-a2b1-92f7659028fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f56e720a-d2fe-4b43-a2b1-92f7659028fa
Content-Type: application/json

--- request body ---
{"handle":"qa-4174cac00dd1","password":"****"}

--- response: 429 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f56e720a-d2fe-4b43-a2b1-92f7659028fa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-f56e720a-d2fe-4b43-a2b1-92f7659028fa"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-067fb9dc-cf2b-4f62-b5ec-7b3d6d1342a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-067fb9dc-cf2b-4f62-b5ec-7b3d6d1342a2
Content-Type: application/json

--- request body ---
{"handle":"qa-62aab4a43f5c","displayName":"QA 62aab4a43f5c","password":"****","region":"eu"}

--- response: 429 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-067fb9dc-cf2b-4f62-b5ec-7b3d6d1342a2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-067fb9dc-cf2b-4f62-b5ec-7b3d6d1342a2"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-f95ef1d9-9202-497e-b9c7-d32c26261c34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f95ef1d9-9202-497e-b9c7-d32c26261c34
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f95ef1d9-9202-497e-b9c7-d32c26261c34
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f95ef1d9-9202-497e-b9c7-d32c26261c34"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3b8a8944-1922-4bc8-8017-864c3908b549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b8a8944-1922-4bc8-8017-864c3908b549
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b8a8944-1922-4bc8-8017-864c3908b549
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3b8a8944-1922-4bc8-8017-864c3908b549"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6f5a3369-19a0-4796-8b9e-7dedaf61a193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f5a3369-19a0-4796-8b9e-7dedaf61a193
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f5a3369-19a0-4796-8b9e-7dedaf61a193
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6f5a3369-19a0-4796-8b9e-7dedaf61a193"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-4174cac00dd1
correlation: qa-1272f874-ae42-49c7-866b-e479a561a295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1272f874-ae42-49c7-866b-e479a561a295
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1272f874-ae42-49c7-866b-e479a561a295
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-4174cac00dd1","correlationId":"qa-1272f874-ae42-49c7-866b-e479a561a295"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-16c8caa7-2e22-4c07-93cb-a159e89c7b01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16c8caa7-2e22-4c07-93cb-a159e89c7b01
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4174cac00dd1","subject":"Probe","message":"Hi"}

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16c8caa7-2e22-4c07-93cb-a159e89c7b01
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-16c8caa7-2e22-4c07-93cb-a159e89c7b01"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-581a3ba4-601b-4c36-97e8-bca835e664eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-581a3ba4-601b-4c36-97e8-bca835e664eb
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-581a3ba4-601b-4c36-97e8-bca835e664eb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-581a3ba4-601b-4c36-97e8-bca835e664eb"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705
correlation: qa-46a91732-f2d5-4c1e-a973-40d16ad3e680

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46a91732-f2d5-4c1e-a973-40d16ad3e680
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-46a91732-f2d5-4c1e-a973-40d16ad3e680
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705","correlationId":"qa-46a91732-f2d5-4c1e-a973-40d16ad3e680"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705/messages
correlation: qa-d33a003a-4fd0-4873-976f-4a922fabab9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d33a003a-4fd0-4873-976f-4a922fabab9c
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d33a003a-4fd0-4873-976f-4a922fabab9c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705/messages","correlationId":"qa-d33a003a-4fd0-4873-976f-4a922fabab9c"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705/messages
correlation: qa-6aa18c13-cfc7-4a8d-9912-62040a60bbf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aa18c13-cfc7-4a8d-9912-62040a60bbf0
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6aa18c13-cfc7-4a8d-9912-62040a60bbf0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705/messages","correlationId":"qa-6aa18c13-cfc7-4a8d-9912-62040a60bbf0"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705/read
correlation: qa-8b1b486d-350f-4ebc-9bd5-e17d5251f3bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b1b486d-350f-4ebc-9bd5-e17d5251f3bd
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b1b486d-350f-4ebc-9bd5-e17d5251f3bd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705/read","correlationId":"qa-8b1b486d-350f-4ebc-9bd5-e17d5251f3bd"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705/close
correlation: qa-69e6d323-10a5-472d-9fb5-85e4fc61bdb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69e6d323-10a5-472d-9fb5-85e4fc61bdb3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69e6d323-10a5-472d-9fb5-85e4fc61bdb3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d72e9c9b-cfb2-453f-8969-c8aa6bec5705/close","correlationId":"qa-69e6d323-10a5-472d-9fb5-85e4fc61bdb3"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-04b85c5e-b513-48a8-b55e-b048d177cd7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04b85c5e-b513-48a8-b55e-b048d177cd7e
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04b85c5e-b513-48a8-b55e-b048d177cd7e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-04b85c5e-b513-48a8-b55e-b048d177cd7e"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-1fd92261-8f7f-46a5-abf2-252300e9d92b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fd92261-8f7f-46a5-abf2-252300e9d92b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1fd92261-8f7f-46a5-abf2-252300e9d92b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-1fd92261-8f7f-46a5-abf2-252300e9d92b"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-016dcd40-1bc1-4c48-87b3-d7af2746f420

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3becb734cce34ba9b43a1dae79f7d511
X-Correlation-Id: qa-016dcd40-1bc1-4c48-87b3-d7af2746f420
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-016dcd40-1bc1-4c48-87b3-d7af2746f420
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-016dcd40-1bc1-4c48-87b3-d7af2746f420"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-5d914765-4ee0-4271-ad64-44fc2cfa05cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d914765-4ee0-4271-ad64-44fc2cfa05cb
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d914765-4ee0-4271-ad64-44fc2cfa05cb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-5d914765-4ee0-4271-ad64-44fc2cfa05cb"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e675bf7-abf2-44f5-88bc-3a4114e31e5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e675bf7-abf2-44f5-88bc-3a4114e31e5f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e675bf7-abf2-44f5-88bc-3a4114e31e5f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1e675bf7-abf2-44f5-88bc-3a4114e31e5f"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-72b9bb69-bdb7-4b48-8f77-7386537e01a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72b9bb69-bdb7-4b48-8f77-7386537e01a5
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72b9bb69-bdb7-4b48-8f77-7386537e01a5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-72b9bb69-bdb7-4b48-8f77-7386537e01a5"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-51935dbd-d52a-4aaa-8d4f-e741d79d296c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51935dbd-d52a-4aaa-8d4f-e741d79d296c
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51935dbd-d52a-4aaa-8d4f-e741d79d296c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-51935dbd-d52a-4aaa-8d4f-e741d79d296c"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-7321f086-1d62-4b39-b635-f1508857b8c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7321f086-1d62-4b39-b635-f1508857b8c5
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7321f086-1d62-4b39-b635-f1508857b8c5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7321f086-1d62-4b39-b635-f1508857b8c5"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1a8d09e-8cb7-4e26-a23d-36c75928e1e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1a8d09e-8cb7-4e26-a23d-36c75928e1e2
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1a8d09e-8cb7-4e26-a23d-36c75928e1e2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c1a8d09e-8cb7-4e26-a23d-36c75928e1e2"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-94005174-0f4e-4324-8413-7bb1455b4962

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94005174-0f4e-4324-8413-7bb1455b4962
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94005174-0f4e-4324-8413-7bb1455b4962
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-94005174-0f4e-4324-8413-7bb1455b4962"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-7cd1bae9-29f4-4ba2-9afe-70372d190ac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cd1bae9-29f4-4ba2-9afe-70372d190ac3
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7cd1bae9-29f4-4ba2-9afe-70372d190ac3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7cd1bae9-29f4-4ba2-9afe-70372d190ac3"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-190d58ee-1290-4de0-b914-ec25d9188a86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-190d58ee-1290-4de0-b914-ec25d9188a86
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-190d58ee-1290-4de0-b914-ec25d9188a86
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-190d58ee-1290-4de0-b914-ec25d9188a86"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d39d8d4-ae3d-4511-941f-107bd293f67f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d39d8d4-ae3d-4511-941f-107bd293f67f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d39d8d4-ae3d-4511-941f-107bd293f67f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5d39d8d4-ae3d-4511-941f-107bd293f67f"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-0cf6154f-8479-4400-8984-cbf75c131215

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cf6154f-8479-4400-8984-cbf75c131215
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0cf6154f-8479-4400-8984-cbf75c131215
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0cf6154f-8479-4400-8984-cbf75c131215"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-31a1e761-327f-46e0-98b0-4424b0efd8ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31a1e761-327f-46e0-98b0-4424b0efd8ad
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31a1e761-327f-46e0-98b0-4424b0efd8ad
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-31a1e761-327f-46e0-98b0-4424b0efd8ad"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-9282d87b-33a1-499f-b8c3-991e939a1fe7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9282d87b-33a1-499f-b8c3-991e939a1fe7
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9282d87b-33a1-499f-b8c3-991e939a1fe7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9282d87b-33a1-499f-b8c3-991e939a1fe7"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-31d66b30-42ff-4392-92cf-5946ed1efa7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31d66b30-42ff-4392-92cf-5946ed1efa7a
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31d66b30-42ff-4392-92cf-5946ed1efa7a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-31d66b30-42ff-4392-92cf-5946ed1efa7a"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-985fcde0-0e42-4ab1-b404-0b3f6bdf2040

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-985fcde0-0e42-4ab1-b404-0b3f6bdf2040
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-985fcde0-0e42-4ab1-b404-0b3f6bdf2040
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-985fcde0-0e42-4ab1-b404-0b3f6bdf2040"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-29b4821d-daa6-4802-9868-1d6872749cc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29b4821d-daa6-4802-9868-1d6872749cc2
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29b4821d-daa6-4802-9868-1d6872749cc2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-29b4821d-daa6-4802-9868-1d6872749cc2"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-070919ab-75eb-4463-995a-56c9ec357e23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-070919ab-75eb-4463-995a-56c9ec357e23
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-070919ab-75eb-4463-995a-56c9ec357e23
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-070919ab-75eb-4463-995a-56c9ec357e23"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce202e49-187f-402c-9be4-210f055f5d69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce202e49-187f-402c-9be4-210f055f5d69
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce202e49-187f-402c-9be4-210f055f5d69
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

{"id":"acc_6b05ea59-0ef5-483d-a93f-fb27838139f7","handle":"qa-4174cac00dd1","displayName":"QA 4174cac00dd1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.261540114Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-21a83876-6c88-49eb-b55b-6bb79ca0424e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21a83876-6c88-49eb-b55b-6bb79ca0424e
Content-Type: application/json

--- request body ---
{"handle":"qa-0b9f587896ca","password":"****"}

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-21a83876-6c88-49eb-b55b-6bb79ca0424e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee1f27db-805f-4789-8e8e-741d797268ed"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ea25c612-ca60-4836-aba8-0a859cffc68a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea25c612-ca60-4836-aba8-0a859cffc68a
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ea25c612-ca60-4836-aba8-0a859cffc68a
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
correlation: qa-b1115931-58e6-4803-8963-0a675943b84f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1115931-58e6-4803-8963-0a675943b84f
Content-Type: application/json

--- request body ---
{"handle":"qa-0b9f587896ca","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1115931-58e6-4803-8963-0a675943b84f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1115931-58e6-4803-8963-0a675943b84f"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-042a5828-d02b-439a-b282-0274513d6d82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-042a5828-d02b-439a-b282-0274513d6d82
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-042a5828-d02b-439a-b282-0274513d6d82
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
correlation: qa-9504384b-9efa-468f-bdc3-01a3230d3178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9504384b-9efa-468f-bdc3-01a3230d3178
Content-Type: application/json

--- request body ---
{"handle":"qa-4174cac00dd1","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9504384b-9efa-468f-bdc3-01a3230d3178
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9504384b-9efa-468f-bdc3-01a3230d3178"}
```
