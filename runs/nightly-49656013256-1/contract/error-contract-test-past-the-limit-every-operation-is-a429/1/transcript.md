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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-17d8ee2e-37a0-4107-ab41-74d19697d68c` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-6169108c-4e4b-4aa3-8825-0faf331a8744` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-6919f149-3bbf-4ffd-8740-3ce54e25bf1d` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-933f554c-dd79-4c9b-9edc-64a3e5c2ee64` |
| 5 | `GET /v1/accounts/me` | 200 | 12 | `qa-c062cf22-063a-4650-af3e-844c9d496b4c` |
| 6 | `GET /v1/accounts/me` | 200 | 18 | `qa-2165347d-3f10-4c1a-9d61-80ad0000d053` |
| 7 | `GET /v1/accounts/me` | 200 | 15 | `qa-97c775d3-b10e-4d61-a8f6-e6da53e9fc3b` |
| 8 | `GET /v1/accounts/me` | 200 | 12 | `qa-0622a5af-a9cc-4ff6-856d-0e4d23381860` |
| 9 | `GET /v1/accounts/me` | 200 | 4 | `qa-e6b946f2-df3f-44bf-a048-121c4e249ba8` |
| 10 | `GET /v1/accounts/me` | 200 | 30 | `qa-d0683282-308e-4a9d-9b49-6c80485389db` |
| 11 | `GET /v1/accounts/me` | 200 | 24 | `qa-26b959bd-e205-46b9-9f94-a83df917e89c` |
| 12 | `GET /v1/accounts/me` | 200 | 6 | `qa-a6fd1ec5-35e1-418b-935f-e7b14103249d` |
| 13 | `GET /v1/accounts/me` | 200 | 7 | `qa-a4e1799d-6aef-4593-abb3-02c7d2a52e82` |
| 14 | `GET /v1/accounts/me` | 200 | 88 | `qa-b0b0628a-b698-4fac-aec6-dacc4091e300` |
| 15 | `GET /v1/accounts/me` | 200 | 20 | `qa-306a9803-41aa-4808-b84d-0251f3b93045` |
| 16 | `GET /v1/accounts/me` | 200 | 22 | `qa-72c3ba89-bdc2-4019-bd36-a147f44492ff` |
| 17 | `GET /v1/accounts/me` | 200 | 12 | `qa-1e503880-ee09-417a-bf12-1f76cda78ceb` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-cf9c9d15-63c0-4717-abc0-c405e1f972bb` |
| 19 | `GET /v1/accounts/me` | 200 | 50 | `qa-51eab338-6bc0-4668-a188-e4e9acb5b1f6` |
| 20 | `GET /v1/accounts/me` | 200 | 14 | `qa-223e6fec-c9fa-45cc-8e57-d69859d11ec6` |
| 21 | `GET /v1/accounts/me` | 200 | 19 | `qa-e37ebcfe-8321-4326-9c9f-a103e815312d` |
| 22 | `GET /v1/accounts/me` | 200 | 36 | `qa-42a583b8-6826-49de-9410-7e8d1f127b32` |
| 23 | `GET /v1/accounts/me` | 200 | 15 | `qa-dec20a75-bb65-4e8e-b697-8bd102321174` |
| 24 | `GET /v1/accounts/me` | 200 | 9 | `qa-b97af5ac-339b-4f07-989a-27b1d91cb7f3` |
| 25 | `GET /v1/accounts/me` | 200 | 16 | `qa-4e9dfea3-c7da-4d57-b1ce-dd1f757593d1` |
| 26 | `GET /v1/accounts/me` | 200 | 14 | `qa-9fbb613a-1fed-42fa-a65f-4c8899fbbdd1` |
| 27 | `GET /v1/accounts/me` | 200 | 19 | `qa-01cb9ea3-018e-4151-ba04-e09e18effbaa` |
| 28 | `GET /v1/accounts/me` | 200 | 4 | `qa-99227bdc-7121-4b81-836a-52c93f64804f` |
| 29 | `GET /v1/accounts/me` | 200 | 23 | `qa-bd7e1e30-098d-473a-8ac4-f6ae99010ad3` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-63abd0a4-b91d-4414-8a0b-0fd24f5f7a93` |
| 31 | `GET /v1/accounts/me` | 200 | 26 | `qa-1257222b-13f9-433d-9fe1-0fd788127dbf` |
| 32 | `GET /v1/accounts/me` | 200 | 6 | `qa-1198fade-e6ab-40f2-afab-e5824619f6fa` |
| 33 | `GET /v1/accounts/me` | 200 | 15 | `qa-fc09e920-60b4-49f6-acbc-4943c7433cf1` |
| 34 | `GET /v1/accounts/me` | 200 | 30 | `qa-8c8b7de3-305d-4f3d-a237-bab1e0ac767b` |
| 35 | `GET /v1/accounts/me` | 200 | 13 | `qa-766b0b34-fa80-4bc1-a611-7bcab4d59d44` |
| 36 | `GET /v1/accounts/me` | 200 | 15 | `qa-645580a4-366b-4bbc-adc0-9e51ee0d00d4` |
| 37 | `GET /v1/accounts/me` | 200 | 13 | `qa-6d97c69e-db3d-4429-a7ef-ff8ce60b8c56` |
| 38 | `GET /v1/accounts/me` | 200 | 9 | `qa-4885b2b2-a780-4d3d-8ccc-b570bd2b2fb7` |
| 39 | `GET /v1/accounts/me` | 200 | 12 | `qa-724891dd-27ea-428a-a678-c1b8429aecab` |
| 40 | `GET /v1/accounts/me` | 200 | 6 | `qa-093dab95-6af8-4496-aa72-1622eb6adff8` |
| 41 | `GET /v1/accounts/me` | 200 | 14 | `qa-fff06429-a02e-4253-84c7-1ddf8499bc1c` |
| 42 | `GET /v1/accounts/me` | 200 | 16 | `qa-7eb9e038-854b-421c-b8ee-5253fbc3d529` |
| 43 | `GET /v1/accounts/me` | 200 | 25 | `qa-c13579e0-9031-4e0f-94cd-0a3b14f2db58` |
| 44 | `GET /v1/accounts/me` | 200 | 12 | `qa-cea361b8-0648-4bdd-9e6b-0de786e16e9d` |
| 45 | `GET /v1/accounts/me` | 200 | 15 | `qa-0aac1482-d092-4048-b2fe-cee3bd20882f` |
| 46 | `GET /v1/accounts/me` | 200 | 13 | `qa-d01fa720-67eb-4fb4-8c23-e9150b52a6b0` |
| 47 | `GET /v1/accounts/me` | 200 | 16 | `qa-f0354ef5-84d5-4d76-8f3b-7f36ba64b178` |
| 48 | `GET /v1/accounts/me` | 200 | 12 | `qa-b205a02c-53bc-47dc-8e3c-899eb103dc37` |
| 49 | `GET /v1/accounts/me` | 200 | 8 | `qa-f63a3ef9-1c90-4888-a973-274250c53533` |
| 50 | `GET /v1/accounts/me` | 200 | 8 | `qa-513f3f1c-0e47-4ec5-9130-4dbdff18a5c4` |
| 51 | `GET /v1/accounts/me` | 200 | 8 | `qa-83abda8e-2330-4631-9918-f3304c323edd` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-5a46719d-bf31-49c9-9434-e0d11b46f783` |
| 53 | `GET /v1/accounts/me` | 200 | 6 | `qa-c8cfe004-4667-4a1f-a1e0-74e565b1359a` |
| 54 | `GET /v1/accounts/me` | 200 | 7 | `qa-01e993a9-2724-46f5-a9ba-d654e9791289` |
| 55 | `GET /v1/accounts/me` | 200 | 8 | `qa-dc8ad90b-3009-4786-bb53-4432e7311c7c` |
| 56 | `GET /v1/accounts/me` | 200 | 10 | `qa-a581672f-8c94-4213-a9cd-883f91e2164d` |
| 57 | `GET /v1/accounts/me` | 200 | 4 | `qa-906668c3-2782-4fc9-84bd-113e339e240f` |
| 58 | `GET /v1/accounts/me` | 200 | 9 | `qa-ac264b6b-ddd1-441d-8078-a4a305a775f8` |
| 59 | `GET /v1/accounts/me` | 200 | 5 | `qa-10bc5553-a8d8-477b-a3d0-3d2a3b8f67c2` |
| 60 | `GET /v1/accounts/me` | 200 | 8 | `qa-15e80b3d-72b0-431e-82ba-c5e4cd99a115` |
| 61 | `GET /v1/accounts/me` | 200 | 6 | `qa-4b68dc88-cc18-4b82-8176-75a06727e707` |
| 62 | `GET /v1/accounts/me` | 200 | 11 | `qa-ab76791f-ea89-4ca1-aee7-450fbcdc6f2f` |
| 63 | `GET /v1/accounts/me` | 200 | 9 | `qa-4cb28d6c-5462-4261-924c-1d3ac664620e` |
| 64 | `GET /v1/accounts/me` | 429 | 8 | `qa-c31c2a32-3e36-4c2e-a75e-2641755a9ad9` |
| 65 | `POST /v1/auth/token` | 429 | 10 | `qa-8ef33782-49a3-4d31-bd2a-4a83d1d1ec9a` |
| 66 | `POST /v1/accounts` | 429 | 14 | `qa-5961e1e8-ff27-4cf9-88c3-f5d83e123acd` |
| 67 | `GET /v1/accounts/me` | 429 | 13 | `qa-34e77f45-ec0b-45dd-851d-9e6908bde0c9` |
| 68 | `PATCH /v1/accounts/me` | 429 | 7 | `qa-9bb9f15a-7be3-4479-b5e1-29292ef39bf2` |
| 69 | `DELETE /v1/accounts/me` | 429 | 6 | `qa-10dc558f-409b-4af8-b35e-137a60c2c583` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 6 | `qa-9e4e86c2-c671-4f45-8a12-aeeb581f11ca` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-55831260-d63b-400c-955e-ecee87d1ac04` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-b96bf7ff-b213-4d63-9853-196a42e002ce` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-411079cf-38da-4992-9b60-84f0315cc01a` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-d331126b-955f-439a-aa9c-87595e63bd0d` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 5 | `qa-1d8d763d-6d05-45de-ac7c-fb36a3a9d9b7` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 7 | `qa-3759e49f-19bf-4ed4-830b-437041e5d4b4` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 6 | `qa-010e0183-1e0b-4f69-967e-a1eaff6bf251` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-faed5289-6730-4a3a-97f0-5270ee98288d` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-bda0d20c-db1e-4712-b869-18163f972677` |
| 80 | `POST /v1/credits/purchases` | 429 | 4 | `qa-addf7587-22d6-45e3-b30c-89a6c6d2a6b5` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-c801999f-8ea3-41cd-a2bc-9dcc2315f2fd` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-4e4ccdd9-8fe2-4d9c-9265-93dab442d221` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-d12d8f4f-7786-487b-abba-41b04bee5a31` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-4a0e32e0-aa77-4642-a0a1-224b15b2d8d6` |
| 85 | `GET /v1/accounts/me` | 429 | 25 | `qa-577e715c-9f5a-4c39-8f90-4cbdd5e18c02` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-cb5d8e53-0112-47e3-a538-96f76a57619b` |
| 87 | `GET /v1/accounts/me` | 429 | 5 | `qa-4cda7228-ed08-484f-a442-48a006d8f840` |
| 88 | `GET /v1/accounts/me` | 429 | 5 | `qa-71972dc3-5b7b-4303-befd-966eabf34d78` |
| 89 | `GET /v1/accounts/me` | 429 | 4 | `qa-f22055d5-620d-4bf6-862f-4d380d4e7f64` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-1e4b0b93-7c1d-4ed8-99be-39b23c2e88ff` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-891a4b3d-2908-43d3-a80e-4e1d5cde6060` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-a8b7c0d0-aac4-4462-aa80-2abf6723e8aa` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-1fa23b78-3621-46f1-bc06-55ecc8aeb556` |
| 94 | `GET /v1/accounts/me` | 429 | 10 | `qa-2da4017f-e99d-46cb-9164-315d2e3f97cd` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-ef7801e7-fdbb-4a7b-9c2d-769f91e9fe0d` |
| 96 | `GET /v1/accounts/me` | 429 | 5 | `qa-afe21405-93da-4c9f-97ed-159449900e4f` |
| 97 | `GET /v1/accounts/me` | 200 | 5 | `qa-c81fe507-22c2-478c-af2e-be67b6bde578` |
| 98 | `POST /v1/auth/token` | 200 | 9 | `qa-55ff67d4-a2dc-4693-a67a-7a87ca0570f4` |
| 99 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-f42de0dd-5285-4b6c-8acd-3fec625bfede` |
| 100 | `POST /v1/auth/token` | 401 | 6 | `qa-4c758794-53cd-4c7d-99fc-205bc2b6df6e` |
| 101 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-70698d67-820e-41cf-b622-6467a87c1dce` |
| 102 | `POST /v1/auth/token` | 401 | 5 | `qa-c36d4de3-4b13-4b64-b98e-be8a3ea05917` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-17d8ee2e-37a0-4107-ab41-74d19697d68c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17d8ee2e-37a0-4107-ab41-74d19697d68c
Content-Type: application/json

--- request body ---
{"handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-17d8ee2e-37a0-4107-ab41-74d19697d68c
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
Location: /v1/accounts/qa-54d8e78a13bb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6169108c-4e4b-4aa3-8825-0faf331a8744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6169108c-4e4b-4aa3-8825-0faf331a8744
Content-Type: application/json

--- request body ---
{"handle":"qa-3afd391419ea","displayName":"QA 3afd391419ea","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6169108c-4e4b-4aa3-8825-0faf331a8744
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 7
Location: /v1/accounts/qa-3afd391419ea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c9fab620-7100-46b3-8da4-261439d7472f","handle":"qa-3afd391419ea","displayName":"QA 3afd391419ea","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.705495198Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6919f149-3bbf-4ffd-8740-3ce54e25bf1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6919f149-3bbf-4ffd-8740-3ce54e25bf1d
Content-Type: application/json

--- request body ---
{"handle":"qa-54d8e78a13bb","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6919f149-3bbf-4ffd-8740-3ce54e25bf1d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-933f554c-dd79-4c9b-9edc-64a3e5c2ee64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-933f554c-dd79-4c9b-9edc-64a3e5c2ee64
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3afd391419ea","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-933f554c-dd79-4c9b-9edc-64a3e5c2ee64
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
Location: /v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_59f89abb-10e5-47cb-ac86-b0641332ffda","subject":"Error contract","status":"open","region":"eu","participants":["qa-54d8e78a13bb","qa-3afd391419ea"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.768620216Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-c062cf22-063a-4650-af3e-844c9d496b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c062cf22-063a-4650-af3e-844c9d496b4c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c062cf22-063a-4650-af3e-844c9d496b4c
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-2165347d-3f10-4c1a-9d61-80ad0000d053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2165347d-3f10-4c1a-9d61-80ad0000d053
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-2165347d-3f10-4c1a-9d61-80ad0000d053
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-97c775d3-b10e-4d61-a8f6-e6da53e9fc3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c775d3-b10e-4d61-a8f6-e6da53e9fc3b
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-97c775d3-b10e-4d61-a8f6-e6da53e9fc3b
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-0622a5af-a9cc-4ff6-856d-0e4d23381860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0622a5af-a9cc-4ff6-856d-0e4d23381860
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0622a5af-a9cc-4ff6-856d-0e4d23381860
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6b946f2-df3f-44bf-a048-121c4e249ba8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6b946f2-df3f-44bf-a048-121c4e249ba8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6b946f2-df3f-44bf-a048-121c4e249ba8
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0683282-308e-4a9d-9b49-6c80485389db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0683282-308e-4a9d-9b49-6c80485389db
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0683282-308e-4a9d-9b49-6c80485389db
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-26b959bd-e205-46b9-9f94-a83df917e89c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b959bd-e205-46b9-9f94-a83df917e89c
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-26b959bd-e205-46b9-9f94-a83df917e89c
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6fd1ec5-35e1-418b-935f-e7b14103249d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6fd1ec5-35e1-418b-935f-e7b14103249d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6fd1ec5-35e1-418b-935f-e7b14103249d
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-a4e1799d-6aef-4593-abb3-02c7d2a52e82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4e1799d-6aef-4593-abb3-02c7d2a52e82
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4e1799d-6aef-4593-abb3-02c7d2a52e82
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-b0b0628a-b698-4fac-aec6-dacc4091e300

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0b0628a-b698-4fac-aec6-dacc4091e300
Content-Type: application/json

--- response: 200 in 88 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0b0628a-b698-4fac-aec6-dacc4091e300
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-306a9803-41aa-4808-b84d-0251f3b93045

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-306a9803-41aa-4808-b84d-0251f3b93045
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-306a9803-41aa-4808-b84d-0251f3b93045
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-72c3ba89-bdc2-4019-bd36-a147f44492ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72c3ba89-bdc2-4019-bd36-a147f44492ff
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-72c3ba89-bdc2-4019-bd36-a147f44492ff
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e503880-ee09-417a-bf12-1f76cda78ceb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e503880-ee09-417a-bf12-1f76cda78ceb
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e503880-ee09-417a-bf12-1f76cda78ceb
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf9c9d15-63c0-4717-abc0-c405e1f972bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf9c9d15-63c0-4717-abc0-c405e1f972bb
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf9c9d15-63c0-4717-abc0-c405e1f972bb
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-51eab338-6bc0-4668-a188-e4e9acb5b1f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51eab338-6bc0-4668-a188-e4e9acb5b1f6
Content-Type: application/json

--- response: 200 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-51eab338-6bc0-4668-a188-e4e9acb5b1f6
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-223e6fec-c9fa-45cc-8e57-d69859d11ec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-223e6fec-c9fa-45cc-8e57-d69859d11ec6
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-223e6fec-c9fa-45cc-8e57-d69859d11ec6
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-e37ebcfe-8321-4326-9c9f-a103e815312d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e37ebcfe-8321-4326-9c9f-a103e815312d
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e37ebcfe-8321-4326-9c9f-a103e815312d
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-42a583b8-6826-49de-9410-7e8d1f127b32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42a583b8-6826-49de-9410-7e8d1f127b32
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-42a583b8-6826-49de-9410-7e8d1f127b32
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-dec20a75-bb65-4e8e-b697-8bd102321174

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dec20a75-bb65-4e8e-b697-8bd102321174
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-dec20a75-bb65-4e8e-b697-8bd102321174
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-b97af5ac-339b-4f07-989a-27b1d91cb7f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b97af5ac-339b-4f07-989a-27b1d91cb7f3
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b97af5ac-339b-4f07-989a-27b1d91cb7f3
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e9dfea3-c7da-4d57-b1ce-dd1f757593d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e9dfea3-c7da-4d57-b1ce-dd1f757593d1
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e9dfea3-c7da-4d57-b1ce-dd1f757593d1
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-9fbb613a-1fed-42fa-a65f-4c8899fbbdd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fbb613a-1fed-42fa-a65f-4c8899fbbdd1
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fbb613a-1fed-42fa-a65f-4c8899fbbdd1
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-01cb9ea3-018e-4151-ba04-e09e18effbaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01cb9ea3-018e-4151-ba04-e09e18effbaa
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-01cb9ea3-018e-4151-ba04-e09e18effbaa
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-99227bdc-7121-4b81-836a-52c93f64804f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99227bdc-7121-4b81-836a-52c93f64804f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-99227bdc-7121-4b81-836a-52c93f64804f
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd7e1e30-098d-473a-8ac4-f6ae99010ad3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd7e1e30-098d-473a-8ac4-f6ae99010ad3
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd7e1e30-098d-473a-8ac4-f6ae99010ad3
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-63abd0a4-b91d-4414-8a0b-0fd24f5f7a93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63abd0a4-b91d-4414-8a0b-0fd24f5f7a93
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-63abd0a4-b91d-4414-8a0b-0fd24f5f7a93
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-1257222b-13f9-433d-9fe1-0fd788127dbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1257222b-13f9-433d-9fe1-0fd788127dbf
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-1257222b-13f9-433d-9fe1-0fd788127dbf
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-1198fade-e6ab-40f2-afab-e5824619f6fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1198fade-e6ab-40f2-afab-e5824619f6fa
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-1198fade-e6ab-40f2-afab-e5824619f6fa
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc09e920-60b4-49f6-acbc-4943c7433cf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc09e920-60b4-49f6-acbc-4943c7433cf1
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc09e920-60b4-49f6-acbc-4943c7433cf1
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-8c8b7de3-305d-4f3d-a237-bab1e0ac767b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c8b7de3-305d-4f3d-a237-bab1e0ac767b
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c8b7de3-305d-4f3d-a237-bab1e0ac767b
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-766b0b34-fa80-4bc1-a611-7bcab4d59d44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-766b0b34-fa80-4bc1-a611-7bcab4d59d44
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-766b0b34-fa80-4bc1-a611-7bcab4d59d44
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-645580a4-366b-4bbc-adc0-9e51ee0d00d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-645580a4-366b-4bbc-adc0-9e51ee0d00d4
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-645580a4-366b-4bbc-adc0-9e51ee0d00d4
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d97c69e-db3d-4429-a7ef-ff8ce60b8c56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d97c69e-db3d-4429-a7ef-ff8ce60b8c56
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d97c69e-db3d-4429-a7ef-ff8ce60b8c56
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-4885b2b2-a780-4d3d-8ccc-b570bd2b2fb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4885b2b2-a780-4d3d-8ccc-b570bd2b2fb7
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-4885b2b2-a780-4d3d-8ccc-b570bd2b2fb7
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-724891dd-27ea-428a-a678-c1b8429aecab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-724891dd-27ea-428a-a678-c1b8429aecab
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-724891dd-27ea-428a-a678-c1b8429aecab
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-093dab95-6af8-4496-aa72-1622eb6adff8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-093dab95-6af8-4496-aa72-1622eb6adff8
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-093dab95-6af8-4496-aa72-1622eb6adff8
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-fff06429-a02e-4253-84c7-1ddf8499bc1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fff06429-a02e-4253-84c7-1ddf8499bc1c
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-fff06429-a02e-4253-84c7-1ddf8499bc1c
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-7eb9e038-854b-421c-b8ee-5253fbc3d529

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eb9e038-854b-421c-b8ee-5253fbc3d529
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-7eb9e038-854b-421c-b8ee-5253fbc3d529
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-c13579e0-9031-4e0f-94cd-0a3b14f2db58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c13579e0-9031-4e0f-94cd-0a3b14f2db58
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c13579e0-9031-4e0f-94cd-0a3b14f2db58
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-cea361b8-0648-4bdd-9e6b-0de786e16e9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cea361b8-0648-4bdd-9e6b-0de786e16e9d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-cea361b8-0648-4bdd-9e6b-0de786e16e9d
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-0aac1482-d092-4048-b2fe-cee3bd20882f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0aac1482-d092-4048-b2fe-cee3bd20882f
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-0aac1482-d092-4048-b2fe-cee3bd20882f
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-d01fa720-67eb-4fb4-8c23-e9150b52a6b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d01fa720-67eb-4fb4-8c23-e9150b52a6b0
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d01fa720-67eb-4fb4-8c23-e9150b52a6b0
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0354ef5-84d5-4d76-8f3b-7f36ba64b178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0354ef5-84d5-4d76-8f3b-7f36ba64b178
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0354ef5-84d5-4d76-8f3b-7f36ba64b178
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-b205a02c-53bc-47dc-8e3c-899eb103dc37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b205a02c-53bc-47dc-8e3c-899eb103dc37
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b205a02c-53bc-47dc-8e3c-899eb103dc37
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-f63a3ef9-1c90-4888-a973-274250c53533

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f63a3ef9-1c90-4888-a973-274250c53533
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f63a3ef9-1c90-4888-a973-274250c53533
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-513f3f1c-0e47-4ec5-9130-4dbdff18a5c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-513f3f1c-0e47-4ec5-9130-4dbdff18a5c4
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-513f3f1c-0e47-4ec5-9130-4dbdff18a5c4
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-83abda8e-2330-4631-9918-f3304c323edd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83abda8e-2330-4631-9918-f3304c323edd
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-83abda8e-2330-4631-9918-f3304c323edd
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a46719d-bf31-49c9-9434-e0d11b46f783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a46719d-bf31-49c9-9434-e0d11b46f783
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a46719d-bf31-49c9-9434-e0d11b46f783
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8cfe004-4667-4a1f-a1e0-74e565b1359a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8cfe004-4667-4a1f-a1e0-74e565b1359a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8cfe004-4667-4a1f-a1e0-74e565b1359a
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-01e993a9-2724-46f5-a9ba-d654e9791289

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01e993a9-2724-46f5-a9ba-d654e9791289
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-01e993a9-2724-46f5-a9ba-d654e9791289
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc8ad90b-3009-4786-bb53-4432e7311c7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc8ad90b-3009-4786-bb53-4432e7311c7c
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc8ad90b-3009-4786-bb53-4432e7311c7c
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-a581672f-8c94-4213-a9cd-883f91e2164d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a581672f-8c94-4213-a9cd-883f91e2164d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-a581672f-8c94-4213-a9cd-883f91e2164d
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-906668c3-2782-4fc9-84bd-113e339e240f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-906668c3-2782-4fc9-84bd-113e339e240f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-906668c3-2782-4fc9-84bd-113e339e240f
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac264b6b-ddd1-441d-8078-a4a305a775f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac264b6b-ddd1-441d-8078-a4a305a775f8
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac264b6b-ddd1-441d-8078-a4a305a775f8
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-10bc5553-a8d8-477b-a3d0-3d2a3b8f67c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10bc5553-a8d8-477b-a3d0-3d2a3b8f67c2
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-10bc5553-a8d8-477b-a3d0-3d2a3b8f67c2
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-15e80b3d-72b0-431e-82ba-c5e4cd99a115

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15e80b3d-72b0-431e-82ba-c5e4cd99a115
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-15e80b3d-72b0-431e-82ba-c5e4cd99a115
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b68dc88-cc18-4b82-8176-75a06727e707

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b68dc88-cc18-4b82-8176-75a06727e707
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b68dc88-cc18-4b82-8176-75a06727e707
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-ab76791f-ea89-4ca1-aee7-450fbcdc6f2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab76791f-ea89-4ca1-aee7-450fbcdc6f2f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab76791f-ea89-4ca1-aee7-450fbcdc6f2f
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-4cb28d6c-5462-4261-924c-1d3ac664620e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cb28d6c-5462-4261-924c-1d3ac664620e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cb28d6c-5462-4261-924c-1d3ac664620e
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-c31c2a32-3e36-4c2e-a75e-2641755a9ad9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c31c2a32-3e36-4c2e-a75e-2641755a9ad9
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c31c2a32-3e36-4c2e-a75e-2641755a9ad9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c31c2a32-3e36-4c2e-a75e-2641755a9ad9"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-8ef33782-49a3-4d31-bd2a-4a83d1d1ec9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ef33782-49a3-4d31-bd2a-4a83d1d1ec9a
Content-Type: application/json

--- request body ---
{"handle":"qa-54d8e78a13bb","password":"****"}

--- response: 429 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ef33782-49a3-4d31-bd2a-4a83d1d1ec9a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-8ef33782-49a3-4d31-bd2a-4a83d1d1ec9a"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-5961e1e8-ff27-4cf9-88c3-f5d83e123acd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5961e1e8-ff27-4cf9-88c3-f5d83e123acd
Content-Type: application/json

--- request body ---
{"handle":"qa-5b88c7407762","displayName":"QA 5b88c7407762","password":"****","region":"eu"}

--- response: 429 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5961e1e8-ff27-4cf9-88c3-f5d83e123acd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-5961e1e8-ff27-4cf9-88c3-f5d83e123acd"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-34e77f45-ec0b-45dd-851d-9e6908bde0c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34e77f45-ec0b-45dd-851d-9e6908bde0c9
Content-Type: application/json

--- response: 429 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34e77f45-ec0b-45dd-851d-9e6908bde0c9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-34e77f45-ec0b-45dd-851d-9e6908bde0c9"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-9bb9f15a-7be3-4479-b5e1-29292ef39bf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bb9f15a-7be3-4479-b5e1-29292ef39bf2
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9bb9f15a-7be3-4479-b5e1-29292ef39bf2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9bb9f15a-7be3-4479-b5e1-29292ef39bf2"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10dc558f-409b-4af8-b35e-137a60c2c583

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10dc558f-409b-4af8-b35e-137a60c2c583
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10dc558f-409b-4af8-b35e-137a60c2c583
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-10dc558f-409b-4af8-b35e-137a60c2c583"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-54d8e78a13bb
correlation: qa-9e4e86c2-c671-4f45-8a12-aeeb581f11ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e4e86c2-c671-4f45-8a12-aeeb581f11ca
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e4e86c2-c671-4f45-8a12-aeeb581f11ca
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-54d8e78a13bb","correlationId":"qa-9e4e86c2-c671-4f45-8a12-aeeb581f11ca"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-55831260-d63b-400c-955e-ecee87d1ac04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55831260-d63b-400c-955e-ecee87d1ac04
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-54d8e78a13bb","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55831260-d63b-400c-955e-ecee87d1ac04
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-55831260-d63b-400c-955e-ecee87d1ac04"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-b96bf7ff-b213-4d63-9853-196a42e002ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b96bf7ff-b213-4d63-9853-196a42e002ce
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b96bf7ff-b213-4d63-9853-196a42e002ce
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-b96bf7ff-b213-4d63-9853-196a42e002ce"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda
correlation: qa-411079cf-38da-4992-9b60-84f0315cc01a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-411079cf-38da-4992-9b60-84f0315cc01a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-411079cf-38da-4992-9b60-84f0315cc01a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda","correlationId":"qa-411079cf-38da-4992-9b60-84f0315cc01a"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda/messages
correlation: qa-d331126b-955f-439a-aa9c-87595e63bd0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d331126b-955f-439a-aa9c-87595e63bd0d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d331126b-955f-439a-aa9c-87595e63bd0d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda/messages","correlationId":"qa-d331126b-955f-439a-aa9c-87595e63bd0d"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda/messages
correlation: qa-1d8d763d-6d05-45de-ac7c-fb36a3a9d9b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d8d763d-6d05-45de-ac7c-fb36a3a9d9b7
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d8d763d-6d05-45de-ac7c-fb36a3a9d9b7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda/messages","correlationId":"qa-1d8d763d-6d05-45de-ac7c-fb36a3a9d9b7"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda/read
correlation: qa-3759e49f-19bf-4ed4-830b-437041e5d4b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3759e49f-19bf-4ed4-830b-437041e5d4b4
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3759e49f-19bf-4ed4-830b-437041e5d4b4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda/read","correlationId":"qa-3759e49f-19bf-4ed4-830b-437041e5d4b4"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda/close
correlation: qa-010e0183-1e0b-4f69-967e-a1eaff6bf251

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-010e0183-1e0b-4f69-967e-a1eaff6bf251
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-010e0183-1e0b-4f69-967e-a1eaff6bf251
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_59f89abb-10e5-47cb-ac86-b0641332ffda/close","correlationId":"qa-010e0183-1e0b-4f69-967e-a1eaff6bf251"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-faed5289-6730-4a3a-97f0-5270ee98288d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faed5289-6730-4a3a-97f0-5270ee98288d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-faed5289-6730-4a3a-97f0-5270ee98288d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-faed5289-6730-4a3a-97f0-5270ee98288d"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-bda0d20c-db1e-4712-b869-18163f972677

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bda0d20c-db1e-4712-b869-18163f972677
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bda0d20c-db1e-4712-b869-18163f972677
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-bda0d20c-db1e-4712-b869-18163f972677"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-addf7587-22d6-45e3-b30c-89a6c6d2a6b5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d13f24f846ba401ca409308075e439f5
X-Correlation-Id: qa-addf7587-22d6-45e3-b30c-89a6c6d2a6b5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-addf7587-22d6-45e3-b30c-89a6c6d2a6b5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-addf7587-22d6-45e3-b30c-89a6c6d2a6b5"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-c801999f-8ea3-41cd-a2bc-9dcc2315f2fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c801999f-8ea3-41cd-a2bc-9dcc2315f2fd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c801999f-8ea3-41cd-a2bc-9dcc2315f2fd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-c801999f-8ea3-41cd-a2bc-9dcc2315f2fd"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e4ccdd9-8fe2-4d9c-9265-93dab442d221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e4ccdd9-8fe2-4d9c-9265-93dab442d221
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e4ccdd9-8fe2-4d9c-9265-93dab442d221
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4e4ccdd9-8fe2-4d9c-9265-93dab442d221"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-d12d8f4f-7786-487b-abba-41b04bee5a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d12d8f4f-7786-487b-abba-41b04bee5a31
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d12d8f4f-7786-487b-abba-41b04bee5a31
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d12d8f4f-7786-487b-abba-41b04bee5a31"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a0e32e0-aa77-4642-a0a1-224b15b2d8d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a0e32e0-aa77-4642-a0a1-224b15b2d8d6
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a0e32e0-aa77-4642-a0a1-224b15b2d8d6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4a0e32e0-aa77-4642-a0a1-224b15b2d8d6"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-577e715c-9f5a-4c39-8f90-4cbdd5e18c02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-577e715c-9f5a-4c39-8f90-4cbdd5e18c02
Content-Type: application/json

--- response: 429 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-577e715c-9f5a-4c39-8f90-4cbdd5e18c02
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-577e715c-9f5a-4c39-8f90-4cbdd5e18c02"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-cb5d8e53-0112-47e3-a538-96f76a57619b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb5d8e53-0112-47e3-a538-96f76a57619b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb5d8e53-0112-47e3-a538-96f76a57619b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cb5d8e53-0112-47e3-a538-96f76a57619b"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-4cda7228-ed08-484f-a442-48a006d8f840

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cda7228-ed08-484f-a442-48a006d8f840
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4cda7228-ed08-484f-a442-48a006d8f840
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4cda7228-ed08-484f-a442-48a006d8f840"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-71972dc3-5b7b-4303-befd-966eabf34d78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71972dc3-5b7b-4303-befd-966eabf34d78
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71972dc3-5b7b-4303-befd-966eabf34d78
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-71972dc3-5b7b-4303-befd-966eabf34d78"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-f22055d5-620d-4bf6-862f-4d380d4e7f64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f22055d5-620d-4bf6-862f-4d380d4e7f64
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f22055d5-620d-4bf6-862f-4d380d4e7f64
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f22055d5-620d-4bf6-862f-4d380d4e7f64"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e4b0b93-7c1d-4ed8-99be-39b23c2e88ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e4b0b93-7c1d-4ed8-99be-39b23c2e88ff
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e4b0b93-7c1d-4ed8-99be-39b23c2e88ff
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1e4b0b93-7c1d-4ed8-99be-39b23c2e88ff"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-891a4b3d-2908-43d3-a80e-4e1d5cde6060

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-891a4b3d-2908-43d3-a80e-4e1d5cde6060
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-891a4b3d-2908-43d3-a80e-4e1d5cde6060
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-891a4b3d-2908-43d3-a80e-4e1d5cde6060"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8b7c0d0-aac4-4462-aa80-2abf6723e8aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8b7c0d0-aac4-4462-aa80-2abf6723e8aa
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8b7c0d0-aac4-4462-aa80-2abf6723e8aa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a8b7c0d0-aac4-4462-aa80-2abf6723e8aa"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-1fa23b78-3621-46f1-bc06-55ecc8aeb556

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fa23b78-3621-46f1-bc06-55ecc8aeb556
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1fa23b78-3621-46f1-bc06-55ecc8aeb556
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1fa23b78-3621-46f1-bc06-55ecc8aeb556"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-2da4017f-e99d-46cb-9164-315d2e3f97cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2da4017f-e99d-46cb-9164-315d2e3f97cd
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2da4017f-e99d-46cb-9164-315d2e3f97cd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2da4017f-e99d-46cb-9164-315d2e3f97cd"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef7801e7-fdbb-4a7b-9c2d-769f91e9fe0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef7801e7-fdbb-4a7b-9c2d-769f91e9fe0d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef7801e7-fdbb-4a7b-9c2d-769f91e9fe0d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ef7801e7-fdbb-4a7b-9c2d-769f91e9fe0d"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-afe21405-93da-4c9f-97ed-159449900e4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afe21405-93da-4c9f-97ed-159449900e4f
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afe21405-93da-4c9f-97ed-159449900e4f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-afe21405-93da-4c9f-97ed-159449900e4f"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-c81fe507-22c2-478c-af2e-be67b6bde578

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c81fe507-22c2-478c-af2e-be67b6bde578
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c81fe507-22c2-478c-af2e-be67b6bde578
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

{"id":"acc_b5bc230f-6fda-4113-8bd9-8b64c68d0f80","handle":"qa-54d8e78a13bb","displayName":"QA 54d8e78a13bb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.626178764Z"}
```

