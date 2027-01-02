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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-c0cbf7e2-17a1-4db8-98ef-15ebb8e2e7e8` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-bfc6921c-0ac4-447d-b94c-0e31cefcc50b` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-5b99c9c6-26cc-45ce-86af-092883b8f5ba` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-991fb2dc-41ed-439b-a409-4fa963bd4942` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-9a0f38a2-e5b8-4f31-b82e-12a424fa4400` |
| 6 | `GET /v1/accounts/me` | 200 | 11 | `qa-f83601fe-cf9a-4cc9-85ac-985838431b11` |
| 7 | `GET /v1/accounts/me` | 200 | 3 | `qa-ddc36b07-1ada-44e8-985b-9ca8b5aec1ed` |
| 8 | `GET /v1/accounts/me` | 200 | 4 | `qa-d5fe67b2-3324-4b5d-a43f-32c841a6c0a0` |
| 9 | `GET /v1/accounts/me` | 200 | 9 | `qa-8cd13eb8-0415-4e7b-a49e-04f4ac76442f` |
| 10 | `GET /v1/accounts/me` | 200 | 30 | `qa-f0e3ad1c-dec7-4bb3-860f-de5bf3214f30` |
| 11 | `GET /v1/accounts/me` | 200 | 24 | `qa-ac4ccf1f-c259-4812-97f3-76c9b2da8ea3` |
| 12 | `GET /v1/accounts/me` | 200 | 28 | `qa-13f2b34d-6d85-4fdb-acfc-598d09e3fbee` |
| 13 | `GET /v1/accounts/me` | 200 | 20 | `qa-cf9338fa-aac2-4f6f-8b49-67dc166e9c36` |
| 14 | `GET /v1/accounts/me` | 200 | 17 | `qa-9c2dc178-0547-43e6-b683-a5886eed1872` |
| 15 | `GET /v1/accounts/me` | 200 | 16 | `qa-fe90b48f-9086-46cc-9179-319ae42d5f6e` |
| 16 | `GET /v1/accounts/me` | 200 | 26 | `qa-6cbb5a11-ea22-4b13-83ec-d209ccc0839c` |
| 17 | `GET /v1/accounts/me` | 200 | 52 | `qa-a4f6ca9f-d76d-42c5-8c1d-57deb54c910e` |
| 18 | `GET /v1/accounts/me` | 200 | 17 | `qa-b4c07682-6fff-4d6c-b40d-64d8bc7eb131` |
| 19 | `GET /v1/accounts/me` | 200 | 19 | `qa-afdf547d-14aa-4f85-9f3f-fb29a93aee00` |
| 20 | `GET /v1/accounts/me` | 200 | 14 | `qa-e17c1f85-56dc-4ad4-a093-e693b5c8b062` |
| 21 | `GET /v1/accounts/me` | 200 | 25 | `qa-e69fcef9-425a-4513-8a5f-619585f73ed8` |
| 22 | `GET /v1/accounts/me` | 200 | 15 | `qa-6d354b02-ae94-4bc1-bca9-1153c040c169` |
| 23 | `GET /v1/accounts/me` | 200 | 39 | `qa-9dd1eaea-41a6-4f02-b3b1-92925b82f343` |
| 24 | `GET /v1/accounts/me` | 200 | 21 | `qa-64db434d-1d76-481c-939c-e57bcc9da750` |
| 25 | `GET /v1/accounts/me` | 200 | 25 | `qa-00de25ee-82ff-4392-a25d-cf5745ec8097` |
| 26 | `GET /v1/accounts/me` | 200 | 11 | `qa-2e621db6-418b-4f85-bec6-8fe1c0683d46` |
| 27 | `GET /v1/accounts/me` | 200 | 16 | `qa-a58694ca-9989-4b96-921d-f00a477fe472` |
| 28 | `GET /v1/accounts/me` | 200 | 19 | `qa-dec94b49-8c63-4063-a913-e6a3d424fd43` |
| 29 | `GET /v1/accounts/me` | 200 | 11 | `qa-a9c4bff9-a581-4b0d-b8b9-0c0898e43029` |
| 30 | `GET /v1/accounts/me` | 200 | 20 | `qa-417a456e-3f8c-4d54-b9d5-fcca22f4a1d3` |
| 31 | `GET /v1/accounts/me` | 200 | 12 | `qa-34481044-56ff-4e3d-9176-c11f1ba59fc0` |
| 32 | `GET /v1/accounts/me` | 200 | 15 | `qa-aa098c33-277e-4781-8419-89bfb74ab2ff` |
| 33 | `GET /v1/accounts/me` | 200 | 55 | `qa-7e141cf4-cb8d-4cb6-9df4-86e1a4cfb0a1` |
| 34 | `GET /v1/accounts/me` | 200 | 27 | `qa-b51e5c1a-7da5-4132-8ddb-d6bb88e005a1` |
| 35 | `GET /v1/accounts/me` | 200 | 10 | `qa-b7dcde86-9c97-4784-9750-527878874fed` |
| 36 | `GET /v1/accounts/me` | 200 | 21 | `qa-2ce05a0b-e3b8-4152-83c1-a217ac74a926` |
| 37 | `GET /v1/accounts/me` | 200 | 14 | `qa-2847b141-2b75-4b41-8a05-add87c3a4dee` |
| 38 | `GET /v1/accounts/me` | 200 | 15 | `qa-bd1b0789-dda9-424f-9031-b739930a8cf0` |
| 39 | `GET /v1/accounts/me` | 200 | 28 | `qa-7764f7bb-783b-4f59-839a-d5dd239f8f0c` |
| 40 | `GET /v1/accounts/me` | 200 | 15 | `qa-9598aac6-9c2c-4ad9-9993-6cead4bfe5db` |
| 41 | `GET /v1/accounts/me` | 200 | 11 | `qa-8118892c-52d9-422b-b63b-1e61d419cfde` |
| 42 | `GET /v1/accounts/me` | 200 | 6 | `qa-42383691-9129-4a94-998f-df6671e0b356` |
| 43 | `GET /v1/accounts/me` | 200 | 22 | `qa-4b0e1e54-53fe-4c00-9c88-11a0b0d02989` |
| 44 | `GET /v1/accounts/me` | 200 | 14 | `qa-186153b9-1817-4786-9145-b4b7d4edea89` |
| 45 | `GET /v1/accounts/me` | 200 | 23 | `qa-6e8a85d4-1847-40f9-af52-4c87f2057f3c` |
| 46 | `GET /v1/accounts/me` | 200 | 11 | `qa-eda806e4-7e22-412a-8ab1-c75f9e45bfe2` |
| 47 | `GET /v1/accounts/me` | 200 | 18 | `qa-3df74726-3987-4fab-a8e6-b2bcb5469db3` |
| 48 | `GET /v1/accounts/me` | 200 | 10 | `qa-217dca5c-5459-4c42-9a70-1ac42175d3ad` |
| 49 | `GET /v1/accounts/me` | 200 | 13 | `qa-0a1e7426-3eab-4da8-bb8a-adcff68e575d` |
| 50 | `GET /v1/accounts/me` | 200 | 12 | `qa-408b7c4a-5709-4808-b431-632233706fe9` |
| 51 | `GET /v1/accounts/me` | 200 | 12 | `qa-158fe572-5e3c-4e9c-a3c4-12c2368a2a90` |
| 52 | `GET /v1/accounts/me` | 200 | 8 | `qa-befeaf2a-dacc-47f5-a157-9f15f6dfdc31` |
| 53 | `GET /v1/accounts/me` | 200 | 12 | `qa-df66d862-fc00-48ef-b291-eb5a7c30ba70` |
| 54 | `GET /v1/accounts/me` | 200 | 8 | `qa-3878f480-f9e0-4a17-b9ad-c6c2b93e9d8b` |
| 55 | `GET /v1/accounts/me` | 200 | 10 | `qa-56dad18f-1cff-47bf-8971-cba20bbe7474` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-e9cbf9b4-cfe2-4207-b82d-a601906b5c2a` |
| 57 | `GET /v1/accounts/me` | 200 | 13 | `qa-e5da0d07-48f4-4ebf-a94b-c8162c9af65f` |
| 58 | `GET /v1/accounts/me` | 200 | 8 | `qa-d165881a-391a-42e6-9193-e8d3338465ae` |
| 59 | `GET /v1/accounts/me` | 200 | 13 | `qa-9a214c39-eb14-426f-939d-f0f16520f622` |
| 60 | `GET /v1/accounts/me` | 200 | 15 | `qa-12242a67-3bb1-407a-9adf-d30ce2e98372` |
| 61 | `GET /v1/accounts/me` | 200 | 11 | `qa-386f4eff-e9b0-4b0f-b517-6f6feb132c41` |
| 62 | `GET /v1/accounts/me` | 200 | 12 | `qa-f1a2db01-de56-45ae-b491-49f96f88fbaa` |
| 63 | `GET /v1/accounts/me` | 200 | 19 | `qa-0f4e2dc0-d7af-4a5a-be91-ceda7da93ae3` |
| 64 | `GET /v1/accounts/me` | 429 | 13 | `qa-16bccb23-b7b0-484e-af80-ad14a8dad714` |
| 65 | `POST /v1/auth/token` | 429 | 15 | `qa-eeee4354-8fe6-4a20-829e-095fed71b16f` |
| 66 | `POST /v1/accounts` | 429 | 4 | `qa-f4ca40a0-1ca0-49f5-941d-56851f89a97b` |
| 67 | `GET /v1/accounts/me` | 429 | 3 | `qa-ae573c25-b2df-4333-85a8-05e54bd1e6a9` |
| 68 | `PATCH /v1/accounts/me` | 429 | 5 | `qa-2718c686-5a51-46c1-9524-3e4b08aa0baa` |
| 69 | `DELETE /v1/accounts/me` | 429 | 7 | `qa-dc05c5fc-d9d3-4bf0-a618-c3083ddaa88c` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 4 | `qa-d57f8897-8f28-4dd1-862b-f2ddf1a4edf8` |
| 71 | `POST /v1/conversations` | 429 | 3 | `qa-cdc31e01-a8f6-49ee-bc9e-1ea6d7e16ac5` |
| 72 | `GET /v1/conversations` | 429 | 3 | `qa-332148aa-8fd0-4ba6-b646-2952075507c5` |
| 73 | `GET /v1/conversations/{id}` | 429 | 3 | `qa-a7140467-59a5-412f-b49b-6c1d553213e1` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 5 | `qa-8fc31a27-f5e7-4030-b0eb-e1226380112d` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-5172383f-d2fd-4d46-a574-1540523e6759` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-83ed5cc9-b32a-44bf-a215-ef4dceb80752` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 3 | `qa-5b8e555e-bb38-4009-92d3-14303e80b036` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-a56af19e-8f95-4c45-a42d-321d017264c4` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-591796c8-fa6c-440c-8ed3-e99867282be1` |
| 80 | `POST /v1/credits/purchases` | 429 | 6 | `qa-6c7cb21e-c025-471a-97e2-67e5f2b34550` |
| 81 | `GET /v1/admin/stats` | 429 | 3 | `qa-07ca82c2-4dcf-4578-ad61-71548721bab6` |
| 82 | `GET /v1/accounts/me` | 429 | 5 | `qa-a54ade48-5b2a-4735-896e-41898901c4e7` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-130c463f-941c-4c44-b5ad-eaf1cfe4295a` |
| 84 | `GET /v1/accounts/me` | 429 | 5 | `qa-5be95667-4ad3-41b7-83d1-4007c0ae1fcc` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-f408113d-051e-4bd9-b913-d2d7bfa520ef` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-e8e55f78-74e6-4ff7-974f-209d5de60d07` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-657066b0-07ef-42b4-a43b-c60599932958` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-d75ec85c-a0c0-4cc0-86a8-6d249add1444` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-97f29030-8565-461d-95d8-e8bafb35892f` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-b28cb650-2105-4553-acb1-277b74e981dd` |
| 91 | `GET /v1/accounts/me` | 429 | 4 | `qa-5da19243-dbcc-47f5-a33c-0d78b1978b92` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-48a867ee-7050-4c00-9fce-481d51f0b98d` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-d8e41785-74c7-4c99-b834-d7f832122caa` |
| 94 | `GET /v1/accounts/me` | 429 | 4 | `qa-c207c7c5-cae1-4347-9635-0c6ea98c7635` |
| 95 | `GET /v1/accounts/me` | 429 | 5 | `qa-693d9bde-f3bd-4e88-ba6c-7606ab771ac4` |
| 96 | `GET /v1/accounts/me` | 200 | 11 | `qa-b1f9b296-8f4f-40c0-9390-248d5ad8aec4` |
| 97 | `POST /v1/auth/token` | 200 | 12 | `qa-cdee4b94-40a6-4fd5-9dd0-080614d70d2d` |
| 98 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-bfe5bee7-d62b-4ca8-aa69-f55fb128d875` |
| 99 | `POST /v1/auth/token` | 401 | 5 | `qa-59442118-f250-4eb0-82d0-29b3977302ea` |
| 100 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-671dfeb7-c213-49b4-916f-c2ab1057fcb2` |
| 101 | `POST /v1/auth/token` | 401 | 4 | `qa-a9b0387a-f763-4b12-921a-30e1c46b70d8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c0cbf7e2-17a1-4db8-98ef-15ebb8e2e7e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0cbf7e2-17a1-4db8-98ef-15ebb8e2e7e8
Content-Type: application/json

