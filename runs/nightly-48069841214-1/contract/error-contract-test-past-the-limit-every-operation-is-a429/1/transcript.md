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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-e31e8b48-e121-431c-ae15-c611e60a0910` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-2ff9e20c-4179-40db-bad2-c7c46bca6c05` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-46ed2101-8008-4dc5-ac47-6880650e937e` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-ad0d4e3d-187b-4791-8124-8008eccff1c7` |
| 5 | `GET /v1/accounts/me` | 200 | 8 | `qa-d69a4546-9135-41b5-a642-b6d30b55abe2` |
| 6 | `GET /v1/accounts/me` | 200 | 9 | `qa-676df2c8-2ee8-4962-b8b2-44c8d08c5eba` |
| 7 | `GET /v1/accounts/me` | 200 | 20 | `qa-1c602bda-1a2f-4c11-8515-457c4a2b3a93` |
| 8 | `GET /v1/accounts/me` | 200 | 17 | `qa-f36478cf-61dc-4d48-9719-a0248fd9b109` |
| 9 | `GET /v1/accounts/me` | 200 | 9 | `qa-193c1d68-6467-458e-8a44-a733e3956a33` |
| 10 | `GET /v1/accounts/me` | 200 | 7 | `qa-39b7c7ec-1359-4fb9-abe0-bf61c6726eff` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-ec746640-761a-4475-bda4-478c1bba6aff` |
| 12 | `GET /v1/accounts/me` | 200 | 14 | `qa-c61c8ad7-4bed-4199-b859-7d50bc08f449` |
| 13 | `GET /v1/accounts/me` | 200 | 15 | `qa-a6fc8238-c34e-414a-93dc-aa0c5c66b6d9` |
| 14 | `GET /v1/accounts/me` | 200 | 19 | `qa-4afba182-16c3-4cee-927b-b6263034d183` |
| 15 | `GET /v1/accounts/me` | 200 | 19 | `qa-8b2351de-7fbc-4de1-8475-37579dfd1806` |
| 16 | `GET /v1/accounts/me` | 200 | 14 | `qa-38f11cab-fddc-4869-99be-5a6a333650e5` |
| 17 | `GET /v1/accounts/me` | 200 | 10 | `qa-e68dfd64-7b34-4272-9ca6-065d51725d7b` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-021c7c3c-eecb-4660-b172-6e3b9016d7bc` |
| 19 | `GET /v1/accounts/me` | 200 | 17 | `qa-951726e7-d81f-4970-8fa7-4d30bb5ec1eb` |
| 20 | `GET /v1/accounts/me` | 200 | 13 | `qa-549bd3ef-81ff-45bd-adaf-5fdcb91dd535` |
| 21 | `GET /v1/accounts/me` | 200 | 11 | `qa-f95d4387-bf96-44f3-9d6c-e5660d084441` |
| 22 | `GET /v1/accounts/me` | 200 | 14 | `qa-01b6e5b8-7b55-4f87-8b69-fbefa00b940c` |
| 23 | `GET /v1/accounts/me` | 200 | 7 | `qa-bbc1fb83-0693-4b5b-ac0b-e16d7d6d3adc` |
| 24 | `GET /v1/accounts/me` | 200 | 11 | `qa-0b12d1b4-790e-43ec-8c61-39804864a2e1` |
| 25 | `GET /v1/accounts/me` | 200 | 10 | `qa-fe3055c2-7de9-49e8-8b56-ea093597fdbf` |
| 26 | `GET /v1/accounts/me` | 200 | 11 | `qa-71a2ab14-40e9-4410-9d22-5bc3237abe7b` |
| 27 | `GET /v1/accounts/me` | 200 | 25 | `qa-5269e101-60d7-442c-ba27-a25d1f67c7f7` |
| 28 | `GET /v1/accounts/me` | 200 | 9 | `qa-41bbb1ac-282e-4460-bdf4-74f228c3186d` |
| 29 | `GET /v1/accounts/me` | 200 | 23 | `qa-6651ac76-7ff9-43a3-8e4c-c397e6ba822b` |
| 30 | `GET /v1/accounts/me` | 200 | 12 | `qa-d7f2ae46-b55c-4527-b19a-1362dffb3dda` |
| 31 | `GET /v1/accounts/me` | 200 | 29 | `qa-b1238c36-40f3-4779-95f6-d0536b600846` |
| 32 | `GET /v1/accounts/me` | 200 | 16 | `qa-201e317f-6e71-41c2-ac5a-9a861783dc57` |
| 33 | `GET /v1/accounts/me` | 200 | 21 | `qa-a0de092d-73d5-4746-a61f-8c6479c538cf` |
| 34 | `GET /v1/accounts/me` | 200 | 16 | `qa-9d4ca6f4-cda2-4924-abbd-34e97308d3ac` |
| 35 | `GET /v1/accounts/me` | 200 | 122 | `qa-1daf6c94-781d-490e-9020-b5a1f6c89a79` |
| 36 | `GET /v1/accounts/me` | 200 | 17 | `qa-3bceb3e1-2d33-4cc1-9736-8b837c20a23c` |
| 37 | `GET /v1/accounts/me` | 200 | 19 | `qa-f11d4159-56ca-4ed0-8fca-5dbf16c872bc` |
| 38 | `GET /v1/accounts/me` | 200 | 17 | `qa-d29c8904-b16e-4e83-9d35-093a7f4affde` |
| 39 | `GET /v1/accounts/me` | 200 | 16 | `qa-e5861b07-1123-4500-9a04-7221d1766da4` |
| 40 | `GET /v1/accounts/me` | 200 | 15 | `qa-42199cf1-8d87-4795-8ce4-ddfc4ffd9248` |
| 41 | `GET /v1/accounts/me` | 200 | 16 | `qa-b3b33812-fbdb-4429-b86e-5409d92ad715` |
| 42 | `GET /v1/accounts/me` | 200 | 18 | `qa-e0efc667-00ce-4a90-a398-ccf000d119d4` |
| 43 | `GET /v1/accounts/me` | 200 | 11 | `qa-5c47c714-1ad0-46fe-8e3b-f2bcc5544e6e` |
| 44 | `GET /v1/accounts/me` | 200 | 14 | `qa-95c92479-99e7-4a3d-aa07-3b39d8e9c675` |
| 45 | `GET /v1/accounts/me` | 200 | 16 | `qa-a95f4ea7-b4d7-4a9a-8dd2-a77c4f24cc8f` |
| 46 | `GET /v1/accounts/me` | 200 | 12 | `qa-1bb5172a-f7fb-496f-bad9-1dde195532ee` |
| 47 | `GET /v1/accounts/me` | 200 | 8 | `qa-0299ac99-8d1f-4114-affb-4d690519837d` |
| 48 | `GET /v1/accounts/me` | 200 | 3 | `qa-fc649c84-dda9-4683-ac95-ff4f71c91499` |
| 49 | `GET /v1/accounts/me` | 200 | 7 | `qa-750209e1-84de-4e9d-8628-984f7b17e696` |
| 50 | `GET /v1/accounts/me` | 200 | 10 | `qa-cf3de665-44a7-488c-9872-4c8ba345b3aa` |
| 51 | `GET /v1/accounts/me` | 200 | 7 | `qa-076c72dc-b213-40fc-afa9-a7f112b80f8e` |
| 52 | `GET /v1/accounts/me` | 200 | 4 | `qa-7f69acc6-300e-46b2-a450-226424abff2c` |
| 53 | `GET /v1/accounts/me` | 200 | 10 | `qa-5b37aa1f-fe20-4a48-9212-958076618976` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-c48f8f64-60b9-4f4b-b4b7-2cfb626f46bd` |
| 55 | `GET /v1/accounts/me` | 200 | 14 | `qa-305eae5b-60ed-41fa-b137-cd2094792f85` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-fe1bfb78-2515-4b4e-931a-9f16818846f8` |
| 57 | `GET /v1/accounts/me` | 200 | 10 | `qa-af9e0d06-57de-47ab-aab0-60ab451cdf63` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-62eff62e-7c0f-43bf-b2d1-de18e819eaa7` |
| 59 | `GET /v1/accounts/me` | 200 | 3 | `qa-e42cfc9d-892d-4002-8f16-1a11167261aa` |
| 60 | `GET /v1/accounts/me` | 200 | 8 | `qa-5aa680c2-58c5-4c0b-99f2-11b92b5fe6ee` |
| 61 | `GET /v1/accounts/me` | 200 | 10 | `qa-0b9cad1d-261f-4825-a28a-24b1b5e465c4` |
| 62 | `GET /v1/accounts/me` | 200 | 12 | `qa-e1fb6a3c-3633-4aa7-b474-617313980137` |
| 63 | `GET /v1/accounts/me` | 200 | 16 | `qa-097c535a-677d-401c-9e9d-5dfafa79ca8f` |
| 64 | `GET /v1/accounts/me` | 429 | 17 | `qa-dd7ab3b6-54c5-45e8-a453-48dca1e9cd44` |
| 65 | `POST /v1/auth/token` | 429 | 6 | `qa-cab4f11d-70d3-4e0e-9db6-e0b1af758aaf` |
| 66 | `POST /v1/accounts` | 429 | 8 | `qa-c6f60400-e937-42f8-8f37-669054df9570` |
| 67 | `GET /v1/accounts/me` | 429 | 6 | `qa-0d231646-9377-4923-951e-e045bdabd8ae` |
| 68 | `PATCH /v1/accounts/me` | 429 | 8 | `qa-7474f4b5-07db-455e-9de2-643d92396563` |
| 69 | `DELETE /v1/accounts/me` | 429 | 3 | `qa-f1ad7880-3346-426c-87be-01f28a0aabf9` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 6 | `qa-08f79edb-fb28-4c40-8fb6-1abdf80727e3` |
| 71 | `POST /v1/conversations` | 429 | 3 | `qa-c74b4a88-92da-4aff-a813-bb9dc0636d03` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-fb0a1f12-8eed-42a1-8afb-8c21d71b9333` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-f0c07696-448b-4e68-8428-8d296420e441` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 8 | `qa-0905b2f0-b99c-4e0c-9fef-522e104a2b4c` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-3e577624-46c8-47da-8af1-3a6a495f0a43` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-1a78a222-709e-4bc9-bfd7-808286e93b7b` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-3b7f368c-e03a-410a-80f0-55afb22d085f` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-8b0a111a-5b3a-4287-bf9b-56f8ef6dbaab` |
| 79 | `GET /v1/credits/ledger` | 429 | 3 | `qa-ac781c4a-7579-4fbd-8dcc-faad260b1005` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-7e0a45c5-2930-4e64-b516-0868835ca0f2` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-ceb68526-d955-433a-aa8c-bbb7b6e2e7df` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-2ed029b5-90b4-4803-8a87-7fdd3e48203e` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-3de25fe0-9018-4edf-a193-7ea436fdb48e` |
| 84 | `GET /v1/accounts/me` | 429 | 4 | `qa-7bba03be-3568-4a90-a46d-8b6785528adb` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-9cd91c3c-a55e-47a5-9374-f1d6174db325` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-bd5a17cf-1ab5-41d5-ba7e-30c3e5fd140f` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-58b581b0-0565-40be-9993-e5126abb6de2` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-182a0d85-8108-47d1-819d-6564eabbef42` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-e753f9ed-4b46-4639-aa7a-cc0cee0c24d6` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-778f566e-4a4c-4b52-a994-8f4bd5c31c8b` |
| 91 | `GET /v1/accounts/me` | 429 | 5 | `qa-728ca94d-7240-42bf-94e4-134aad69aa7c` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-8ba44d12-7bd1-4de9-9f97-bbdf18c70d97` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-73902491-2e27-4a69-80c7-22d1dc15b4f4` |
| 94 | `GET /v1/accounts/me` | 429 | 7 | `qa-a772a261-1119-4c96-b8c5-81c7ba817daa` |
| 95 | `GET /v1/accounts/me` | 429 | 6 | `qa-343fbf86-83ad-4423-93d4-f8536ff94889` |
| 96 | `GET /v1/accounts/me` | 429 | 8 | `qa-59306147-b553-4360-9bec-df1aef13ddd3` |
| 97 | `GET /v1/accounts/me` | 200 | 6 | `qa-618e1a03-2c1c-4d41-9a08-064374b90ada` |
| 98 | `POST /v1/auth/token` | 200 | 11 | `qa-19bff3b5-04de-497f-bc3e-dbfc53ba3bb4` |
| 99 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-a6353edf-cafa-481f-b915-c6a3061728ac` |
| 100 | `POST /v1/auth/token` | 401 | 4 | `qa-5e47f952-eeb4-4176-bc34-48c4984c6949` |
| 101 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-5b260c77-8e0b-4d1d-8b0d-f5e805ee67e8` |
| 102 | `POST /v1/auth/token` | 401 | 5 | `qa-9ec58438-580e-48b6-8009-2fbffb05c912` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e31e8b48-e121-431c-ae15-c611e60a0910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e31e8b48-e121-431c-ae15-c611e60a0910
Content-Type: application/json

--- request body ---
{"handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e31e8b48-e121-431c-ae15-c611e60a0910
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
Location: /v1/accounts/qa-0340a9a52f18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ff9e20c-4179-40db-bad2-c7c46bca6c05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ff9e20c-4179-40db-bad2-c7c46bca6c05
Content-Type: application/json

--- request body ---
{"handle":"qa-a947936fa606","displayName":"QA a947936fa606","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ff9e20c-4179-40db-bad2-c7c46bca6c05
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
Location: /v1/accounts/qa-a947936fa606
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7214743e-5d5e-49ab-a9a9-c6905f2e8939","handle":"qa-a947936fa606","displayName":"QA a947936fa606","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.588438726Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-46ed2101-8008-4dc5-ac47-6880650e937e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46ed2101-8008-4dc5-ac47-6880650e937e
Content-Type: application/json

--- request body ---
{"handle":"qa-0340a9a52f18","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-46ed2101-8008-4dc5-ac47-6880650e937e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ad0d4e3d-187b-4791-8124-8008eccff1c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad0d4e3d-187b-4791-8124-8008eccff1c7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a947936fa606","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad0d4e3d-187b-4791-8124-8008eccff1c7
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
Location: /v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8","subject":"Error contract","status":"open","region":"eu","participants":["qa-0340a9a52f18","qa-a947936fa606"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.625544226Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-d69a4546-9135-41b5-a642-b6d30b55abe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d69a4546-9135-41b5-a642-b6d30b55abe2
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d69a4546-9135-41b5-a642-b6d30b55abe2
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-676df2c8-2ee8-4962-b8b2-44c8d08c5eba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-676df2c8-2ee8-4962-b8b2-44c8d08c5eba
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-676df2c8-2ee8-4962-b8b2-44c8d08c5eba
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c602bda-1a2f-4c11-8515-457c4a2b3a93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c602bda-1a2f-4c11-8515-457c4a2b3a93
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c602bda-1a2f-4c11-8515-457c4a2b3a93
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-f36478cf-61dc-4d48-9719-a0248fd9b109

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f36478cf-61dc-4d48-9719-a0248fd9b109
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f36478cf-61dc-4d48-9719-a0248fd9b109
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-193c1d68-6467-458e-8a44-a733e3956a33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-193c1d68-6467-458e-8a44-a733e3956a33
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-193c1d68-6467-458e-8a44-a733e3956a33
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-39b7c7ec-1359-4fb9-abe0-bf61c6726eff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39b7c7ec-1359-4fb9-abe0-bf61c6726eff
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-39b7c7ec-1359-4fb9-abe0-bf61c6726eff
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec746640-761a-4475-bda4-478c1bba6aff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec746640-761a-4475-bda4-478c1bba6aff
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec746640-761a-4475-bda4-478c1bba6aff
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-c61c8ad7-4bed-4199-b859-7d50bc08f449

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c61c8ad7-4bed-4199-b859-7d50bc08f449
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c61c8ad7-4bed-4199-b859-7d50bc08f449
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6fc8238-c34e-414a-93dc-aa0c5c66b6d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6fc8238-c34e-414a-93dc-aa0c5c66b6d9
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6fc8238-c34e-414a-93dc-aa0c5c66b6d9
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-4afba182-16c3-4cee-927b-b6263034d183

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4afba182-16c3-4cee-927b-b6263034d183
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4afba182-16c3-4cee-927b-b6263034d183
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b2351de-7fbc-4de1-8475-37579dfd1806

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b2351de-7fbc-4de1-8475-37579dfd1806
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b2351de-7fbc-4de1-8475-37579dfd1806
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-38f11cab-fddc-4869-99be-5a6a333650e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38f11cab-fddc-4869-99be-5a6a333650e5
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-38f11cab-fddc-4869-99be-5a6a333650e5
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-e68dfd64-7b34-4272-9ca6-065d51725d7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e68dfd64-7b34-4272-9ca6-065d51725d7b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e68dfd64-7b34-4272-9ca6-065d51725d7b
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-021c7c3c-eecb-4660-b172-6e3b9016d7bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-021c7c3c-eecb-4660-b172-6e3b9016d7bc
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-021c7c3c-eecb-4660-b172-6e3b9016d7bc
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-951726e7-d81f-4970-8fa7-4d30bb5ec1eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-951726e7-d81f-4970-8fa7-4d30bb5ec1eb
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-951726e7-d81f-4970-8fa7-4d30bb5ec1eb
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-549bd3ef-81ff-45bd-adaf-5fdcb91dd535

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-549bd3ef-81ff-45bd-adaf-5fdcb91dd535
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-549bd3ef-81ff-45bd-adaf-5fdcb91dd535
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-f95d4387-bf96-44f3-9d6c-e5660d084441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f95d4387-bf96-44f3-9d6c-e5660d084441
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f95d4387-bf96-44f3-9d6c-e5660d084441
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-01b6e5b8-7b55-4f87-8b69-fbefa00b940c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01b6e5b8-7b55-4f87-8b69-fbefa00b940c
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-01b6e5b8-7b55-4f87-8b69-fbefa00b940c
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbc1fb83-0693-4b5b-ac0b-e16d7d6d3adc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbc1fb83-0693-4b5b-ac0b-e16d7d6d3adc
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbc1fb83-0693-4b5b-ac0b-e16d7d6d3adc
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b12d1b4-790e-43ec-8c61-39804864a2e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b12d1b4-790e-43ec-8c61-39804864a2e1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b12d1b4-790e-43ec-8c61-39804864a2e1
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe3055c2-7de9-49e8-8b56-ea093597fdbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe3055c2-7de9-49e8-8b56-ea093597fdbf
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe3055c2-7de9-49e8-8b56-ea093597fdbf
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-71a2ab14-40e9-4410-9d22-5bc3237abe7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71a2ab14-40e9-4410-9d22-5bc3237abe7b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-71a2ab14-40e9-4410-9d22-5bc3237abe7b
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-5269e101-60d7-442c-ba27-a25d1f67c7f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5269e101-60d7-442c-ba27-a25d1f67c7f7
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5269e101-60d7-442c-ba27-a25d1f67c7f7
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-41bbb1ac-282e-4460-bdf4-74f228c3186d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41bbb1ac-282e-4460-bdf4-74f228c3186d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-41bbb1ac-282e-4460-bdf4-74f228c3186d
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-6651ac76-7ff9-43a3-8e4c-c397e6ba822b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6651ac76-7ff9-43a3-8e4c-c397e6ba822b
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6651ac76-7ff9-43a3-8e4c-c397e6ba822b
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7f2ae46-b55c-4527-b19a-1362dffb3dda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7f2ae46-b55c-4527-b19a-1362dffb3dda
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7f2ae46-b55c-4527-b19a-1362dffb3dda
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-b1238c36-40f3-4779-95f6-d0536b600846

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1238c36-40f3-4779-95f6-d0536b600846
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1238c36-40f3-4779-95f6-d0536b600846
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-201e317f-6e71-41c2-ac5a-9a861783dc57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-201e317f-6e71-41c2-ac5a-9a861783dc57
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-201e317f-6e71-41c2-ac5a-9a861783dc57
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-a0de092d-73d5-4746-a61f-8c6479c538cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0de092d-73d5-4746-a61f-8c6479c538cf
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0de092d-73d5-4746-a61f-8c6479c538cf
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-9d4ca6f4-cda2-4924-abbd-34e97308d3ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d4ca6f4-cda2-4924-abbd-34e97308d3ac
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d4ca6f4-cda2-4924-abbd-34e97308d3ac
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-1daf6c94-781d-490e-9020-b5a1f6c89a79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1daf6c94-781d-490e-9020-b5a1f6c89a79
Content-Type: application/json

--- response: 200 in 122 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1daf6c94-781d-490e-9020-b5a1f6c89a79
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-3bceb3e1-2d33-4cc1-9736-8b837c20a23c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bceb3e1-2d33-4cc1-9736-8b837c20a23c
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bceb3e1-2d33-4cc1-9736-8b837c20a23c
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-f11d4159-56ca-4ed0-8fca-5dbf16c872bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f11d4159-56ca-4ed0-8fca-5dbf16c872bc
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f11d4159-56ca-4ed0-8fca-5dbf16c872bc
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-d29c8904-b16e-4e83-9d35-093a7f4affde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d29c8904-b16e-4e83-9d35-093a7f4affde
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d29c8904-b16e-4e83-9d35-093a7f4affde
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5861b07-1123-4500-9a04-7221d1766da4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5861b07-1123-4500-9a04-7221d1766da4
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5861b07-1123-4500-9a04-7221d1766da4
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-42199cf1-8d87-4795-8ce4-ddfc4ffd9248

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42199cf1-8d87-4795-8ce4-ddfc4ffd9248
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-42199cf1-8d87-4795-8ce4-ddfc4ffd9248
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-b3b33812-fbdb-4429-b86e-5409d92ad715

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3b33812-fbdb-4429-b86e-5409d92ad715
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3b33812-fbdb-4429-b86e-5409d92ad715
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-e0efc667-00ce-4a90-a398-ccf000d119d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0efc667-00ce-4a90-a398-ccf000d119d4
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0efc667-00ce-4a90-a398-ccf000d119d4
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c47c714-1ad0-46fe-8e3b-f2bcc5544e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c47c714-1ad0-46fe-8e3b-f2bcc5544e6e
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c47c714-1ad0-46fe-8e3b-f2bcc5544e6e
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-95c92479-99e7-4a3d-aa07-3b39d8e9c675

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95c92479-99e7-4a3d-aa07-3b39d8e9c675
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-95c92479-99e7-4a3d-aa07-3b39d8e9c675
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-a95f4ea7-b4d7-4a9a-8dd2-a77c4f24cc8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a95f4ea7-b4d7-4a9a-8dd2-a77c4f24cc8f
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a95f4ea7-b4d7-4a9a-8dd2-a77c4f24cc8f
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-1bb5172a-f7fb-496f-bad9-1dde195532ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bb5172a-f7fb-496f-bad9-1dde195532ee
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bb5172a-f7fb-496f-bad9-1dde195532ee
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-0299ac99-8d1f-4114-affb-4d690519837d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0299ac99-8d1f-4114-affb-4d690519837d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0299ac99-8d1f-4114-affb-4d690519837d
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc649c84-dda9-4683-ac95-ff4f71c91499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc649c84-dda9-4683-ac95-ff4f71c91499
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc649c84-dda9-4683-ac95-ff4f71c91499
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-750209e1-84de-4e9d-8628-984f7b17e696

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-750209e1-84de-4e9d-8628-984f7b17e696
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-750209e1-84de-4e9d-8628-984f7b17e696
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf3de665-44a7-488c-9872-4c8ba345b3aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf3de665-44a7-488c-9872-4c8ba345b3aa
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf3de665-44a7-488c-9872-4c8ba345b3aa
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-076c72dc-b213-40fc-afa9-a7f112b80f8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-076c72dc-b213-40fc-afa9-a7f112b80f8e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-076c72dc-b213-40fc-afa9-a7f112b80f8e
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f69acc6-300e-46b2-a450-226424abff2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f69acc6-300e-46b2-a450-226424abff2c
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f69acc6-300e-46b2-a450-226424abff2c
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b37aa1f-fe20-4a48-9212-958076618976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b37aa1f-fe20-4a48-9212-958076618976
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b37aa1f-fe20-4a48-9212-958076618976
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-c48f8f64-60b9-4f4b-b4b7-2cfb626f46bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c48f8f64-60b9-4f4b-b4b7-2cfb626f46bd
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c48f8f64-60b9-4f4b-b4b7-2cfb626f46bd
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-305eae5b-60ed-41fa-b137-cd2094792f85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-305eae5b-60ed-41fa-b137-cd2094792f85
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-305eae5b-60ed-41fa-b137-cd2094792f85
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe1bfb78-2515-4b4e-931a-9f16818846f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe1bfb78-2515-4b4e-931a-9f16818846f8
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe1bfb78-2515-4b4e-931a-9f16818846f8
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-af9e0d06-57de-47ab-aab0-60ab451cdf63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af9e0d06-57de-47ab-aab0-60ab451cdf63
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-af9e0d06-57de-47ab-aab0-60ab451cdf63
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-62eff62e-7c0f-43bf-b2d1-de18e819eaa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62eff62e-7c0f-43bf-b2d1-de18e819eaa7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-62eff62e-7c0f-43bf-b2d1-de18e819eaa7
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-e42cfc9d-892d-4002-8f16-1a11167261aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e42cfc9d-892d-4002-8f16-1a11167261aa
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e42cfc9d-892d-4002-8f16-1a11167261aa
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-5aa680c2-58c5-4c0b-99f2-11b92b5fe6ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5aa680c2-58c5-4c0b-99f2-11b92b5fe6ee
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5aa680c2-58c5-4c0b-99f2-11b92b5fe6ee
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b9cad1d-261f-4825-a28a-24b1b5e465c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b9cad1d-261f-4825-a28a-24b1b5e465c4
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b9cad1d-261f-4825-a28a-24b1b5e465c4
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-e1fb6a3c-3633-4aa7-b474-617313980137

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1fb6a3c-3633-4aa7-b474-617313980137
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1fb6a3c-3633-4aa7-b474-617313980137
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-097c535a-677d-401c-9e9d-5dfafa79ca8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-097c535a-677d-401c-9e9d-5dfafa79ca8f
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-097c535a-677d-401c-9e9d-5dfafa79ca8f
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd7ab3b6-54c5-45e8-a453-48dca1e9cd44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd7ab3b6-54c5-45e8-a453-48dca1e9cd44
Content-Type: application/json

--- response: 429 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd7ab3b6-54c5-45e8-a453-48dca1e9cd44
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dd7ab3b6-54c5-45e8-a453-48dca1e9cd44"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-cab4f11d-70d3-4e0e-9db6-e0b1af758aaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cab4f11d-70d3-4e0e-9db6-e0b1af758aaf
Content-Type: application/json

--- request body ---
{"handle":"qa-0340a9a52f18","password":"****"}

--- response: 429 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cab4f11d-70d3-4e0e-9db6-e0b1af758aaf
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-cab4f11d-70d3-4e0e-9db6-e0b1af758aaf"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-c6f60400-e937-42f8-8f37-669054df9570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6f60400-e937-42f8-8f37-669054df9570
Content-Type: application/json

--- request body ---
{"handle":"qa-16c1623df00d","displayName":"QA 16c1623df00d","password":"****","region":"eu"}

--- response: 429 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6f60400-e937-42f8-8f37-669054df9570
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-c6f60400-e937-42f8-8f37-669054df9570"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d231646-9377-4923-951e-e045bdabd8ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d231646-9377-4923-951e-e045bdabd8ae
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d231646-9377-4923-951e-e045bdabd8ae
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0d231646-9377-4923-951e-e045bdabd8ae"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-7474f4b5-07db-455e-9de2-643d92396563

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7474f4b5-07db-455e-9de2-643d92396563
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7474f4b5-07db-455e-9de2-643d92396563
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7474f4b5-07db-455e-9de2-643d92396563"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f1ad7880-3346-426c-87be-01f28a0aabf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1ad7880-3346-426c-87be-01f28a0aabf9
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1ad7880-3346-426c-87be-01f28a0aabf9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f1ad7880-3346-426c-87be-01f28a0aabf9"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-0340a9a52f18
correlation: qa-08f79edb-fb28-4c40-8fb6-1abdf80727e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08f79edb-fb28-4c40-8fb6-1abdf80727e3
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08f79edb-fb28-4c40-8fb6-1abdf80727e3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-0340a9a52f18","correlationId":"qa-08f79edb-fb28-4c40-8fb6-1abdf80727e3"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-c74b4a88-92da-4aff-a813-bb9dc0636d03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c74b4a88-92da-4aff-a813-bb9dc0636d03
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0340a9a52f18","subject":"Probe","message":"Hi"}

--- response: 429 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c74b4a88-92da-4aff-a813-bb9dc0636d03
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-c74b4a88-92da-4aff-a813-bb9dc0636d03"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-fb0a1f12-8eed-42a1-8afb-8c21d71b9333

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb0a1f12-8eed-42a1-8afb-8c21d71b9333
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb0a1f12-8eed-42a1-8afb-8c21d71b9333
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-fb0a1f12-8eed-42a1-8afb-8c21d71b9333"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8
correlation: qa-f0c07696-448b-4e68-8428-8d296420e441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0c07696-448b-4e68-8428-8d296420e441
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0c07696-448b-4e68-8428-8d296420e441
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8","correlationId":"qa-f0c07696-448b-4e68-8428-8d296420e441"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8/messages
correlation: qa-0905b2f0-b99c-4e0c-9fef-522e104a2b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0905b2f0-b99c-4e0c-9fef-522e104a2b4c
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0905b2f0-b99c-4e0c-9fef-522e104a2b4c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8/messages","correlationId":"qa-0905b2f0-b99c-4e0c-9fef-522e104a2b4c"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8/messages
correlation: qa-3e577624-46c8-47da-8af1-3a6a495f0a43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e577624-46c8-47da-8af1-3a6a495f0a43
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e577624-46c8-47da-8af1-3a6a495f0a43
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8/messages","correlationId":"qa-3e577624-46c8-47da-8af1-3a6a495f0a43"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8/read
correlation: qa-1a78a222-709e-4bc9-bfd7-808286e93b7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a78a222-709e-4bc9-bfd7-808286e93b7b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a78a222-709e-4bc9-bfd7-808286e93b7b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8/read","correlationId":"qa-1a78a222-709e-4bc9-bfd7-808286e93b7b"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8/close
correlation: qa-3b7f368c-e03a-410a-80f0-55afb22d085f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b7f368c-e03a-410a-80f0-55afb22d085f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b7f368c-e03a-410a-80f0-55afb22d085f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_83ed5215-cee3-4cd9-8df1-2480159aa8c8/close","correlationId":"qa-3b7f368c-e03a-410a-80f0-55afb22d085f"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-8b0a111a-5b3a-4287-bf9b-56f8ef6dbaab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b0a111a-5b3a-4287-bf9b-56f8ef6dbaab
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b0a111a-5b3a-4287-bf9b-56f8ef6dbaab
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-8b0a111a-5b3a-4287-bf9b-56f8ef6dbaab"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ac781c4a-7579-4fbd-8dcc-faad260b1005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac781c4a-7579-4fbd-8dcc-faad260b1005
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac781c4a-7579-4fbd-8dcc-faad260b1005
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-ac781c4a-7579-4fbd-8dcc-faad260b1005"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7e0a45c5-2930-4e64-b516-0868835ca0f2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f68869b8a8884f53a632a3e4d7bfc404
X-Correlation-Id: qa-7e0a45c5-2930-4e64-b516-0868835ca0f2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e0a45c5-2930-4e64-b516-0868835ca0f2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-7e0a45c5-2930-4e64-b516-0868835ca0f2"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-ceb68526-d955-433a-aa8c-bbb7b6e2e7df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceb68526-d955-433a-aa8c-bbb7b6e2e7df
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceb68526-d955-433a-aa8c-bbb7b6e2e7df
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-ceb68526-d955-433a-aa8c-bbb7b6e2e7df"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ed029b5-90b4-4803-8a87-7fdd3e48203e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ed029b5-90b4-4803-8a87-7fdd3e48203e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ed029b5-90b4-4803-8a87-7fdd3e48203e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2ed029b5-90b4-4803-8a87-7fdd3e48203e"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-3de25fe0-9018-4edf-a193-7ea436fdb48e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3de25fe0-9018-4edf-a193-7ea436fdb48e
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3de25fe0-9018-4edf-a193-7ea436fdb48e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3de25fe0-9018-4edf-a193-7ea436fdb48e"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-7bba03be-3568-4a90-a46d-8b6785528adb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bba03be-3568-4a90-a46d-8b6785528adb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7bba03be-3568-4a90-a46d-8b6785528adb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7bba03be-3568-4a90-a46d-8b6785528adb"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-9cd91c3c-a55e-47a5-9374-f1d6174db325

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cd91c3c-a55e-47a5-9374-f1d6174db325
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cd91c3c-a55e-47a5-9374-f1d6174db325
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9cd91c3c-a55e-47a5-9374-f1d6174db325"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd5a17cf-1ab5-41d5-ba7e-30c3e5fd140f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd5a17cf-1ab5-41d5-ba7e-30c3e5fd140f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd5a17cf-1ab5-41d5-ba7e-30c3e5fd140f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bd5a17cf-1ab5-41d5-ba7e-30c3e5fd140f"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-58b581b0-0565-40be-9993-e5126abb6de2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58b581b0-0565-40be-9993-e5126abb6de2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58b581b0-0565-40be-9993-e5126abb6de2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-58b581b0-0565-40be-9993-e5126abb6de2"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-182a0d85-8108-47d1-819d-6564eabbef42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-182a0d85-8108-47d1-819d-6564eabbef42
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-182a0d85-8108-47d1-819d-6564eabbef42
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-182a0d85-8108-47d1-819d-6564eabbef42"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-e753f9ed-4b46-4639-aa7a-cc0cee0c24d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e753f9ed-4b46-4639-aa7a-cc0cee0c24d6
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e753f9ed-4b46-4639-aa7a-cc0cee0c24d6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e753f9ed-4b46-4639-aa7a-cc0cee0c24d6"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-778f566e-4a4c-4b52-a994-8f4bd5c31c8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-778f566e-4a4c-4b52-a994-8f4bd5c31c8b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-778f566e-4a4c-4b52-a994-8f4bd5c31c8b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-778f566e-4a4c-4b52-a994-8f4bd5c31c8b"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-728ca94d-7240-42bf-94e4-134aad69aa7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-728ca94d-7240-42bf-94e4-134aad69aa7c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-728ca94d-7240-42bf-94e4-134aad69aa7c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-728ca94d-7240-42bf-94e4-134aad69aa7c"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ba44d12-7bd1-4de9-9f97-bbdf18c70d97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ba44d12-7bd1-4de9-9f97-bbdf18c70d97
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ba44d12-7bd1-4de9-9f97-bbdf18c70d97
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8ba44d12-7bd1-4de9-9f97-bbdf18c70d97"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-73902491-2e27-4a69-80c7-22d1dc15b4f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73902491-2e27-4a69-80c7-22d1dc15b4f4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73902491-2e27-4a69-80c7-22d1dc15b4f4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-73902491-2e27-4a69-80c7-22d1dc15b4f4"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-a772a261-1119-4c96-b8c5-81c7ba817daa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a772a261-1119-4c96-b8c5-81c7ba817daa
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a772a261-1119-4c96-b8c5-81c7ba817daa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a772a261-1119-4c96-b8c5-81c7ba817daa"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-343fbf86-83ad-4423-93d4-f8536ff94889

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-343fbf86-83ad-4423-93d4-f8536ff94889
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-343fbf86-83ad-4423-93d4-f8536ff94889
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-343fbf86-83ad-4423-93d4-f8536ff94889"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-59306147-b553-4360-9bec-df1aef13ddd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59306147-b553-4360-9bec-df1aef13ddd3
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59306147-b553-4360-9bec-df1aef13ddd3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-59306147-b553-4360-9bec-df1aef13ddd3"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-618e1a03-2c1c-4d41-9a08-064374b90ada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-618e1a03-2c1c-4d41-9a08-064374b90ada
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-618e1a03-2c1c-4d41-9a08-064374b90ada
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

{"id":"acc_8d7fb405-ad86-4feb-a241-3be3b6f15e3f","handle":"qa-0340a9a52f18","displayName":"QA 0340a9a52f18","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.545615742Z"}
```