## 98. POST /v1/auth/token

```text
#98 POST http://localhost:7070/v1/auth/token
correlation: qa-55ff67d4-a2dc-4693-a67a-7a87ca0570f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55ff67d4-a2dc-4693-a67a-7a87ca0570f4
Content-Type: application/json

--- request body ---
{"handle":"qa-3afd391419ea","password":"****"}

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-55ff67d4-a2dc-4693-a67a-7a87ca0570f4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c9fab620-7100-46b3-8da4-261439d7472f"}
```

## 99. DELETE /v1/accounts/me

```text
#99 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f42de0dd-5285-4b6c-8acd-3fec625bfede

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f42de0dd-5285-4b6c-8acd-3fec625bfede
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f42de0dd-5285-4b6c-8acd-3fec625bfede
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
correlation: qa-4c758794-53cd-4c7d-99fc-205bc2b6df6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c758794-53cd-4c7d-99fc-205bc2b6df6e
Content-Type: application/json

--- request body ---
{"handle":"qa-3afd391419ea","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c758794-53cd-4c7d-99fc-205bc2b6df6e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c758794-53cd-4c7d-99fc-205bc2b6df6e"}
```

## 101. DELETE /v1/accounts/me

```text
#101 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70698d67-820e-41cf-b622-6467a87c1dce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70698d67-820e-41cf-b622-6467a87c1dce
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70698d67-820e-41cf-b622-6467a87c1dce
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
correlation: qa-c36d4de3-4b13-4b64-b98e-be8a3ea05917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c36d4de3-4b13-4b64-b98e-be8a3ea05917
Content-Type: application/json

--- request body ---
{"handle":"qa-54d8e78a13bb","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c36d4de3-4b13-4b64-b98e-be8a3ea05917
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c36d4de3-4b13-4b64-b98e-be8a3ea05917"}
```