--- request body ---
{"handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0cbf7e2-17a1-4db8-98ef-15ebb8e2e7e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Location: /v1/accounts/qa-ef020c900e39
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bfc6921c-0ac4-447d-b94c-0e31cefcc50b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfc6921c-0ac4-447d-b94c-0e31cefcc50b
Content-Type: application/json

--- request body ---
{"handle":"qa-53d987fe78d6","displayName":"QA 53d987fe78d6","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfc6921c-0ac4-447d-b94c-0e31cefcc50b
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
Location: /v1/accounts/qa-53d987fe78d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0b7882be-a55f-476f-9f00-4bfe20cd68c6","handle":"qa-53d987fe78d6","displayName":"QA 53d987fe78d6","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.219835240Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5b99c9c6-26cc-45ce-86af-092883b8f5ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b99c9c6-26cc-45ce-86af-092883b8f5ba
Content-Type: application/json

--- request body ---
{"handle":"qa-ef020c900e39","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b99c9c6-26cc-45ce-86af-092883b8f5ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-991fb2dc-41ed-439b-a409-4fa963bd4942

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-991fb2dc-41ed-439b-a409-4fa963bd4942
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-53d987fe78d6","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-991fb2dc-41ed-439b-a409-4fa963bd4942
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
Location: /v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_33010de9-5f26-4d0d-8c1e-390b48341125","subject":"Error contract","status":"open","region":"eu","participants":["qa-ef020c900e39","qa-53d987fe78d6"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.266780383Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a0f38a2-e5b8-4f31-b82e-12a424fa4400

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a0f38a2-e5b8-4f31-b82e-12a424fa4400
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a0f38a2-e5b8-4f31-b82e-12a424fa4400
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-f83601fe-cf9a-4cc9-85ac-985838431b11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f83601fe-cf9a-4cc9-85ac-985838431b11
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f83601fe-cf9a-4cc9-85ac-985838431b11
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-ddc36b07-1ada-44e8-985b-9ca8b5aec1ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddc36b07-1ada-44e8-985b-9ca8b5aec1ed
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddc36b07-1ada-44e8-985b-9ca8b5aec1ed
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-d5fe67b2-3324-4b5d-a43f-32c841a6c0a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5fe67b2-3324-4b5d-a43f-32c841a6c0a0
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5fe67b2-3324-4b5d-a43f-32c841a6c0a0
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-8cd13eb8-0415-4e7b-a49e-04f4ac76442f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cd13eb8-0415-4e7b-a49e-04f4ac76442f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cd13eb8-0415-4e7b-a49e-04f4ac76442f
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0e3ad1c-dec7-4bb3-860f-de5bf3214f30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0e3ad1c-dec7-4bb3-860f-de5bf3214f30
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0e3ad1c-dec7-4bb3-860f-de5bf3214f30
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac4ccf1f-c259-4812-97f3-76c9b2da8ea3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac4ccf1f-c259-4812-97f3-76c9b2da8ea3
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac4ccf1f-c259-4812-97f3-76c9b2da8ea3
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-13f2b34d-6d85-4fdb-acfc-598d09e3fbee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13f2b34d-6d85-4fdb-acfc-598d09e3fbee
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-13f2b34d-6d85-4fdb-acfc-598d09e3fbee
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf9338fa-aac2-4f6f-8b49-67dc166e9c36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf9338fa-aac2-4f6f-8b49-67dc166e9c36
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf9338fa-aac2-4f6f-8b49-67dc166e9c36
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c2dc178-0547-43e6-b683-a5886eed1872

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c2dc178-0547-43e6-b683-a5886eed1872
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c2dc178-0547-43e6-b683-a5886eed1872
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe90b48f-9086-46cc-9179-319ae42d5f6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe90b48f-9086-46cc-9179-319ae42d5f6e
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe90b48f-9086-46cc-9179-319ae42d5f6e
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-6cbb5a11-ea22-4b13-83ec-d209ccc0839c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cbb5a11-ea22-4b13-83ec-d209ccc0839c
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cbb5a11-ea22-4b13-83ec-d209ccc0839c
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-a4f6ca9f-d76d-42c5-8c1d-57deb54c910e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4f6ca9f-d76d-42c5-8c1d-57deb54c910e
Content-Type: application/json

--- response: 200 in 52 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4f6ca9f-d76d-42c5-8c1d-57deb54c910e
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4c07682-6fff-4d6c-b40d-64d8bc7eb131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4c07682-6fff-4d6c-b40d-64d8bc7eb131
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4c07682-6fff-4d6c-b40d-64d8bc7eb131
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-afdf547d-14aa-4f85-9f3f-fb29a93aee00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afdf547d-14aa-4f85-9f3f-fb29a93aee00
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-afdf547d-14aa-4f85-9f3f-fb29a93aee00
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-e17c1f85-56dc-4ad4-a093-e693b5c8b062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e17c1f85-56dc-4ad4-a093-e693b5c8b062
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e17c1f85-56dc-4ad4-a093-e693b5c8b062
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-e69fcef9-425a-4513-8a5f-619585f73ed8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e69fcef9-425a-4513-8a5f-619585f73ed8
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e69fcef9-425a-4513-8a5f-619585f73ed8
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d354b02-ae94-4bc1-bca9-1153c040c169

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d354b02-ae94-4bc1-bca9-1153c040c169
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d354b02-ae94-4bc1-bca9-1153c040c169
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-9dd1eaea-41a6-4f02-b3b1-92925b82f343

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dd1eaea-41a6-4f02-b3b1-92925b82f343
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9dd1eaea-41a6-4f02-b3b1-92925b82f343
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-64db434d-1d76-481c-939c-e57bcc9da750

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64db434d-1d76-481c-939c-e57bcc9da750
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-64db434d-1d76-481c-939c-e57bcc9da750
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-00de25ee-82ff-4392-a25d-cf5745ec8097

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00de25ee-82ff-4392-a25d-cf5745ec8097
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-00de25ee-82ff-4392-a25d-cf5745ec8097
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e621db6-418b-4f85-bec6-8fe1c0683d46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e621db6-418b-4f85-bec6-8fe1c0683d46
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e621db6-418b-4f85-bec6-8fe1c0683d46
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-a58694ca-9989-4b96-921d-f00a477fe472

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a58694ca-9989-4b96-921d-f00a477fe472
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a58694ca-9989-4b96-921d-f00a477fe472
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-dec94b49-8c63-4063-a913-e6a3d424fd43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dec94b49-8c63-4063-a913-e6a3d424fd43
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-dec94b49-8c63-4063-a913-e6a3d424fd43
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-a9c4bff9-a581-4b0d-b8b9-0c0898e43029

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9c4bff9-a581-4b0d-b8b9-0c0898e43029
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9c4bff9-a581-4b0d-b8b9-0c0898e43029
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-417a456e-3f8c-4d54-b9d5-fcca22f4a1d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-417a456e-3f8c-4d54-b9d5-fcca22f4a1d3
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-417a456e-3f8c-4d54-b9d5-fcca22f4a1d3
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-34481044-56ff-4e3d-9176-c11f1ba59fc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34481044-56ff-4e3d-9176-c11f1ba59fc0
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-34481044-56ff-4e3d-9176-c11f1ba59fc0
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa098c33-277e-4781-8419-89bfb74ab2ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa098c33-277e-4781-8419-89bfb74ab2ff
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa098c33-277e-4781-8419-89bfb74ab2ff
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e141cf4-cb8d-4cb6-9df4-86e1a4cfb0a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e141cf4-cb8d-4cb6-9df4-86e1a4cfb0a1
Content-Type: application/json

--- response: 200 in 55 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e141cf4-cb8d-4cb6-9df4-86e1a4cfb0a1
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-b51e5c1a-7da5-4132-8ddb-d6bb88e005a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b51e5c1a-7da5-4132-8ddb-d6bb88e005a1
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-b51e5c1a-7da5-4132-8ddb-d6bb88e005a1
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7dcde86-9c97-4784-9750-527878874fed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7dcde86-9c97-4784-9750-527878874fed
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7dcde86-9c97-4784-9750-527878874fed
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ce05a0b-e3b8-4152-83c1-a217ac74a926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ce05a0b-e3b8-4152-83c1-a217ac74a926
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ce05a0b-e3b8-4152-83c1-a217ac74a926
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-2847b141-2b75-4b41-8a05-add87c3a4dee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2847b141-2b75-4b41-8a05-add87c3a4dee
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2847b141-2b75-4b41-8a05-add87c3a4dee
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd1b0789-dda9-424f-9031-b739930a8cf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd1b0789-dda9-424f-9031-b739930a8cf0
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd1b0789-dda9-424f-9031-b739930a8cf0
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-7764f7bb-783b-4f59-839a-d5dd239f8f0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7764f7bb-783b-4f59-839a-d5dd239f8f0c
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7764f7bb-783b-4f59-839a-d5dd239f8f0c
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-9598aac6-9c2c-4ad9-9993-6cead4bfe5db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9598aac6-9c2c-4ad9-9993-6cead4bfe5db
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-9598aac6-9c2c-4ad9-9993-6cead4bfe5db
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-8118892c-52d9-422b-b63b-1e61d419cfde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8118892c-52d9-422b-b63b-1e61d419cfde
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-8118892c-52d9-422b-b63b-1e61d419cfde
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-42383691-9129-4a94-998f-df6671e0b356

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42383691-9129-4a94-998f-df6671e0b356
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-42383691-9129-4a94-998f-df6671e0b356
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b0e1e54-53fe-4c00-9c88-11a0b0d02989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b0e1e54-53fe-4c00-9c88-11a0b0d02989
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b0e1e54-53fe-4c00-9c88-11a0b0d02989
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-186153b9-1817-4786-9145-b4b7d4edea89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-186153b9-1817-4786-9145-b4b7d4edea89
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-186153b9-1817-4786-9145-b4b7d4edea89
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e8a85d4-1847-40f9-af52-4c87f2057f3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e8a85d4-1847-40f9-af52-4c87f2057f3c
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e8a85d4-1847-40f9-af52-4c87f2057f3c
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-eda806e4-7e22-412a-8ab1-c75f9e45bfe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda806e4-7e22-412a-8ab1-c75f9e45bfe2
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-eda806e4-7e22-412a-8ab1-c75f9e45bfe2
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-3df74726-3987-4fab-a8e6-b2bcb5469db3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3df74726-3987-4fab-a8e6-b2bcb5469db3
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3df74726-3987-4fab-a8e6-b2bcb5469db3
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-217dca5c-5459-4c42-9a70-1ac42175d3ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-217dca5c-5459-4c42-9a70-1ac42175d3ad
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-217dca5c-5459-4c42-9a70-1ac42175d3ad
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a1e7426-3eab-4da8-bb8a-adcff68e575d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a1e7426-3eab-4da8-bb8a-adcff68e575d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a1e7426-3eab-4da8-bb8a-adcff68e575d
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-408b7c4a-5709-4808-b431-632233706fe9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-408b7c4a-5709-4808-b431-632233706fe9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-408b7c4a-5709-4808-b431-632233706fe9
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-158fe572-5e3c-4e9c-a3c4-12c2368a2a90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-158fe572-5e3c-4e9c-a3c4-12c2368a2a90
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-158fe572-5e3c-4e9c-a3c4-12c2368a2a90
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-befeaf2a-dacc-47f5-a157-9f15f6dfdc31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-befeaf2a-dacc-47f5-a157-9f15f6dfdc31
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-befeaf2a-dacc-47f5-a157-9f15f6dfdc31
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-df66d862-fc00-48ef-b291-eb5a7c30ba70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df66d862-fc00-48ef-b291-eb5a7c30ba70
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-df66d862-fc00-48ef-b291-eb5a7c30ba70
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-3878f480-f9e0-4a17-b9ad-c6c2b93e9d8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3878f480-f9e0-4a17-b9ad-c6c2b93e9d8b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3878f480-f9e0-4a17-b9ad-c6c2b93e9d8b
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-56dad18f-1cff-47bf-8971-cba20bbe7474

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56dad18f-1cff-47bf-8971-cba20bbe7474
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-56dad18f-1cff-47bf-8971-cba20bbe7474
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9cbf9b4-cfe2-4207-b82d-a601906b5c2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9cbf9b4-cfe2-4207-b82d-a601906b5c2a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9cbf9b4-cfe2-4207-b82d-a601906b5c2a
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5da0d07-48f4-4ebf-a94b-c8162c9af65f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5da0d07-48f4-4ebf-a94b-c8162c9af65f
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5da0d07-48f4-4ebf-a94b-c8162c9af65f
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-d165881a-391a-42e6-9193-e8d3338465ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d165881a-391a-42e6-9193-e8d3338465ae
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-d165881a-391a-42e6-9193-e8d3338465ae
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a214c39-eb14-426f-939d-f0f16520f622

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a214c39-eb14-426f-939d-f0f16520f622
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a214c39-eb14-426f-939d-f0f16520f622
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-12242a67-3bb1-407a-9adf-d30ce2e98372

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12242a67-3bb1-407a-9adf-d30ce2e98372
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-12242a67-3bb1-407a-9adf-d30ce2e98372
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-386f4eff-e9b0-4b0f-b517-6f6feb132c41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-386f4eff-e9b0-4b0f-b517-6f6feb132c41
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-386f4eff-e9b0-4b0f-b517-6f6feb132c41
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1a2db01-de56-45ae-b491-49f96f88fbaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1a2db01-de56-45ae-b491-49f96f88fbaa
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1a2db01-de56-45ae-b491-49f96f88fbaa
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f4e2dc0-d7af-4a5a-be91-ceda7da93ae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f4e2dc0-d7af-4a5a-be91-ceda7da93ae3
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f4e2dc0-d7af-4a5a-be91-ceda7da93ae3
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-16bccb23-b7b0-484e-af80-ad14a8dad714

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16bccb23-b7b0-484e-af80-ad14a8dad714
Content-Type: application/json

--- response: 429 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16bccb23-b7b0-484e-af80-ad14a8dad714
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-16bccb23-b7b0-484e-af80-ad14a8dad714"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-eeee4354-8fe6-4a20-829e-095fed71b16f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeee4354-8fe6-4a20-829e-095fed71b16f
Content-Type: application/json

--- request body ---
{"handle":"qa-ef020c900e39","password":"****"}

--- response: 429 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eeee4354-8fe6-4a20-829e-095fed71b16f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-eeee4354-8fe6-4a20-829e-095fed71b16f"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-f4ca40a0-1ca0-49f5-941d-56851f89a97b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4ca40a0-1ca0-49f5-941d-56851f89a97b
Content-Type: application/json

--- request body ---
{"handle":"qa-1045605e9877","displayName":"QA 1045605e9877","password":"****","region":"eu"}

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4ca40a0-1ca0-49f5-941d-56851f89a97b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts","correlationId":"qa-f4ca40a0-1ca0-49f5-941d-56851f89a97b"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae573c25-b2df-4333-85a8-05e54bd1e6a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae573c25-b2df-4333-85a8-05e54bd1e6a9
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae573c25-b2df-4333-85a8-05e54bd1e6a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ae573c25-b2df-4333-85a8-05e54bd1e6a9"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2718c686-5a51-46c1-9524-3e4b08aa0baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2718c686-5a51-46c1-9524-3e4b08aa0baa
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2718c686-5a51-46c1-9524-3e4b08aa0baa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2718c686-5a51-46c1-9524-3e4b08aa0baa"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dc05c5fc-d9d3-4bf0-a618-c3083ddaa88c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc05c5fc-d9d3-4bf0-a618-c3083ddaa88c
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc05c5fc-d9d3-4bf0-a618-c3083ddaa88c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dc05c5fc-d9d3-4bf0-a618-c3083ddaa88c"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-ef020c900e39
correlation: qa-d57f8897-8f28-4dd1-862b-f2ddf1a4edf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d57f8897-8f28-4dd1-862b-f2ddf1a4edf8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d57f8897-8f28-4dd1-862b-f2ddf1a4edf8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-ef020c900e39","correlationId":"qa-d57f8897-8f28-4dd1-862b-f2ddf1a4edf8"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-cdc31e01-a8f6-49ee-bc9e-1ea6d7e16ac5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdc31e01-a8f6-49ee-bc9e-1ea6d7e16ac5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ef020c900e39","subject":"Probe","message":"Hi"}

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdc31e01-a8f6-49ee-bc9e-1ea6d7e16ac5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-cdc31e01-a8f6-49ee-bc9e-1ea6d7e16ac5"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-332148aa-8fd0-4ba6-b646-2952075507c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-332148aa-8fd0-4ba6-b646-2952075507c5
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-332148aa-8fd0-4ba6-b646-2952075507c5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-332148aa-8fd0-4ba6-b646-2952075507c5"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125
correlation: qa-a7140467-59a5-412f-b49b-6c1d553213e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7140467-59a5-412f-b49b-6c1d553213e1
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7140467-59a5-412f-b49b-6c1d553213e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125","correlationId":"qa-a7140467-59a5-412f-b49b-6c1d553213e1"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125/messages
correlation: qa-8fc31a27-f5e7-4030-b0eb-e1226380112d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fc31a27-f5e7-4030-b0eb-e1226380112d
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fc31a27-f5e7-4030-b0eb-e1226380112d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125/messages","correlationId":"qa-8fc31a27-f5e7-4030-b0eb-e1226380112d"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125/messages
correlation: qa-5172383f-d2fd-4d46-a574-1540523e6759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5172383f-d2fd-4d46-a574-1540523e6759
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5172383f-d2fd-4d46-a574-1540523e6759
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125/messages","correlationId":"qa-5172383f-d2fd-4d46-a574-1540523e6759"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125/read
correlation: qa-83ed5cc9-b32a-44bf-a215-ef4dceb80752

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83ed5cc9-b32a-44bf-a215-ef4dceb80752
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83ed5cc9-b32a-44bf-a215-ef4dceb80752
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125/read","correlationId":"qa-83ed5cc9-b32a-44bf-a215-ef4dceb80752"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125/close
correlation: qa-5b8e555e-bb38-4009-92d3-14303e80b036

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b8e555e-bb38-4009-92d3-14303e80b036
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b8e555e-bb38-4009-92d3-14303e80b036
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_33010de9-5f26-4d0d-8c1e-390b48341125/close","correlationId":"qa-5b8e555e-bb38-4009-92d3-14303e80b036"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-a56af19e-8f95-4c45-a42d-321d017264c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a56af19e-8f95-4c45-a42d-321d017264c4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a56af19e-8f95-4c45-a42d-321d017264c4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-a56af19e-8f95-4c45-a42d-321d017264c4"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-591796c8-fa6c-440c-8ed3-e99867282be1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-591796c8-fa6c-440c-8ed3-e99867282be1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-591796c8-fa6c-440c-8ed3-e99867282be1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-591796c8-fa6c-440c-8ed3-e99867282be1"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6c7cb21e-c025-471a-97e2-67e5f2b34550

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4123f52629e2459080fd42fd9cb1c9ea
X-Correlation-Id: qa-6c7cb21e-c025-471a-97e2-67e5f2b34550
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c7cb21e-c025-471a-97e2-67e5f2b34550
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-6c7cb21e-c025-471a-97e2-67e5f2b34550"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-07ca82c2-4dcf-4578-ad61-71548721bab6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07ca82c2-4dcf-4578-ad61-71548721bab6
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07ca82c2-4dcf-4578-ad61-71548721bab6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-07ca82c2-4dcf-4578-ad61-71548721bab6"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-a54ade48-5b2a-4735-896e-41898901c4e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a54ade48-5b2a-4735-896e-41898901c4e7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a54ade48-5b2a-4735-896e-41898901c4e7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a54ade48-5b2a-4735-896e-41898901c4e7"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-130c463f-941c-4c44-b5ad-eaf1cfe4295a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-130c463f-941c-4c44-b5ad-eaf1cfe4295a
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-130c463f-941c-4c44-b5ad-eaf1cfe4295a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-130c463f-941c-4c44-b5ad-eaf1cfe4295a"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-5be95667-4ad3-41b7-83d1-4007c0ae1fcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5be95667-4ad3-41b7-83d1-4007c0ae1fcc
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5be95667-4ad3-41b7-83d1-4007c0ae1fcc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5be95667-4ad3-41b7-83d1-4007c0ae1fcc"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-f408113d-051e-4bd9-b913-d2d7bfa520ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f408113d-051e-4bd9-b913-d2d7bfa520ef
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f408113d-051e-4bd9-b913-d2d7bfa520ef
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f408113d-051e-4bd9-b913-d2d7bfa520ef"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-e8e55f78-74e6-4ff7-974f-209d5de60d07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8e55f78-74e6-4ff7-974f-209d5de60d07
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8e55f78-74e6-4ff7-974f-209d5de60d07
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e8e55f78-74e6-4ff7-974f-209d5de60d07"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-657066b0-07ef-42b4-a43b-c60599932958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-657066b0-07ef-42b4-a43b-c60599932958
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-657066b0-07ef-42b4-a43b-c60599932958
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-657066b0-07ef-42b4-a43b-c60599932958"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-d75ec85c-a0c0-4cc0-86a8-6d249add1444

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d75ec85c-a0c0-4cc0-86a8-6d249add1444
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d75ec85c-a0c0-4cc0-86a8-6d249add1444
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d75ec85c-a0c0-4cc0-86a8-6d249add1444"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-97f29030-8565-461d-95d8-e8bafb35892f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97f29030-8565-461d-95d8-e8bafb35892f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97f29030-8565-461d-95d8-e8bafb35892f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-97f29030-8565-461d-95d8-e8bafb35892f"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-b28cb650-2105-4553-acb1-277b74e981dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b28cb650-2105-4553-acb1-277b74e981dd
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 01 Jan 2027 09:55:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b28cb650-2105-4553-acb1-277b74e981dd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b28cb650-2105-4553-acb1-277b74e981dd"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-5da19243-dbcc-47f5-a33c-0d78b1978b92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5da19243-dbcc-47f5-a33c-0d78b1978b92
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5da19243-dbcc-47f5-a33c-0d78b1978b92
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5da19243-dbcc-47f5-a33c-0d78b1978b92"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-48a867ee-7050-4c00-9fce-481d51f0b98d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48a867ee-7050-4c00-9fce-481d51f0b98d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48a867ee-7050-4c00-9fce-481d51f0b98d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-48a867ee-7050-4c00-9fce-481d51f0b98d"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-d8e41785-74c7-4c99-b834-d7f832122caa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8e41785-74c7-4c99-b834-d7f832122caa
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8e41785-74c7-4c99-b834-d7f832122caa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d8e41785-74c7-4c99-b834-d7f832122caa"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-c207c7c5-cae1-4347-9635-0c6ea98c7635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c207c7c5-cae1-4347-9635-0c6ea98c7635
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c207c7c5-cae1-4347-9635-0c6ea98c7635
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c207c7c5-cae1-4347-9635-0c6ea98c7635"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-693d9bde-f3bd-4e88-ba6c-7606ab771ac4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-693d9bde-f3bd-4e88-ba6c-7606ab771ac4
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-693d9bde-f3bd-4e88-ba6c-7606ab771ac4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-693d9bde-f3bd-4e88-ba6c-7606ab771ac4"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-b1f9b296-8f4f-40c0-9390-248d5ad8aec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1f9b296-8f4f-40c0-9390-248d5ad8aec4
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1f9b296-8f4f-40c0-9390-248d5ad8aec4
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

{"id":"acc_ee217f8a-c8d8-479e-bac2-032560f24a11","handle":"qa-ef020c900e39","displayName":"QA ef020c900e39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.175866353Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-cdee4b94-40a6-4fd5-9dd0-080614d70d2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdee4b94-40a6-4fd5-9dd0-080614d70d2d
Content-Type: application/json

--- request body ---
{"handle":"qa-53d987fe78d6","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdee4b94-40a6-4fd5-9dd0-080614d70d2d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0b7882be-a55f-476f-9f00-4bfe20cd68c6"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bfe5bee7-d62b-4ca8-aa69-f55fb128d875

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfe5bee7-d62b-4ca8-aa69-f55fb128d875
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bfe5bee7-d62b-4ca8-aa69-f55fb128d875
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
correlation: qa-59442118-f250-4eb0-82d0-29b3977302ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59442118-f250-4eb0-82d0-29b3977302ea
Content-Type: application/json

--- request body ---
{"handle":"qa-53d987fe78d6","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59442118-f250-4eb0-82d0-29b3977302ea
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-59442118-f250-4eb0-82d0-29b3977302ea"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-671dfeb7-c213-49b4-916f-c2ab1057fcb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-671dfeb7-c213-49b4-916f-c2ab1057fcb2
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-671dfeb7-c213-49b4-916f-c2ab1057fcb2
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
correlation: qa-a9b0387a-f763-4b12-921a-30e1c46b70d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9b0387a-f763-4b12-921a-30e1c46b70d8
Content-Type: application/json

--- request body ---
{"handle":"qa-ef020c900e39","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9b0387a-f763-4b12-921a-30e1c46b70d8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a9b0387a-f763-4b12-921a-30e1c46b70d8"}
```
