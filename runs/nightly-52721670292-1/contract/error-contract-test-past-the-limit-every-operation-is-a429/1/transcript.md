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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-5075cf4b-65d7-4f7d-a1da-abc92e7873da` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-3d1b739d-f029-4558-978b-baedc2351d12` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-b8e73b82-e1ed-4dab-8228-b40923232011` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-1e083d4d-b22f-42fe-8b16-cd19cc3ac7b7` |
| 5 | `GET /v1/accounts/me` | 200 | 21 | `qa-01e1028a-833b-48e9-84aa-4a5197d08354` |
| 6 | `GET /v1/accounts/me` | 200 | 38 | `qa-4a133d26-1636-473e-8534-8a02d0cd4b24` |
| 7 | `GET /v1/accounts/me` | 200 | 11 | `qa-c05f268f-3435-4680-bcce-8a0221734ec9` |
| 8 | `GET /v1/accounts/me` | 200 | 16 | `qa-14589e66-9c66-40b2-ab9c-e577aff1698b` |
| 9 | `GET /v1/accounts/me` | 200 | 6 | `qa-61c4c890-e7de-41a8-a75d-58cba5e0a067` |
| 10 | `GET /v1/accounts/me` | 200 | 22 | `qa-ddd502a0-e688-484d-a873-5add4af0f537` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-62414d24-80a8-4674-b78f-e6271a486291` |
| 12 | `GET /v1/accounts/me` | 200 | 22 | `qa-02acbee3-bf34-4493-a196-c0eda8954788` |
| 13 | `GET /v1/accounts/me` | 200 | 33 | `qa-2960990e-9194-4a4f-b8bf-8bf4617aef32` |
| 14 | `GET /v1/accounts/me` | 200 | 6 | `qa-b7a6e52e-1667-4bc8-94c3-54b6114afe09` |
| 15 | `GET /v1/accounts/me` | 200 | 21 | `qa-ac3c3eea-ec32-435a-8224-42e895d0f759` |
| 16 | `GET /v1/accounts/me` | 200 | 9 | `qa-43bb3def-4535-4a2c-b9ec-d502c27e2645` |
| 17 | `GET /v1/accounts/me` | 200 | 20 | `qa-cb981eb5-b8f4-4306-967a-38011b379498` |
| 18 | `GET /v1/accounts/me` | 200 | 10 | `qa-4ed96ea9-97e6-4201-935e-dcc08afa4b03` |
| 19 | `GET /v1/accounts/me` | 200 | 10 | `qa-fcc73bdb-6925-40ae-b095-0529a046342c` |
| 20 | `GET /v1/accounts/me` | 200 | 21 | `qa-232a06ae-4b37-4262-ac5f-3a6e1b76e08c` |
| 21 | `GET /v1/accounts/me` | 200 | 11 | `qa-0b02f0b1-b132-412f-a6a7-92f0558452a7` |
| 22 | `GET /v1/accounts/me` | 200 | 22 | `qa-a80c1306-d891-40ec-8bed-5a2a15f24e7a` |
| 23 | `GET /v1/accounts/me` | 200 | 22 | `qa-3416293f-5219-4f7b-be54-d42ff09c1bcd` |
| 24 | `GET /v1/accounts/me` | 200 | 6 | `qa-30c95a64-3a21-49af-bd3e-eeb3bc9136e9` |
| 25 | `GET /v1/accounts/me` | 200 | 11 | `qa-f8874786-14d6-4ff5-91d3-ccad6cec1daa` |
| 26 | `GET /v1/accounts/me` | 200 | 20 | `qa-11813301-0a33-4d1a-99dd-c158b5cf9862` |
| 27 | `GET /v1/accounts/me` | 200 | 21 | `qa-c3481618-ff4a-449d-8789-32a621284c43` |
| 28 | `GET /v1/accounts/me` | 200 | 19 | `qa-d445f71d-360e-4fa8-bcf5-7db44165255a` |
| 29 | `GET /v1/accounts/me` | 200 | 14 | `qa-21d5b2e6-34ea-4451-9b46-7406d108e4ef` |
| 30 | `GET /v1/accounts/me` | 200 | 16 | `qa-574fb5d5-3dd6-4e9c-9569-72877296da23` |
| 31 | `GET /v1/accounts/me` | 200 | 28 | `qa-6eceef4d-a3a4-46b7-95e3-1da6ce7a3f16` |
| 32 | `GET /v1/accounts/me` | 200 | 19 | `qa-543a330f-9de5-4d1c-b7fb-ced48c05b5cd` |
| 33 | `GET /v1/accounts/me` | 200 | 13 | `qa-8d5cad4f-a2eb-46e1-a5e3-ab1e97cc8614` |
| 34 | `GET /v1/accounts/me` | 200 | 13 | `qa-1ce52aaf-240b-44b6-8ae4-46bf63ad8c82` |
| 35 | `GET /v1/accounts/me` | 200 | 9 | `qa-f15df3f4-25fd-4c60-8b77-4840e0bbc28f` |
| 36 | `GET /v1/accounts/me` | 200 | 26 | `qa-3b75d7d3-88bb-41cd-ba44-2a1e481be075` |
| 37 | `GET /v1/accounts/me` | 200 | 12 | `qa-5ece7320-feae-4ef4-86af-ddda0a755ebf` |
| 38 | `GET /v1/accounts/me` | 200 | 12 | `qa-85e3c790-f12a-4053-bf9d-1bca7c07d26c` |
| 39 | `GET /v1/accounts/me` | 200 | 16 | `qa-490c87bb-f573-4b6e-b2cb-7e9ed1cc440a` |
| 40 | `GET /v1/accounts/me` | 200 | 9 | `qa-28c717fe-d9aa-4dda-9f5e-e85a96b17ea1` |
| 41 | `GET /v1/accounts/me` | 200 | 10 | `qa-2fc36946-608e-4eca-94ab-3f084901b433` |
| 42 | `GET /v1/accounts/me` | 200 | 12 | `qa-97df6e21-5f7f-4010-9247-d0be786717c9` |
| 43 | `GET /v1/accounts/me` | 200 | 14 | `qa-2a698be6-9da1-4aee-aa51-6296690f01b7` |
| 44 | `GET /v1/accounts/me` | 200 | 12 | `qa-3c5ed177-b672-4bcd-b347-5df306af61ef` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-b735a2aa-2f5c-4ed7-a400-97892e14d2ab` |
| 46 | `GET /v1/accounts/me` | 200 | 12 | `qa-aa1a2330-0868-4f7c-9824-52c0cc6e47ba` |
| 47 | `GET /v1/accounts/me` | 200 | 10 | `qa-dbe881e3-98cb-4153-b2c5-055b6c3bcfd1` |
| 48 | `GET /v1/accounts/me` | 200 | 21 | `qa-2bc497d5-7798-499b-86a8-47c98bcb95b0` |
| 49 | `GET /v1/accounts/me` | 200 | 12 | `qa-79a8b521-a018-4d63-8bf8-00accf0320fd` |
| 50 | `GET /v1/accounts/me` | 200 | 9 | `qa-5309f8d6-0fcf-41a0-a9ff-ab9a1139101e` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-e9303194-84e8-4bbc-932f-a5ee211239b0` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-e3e28d87-1b45-48f5-bddf-2ad683ca376c` |
| 53 | `GET /v1/accounts/me` | 200 | 4 | `qa-8c8b925b-62ed-48c3-9d69-9777130cbd0d` |
| 54 | `GET /v1/accounts/me` | 200 | 3 | `qa-811fa2a0-810b-4061-a0dc-2848df3743bc` |
| 55 | `GET /v1/accounts/me` | 200 | 7 | `qa-acca5921-28fc-4710-a73d-677e4a5633e2` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-d794efe0-c349-4c25-9428-cee9fecaf4f8` |
| 57 | `GET /v1/accounts/me` | 200 | 13 | `qa-95269c4a-916f-4a4b-8f40-2ebbb3b5c256` |
| 58 | `GET /v1/accounts/me` | 200 | 18 | `qa-49e5cb87-348e-405d-ad00-be68e61f8388` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-e16b1e30-c65e-4119-8128-be6c15d4bffd` |
| 60 | `GET /v1/accounts/me` | 200 | 18 | `qa-0518bfd7-d2f0-434f-bb2d-f420de120bb7` |
| 61 | `GET /v1/accounts/me` | 200 | 10 | `qa-e99a34af-40d2-425c-85a4-1ae5350b36e4` |
| 62 | `GET /v1/accounts/me` | 200 | 8 | `qa-9b307715-e6d2-49bf-86b9-fd4551510519` |
| 63 | `GET /v1/accounts/me` | 200 | 14 | `qa-1d194a8e-bc59-4c37-8cc1-ca1715115fbf` |
| 64 | `GET /v1/accounts/me` | 429 | 12 | `qa-905e5628-eaa1-495e-8aee-69eea794f841` |
| 65 | `POST /v1/auth/token` | 429 | 6 | `qa-26b777cd-b71a-4e8b-b4f9-37d6b2c9a23e` |
| 66 | `POST /v1/accounts` | 429 | 7 | `qa-18974aac-d7ae-41f5-8faf-ad54c89240ad` |
| 67 | `GET /v1/accounts/me` | 429 | 11 | `qa-cd0794bb-cafb-4a03-b39b-c806b8ffb0d2` |
| 68 | `PATCH /v1/accounts/me` | 429 | 5 | `qa-989955d6-449d-4483-aa73-bc8d5f5e1c97` |
| 69 | `DELETE /v1/accounts/me` | 429 | 6 | `qa-1f645d9f-17f5-4398-a00c-2581e1d678f7` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 5 | `qa-de98fe48-8df4-498b-bffc-fbe990a5a918` |
| 71 | `POST /v1/conversations` | 429 | 2 | `qa-369094ce-01a2-4f3e-9027-98e931502189` |
| 72 | `GET /v1/conversations` | 429 | 3 | `qa-a07e2a20-4ffe-40c2-bcc1-5c980c006144` |
| 73 | `GET /v1/conversations/{id}` | 429 | 2 | `qa-b67d6dbe-d03a-41dd-b22b-0da960353fed` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 3 | `qa-74701223-477b-4f2f-8958-8beda04f901e` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 3 | `qa-d7e2845b-6847-4d14-99d1-1d2ae66271ce` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 3 | `qa-54ae7c6e-559a-43fd-8b22-7fd66d08792e` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 3 | `qa-77f5fbf6-07e2-4721-b171-b2892240f810` |
| 78 | `GET /v1/credits/balance` | 429 | 3 | `qa-95d72331-8ea5-4f7e-8d56-f105e46dd708` |
| 79 | `GET /v1/credits/ledger` | 429 | 3 | `qa-8ded571f-a050-43e6-a6fc-9705ff7029af` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-052910b9-754a-416d-8678-92c320843893` |
| 81 | `GET /v1/admin/stats` | 429 | 3 | `qa-7c4b7f77-9173-4aa5-9fcf-dbd6ae7873db` |
| 82 | `GET /v1/accounts/me` | 429 | 3 | `qa-d3535c5f-bcd1-4283-b484-30fee6463aaa` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-543cbef9-935a-410d-9236-05449ed9cd6a` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-3afe9a64-a7d2-4b60-b610-d7cb3d99f4b8` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-b4aa6860-a793-4fd2-b2a9-f2b8799ac555` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-c4d55a44-c783-4d73-be9b-d237afe6c162` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-e9a7c694-9225-4d2c-abf7-1e2ca9af85c7` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-ba3c4df1-45a7-4897-b3a1-1dc9891e8e84` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-c161ef18-9bbb-41bb-a2a7-25b2140b8099` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-e5b735fb-d4e5-4edf-99c5-d1a21f95503e` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-2b779acc-5f40-4dd9-aad8-c90c03f23b78` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-816460ac-17bd-4263-b881-060305ad5a2f` |
| 93 | `GET /v1/accounts/me` | 429 | 3 | `qa-cb261cc2-8976-4654-a1f4-0f382a36e2a9` |
| 94 | `GET /v1/accounts/me` | 429 | 4 | `qa-2a0003f3-afdb-410f-931a-923983948ec6` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-1f713118-1af1-40f6-a056-c44f913f3549` |
| 96 | `GET /v1/accounts/me` | 429 | 4 | `qa-440c823d-ab01-414e-b7a9-ace449f60b53` |
| 97 | `GET /v1/accounts/me` | 429 | 7 | `qa-f1181998-9434-4d2e-84d1-4302ea1e1c9a` |
| 98 | `GET /v1/accounts/me` | 200 | 7 | `qa-560187c3-2f07-4b55-8244-e28138d8c3a5` |
| 99 | `POST /v1/auth/token` | 200 | 13 | `qa-146b8f1d-8bcf-4f7e-9b02-f0bbfcd28679` |
| 100 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-202467fd-a04b-4588-994a-8dafcdf8994c` |
| 101 | `POST /v1/auth/token` | 401 | 5 | `qa-d50104f0-14f4-477e-9105-9bb0646a90c2` |
| 102 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-47070eb0-a927-4379-829e-18c3674b17d5` |
| 103 | `POST /v1/auth/token` | 401 | 2 | `qa-80b23e44-1b3b-4274-a8ea-191c9d244aba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5075cf4b-65d7-4f7d-a1da-abc92e7873da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5075cf4b-65d7-4f7d-a1da-abc92e7873da
Content-Type: application/json

--- request body ---
{"handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5075cf4b-65d7-4f7d-a1da-abc92e7873da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Location: /v1/accounts/qa-e86189c3ffc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3d1b739d-f029-4558-978b-baedc2351d12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d1b739d-f029-4558-978b-baedc2351d12
Content-Type: application/json

--- request body ---
{"handle":"qa-e982dece8920","displayName":"QA e982dece8920","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d1b739d-f029-4558-978b-baedc2351d12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Location: /v1/accounts/qa-e982dece8920
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4bedbb85-186f-45e6-a055-7ab97e2b1239","handle":"qa-e982dece8920","displayName":"QA e982dece8920","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.507040216Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b8e73b82-e1ed-4dab-8228-b40923232011

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8e73b82-e1ed-4dab-8228-b40923232011
Content-Type: application/json

--- request body ---
{"handle":"qa-e86189c3ffc5","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8e73b82-e1ed-4dab-8228-b40923232011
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1e083d4d-b22f-42fe-8b16-cd19cc3ac7b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e083d4d-b22f-42fe-8b16-cd19cc3ac7b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e982dece8920","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e083d4d-b22f-42fe-8b16-cd19cc3ac7b7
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
Location: /v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c","subject":"Error contract","status":"open","region":"eu","participants":["qa-e86189c3ffc5","qa-e982dece8920"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.562036077Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-01e1028a-833b-48e9-84aa-4a5197d08354

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01e1028a-833b-48e9-84aa-4a5197d08354
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-01e1028a-833b-48e9-84aa-4a5197d08354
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a133d26-1636-473e-8534-8a02d0cd4b24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a133d26-1636-473e-8534-8a02d0cd4b24
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a133d26-1636-473e-8534-8a02d0cd4b24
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-c05f268f-3435-4680-bcce-8a0221734ec9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c05f268f-3435-4680-bcce-8a0221734ec9
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c05f268f-3435-4680-bcce-8a0221734ec9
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-14589e66-9c66-40b2-ab9c-e577aff1698b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14589e66-9c66-40b2-ab9c-e577aff1698b
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-14589e66-9c66-40b2-ab9c-e577aff1698b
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-61c4c890-e7de-41a8-a75d-58cba5e0a067

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61c4c890-e7de-41a8-a75d-58cba5e0a067
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-61c4c890-e7de-41a8-a75d-58cba5e0a067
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-ddd502a0-e688-484d-a873-5add4af0f537

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddd502a0-e688-484d-a873-5add4af0f537
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddd502a0-e688-484d-a873-5add4af0f537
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-62414d24-80a8-4674-b78f-e6271a486291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62414d24-80a8-4674-b78f-e6271a486291
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-62414d24-80a8-4674-b78f-e6271a486291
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-02acbee3-bf34-4493-a196-c0eda8954788

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02acbee3-bf34-4493-a196-c0eda8954788
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-02acbee3-bf34-4493-a196-c0eda8954788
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-2960990e-9194-4a4f-b8bf-8bf4617aef32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2960990e-9194-4a4f-b8bf-8bf4617aef32
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2960990e-9194-4a4f-b8bf-8bf4617aef32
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7a6e52e-1667-4bc8-94c3-54b6114afe09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7a6e52e-1667-4bc8-94c3-54b6114afe09
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7a6e52e-1667-4bc8-94c3-54b6114afe09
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac3c3eea-ec32-435a-8224-42e895d0f759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac3c3eea-ec32-435a-8224-42e895d0f759
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac3c3eea-ec32-435a-8224-42e895d0f759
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-43bb3def-4535-4a2c-b9ec-d502c27e2645

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43bb3def-4535-4a2c-b9ec-d502c27e2645
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-43bb3def-4535-4a2c-b9ec-d502c27e2645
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-cb981eb5-b8f4-4306-967a-38011b379498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb981eb5-b8f4-4306-967a-38011b379498
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb981eb5-b8f4-4306-967a-38011b379498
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-4ed96ea9-97e6-4201-935e-dcc08afa4b03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ed96ea9-97e6-4201-935e-dcc08afa4b03
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ed96ea9-97e6-4201-935e-dcc08afa4b03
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-fcc73bdb-6925-40ae-b095-0529a046342c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcc73bdb-6925-40ae-b095-0529a046342c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcc73bdb-6925-40ae-b095-0529a046342c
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-232a06ae-4b37-4262-ac5f-3a6e1b76e08c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-232a06ae-4b37-4262-ac5f-3a6e1b76e08c
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-232a06ae-4b37-4262-ac5f-3a6e1b76e08c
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b02f0b1-b132-412f-a6a7-92f0558452a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b02f0b1-b132-412f-a6a7-92f0558452a7
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b02f0b1-b132-412f-a6a7-92f0558452a7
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-a80c1306-d891-40ec-8bed-5a2a15f24e7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a80c1306-d891-40ec-8bed-5a2a15f24e7a
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a80c1306-d891-40ec-8bed-5a2a15f24e7a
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-3416293f-5219-4f7b-be54-d42ff09c1bcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3416293f-5219-4f7b-be54-d42ff09c1bcd
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3416293f-5219-4f7b-be54-d42ff09c1bcd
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-30c95a64-3a21-49af-bd3e-eeb3bc9136e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30c95a64-3a21-49af-bd3e-eeb3bc9136e9
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-30c95a64-3a21-49af-bd3e-eeb3bc9136e9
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-f8874786-14d6-4ff5-91d3-ccad6cec1daa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8874786-14d6-4ff5-91d3-ccad6cec1daa
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8874786-14d6-4ff5-91d3-ccad6cec1daa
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-11813301-0a33-4d1a-99dd-c158b5cf9862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11813301-0a33-4d1a-99dd-c158b5cf9862
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-11813301-0a33-4d1a-99dd-c158b5cf9862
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3481618-ff4a-449d-8789-32a621284c43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3481618-ff4a-449d-8789-32a621284c43
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3481618-ff4a-449d-8789-32a621284c43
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-d445f71d-360e-4fa8-bcf5-7db44165255a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d445f71d-360e-4fa8-bcf5-7db44165255a
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d445f71d-360e-4fa8-bcf5-7db44165255a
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-21d5b2e6-34ea-4451-9b46-7406d108e4ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21d5b2e6-34ea-4451-9b46-7406d108e4ef
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-21d5b2e6-34ea-4451-9b46-7406d108e4ef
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-574fb5d5-3dd6-4e9c-9569-72877296da23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-574fb5d5-3dd6-4e9c-9569-72877296da23
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-574fb5d5-3dd6-4e9c-9569-72877296da23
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-6eceef4d-a3a4-46b7-95e3-1da6ce7a3f16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6eceef4d-a3a4-46b7-95e3-1da6ce7a3f16
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6eceef4d-a3a4-46b7-95e3-1da6ce7a3f16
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-543a330f-9de5-4d1c-b7fb-ced48c05b5cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-543a330f-9de5-4d1c-b7fb-ced48c05b5cd
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-543a330f-9de5-4d1c-b7fb-ced48c05b5cd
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d5cad4f-a2eb-46e1-a5e3-ab1e97cc8614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d5cad4f-a2eb-46e1-a5e3-ab1e97cc8614
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d5cad4f-a2eb-46e1-a5e3-ab1e97cc8614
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ce52aaf-240b-44b6-8ae4-46bf63ad8c82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ce52aaf-240b-44b6-8ae4-46bf63ad8c82
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ce52aaf-240b-44b6-8ae4-46bf63ad8c82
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-f15df3f4-25fd-4c60-8b77-4840e0bbc28f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f15df3f4-25fd-4c60-8b77-4840e0bbc28f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f15df3f4-25fd-4c60-8b77-4840e0bbc28f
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b75d7d3-88bb-41cd-ba44-2a1e481be075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b75d7d3-88bb-41cd-ba44-2a1e481be075
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b75d7d3-88bb-41cd-ba44-2a1e481be075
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ece7320-feae-4ef4-86af-ddda0a755ebf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ece7320-feae-4ef4-86af-ddda0a755ebf
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ece7320-feae-4ef4-86af-ddda0a755ebf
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-85e3c790-f12a-4053-bf9d-1bca7c07d26c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85e3c790-f12a-4053-bf9d-1bca7c07d26c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-85e3c790-f12a-4053-bf9d-1bca7c07d26c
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-490c87bb-f573-4b6e-b2cb-7e9ed1cc440a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-490c87bb-f573-4b6e-b2cb-7e9ed1cc440a
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-490c87bb-f573-4b6e-b2cb-7e9ed1cc440a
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-28c717fe-d9aa-4dda-9f5e-e85a96b17ea1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28c717fe-d9aa-4dda-9f5e-e85a96b17ea1
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-28c717fe-d9aa-4dda-9f5e-e85a96b17ea1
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-2fc36946-608e-4eca-94ab-3f084901b433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fc36946-608e-4eca-94ab-3f084901b433
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fc36946-608e-4eca-94ab-3f084901b433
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-97df6e21-5f7f-4010-9247-d0be786717c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97df6e21-5f7f-4010-9247-d0be786717c9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-97df6e21-5f7f-4010-9247-d0be786717c9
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a698be6-9da1-4aee-aa51-6296690f01b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a698be6-9da1-4aee-aa51-6296690f01b7
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a698be6-9da1-4aee-aa51-6296690f01b7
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c5ed177-b672-4bcd-b347-5df306af61ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c5ed177-b672-4bcd-b347-5df306af61ef
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c5ed177-b672-4bcd-b347-5df306af61ef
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-b735a2aa-2f5c-4ed7-a400-97892e14d2ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b735a2aa-2f5c-4ed7-a400-97892e14d2ab
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b735a2aa-2f5c-4ed7-a400-97892e14d2ab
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa1a2330-0868-4f7c-9824-52c0cc6e47ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa1a2330-0868-4f7c-9824-52c0cc6e47ba
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa1a2330-0868-4f7c-9824-52c0cc6e47ba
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-dbe881e3-98cb-4153-b2c5-055b6c3bcfd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbe881e3-98cb-4153-b2c5-055b6c3bcfd1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbe881e3-98cb-4153-b2c5-055b6c3bcfd1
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-2bc497d5-7798-499b-86a8-47c98bcb95b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc497d5-7798-499b-86a8-47c98bcb95b0
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bc497d5-7798-499b-86a8-47c98bcb95b0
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-79a8b521-a018-4d63-8bf8-00accf0320fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79a8b521-a018-4d63-8bf8-00accf0320fd
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-79a8b521-a018-4d63-8bf8-00accf0320fd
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-5309f8d6-0fcf-41a0-a9ff-ab9a1139101e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5309f8d6-0fcf-41a0-a9ff-ab9a1139101e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5309f8d6-0fcf-41a0-a9ff-ab9a1139101e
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9303194-84e8-4bbc-932f-a5ee211239b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9303194-84e8-4bbc-932f-a5ee211239b0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9303194-84e8-4bbc-932f-a5ee211239b0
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-e3e28d87-1b45-48f5-bddf-2ad683ca376c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3e28d87-1b45-48f5-bddf-2ad683ca376c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3e28d87-1b45-48f5-bddf-2ad683ca376c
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-8c8b925b-62ed-48c3-9d69-9777130cbd0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c8b925b-62ed-48c3-9d69-9777130cbd0d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c8b925b-62ed-48c3-9d69-9777130cbd0d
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-811fa2a0-810b-4061-a0dc-2848df3743bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-811fa2a0-810b-4061-a0dc-2848df3743bc
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-811fa2a0-810b-4061-a0dc-2848df3743bc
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-acca5921-28fc-4710-a73d-677e4a5633e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acca5921-28fc-4710-a73d-677e4a5633e2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-acca5921-28fc-4710-a73d-677e4a5633e2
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-d794efe0-c349-4c25-9428-cee9fecaf4f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d794efe0-c349-4c25-9428-cee9fecaf4f8
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d794efe0-c349-4c25-9428-cee9fecaf4f8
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-95269c4a-916f-4a4b-8f40-2ebbb3b5c256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95269c4a-916f-4a4b-8f40-2ebbb3b5c256
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-95269c4a-916f-4a4b-8f40-2ebbb3b5c256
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-49e5cb87-348e-405d-ad00-be68e61f8388

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49e5cb87-348e-405d-ad00-be68e61f8388
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-49e5cb87-348e-405d-ad00-be68e61f8388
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-e16b1e30-c65e-4119-8128-be6c15d4bffd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e16b1e30-c65e-4119-8128-be6c15d4bffd
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e16b1e30-c65e-4119-8128-be6c15d4bffd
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-0518bfd7-d2f0-434f-bb2d-f420de120bb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0518bfd7-d2f0-434f-bb2d-f420de120bb7
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0518bfd7-d2f0-434f-bb2d-f420de120bb7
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-e99a34af-40d2-425c-85a4-1ae5350b36e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e99a34af-40d2-425c-85a4-1ae5350b36e4
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e99a34af-40d2-425c-85a4-1ae5350b36e4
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b307715-e6d2-49bf-86b9-fd4551510519

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b307715-e6d2-49bf-86b9-fd4551510519
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b307715-e6d2-49bf-86b9-fd4551510519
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d194a8e-bc59-4c37-8cc1-ca1715115fbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d194a8e-bc59-4c37-8cc1-ca1715115fbf
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d194a8e-bc59-4c37-8cc1-ca1715115fbf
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-905e5628-eaa1-495e-8aee-69eea794f841

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-905e5628-eaa1-495e-8aee-69eea794f841
Content-Type: application/json

--- response: 429 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-905e5628-eaa1-495e-8aee-69eea794f841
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-905e5628-eaa1-495e-8aee-69eea794f841"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-26b777cd-b71a-4e8b-b4f9-37d6b2c9a23e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b777cd-b71a-4e8b-b4f9-37d6b2c9a23e
Content-Type: application/json

--- request body ---
{"handle":"qa-e86189c3ffc5","password":"****"}

--- response: 429 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26b777cd-b71a-4e8b-b4f9-37d6b2c9a23e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-26b777cd-b71a-4e8b-b4f9-37d6b2c9a23e"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-18974aac-d7ae-41f5-8faf-ad54c89240ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18974aac-d7ae-41f5-8faf-ad54c89240ad
Content-Type: application/json

--- request body ---
{"handle":"qa-cb6528eb6022","displayName":"QA cb6528eb6022","password":"****","region":"eu"}

--- response: 429 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18974aac-d7ae-41f5-8faf-ad54c89240ad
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-18974aac-d7ae-41f5-8faf-ad54c89240ad"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd0794bb-cafb-4a03-b39b-c806b8ffb0d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd0794bb-cafb-4a03-b39b-c806b8ffb0d2
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd0794bb-cafb-4a03-b39b-c806b8ffb0d2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cd0794bb-cafb-4a03-b39b-c806b8ffb0d2"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-989955d6-449d-4483-aa73-bc8d5f5e1c97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-989955d6-449d-4483-aa73-bc8d5f5e1c97
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-989955d6-449d-4483-aa73-bc8d5f5e1c97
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-989955d6-449d-4483-aa73-bc8d5f5e1c97"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1f645d9f-17f5-4398-a00c-2581e1d678f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f645d9f-17f5-4398-a00c-2581e1d678f7
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f645d9f-17f5-4398-a00c-2581e1d678f7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1f645d9f-17f5-4398-a00c-2581e1d678f7"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-e86189c3ffc5
correlation: qa-de98fe48-8df4-498b-bffc-fbe990a5a918

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de98fe48-8df4-498b-bffc-fbe990a5a918
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de98fe48-8df4-498b-bffc-fbe990a5a918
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-e86189c3ffc5","correlationId":"qa-de98fe48-8df4-498b-bffc-fbe990a5a918"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-369094ce-01a2-4f3e-9027-98e931502189

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-369094ce-01a2-4f3e-9027-98e931502189
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e86189c3ffc5","subject":"Probe","message":"Hi"}

--- response: 429 in 2 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-369094ce-01a2-4f3e-9027-98e931502189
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-369094ce-01a2-4f3e-9027-98e931502189"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-a07e2a20-4ffe-40c2-bcc1-5c980c006144

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a07e2a20-4ffe-40c2-bcc1-5c980c006144
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a07e2a20-4ffe-40c2-bcc1-5c980c006144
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-a07e2a20-4ffe-40c2-bcc1-5c980c006144"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c
correlation: qa-b67d6dbe-d03a-41dd-b22b-0da960353fed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67d6dbe-d03a-41dd-b22b-0da960353fed
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b67d6dbe-d03a-41dd-b22b-0da960353fed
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c","correlationId":"qa-b67d6dbe-d03a-41dd-b22b-0da960353fed"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c/messages
correlation: qa-74701223-477b-4f2f-8958-8beda04f901e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74701223-477b-4f2f-8958-8beda04f901e
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74701223-477b-4f2f-8958-8beda04f901e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c/messages","correlationId":"qa-74701223-477b-4f2f-8958-8beda04f901e"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c/messages
correlation: qa-d7e2845b-6847-4d14-99d1-1d2ae66271ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7e2845b-6847-4d14-99d1-1d2ae66271ce
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7e2845b-6847-4d14-99d1-1d2ae66271ce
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c/messages","correlationId":"qa-d7e2845b-6847-4d14-99d1-1d2ae66271ce"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c/read
correlation: qa-54ae7c6e-559a-43fd-8b22-7fd66d08792e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54ae7c6e-559a-43fd-8b22-7fd66d08792e
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54ae7c6e-559a-43fd-8b22-7fd66d08792e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c/read","correlationId":"qa-54ae7c6e-559a-43fd-8b22-7fd66d08792e"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c/close
correlation: qa-77f5fbf6-07e2-4721-b171-b2892240f810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77f5fbf6-07e2-4721-b171-b2892240f810
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77f5fbf6-07e2-4721-b171-b2892240f810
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_60ae3dcc-7e50-44ec-80f6-a1a733a2bd7c/close","correlationId":"qa-77f5fbf6-07e2-4721-b171-b2892240f810"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-95d72331-8ea5-4f7e-8d56-f105e46dd708

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95d72331-8ea5-4f7e-8d56-f105e46dd708
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95d72331-8ea5-4f7e-8d56-f105e46dd708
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-95d72331-8ea5-4f7e-8d56-f105e46dd708"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8ded571f-a050-43e6-a6fc-9705ff7029af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ded571f-a050-43e6-a6fc-9705ff7029af
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ded571f-a050-43e6-a6fc-9705ff7029af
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-8ded571f-a050-43e6-a6fc-9705ff7029af"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-052910b9-754a-416d-8678-92c320843893

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b54c852d0e24e6d8edeb6e7ad3af0ee
X-Correlation-Id: qa-052910b9-754a-416d-8678-92c320843893
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-052910b9-754a-416d-8678-92c320843893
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-052910b9-754a-416d-8678-92c320843893"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-7c4b7f77-9173-4aa5-9fcf-dbd6ae7873db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c4b7f77-9173-4aa5-9fcf-dbd6ae7873db
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c4b7f77-9173-4aa5-9fcf-dbd6ae7873db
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-7c4b7f77-9173-4aa5-9fcf-dbd6ae7873db"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3535c5f-bcd1-4283-b484-30fee6463aaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3535c5f-bcd1-4283-b484-30fee6463aaa
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3535c5f-bcd1-4283-b484-30fee6463aaa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d3535c5f-bcd1-4283-b484-30fee6463aaa"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-543cbef9-935a-410d-9236-05449ed9cd6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-543cbef9-935a-410d-9236-05449ed9cd6a
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-543cbef9-935a-410d-9236-05449ed9cd6a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-543cbef9-935a-410d-9236-05449ed9cd6a"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-3afe9a64-a7d2-4b60-b610-d7cb3d99f4b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3afe9a64-a7d2-4b60-b610-d7cb3d99f4b8
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3afe9a64-a7d2-4b60-b610-d7cb3d99f4b8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3afe9a64-a7d2-4b60-b610-d7cb3d99f4b8"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4aa6860-a793-4fd2-b2a9-f2b8799ac555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4aa6860-a793-4fd2-b2a9-f2b8799ac555
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4aa6860-a793-4fd2-b2a9-f2b8799ac555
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b4aa6860-a793-4fd2-b2a9-f2b8799ac555"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-c4d55a44-c783-4d73-be9b-d237afe6c162

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4d55a44-c783-4d73-be9b-d237afe6c162
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4d55a44-c783-4d73-be9b-d237afe6c162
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c4d55a44-c783-4d73-be9b-d237afe6c162"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9a7c694-9225-4d2c-abf7-1e2ca9af85c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9a7c694-9225-4d2c-abf7-1e2ca9af85c7
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9a7c694-9225-4d2c-abf7-1e2ca9af85c7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e9a7c694-9225-4d2c-abf7-1e2ca9af85c7"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba3c4df1-45a7-4897-b3a1-1dc9891e8e84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba3c4df1-45a7-4897-b3a1-1dc9891e8e84
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba3c4df1-45a7-4897-b3a1-1dc9891e8e84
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ba3c4df1-45a7-4897-b3a1-1dc9891e8e84"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-c161ef18-9bbb-41bb-a2a7-25b2140b8099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c161ef18-9bbb-41bb-a2a7-25b2140b8099
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c161ef18-9bbb-41bb-a2a7-25b2140b8099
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c161ef18-9bbb-41bb-a2a7-25b2140b8099"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5b735fb-d4e5-4edf-99c5-d1a21f95503e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5b735fb-d4e5-4edf-99c5-d1a21f95503e
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5b735fb-d4e5-4edf-99c5-d1a21f95503e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e5b735fb-d4e5-4edf-99c5-d1a21f95503e"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b779acc-5f40-4dd9-aad8-c90c03f23b78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b779acc-5f40-4dd9-aad8-c90c03f23b78
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b779acc-5f40-4dd9-aad8-c90c03f23b78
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2b779acc-5f40-4dd9-aad8-c90c03f23b78"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-816460ac-17bd-4263-b881-060305ad5a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-816460ac-17bd-4263-b881-060305ad5a2f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-816460ac-17bd-4263-b881-060305ad5a2f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-816460ac-17bd-4263-b881-060305ad5a2f"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-cb261cc2-8976-4654-a1f4-0f382a36e2a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb261cc2-8976-4654-a1f4-0f382a36e2a9
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb261cc2-8976-4654-a1f4-0f382a36e2a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cb261cc2-8976-4654-a1f4-0f382a36e2a9"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a0003f3-afdb-410f-931a-923983948ec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a0003f3-afdb-410f-931a-923983948ec6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a0003f3-afdb-410f-931a-923983948ec6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2a0003f3-afdb-410f-931a-923983948ec6"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f713118-1af1-40f6-a056-c44f913f3549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f713118-1af1-40f6-a056-c44f913f3549
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f713118-1af1-40f6-a056-c44f913f3549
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1f713118-1af1-40f6-a056-c44f913f3549"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-440c823d-ab01-414e-b7a9-ace449f60b53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-440c823d-ab01-414e-b7a9-ace449f60b53
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-440c823d-ab01-414e-b7a9-ace449f60b53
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-440c823d-ab01-414e-b7a9-ace449f60b53"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1181998-9434-4d2e-84d1-4302ea1e1c9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1181998-9434-4d2e-84d1-4302ea1e1c9a
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1181998-9434-4d2e-84d1-4302ea1e1c9a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f1181998-9434-4d2e-84d1-4302ea1e1c9a"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-560187c3-2f07-4b55-8244-e28138d8c3a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-560187c3-2f07-4b55-8244-e28138d8c3a5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-560187c3-2f07-4b55-8244-e28138d8c3a5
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

{"id":"acc_f3d0fd66-adb7-414e-bf5f-90e03c6536bb","handle":"qa-e86189c3ffc5","displayName":"QA e86189c3ffc5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.466747194Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-146b8f1d-8bcf-4f7e-9b02-f0bbfcd28679

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-146b8f1d-8bcf-4f7e-9b02-f0bbfcd28679
Content-Type: application/json

--- request body ---
{"handle":"qa-e982dece8920","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-146b8f1d-8bcf-4f7e-9b02-f0bbfcd28679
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4bedbb85-186f-45e6-a055-7ab97e2b1239"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-202467fd-a04b-4588-994a-8dafcdf8994c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-202467fd-a04b-4588-994a-8dafcdf8994c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-202467fd-a04b-4588-994a-8dafcdf8994c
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
correlation: qa-d50104f0-14f4-477e-9105-9bb0646a90c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d50104f0-14f4-477e-9105-9bb0646a90c2
Content-Type: application/json

--- request body ---
{"handle":"qa-e982dece8920","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d50104f0-14f4-477e-9105-9bb0646a90c2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d50104f0-14f4-477e-9105-9bb0646a90c2"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-47070eb0-a927-4379-829e-18c3674b17d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47070eb0-a927-4379-829e-18c3674b17d5
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Wed, 30 Dec 2026 09:31:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-47070eb0-a927-4379-829e-18c3674b17d5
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
correlation: qa-80b23e44-1b3b-4274-a8ea-191c9d244aba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80b23e44-1b3b-4274-a8ea-191c9d244aba
Content-Type: application/json

--- request body ---
{"handle":"qa-e86189c3ffc5","password":"****"}

--- response: 401 in 2 ms ---
Date: Wed, 30 Dec 2026 09:31:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80b23e44-1b3b-4274-a8ea-191c9d244aba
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80b23e44-1b3b-4274-a8ea-191c9d244aba"}
```