## 98. POST /v1/auth/token

```text
#98 POST http://localhost:7070/v1/auth/token
correlation: qa-19bff3b5-04de-497f-bc3e-dbfc53ba3bb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19bff3b5-04de-497f-bc3e-dbfc53ba3bb4
Content-Type: application/json

--- request body ---
{"handle":"qa-a947936fa606","password":"****"}

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-19bff3b5-04de-497f-bc3e-dbfc53ba3bb4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7214743e-5d5e-49ab-a9a9-c6905f2e8939"}
```

## 99. DELETE /v1/accounts/me

```text
#99 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a6353edf-cafa-481f-b915-c6a3061728ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6353edf-cafa-481f-b915-c6a3061728ac
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a6353edf-cafa-481f-b915-c6a3061728ac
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
correlation: qa-5e47f952-eeb4-4176-bc34-48c4984c6949

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e47f952-eeb4-4176-bc34-48c4984c6949
Content-Type: application/json

--- request body ---
{"handle":"qa-a947936fa606","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e47f952-eeb4-4176-bc34-48c4984c6949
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e47f952-eeb4-4176-bc34-48c4984c6949"}
```

## 101. DELETE /v1/accounts/me

```text
#101 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b260c77-8e0b-4d1d-8b0d-f5e805ee67e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b260c77-8e0b-4d1d-8b0d-f5e805ee67e8
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b260c77-8e0b-4d1d-8b0d-f5e805ee67e8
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
correlation: qa-9ec58438-580e-48b6-8009-2fbffb05c912

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ec58438-580e-48b6-8009-2fbffb05c912
Content-Type: application/json

--- request body ---
{"handle":"qa-0340a9a52f18","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ec58438-580e-48b6-8009-2fbffb05c912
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9ec58438-580e-48b6-8009-2fbffb05c912"}
```
