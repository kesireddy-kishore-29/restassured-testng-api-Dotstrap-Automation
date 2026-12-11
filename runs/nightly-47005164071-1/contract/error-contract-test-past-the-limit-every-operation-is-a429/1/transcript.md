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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-713fb18d-6738-4201-996d-8a660f6c86a1` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-235887c3-f51e-4588-9e14-5bfb49c249a3` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-40ccfa6d-02fa-4da1-8651-cfd8e6f7f33c` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-c66f4222-a065-41a7-8ddd-03c8d83b8ae3` |
| 5 | `GET /v1/accounts/me` | 200 | 14 | `qa-2e20afd8-0c14-499c-9045-629bd6b4bb6f` |
| 6 | `GET /v1/accounts/me` | 200 | 5 | `qa-d4b8f9ca-89d1-49f7-987c-faf992645b59` |
| 7 | `GET /v1/accounts/me` | 200 | 12 | `qa-ad53e0d6-b20d-4057-91e0-5641f431227a` |
| 8 | `GET /v1/accounts/me` | 200 | 16 | `qa-3303bf97-07df-4c66-a1e6-4a71126e8c6c` |
| 9 | `GET /v1/accounts/me` | 200 | 18 | `qa-b806969a-0869-45ef-aaeb-6a8f589f55ce` |
| 10 | `GET /v1/accounts/me` | 200 | 28 | `qa-10859f8f-53dc-4b2f-928b-6b13f7151e30` |
| 11 | `GET /v1/accounts/me` | 200 | 9 | `qa-552b6e94-983e-4ca6-ae16-1ceb62665ed6` |
| 12 | `GET /v1/accounts/me` | 200 | 10 | `qa-448c82ff-8feb-4ae3-acd9-ac25b288c2ae` |
| 13 | `GET /v1/accounts/me` | 200 | 4 | `qa-0710de53-21f0-445a-afd5-7efa3064d766` |
| 14 | `GET /v1/accounts/me` | 200 | 14 | `qa-5991e826-5f3f-4157-96a4-cba2c0e72be5` |
| 15 | `GET /v1/accounts/me` | 200 | 15 | `qa-d7e14730-ad03-46ad-a3fe-4c67c97db85b` |
| 16 | `GET /v1/accounts/me` | 200 | 13 | `qa-c7290c59-c764-46b5-ab97-3d9cd202375b` |
| 17 | `GET /v1/accounts/me` | 200 | 13 | `qa-ba8d4635-ea72-449a-9c44-8b4b640f266f` |
| 18 | `GET /v1/accounts/me` | 200 | 10 | `qa-7d9944fd-2d57-41fd-bb6a-fde0c3dc0faf` |
| 19 | `GET /v1/accounts/me` | 200 | 8 | `qa-e404b058-e6f5-450e-8827-8012350403ba` |
| 20 | `GET /v1/accounts/me` | 200 | 27 | `qa-5c035482-7357-45ce-a1ca-aa60f5aee003` |
| 21 | `GET /v1/accounts/me` | 200 | 8 | `qa-f9e4aa90-3121-4954-83c8-e0991c0ec761` |
| 22 | `GET /v1/accounts/me` | 200 | 25 | `qa-d20cb94f-a239-4a51-90d0-05d4509a04bb` |
| 23 | `GET /v1/accounts/me` | 200 | 19 | `qa-69db0a7e-0467-447f-9ea0-24a3d5f608ba` |
| 24 | `GET /v1/accounts/me` | 200 | 12 | `qa-8608946c-875c-40d9-9dfc-4b6df7d563fa` |
| 25 | `GET /v1/accounts/me` | 200 | 16 | `qa-91da8ba1-dc55-4312-8973-13c4b4bb09c8` |
| 26 | `GET /v1/accounts/me` | 200 | 18 | `qa-fa31a6e6-9c02-4ffd-9823-d5346c46b21d` |
| 27 | `GET /v1/accounts/me` | 200 | 24 | `qa-cd9515be-68ec-4cf1-939b-d4d3a1840d40` |
| 28 | `GET /v1/accounts/me` | 200 | 10 | `qa-03af3c76-a889-4bfb-a140-d2db7b85e582` |
| 29 | `GET /v1/accounts/me` | 200 | 6 | `qa-049e37ac-3116-4bfc-980c-db3ace120d1d` |
| 30 | `GET /v1/accounts/me` | 200 | 20 | `qa-6cdfc29e-50e9-4213-a3a0-4c39ecce8538` |
| 31 | `GET /v1/accounts/me` | 200 | 9 | `qa-9618614f-966d-427b-8c85-cc4a8c35288b` |
| 32 | `GET /v1/accounts/me` | 200 | 34 | `qa-13c76ced-6a2d-468e-85d1-1de3a7507694` |
| 33 | `GET /v1/accounts/me` | 200 | 18 | `qa-1cecc934-1bf0-40d1-aa3c-c3bcec8a1bf1` |
| 34 | `GET /v1/accounts/me` | 200 | 21 | `qa-67c606fd-3567-479b-9f26-178e70744f96` |
| 35 | `GET /v1/accounts/me` | 200 | 21 | `qa-a4413f68-7a96-4dcb-aa01-e051a8208534` |
| 36 | `GET /v1/accounts/me` | 200 | 23 | `qa-a773f681-2283-45ce-ad30-08512f8dee63` |
| 37 | `GET /v1/accounts/me` | 200 | 11 | `qa-9bb2da55-671d-43d4-b081-5ea8071c682d` |
| 38 | `GET /v1/accounts/me` | 200 | 13 | `qa-87418a25-ebf5-4873-b09a-275a61022c35` |
| 39 | `GET /v1/accounts/me` | 200 | 7 | `qa-dd480634-1fdd-4a39-80a4-b5c6dc88c787` |
| 40 | `GET /v1/accounts/me` | 200 | 13 | `qa-ddc05e29-39a0-428b-8e64-7e1ca2c2b2e5` |
| 41 | `GET /v1/accounts/me` | 200 | 13 | `qa-8cf66574-ae5b-4bfa-bba8-6a517247eaca` |
| 42 | `GET /v1/accounts/me` | 200 | 14 | `qa-cea5f61c-4c1e-40d5-949b-d6258d33c9d4` |
| 43 | `GET /v1/accounts/me` | 200 | 7 | `qa-5c361b3f-c531-4324-afe8-372c05e42644` |
| 44 | `GET /v1/accounts/me` | 200 | 7 | `qa-8996a0cc-8d8f-4a04-9b9e-75c094057ee9` |
| 45 | `GET /v1/accounts/me` | 200 | 8 | `qa-9d9d8583-af8e-4679-809e-87e714899f22` |
| 46 | `GET /v1/accounts/me` | 200 | 10 | `qa-22116402-8b93-4a84-9ed4-0c56fd9c94bc` |
| 47 | `GET /v1/accounts/me` | 200 | 11 | `qa-b47f10b1-3e26-4819-881e-a5b50087e4f9` |
| 48 | `GET /v1/accounts/me` | 200 | 6 | `qa-02f6ccb5-6493-4fda-be49-ccec89792618` |
| 49 | `GET /v1/accounts/me` | 200 | 4 | `qa-66165da0-c4a9-4690-946f-9bed338bd355` |
| 50 | `GET /v1/accounts/me` | 200 | 4 | `qa-344f67e3-7632-45b2-8b02-543f3895fab8` |
| 51 | `GET /v1/accounts/me` | 200 | 4 | `qa-b9b65d80-bd94-42a8-96a3-ba67f302497a` |
| 52 | `GET /v1/accounts/me` | 200 | 4 | `qa-427e3ed9-dd08-434f-8f33-e3599d97a5be` |
| 53 | `GET /v1/accounts/me` | 200 | 8 | `qa-1ec17f8d-11d6-409d-9dbf-9ce2711c17d3` |
| 54 | `GET /v1/accounts/me` | 200 | 10 | `qa-f6c4b85c-4c22-47b6-8d5b-60edccb1e195` |
| 55 | `GET /v1/accounts/me` | 200 | 3 | `qa-f3f78263-43ae-4f31-ad0f-b10c5526e298` |
| 56 | `GET /v1/accounts/me` | 200 | 6 | `qa-104b288f-1bb3-41b1-971b-18ca1658c269` |
| 57 | `GET /v1/accounts/me` | 200 | 13 | `qa-dd25ceb0-3c00-4dba-a690-edd25407184e` |
| 58 | `GET /v1/accounts/me` | 200 | 16 | `qa-53cf64c9-85ff-451d-b0b9-0eae89152cdd` |
| 59 | `GET /v1/accounts/me` | 200 | 11 | `qa-560c9a5c-9ee4-4983-a3b4-2582092b23cf` |
| 60 | `GET /v1/accounts/me` | 200 | 12 | `qa-1dca2c2c-822e-4f31-b98c-99c1ae32efbe` |
| 61 | `GET /v1/accounts/me` | 200 | 9 | `qa-d9670935-4e8e-42ce-a06b-fb668b242265` |
| 62 | `GET /v1/accounts/me` | 200 | 9 | `qa-bebec993-c9ba-4f6e-8e5e-774adb5c0118` |
| 63 | `GET /v1/accounts/me` | 200 | 6 | `qa-7019ae07-4cf8-482d-be0d-b99de1b94aa9` |
| 64 | `GET /v1/accounts/me` | 429 | 8 | `qa-adcf3ea5-919b-46b2-af74-1b0eaa7b4628` |
| 65 | `POST /v1/auth/token` | 429 | 7 | `qa-f44d43fe-e048-42ff-ad7e-a32f857e95e1` |
| 66 | `POST /v1/accounts` | 429 | 7 | `qa-29c5eaf3-67c8-40bc-bee3-5ba3b7a7f2c6` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-18a723b1-95a0-4c42-bc37-a10773122f08` |
| 68 | `PATCH /v1/accounts/me` | 429 | 5 | `qa-adf1fcf5-ce78-41a1-aa04-ab40c2800633` |
| 69 | `DELETE /v1/accounts/me` | 429 | 6 | `qa-70525266-d666-4cbc-8913-cdc76b2e435b` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 4 | `qa-706b19df-a57c-4ad9-82fa-abe336a0a5d3` |
| 71 | `POST /v1/conversations` | 429 | 5 | `qa-c3b45f4b-a047-49ea-b058-3a33291eada5` |
| 72 | `GET /v1/conversations` | 429 | 3 | `qa-aafe95a1-5397-4e5a-b902-ea87716a9bd4` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-64e1db04-59a4-4b7b-8f0a-76a66e5e590c` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-9ed26a1f-8b04-46a8-bd5d-a1f8313734df` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 3 | `qa-8ef1a9c3-88d6-4e40-b46f-32563a887583` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-a770d8cc-1974-4110-a784-4fbf3eb4bfd3` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-a75215b3-6104-4ffd-9865-ad7535ccfdd3` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-8eb9a364-66c1-45d4-b34e-b90f910a619f` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-d003fe6d-9ceb-4c9c-a393-323cf40d4a93` |
| 80 | `POST /v1/credits/purchases` | 429 | 9 | `qa-ad4ecee4-e705-4fa0-a81e-a356b5bee0c8` |
| 81 | `GET /v1/admin/stats` | 429 | 3 | `qa-f631b0cc-2f7c-4666-b8c9-03a3b45c31c3` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-94c04a42-430c-47d6-8d71-e35b88fa63c0` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-7f47c300-bb2d-481a-b53c-77e328b3012b` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-076f68ef-322b-4df0-9b2a-f8de7c680140` |
| 85 | `GET /v1/accounts/me` | 429 | 2 | `qa-0247d029-5910-4040-9d46-346ea24fd6c7` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-cf00e357-09bc-41f2-8209-3ebbe3d3203b` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-1d1b9df5-8360-46ab-89d1-3af9d0e07b64` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-04c065ff-efe3-40ae-9231-0eb135ec6cdc` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-36abac9d-b5c8-4fe4-bed1-c30578af6c83` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-d4bd0a9f-fee2-4341-9a11-5fb5b5a2447b` |
| 91 | `GET /v1/accounts/me` | 429 | 7 | `qa-608aeda0-2efb-43ac-a534-2ee9f599d829` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-a34e0255-96bf-4434-a058-70794baabf90` |
| 93 | `GET /v1/accounts/me` | 429 | 3 | `qa-f356327d-943f-4790-8e67-196e5850de36` |
| 94 | `GET /v1/accounts/me` | 429 | 4 | `qa-08b8d816-3c51-42e6-afd4-925262d45f8c` |
| 95 | `GET /v1/accounts/me` | 429 | 6 | `qa-25878f38-199d-44a3-97c9-9e618427ec6c` |
| 96 | `GET /v1/accounts/me` | 429 | 7 | `qa-1234edce-4eb1-4d9e-b684-9a1febf704e2` |
| 97 | `GET /v1/accounts/me` | 429 | 7 | `qa-92c61108-1fea-4ff7-a8bf-b1d03e4169ee` |
| 98 | `GET /v1/accounts/me` | 200 | 6 | `qa-a66c7305-cc82-45a1-b5d0-d8ee2a43f479` |
| 99 | `POST /v1/auth/token` | 200 | 6 | `qa-50c94536-9528-4b7b-b8bc-20f28c0098ed` |
| 100 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-1ade6ee7-463d-4434-b91b-d5a5f2139a04` |
| 101 | `POST /v1/auth/token` | 401 | 3 | `qa-e5e24a26-7016-4588-8a48-237b69dcdd45` |
| 102 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-cbb14461-5849-483a-a292-63f7d9689f7c` |
| 103 | `POST /v1/auth/token` | 401 | 3 | `qa-702e2f47-0bac-4743-b296-c7dbee3e231e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-713fb18d-6738-4201-996d-8a660f6c86a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-713fb18d-6738-4201-996d-8a660f6c86a1
Content-Type: application/json

--- request body ---
{"handle":"qa-89695bca4503","displayName":"QA 89695bca4503","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-713fb18d-6738-4201-996d-8a660f6c86a1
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
Location: /v1/accounts/qa-89695bca4503
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-235887c3-f51e-4588-9e14-5bfb49c249a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-235887c3-f51e-4588-9e14-5bfb49c249a3
Content-Type: application/json

--- request body ---
{"handle":"qa-732ec822b80f","displayName":"QA 732ec822b80f","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-235887c3-f51e-4588-9e14-5bfb49c249a3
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
Location: /v1/accounts/qa-732ec822b80f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_82f80e04-36c6-41be-a57e-c19514328b51","handle":"qa-732ec822b80f","displayName":"QA 732ec822b80f","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.299648561Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-40ccfa6d-02fa-4da1-8651-cfd8e6f7f33c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40ccfa6d-02fa-4da1-8651-cfd8e6f7f33c
Content-Type: application/json

--- request body ---
{"handle":"qa-89695bca4503","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-40ccfa6d-02fa-4da1-8651-cfd8e6f7f33c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c66f4222-a065-41a7-8ddd-03c8d83b8ae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c66f4222-a065-41a7-8ddd-03c8d83b8ae3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-732ec822b80f","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c66f4222-a065-41a7-8ddd-03c8d83b8ae3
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
Location: /v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81","subject":"Error contract","status":"open","region":"eu","participants":["qa-89695bca4503","qa-732ec822b80f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.351508064Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e20afd8-0c14-499c-9045-629bd6b4bb6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e20afd8-0c14-499c-9045-629bd6b4bb6f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e20afd8-0c14-499c-9045-629bd6b4bb6f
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4b8f9ca-89d1-49f7-987c-faf992645b59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4b8f9ca-89d1-49f7-987c-faf992645b59
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4b8f9ca-89d1-49f7-987c-faf992645b59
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad53e0d6-b20d-4057-91e0-5641f431227a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad53e0d6-b20d-4057-91e0-5641f431227a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad53e0d6-b20d-4057-91e0-5641f431227a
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-3303bf97-07df-4c66-a1e6-4a71126e8c6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3303bf97-07df-4c66-a1e6-4a71126e8c6c
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3303bf97-07df-4c66-a1e6-4a71126e8c6c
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-b806969a-0869-45ef-aaeb-6a8f589f55ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b806969a-0869-45ef-aaeb-6a8f589f55ce
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b806969a-0869-45ef-aaeb-6a8f589f55ce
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-10859f8f-53dc-4b2f-928b-6b13f7151e30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10859f8f-53dc-4b2f-928b-6b13f7151e30
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-10859f8f-53dc-4b2f-928b-6b13f7151e30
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-552b6e94-983e-4ca6-ae16-1ceb62665ed6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-552b6e94-983e-4ca6-ae16-1ceb62665ed6
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-552b6e94-983e-4ca6-ae16-1ceb62665ed6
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-448c82ff-8feb-4ae3-acd9-ac25b288c2ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-448c82ff-8feb-4ae3-acd9-ac25b288c2ae
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-448c82ff-8feb-4ae3-acd9-ac25b288c2ae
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-0710de53-21f0-445a-afd5-7efa3064d766

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0710de53-21f0-445a-afd5-7efa3064d766
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0710de53-21f0-445a-afd5-7efa3064d766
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-5991e826-5f3f-4157-96a4-cba2c0e72be5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5991e826-5f3f-4157-96a4-cba2c0e72be5
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5991e826-5f3f-4157-96a4-cba2c0e72be5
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7e14730-ad03-46ad-a3fe-4c67c97db85b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7e14730-ad03-46ad-a3fe-4c67c97db85b
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7e14730-ad03-46ad-a3fe-4c67c97db85b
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-c7290c59-c764-46b5-ab97-3d9cd202375b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7290c59-c764-46b5-ab97-3d9cd202375b
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7290c59-c764-46b5-ab97-3d9cd202375b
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba8d4635-ea72-449a-9c44-8b4b640f266f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba8d4635-ea72-449a-9c44-8b4b640f266f
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba8d4635-ea72-449a-9c44-8b4b640f266f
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d9944fd-2d57-41fd-bb6a-fde0c3dc0faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d9944fd-2d57-41fd-bb6a-fde0c3dc0faf
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d9944fd-2d57-41fd-bb6a-fde0c3dc0faf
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-e404b058-e6f5-450e-8827-8012350403ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e404b058-e6f5-450e-8827-8012350403ba
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e404b058-e6f5-450e-8827-8012350403ba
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c035482-7357-45ce-a1ca-aa60f5aee003

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c035482-7357-45ce-a1ca-aa60f5aee003
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c035482-7357-45ce-a1ca-aa60f5aee003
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-f9e4aa90-3121-4954-83c8-e0991c0ec761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9e4aa90-3121-4954-83c8-e0991c0ec761
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9e4aa90-3121-4954-83c8-e0991c0ec761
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-d20cb94f-a239-4a51-90d0-05d4509a04bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d20cb94f-a239-4a51-90d0-05d4509a04bb
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d20cb94f-a239-4a51-90d0-05d4509a04bb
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-69db0a7e-0467-447f-9ea0-24a3d5f608ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69db0a7e-0467-447f-9ea0-24a3d5f608ba
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-69db0a7e-0467-447f-9ea0-24a3d5f608ba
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-8608946c-875c-40d9-9dfc-4b6df7d563fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8608946c-875c-40d9-9dfc-4b6df7d563fa
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8608946c-875c-40d9-9dfc-4b6df7d563fa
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-91da8ba1-dc55-4312-8973-13c4b4bb09c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91da8ba1-dc55-4312-8973-13c4b4bb09c8
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-91da8ba1-dc55-4312-8973-13c4b4bb09c8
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa31a6e6-9c02-4ffd-9823-d5346c46b21d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa31a6e6-9c02-4ffd-9823-d5346c46b21d
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa31a6e6-9c02-4ffd-9823-d5346c46b21d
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd9515be-68ec-4cf1-939b-d4d3a1840d40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd9515be-68ec-4cf1-939b-d4d3a1840d40
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd9515be-68ec-4cf1-939b-d4d3a1840d40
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-03af3c76-a889-4bfb-a140-d2db7b85e582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03af3c76-a889-4bfb-a140-d2db7b85e582
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-03af3c76-a889-4bfb-a140-d2db7b85e582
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-049e37ac-3116-4bfc-980c-db3ace120d1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-049e37ac-3116-4bfc-980c-db3ace120d1d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-049e37ac-3116-4bfc-980c-db3ace120d1d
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-6cdfc29e-50e9-4213-a3a0-4c39ecce8538

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cdfc29e-50e9-4213-a3a0-4c39ecce8538
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cdfc29e-50e9-4213-a3a0-4c39ecce8538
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-9618614f-966d-427b-8c85-cc4a8c35288b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9618614f-966d-427b-8c85-cc4a8c35288b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9618614f-966d-427b-8c85-cc4a8c35288b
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-13c76ced-6a2d-468e-85d1-1de3a7507694

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13c76ced-6a2d-468e-85d1-1de3a7507694
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-13c76ced-6a2d-468e-85d1-1de3a7507694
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-1cecc934-1bf0-40d1-aa3c-c3bcec8a1bf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cecc934-1bf0-40d1-aa3c-c3bcec8a1bf1
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cecc934-1bf0-40d1-aa3c-c3bcec8a1bf1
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-67c606fd-3567-479b-9f26-178e70744f96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67c606fd-3567-479b-9f26-178e70744f96
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-67c606fd-3567-479b-9f26-178e70744f96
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-a4413f68-7a96-4dcb-aa01-e051a8208534

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4413f68-7a96-4dcb-aa01-e051a8208534
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4413f68-7a96-4dcb-aa01-e051a8208534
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-a773f681-2283-45ce-ad30-08512f8dee63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a773f681-2283-45ce-ad30-08512f8dee63
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a773f681-2283-45ce-ad30-08512f8dee63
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-9bb2da55-671d-43d4-b081-5ea8071c682d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bb2da55-671d-43d4-b081-5ea8071c682d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bb2da55-671d-43d4-b081-5ea8071c682d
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-87418a25-ebf5-4873-b09a-275a61022c35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87418a25-ebf5-4873-b09a-275a61022c35
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-87418a25-ebf5-4873-b09a-275a61022c35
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd480634-1fdd-4a39-80a4-b5c6dc88c787

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd480634-1fdd-4a39-80a4-b5c6dc88c787
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd480634-1fdd-4a39-80a4-b5c6dc88c787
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-ddc05e29-39a0-428b-8e64-7e1ca2c2b2e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddc05e29-39a0-428b-8e64-7e1ca2c2b2e5
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddc05e29-39a0-428b-8e64-7e1ca2c2b2e5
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-8cf66574-ae5b-4bfa-bba8-6a517247eaca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cf66574-ae5b-4bfa-bba8-6a517247eaca
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cf66574-ae5b-4bfa-bba8-6a517247eaca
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-cea5f61c-4c1e-40d5-949b-d6258d33c9d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cea5f61c-4c1e-40d5-949b-d6258d33c9d4
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-cea5f61c-4c1e-40d5-949b-d6258d33c9d4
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c361b3f-c531-4324-afe8-372c05e42644

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c361b3f-c531-4324-afe8-372c05e42644
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c361b3f-c531-4324-afe8-372c05e42644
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-8996a0cc-8d8f-4a04-9b9e-75c094057ee9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8996a0cc-8d8f-4a04-9b9e-75c094057ee9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8996a0cc-8d8f-4a04-9b9e-75c094057ee9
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-9d9d8583-af8e-4679-809e-87e714899f22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d9d8583-af8e-4679-809e-87e714899f22
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d9d8583-af8e-4679-809e-87e714899f22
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-22116402-8b93-4a84-9ed4-0c56fd9c94bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22116402-8b93-4a84-9ed4-0c56fd9c94bc
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-22116402-8b93-4a84-9ed4-0c56fd9c94bc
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-b47f10b1-3e26-4819-881e-a5b50087e4f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b47f10b1-3e26-4819-881e-a5b50087e4f9
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b47f10b1-3e26-4819-881e-a5b50087e4f9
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-02f6ccb5-6493-4fda-be49-ccec89792618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02f6ccb5-6493-4fda-be49-ccec89792618
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-02f6ccb5-6493-4fda-be49-ccec89792618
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-66165da0-c4a9-4690-946f-9bed338bd355

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66165da0-c4a9-4690-946f-9bed338bd355
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-66165da0-c4a9-4690-946f-9bed338bd355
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-344f67e3-7632-45b2-8b02-543f3895fab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-344f67e3-7632-45b2-8b02-543f3895fab8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-344f67e3-7632-45b2-8b02-543f3895fab8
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9b65d80-bd94-42a8-96a3-ba67f302497a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9b65d80-bd94-42a8-96a3-ba67f302497a
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9b65d80-bd94-42a8-96a3-ba67f302497a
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-427e3ed9-dd08-434f-8f33-e3599d97a5be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-427e3ed9-dd08-434f-8f33-e3599d97a5be
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-427e3ed9-dd08-434f-8f33-e3599d97a5be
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ec17f8d-11d6-409d-9dbf-9ce2711c17d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ec17f8d-11d6-409d-9dbf-9ce2711c17d3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ec17f8d-11d6-409d-9dbf-9ce2711c17d3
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-f6c4b85c-4c22-47b6-8d5b-60edccb1e195

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6c4b85c-4c22-47b6-8d5b-60edccb1e195
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6c4b85c-4c22-47b6-8d5b-60edccb1e195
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3f78263-43ae-4f31-ad0f-b10c5526e298

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3f78263-43ae-4f31-ad0f-b10c5526e298
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3f78263-43ae-4f31-ad0f-b10c5526e298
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-104b288f-1bb3-41b1-971b-18ca1658c269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-104b288f-1bb3-41b1-971b-18ca1658c269
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-104b288f-1bb3-41b1-971b-18ca1658c269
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd25ceb0-3c00-4dba-a690-edd25407184e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd25ceb0-3c00-4dba-a690-edd25407184e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd25ceb0-3c00-4dba-a690-edd25407184e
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-53cf64c9-85ff-451d-b0b9-0eae89152cdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53cf64c9-85ff-451d-b0b9-0eae89152cdd
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-53cf64c9-85ff-451d-b0b9-0eae89152cdd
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-560c9a5c-9ee4-4983-a3b4-2582092b23cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-560c9a5c-9ee4-4983-a3b4-2582092b23cf
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-560c9a5c-9ee4-4983-a3b4-2582092b23cf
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-1dca2c2c-822e-4f31-b98c-99c1ae32efbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dca2c2c-822e-4f31-b98c-99c1ae32efbe
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dca2c2c-822e-4f31-b98c-99c1ae32efbe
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9670935-4e8e-42ce-a06b-fb668b242265

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9670935-4e8e-42ce-a06b-fb668b242265
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9670935-4e8e-42ce-a06b-fb668b242265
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-bebec993-c9ba-4f6e-8e5e-774adb5c0118

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bebec993-c9ba-4f6e-8e5e-774adb5c0118
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-bebec993-c9ba-4f6e-8e5e-774adb5c0118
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-7019ae07-4cf8-482d-be0d-b99de1b94aa9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7019ae07-4cf8-482d-be0d-b99de1b94aa9
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7019ae07-4cf8-482d-be0d-b99de1b94aa9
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-adcf3ea5-919b-46b2-af74-1b0eaa7b4628

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adcf3ea5-919b-46b2-af74-1b0eaa7b4628
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-adcf3ea5-919b-46b2-af74-1b0eaa7b4628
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-adcf3ea5-919b-46b2-af74-1b0eaa7b4628"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-f44d43fe-e048-42ff-ad7e-a32f857e95e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f44d43fe-e048-42ff-ad7e-a32f857e95e1
Content-Type: application/json

--- request body ---
{"handle":"qa-89695bca4503","password":"****"}

--- response: 429 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f44d43fe-e048-42ff-ad7e-a32f857e95e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-f44d43fe-e048-42ff-ad7e-a32f857e95e1"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-29c5eaf3-67c8-40bc-bee3-5ba3b7a7f2c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29c5eaf3-67c8-40bc-bee3-5ba3b7a7f2c6
Content-Type: application/json

--- request body ---
{"handle":"qa-cada045e543b","displayName":"QA cada045e543b","password":"****","region":"eu"}

--- response: 429 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29c5eaf3-67c8-40bc-bee3-5ba3b7a7f2c6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-29c5eaf3-67c8-40bc-bee3-5ba3b7a7f2c6"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-18a723b1-95a0-4c42-bc37-a10773122f08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18a723b1-95a0-4c42-bc37-a10773122f08
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18a723b1-95a0-4c42-bc37-a10773122f08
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-18a723b1-95a0-4c42-bc37-a10773122f08"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-adf1fcf5-ce78-41a1-aa04-ab40c2800633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adf1fcf5-ce78-41a1-aa04-ab40c2800633
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-adf1fcf5-ce78-41a1-aa04-ab40c2800633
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-adf1fcf5-ce78-41a1-aa04-ab40c2800633"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70525266-d666-4cbc-8913-cdc76b2e435b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70525266-d666-4cbc-8913-cdc76b2e435b
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70525266-d666-4cbc-8913-cdc76b2e435b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-70525266-d666-4cbc-8913-cdc76b2e435b"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-89695bca4503
correlation: qa-706b19df-a57c-4ad9-82fa-abe336a0a5d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-706b19df-a57c-4ad9-82fa-abe336a0a5d3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-706b19df-a57c-4ad9-82fa-abe336a0a5d3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-89695bca4503","correlationId":"qa-706b19df-a57c-4ad9-82fa-abe336a0a5d3"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-c3b45f4b-a047-49ea-b058-3a33291eada5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3b45f4b-a047-49ea-b058-3a33291eada5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-89695bca4503","subject":"Probe","message":"Hi"}

--- response: 429 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3b45f4b-a047-49ea-b058-3a33291eada5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-c3b45f4b-a047-49ea-b058-3a33291eada5"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-aafe95a1-5397-4e5a-b902-ea87716a9bd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aafe95a1-5397-4e5a-b902-ea87716a9bd4
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aafe95a1-5397-4e5a-b902-ea87716a9bd4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-aafe95a1-5397-4e5a-b902-ea87716a9bd4"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81
correlation: qa-64e1db04-59a4-4b7b-8f0a-76a66e5e590c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64e1db04-59a4-4b7b-8f0a-76a66e5e590c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64e1db04-59a4-4b7b-8f0a-76a66e5e590c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81","correlationId":"qa-64e1db04-59a4-4b7b-8f0a-76a66e5e590c"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81/messages
correlation: qa-9ed26a1f-8b04-46a8-bd5d-a1f8313734df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ed26a1f-8b04-46a8-bd5d-a1f8313734df
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ed26a1f-8b04-46a8-bd5d-a1f8313734df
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81/messages","correlationId":"qa-9ed26a1f-8b04-46a8-bd5d-a1f8313734df"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81/messages
correlation: qa-8ef1a9c3-88d6-4e40-b46f-32563a887583

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ef1a9c3-88d6-4e40-b46f-32563a887583
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ef1a9c3-88d6-4e40-b46f-32563a887583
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81/messages","correlationId":"qa-8ef1a9c3-88d6-4e40-b46f-32563a887583"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81/read
correlation: qa-a770d8cc-1974-4110-a784-4fbf3eb4bfd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a770d8cc-1974-4110-a784-4fbf3eb4bfd3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a770d8cc-1974-4110-a784-4fbf3eb4bfd3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81/read","correlationId":"qa-a770d8cc-1974-4110-a784-4fbf3eb4bfd3"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81/close
correlation: qa-a75215b3-6104-4ffd-9865-ad7535ccfdd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a75215b3-6104-4ffd-9865-ad7535ccfdd3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a75215b3-6104-4ffd-9865-ad7535ccfdd3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_9a7ff14c-e9b5-451a-8bce-2ba87b9f3f81/close","correlationId":"qa-a75215b3-6104-4ffd-9865-ad7535ccfdd3"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-8eb9a364-66c1-45d4-b34e-b90f910a619f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eb9a364-66c1-45d4-b34e-b90f910a619f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8eb9a364-66c1-45d4-b34e-b90f910a619f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-8eb9a364-66c1-45d4-b34e-b90f910a619f"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d003fe6d-9ceb-4c9c-a393-323cf40d4a93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d003fe6d-9ceb-4c9c-a393-323cf40d4a93
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d003fe6d-9ceb-4c9c-a393-323cf40d4a93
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-d003fe6d-9ceb-4c9c-a393-323cf40d4a93"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ad4ecee4-e705-4fa0-a81e-a356b5bee0c8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-88a11c5c00a84c5487bb8db17b081d4b
X-Correlation-Id: qa-ad4ecee4-e705-4fa0-a81e-a356b5bee0c8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad4ecee4-e705-4fa0-a81e-a356b5bee0c8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-ad4ecee4-e705-4fa0-a81e-a356b5bee0c8"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-f631b0cc-2f7c-4666-b8c9-03a3b45c31c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f631b0cc-2f7c-4666-b8c9-03a3b45c31c3
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f631b0cc-2f7c-4666-b8c9-03a3b45c31c3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-f631b0cc-2f7c-4666-b8c9-03a3b45c31c3"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-94c04a42-430c-47d6-8d71-e35b88fa63c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94c04a42-430c-47d6-8d71-e35b88fa63c0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94c04a42-430c-47d6-8d71-e35b88fa63c0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-94c04a42-430c-47d6-8d71-e35b88fa63c0"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f47c300-bb2d-481a-b53c-77e328b3012b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f47c300-bb2d-481a-b53c-77e328b3012b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f47c300-bb2d-481a-b53c-77e328b3012b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7f47c300-bb2d-481a-b53c-77e328b3012b"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-076f68ef-322b-4df0-9b2a-f8de7c680140

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-076f68ef-322b-4df0-9b2a-f8de7c680140
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-076f68ef-322b-4df0-9b2a-f8de7c680140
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-076f68ef-322b-4df0-9b2a-f8de7c680140"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-0247d029-5910-4040-9d46-346ea24fd6c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0247d029-5910-4040-9d46-346ea24fd6c7
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Thu, 03 Dec 2026 00:40:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0247d029-5910-4040-9d46-346ea24fd6c7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0247d029-5910-4040-9d46-346ea24fd6c7"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf00e357-09bc-41f2-8209-3ebbe3d3203b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf00e357-09bc-41f2-8209-3ebbe3d3203b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf00e357-09bc-41f2-8209-3ebbe3d3203b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cf00e357-09bc-41f2-8209-3ebbe3d3203b"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d1b9df5-8360-46ab-89d1-3af9d0e07b64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d1b9df5-8360-46ab-89d1-3af9d0e07b64
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d1b9df5-8360-46ab-89d1-3af9d0e07b64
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1d1b9df5-8360-46ab-89d1-3af9d0e07b64"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-04c065ff-efe3-40ae-9231-0eb135ec6cdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04c065ff-efe3-40ae-9231-0eb135ec6cdc
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04c065ff-efe3-40ae-9231-0eb135ec6cdc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-04c065ff-efe3-40ae-9231-0eb135ec6cdc"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-36abac9d-b5c8-4fe4-bed1-c30578af6c83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36abac9d-b5c8-4fe4-bed1-c30578af6c83
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36abac9d-b5c8-4fe4-bed1-c30578af6c83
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-36abac9d-b5c8-4fe4-bed1-c30578af6c83"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4bd0a9f-fee2-4341-9a11-5fb5b5a2447b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4bd0a9f-fee2-4341-9a11-5fb5b5a2447b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4bd0a9f-fee2-4341-9a11-5fb5b5a2447b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d4bd0a9f-fee2-4341-9a11-5fb5b5a2447b"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-608aeda0-2efb-43ac-a534-2ee9f599d829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-608aeda0-2efb-43ac-a534-2ee9f599d829
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-608aeda0-2efb-43ac-a534-2ee9f599d829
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-608aeda0-2efb-43ac-a534-2ee9f599d829"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-a34e0255-96bf-4434-a058-70794baabf90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a34e0255-96bf-4434-a058-70794baabf90
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a34e0255-96bf-4434-a058-70794baabf90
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a34e0255-96bf-4434-a058-70794baabf90"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-f356327d-943f-4790-8e67-196e5850de36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f356327d-943f-4790-8e67-196e5850de36
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f356327d-943f-4790-8e67-196e5850de36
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f356327d-943f-4790-8e67-196e5850de36"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-08b8d816-3c51-42e6-afd4-925262d45f8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08b8d816-3c51-42e6-afd4-925262d45f8c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08b8d816-3c51-42e6-afd4-925262d45f8c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-08b8d816-3c51-42e6-afd4-925262d45f8c"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-25878f38-199d-44a3-97c9-9e618427ec6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25878f38-199d-44a3-97c9-9e618427ec6c
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25878f38-199d-44a3-97c9-9e618427ec6c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-25878f38-199d-44a3-97c9-9e618427ec6c"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-1234edce-4eb1-4d9e-b684-9a1febf704e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1234edce-4eb1-4d9e-b684-9a1febf704e2
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1234edce-4eb1-4d9e-b684-9a1febf704e2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1234edce-4eb1-4d9e-b684-9a1febf704e2"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-92c61108-1fea-4ff7-a8bf-b1d03e4169ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92c61108-1fea-4ff7-a8bf-b1d03e4169ee
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92c61108-1fea-4ff7-a8bf-b1d03e4169ee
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-92c61108-1fea-4ff7-a8bf-b1d03e4169ee"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-a66c7305-cc82-45a1-b5d0-d8ee2a43f479

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a66c7305-cc82-45a1-b5d0-d8ee2a43f479
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a66c7305-cc82-45a1-b5d0-d8ee2a43f479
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

{"id":"acc_1f4e2acf-e40a-419a-af93-4f0eaa88ce02","handle":"qa-89695bca4503","displayName":"QA 89695bca4503","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.252895964Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-50c94536-9528-4b7b-b8bc-20f28c0098ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50c94536-9528-4b7b-b8bc-20f28c0098ed
Content-Type: application/json

--- request body ---
{"handle":"qa-732ec822b80f","password":"****"}

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-50c94536-9528-4b7b-b8bc-20f28c0098ed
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82f80e04-36c6-41be-a57e-c19514328b51"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ade6ee7-463d-4434-b91b-d5a5f2139a04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ade6ee7-463d-4434-b91b-d5a5f2139a04
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ade6ee7-463d-4434-b91b-d5a5f2139a04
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
correlation: qa-e5e24a26-7016-4588-8a48-237b69dcdd45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5e24a26-7016-4588-8a48-237b69dcdd45
Content-Type: application/json

--- request body ---
{"handle":"qa-732ec822b80f","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5e24a26-7016-4588-8a48-237b69dcdd45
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5e24a26-7016-4588-8a48-237b69dcdd45"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cbb14461-5849-483a-a292-63f7d9689f7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbb14461-5849-483a-a292-63f7d9689f7c
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cbb14461-5849-483a-a292-63f7d9689f7c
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
correlation: qa-702e2f47-0bac-4743-b296-c7dbee3e231e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-702e2f47-0bac-4743-b296-c7dbee3e231e
Content-Type: application/json

--- request body ---
{"handle":"qa-89695bca4503","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-702e2f47-0bac-4743-b296-c7dbee3e231e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-702e2f47-0bac-4743-b296-c7dbee3e231e"}
```
