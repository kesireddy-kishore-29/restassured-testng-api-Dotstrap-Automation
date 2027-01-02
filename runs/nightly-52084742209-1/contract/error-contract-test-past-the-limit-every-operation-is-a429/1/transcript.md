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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-6981b113-0007-4e41-b7c0-0fa50dc3d64e` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-d9eacbba-32da-4188-8bbd-8a11f0b447c4` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-389e9d88-13bb-4eb7-a3ec-efcad8863d0e` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-7d42fdbe-9600-4c11-93e1-9a1d524a77c2` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-a90dcfb6-7a70-4107-a9c0-657c25ca60da` |
| 6 | `GET /v1/accounts/me` | 200 | 17 | `qa-19eb1f6e-ed4f-4e8d-a015-3ea2094a3c20` |
| 7 | `GET /v1/accounts/me` | 200 | 20 | `qa-024848b5-ea7e-4b6f-b87a-0b0cf45aaa25` |
| 8 | `GET /v1/accounts/me` | 200 | 7 | `qa-e005e5fe-5b38-4a22-8eb2-12eb0eba9fa6` |
| 9 | `GET /v1/accounts/me` | 200 | 17 | `qa-d6f60bcc-2b46-4c3c-aa8b-776518d58c6b` |
| 10 | `GET /v1/accounts/me` | 200 | 18 | `qa-16f6e1a3-4bee-41c9-becf-265c22cc8713` |
| 11 | `GET /v1/accounts/me` | 200 | 6 | `qa-9bd1407f-4d0f-4dc3-b0ac-dc5f92544bf5` |
| 12 | `GET /v1/accounts/me` | 200 | 14 | `qa-252b3e18-7836-47c9-98b3-b2502d44e4b8` |
| 13 | `GET /v1/accounts/me` | 200 | 18 | `qa-fe67761b-9b24-4f87-ad00-adedf28cf80c` |
| 14 | `GET /v1/accounts/me` | 200 | 9 | `qa-2acc4e8e-d213-45cb-9f92-916f74ced71e` |
| 15 | `GET /v1/accounts/me` | 200 | 6 | `qa-dc898184-bce3-497c-9111-afc77844d54c` |
| 16 | `GET /v1/accounts/me` | 200 | 9 | `qa-352f8f89-0139-4ac2-a890-0a481baea81d` |
| 17 | `GET /v1/accounts/me` | 200 | 9 | `qa-19ec3874-d4fa-41b5-bb4e-768c81af40b5` |
| 18 | `GET /v1/accounts/me` | 200 | 10 | `qa-2a0e1672-9d2a-4fed-986c-f0d66afbb0b5` |
| 19 | `GET /v1/accounts/me` | 200 | 9 | `qa-4f0ec144-6b6e-4519-818c-466c79186a6c` |
| 20 | `GET /v1/accounts/me` | 200 | 7 | `qa-5db8f1b7-ab0f-4cff-8352-6228c812282a` |
| 21 | `GET /v1/accounts/me` | 200 | 19 | `qa-410117f1-ce09-4dfe-bba5-b830724b573a` |
| 22 | `GET /v1/accounts/me` | 200 | 9 | `qa-b14f4328-0752-46b1-8a07-06f913dff895` |
| 23 | `GET /v1/accounts/me` | 200 | 7 | `qa-789c370e-bf12-4975-b6a3-08b86023e717` |
| 24 | `GET /v1/accounts/me` | 200 | 22 | `qa-adbaf227-f4d1-42c1-b140-15af86f81ba4` |
| 25 | `GET /v1/accounts/me` | 200 | 29 | `qa-01ef849c-4d93-4b19-94a3-45c45064d711` |
| 26 | `GET /v1/accounts/me` | 200 | 12 | `qa-3cc085f2-1c11-44d9-8971-9a8bdd2ab61a` |
| 27 | `GET /v1/accounts/me` | 200 | 12 | `qa-562a4c2a-cf49-430f-ad9b-61eb61731ce6` |
| 28 | `GET /v1/accounts/me` | 200 | 20 | `qa-d828320a-8782-45a1-951f-cea732a0f87e` |
| 29 | `GET /v1/accounts/me` | 200 | 9 | `qa-b5d61318-03d4-4d5a-a1e9-e883480df2c2` |
| 30 | `GET /v1/accounts/me` | 200 | 11 | `qa-27cdb07f-0b1a-482b-ad59-ad96fa866cc1` |
| 31 | `GET /v1/accounts/me` | 200 | 7 | `qa-eb632aba-6733-4308-b1a5-20f45c635610` |
| 32 | `GET /v1/accounts/me` | 200 | 16 | `qa-39ab3e8a-911c-48d4-94be-7ff829f0a410` |
| 33 | `GET /v1/accounts/me` | 200 | 21 | `qa-3d25801c-e3d9-4291-abac-4ce066fa3490` |
| 34 | `GET /v1/accounts/me` | 200 | 12 | `qa-927e74f9-81d2-4cb4-9795-b5a94a808928` |
| 35 | `GET /v1/accounts/me` | 200 | 11 | `qa-bb2dfd5a-e635-4e47-a9bb-a70b17562655` |
| 36 | `GET /v1/accounts/me` | 200 | 22 | `qa-f7978bce-1196-4d98-88ff-d0df7b15890a` |
| 37 | `GET /v1/accounts/me` | 200 | 11 | `qa-04678654-399b-4d34-9249-ab227a66f26f` |
| 38 | `GET /v1/accounts/me` | 200 | 14 | `qa-35fa075e-413e-417f-be20-635cdd66bb44` |
| 39 | `GET /v1/accounts/me` | 200 | 16 | `qa-eedd9c71-9953-48a8-b9ac-c224db7faa3a` |
| 40 | `GET /v1/accounts/me` | 200 | 24 | `qa-ef264fde-a309-4aba-bc51-5332bfbaef5c` |
| 41 | `GET /v1/accounts/me` | 200 | 9 | `qa-9536ab85-f0b4-4d97-8ebf-e26817470d7f` |
| 42 | `GET /v1/accounts/me` | 200 | 15 | `qa-a8347bd5-dbda-49d7-a419-6d87676388ef` |
| 43 | `GET /v1/accounts/me` | 200 | 19 | `qa-bac260f4-481c-47d9-a1f9-8c2f45c0bcc7` |
| 44 | `GET /v1/accounts/me` | 200 | 16 | `qa-bc1282cf-5346-4445-85b1-accbc8b47766` |
| 45 | `GET /v1/accounts/me` | 200 | 15 | `qa-64be3349-55a6-4f71-bf7d-6aac28c44ced` |
| 46 | `GET /v1/accounts/me` | 200 | 11 | `qa-0b64d695-f3f7-43cf-9a8b-f8f5221576b7` |
| 47 | `GET /v1/accounts/me` | 200 | 15 | `qa-90f71794-f787-4080-9502-fac16e5239e6` |
| 48 | `GET /v1/accounts/me` | 200 | 6 | `qa-d210cfa6-8008-48a1-be99-a7c2500f29cc` |
| 49 | `GET /v1/accounts/me` | 200 | 12 | `qa-11c10b39-a3d1-4546-b93e-dcec378952f5` |
| 50 | `GET /v1/accounts/me` | 200 | 12 | `qa-8a18eeef-bbc6-4d46-886c-1ce4090fc711` |
| 51 | `GET /v1/accounts/me` | 200 | 7 | `qa-b59d73f2-e6cb-4ff3-a601-ee2b1c72a27d` |
| 52 | `GET /v1/accounts/me` | 200 | 12 | `qa-9dce22ff-750f-4ac0-877d-df4acf0ffe5e` |
| 53 | `GET /v1/accounts/me` | 200 | 7 | `qa-2548554a-33b7-4298-9f34-fc327bcc5789` |
| 54 | `GET /v1/accounts/me` | 200 | 9 | `qa-a3bfe883-4109-4e42-9945-c155da2510fe` |
| 55 | `GET /v1/accounts/me` | 200 | 16 | `qa-7fd8dea4-c0d0-4616-ae99-b10e5642d7d9` |
| 56 | `GET /v1/accounts/me` | 200 | 12 | `qa-21e54e5a-9fcd-4fc7-9f03-f586c2849e15` |
| 57 | `GET /v1/accounts/me` | 200 | 19 | `qa-652325a8-ef1d-47ab-b3e7-02c578ed3f84` |
| 58 | `GET /v1/accounts/me` | 200 | 14 | `qa-49e5ff83-a0ae-4547-9480-7b390c0ae120` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-be9e5781-a232-42fd-bac5-61d42979e78b` |
| 60 | `GET /v1/accounts/me` | 200 | 8 | `qa-ef83af90-6c84-4778-a8e6-62f4c853109c` |
| 61 | `GET /v1/accounts/me` | 200 | 7 | `qa-c93f7d00-a36b-47d4-83c9-12ef7a735acb` |
| 62 | `GET /v1/accounts/me` | 200 | 10 | `qa-3b55fe6e-facd-48df-b6e8-69d1246b0a45` |
| 63 | `GET /v1/accounts/me` | 200 | 9 | `qa-32e18126-a78c-4a44-8836-456cc12a963a` |
| 64 | `GET /v1/accounts/me` | 429 | 10 | `qa-52f45c93-7c73-448f-8b85-5aea92da3e2a` |
| 65 | `POST /v1/auth/token` | 429 | 6 | `qa-03869da9-f689-41b8-a062-920cf662d482` |
| 66 | `POST /v1/accounts` | 429 | 8 | `qa-9e2bbe4e-bb98-4eaf-a2cf-505152ef9913` |
| 67 | `GET /v1/accounts/me` | 429 | 9 | `qa-74663561-3fba-4f24-9d0f-b74090a887a8` |
| 68 | `PATCH /v1/accounts/me` | 429 | 6 | `qa-8737d14d-259c-4d4d-9ba0-59abe7022ef7` |
| 69 | `DELETE /v1/accounts/me` | 429 | 7 | `qa-8ebaca9a-beaa-4caf-a6d8-27b8f03a09ec` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 4 | `qa-8efa1cc3-0bd5-4f74-9646-c702bc406026` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-93cca68a-b0ee-4634-9717-086009b770ee` |
| 72 | `GET /v1/conversations` | 429 | 3 | `qa-4f9e77df-cab0-490d-af7e-5b801aae2792` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-24461477-5db6-4929-99ef-09b3be13d09c` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-a01189b1-9468-4c65-a54d-b8e9b103e907` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-2ebae176-78b4-4bdb-bc49-c03fbfedd3ab` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-04134cba-9d29-439a-b957-ce26d4b32141` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-443fc1aa-d601-463b-b6da-78844089a6a4` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-c6bfbf6a-f2da-4ada-ab29-8dac8a40f66e` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-0ba6a5e4-6d9b-4feb-85b7-9011f34b8879` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-1807671b-3a6f-4741-acee-ade762ce8fc7` |
| 81 | `GET /v1/admin/stats` | 429 | 3 | `qa-bc0be30d-4fff-48a3-aa0b-beeb044b19b0` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-6e365c03-f269-4668-a047-bd34892dbc52` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-0665179c-c7a4-42a0-b50d-b183df7762c2` |
| 84 | `GET /v1/accounts/me` | 429 | 4 | `qa-ecf98f1a-75cd-4427-bde5-33910c84efdb` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-eb700772-501e-4608-8a51-6b830b7e0283` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-39164a56-598f-4c52-8f0d-26881886cde2` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-97c7b23a-7ede-474d-8872-823ba146d886` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-98e266c3-4216-4336-bebc-d9aebab7df33` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-4812e882-f003-4e8c-a84b-36d06af5b8e2` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-65968fad-3068-4dbd-8f4e-95bdd755cf3f` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-66cf3eca-f9d8-4227-9a60-1f02aaa64330` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-c4170b17-7947-4a74-be9c-dd76aaa10df3` |
| 93 | `GET /v1/accounts/me` | 429 | 3 | `qa-c9b9fa99-c492-4ce4-91d7-4bb3709ad6f9` |
| 94 | `GET /v1/accounts/me` | 429 | 3 | `qa-7ba17903-eb12-43d1-b5f2-abef24fec187` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-a867f99c-381f-4cba-88de-2bf47fe674a0` |
| 96 | `GET /v1/accounts/me` | 429 | 4 | `qa-b2aa3781-ec2b-4b01-a777-7eeacda1378b` |
| 97 | `GET /v1/accounts/me` | 429 | 4 | `qa-5e88960a-22da-4145-b67d-1f0ece6fcde1` |
| 98 | `GET /v1/accounts/me` | 200 | 8 | `qa-55ca36da-ddea-4d95-8ab0-9372717608a3` |
| 99 | `POST /v1/auth/token` | 200 | 8 | `qa-ba7ea50e-9999-4b2b-bd27-1e032a99e0a9` |
| 100 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-b55f9c6c-fa9e-48df-8f70-7f89db1ed9ff` |
| 101 | `POST /v1/auth/token` | 401 | 3 | `qa-2db8cbc8-ae0c-4a24-86d8-5799ad26e425` |
| 102 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-322d2abd-b3f8-4168-ae23-60c590002ff0` |
| 103 | `POST /v1/auth/token` | 401 | 3 | `qa-dfaaf656-796c-456f-b00a-8748100e7805` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6981b113-0007-4e41-b7c0-0fa50dc3d64e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6981b113-0007-4e41-b7c0-0fa50dc3d64e
Content-Type: application/json

--- request body ---
{"handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-6981b113-0007-4e41-b7c0-0fa50dc3d64e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 9
Location: /v1/accounts/qa-6d90bc58d69b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d9eacbba-32da-4188-8bbd-8a11f0b447c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9eacbba-32da-4188-8bbd-8a11f0b447c4
Content-Type: application/json

--- request body ---
{"handle":"qa-2092e5cff308","displayName":"QA 2092e5cff308","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9eacbba-32da-4188-8bbd-8a11f0b447c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 9
Location: /v1/accounts/qa-2092e5cff308
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a15d631d-46a0-47a7-a5c7-5ae766b6e9e7","handle":"qa-2092e5cff308","displayName":"QA 2092e5cff308","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.883442540Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-389e9d88-13bb-4eb7-a3ec-efcad8863d0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-389e9d88-13bb-4eb7-a3ec-efcad8863d0e
Content-Type: application/json

--- request body ---
{"handle":"qa-6d90bc58d69b","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-389e9d88-13bb-4eb7-a3ec-efcad8863d0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_effb074a-e632-4969-87dc-06e694782e82"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7d42fdbe-9600-4c11-93e1-9a1d524a77c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d42fdbe-9600-4c11-93e1-9a1d524a77c2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2092e5cff308","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d42fdbe-9600-4c11-93e1-9a1d524a77c2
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
Location: /v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2a63551b-6354-496a-9196-1d49b6a715d8","subject":"Error contract","status":"open","region":"eu","participants":["qa-6d90bc58d69b","qa-2092e5cff308"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.951378441Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-a90dcfb6-7a70-4107-a9c0-657c25ca60da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90dcfb6-7a70-4107-a9c0-657c25ca60da
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-a90dcfb6-7a70-4107-a9c0-657c25ca60da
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-19eb1f6e-ed4f-4e8d-a015-3ea2094a3c20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19eb1f6e-ed4f-4e8d-a015-3ea2094a3c20
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-19eb1f6e-ed4f-4e8d-a015-3ea2094a3c20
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-024848b5-ea7e-4b6f-b87a-0b0cf45aaa25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-024848b5-ea7e-4b6f-b87a-0b0cf45aaa25
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-024848b5-ea7e-4b6f-b87a-0b0cf45aaa25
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-e005e5fe-5b38-4a22-8eb2-12eb0eba9fa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e005e5fe-5b38-4a22-8eb2-12eb0eba9fa6
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e005e5fe-5b38-4a22-8eb2-12eb0eba9fa6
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6f60bcc-2b46-4c3c-aa8b-776518d58c6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6f60bcc-2b46-4c3c-aa8b-776518d58c6b
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6f60bcc-2b46-4c3c-aa8b-776518d58c6b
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-16f6e1a3-4bee-41c9-becf-265c22cc8713

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16f6e1a3-4bee-41c9-becf-265c22cc8713
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-16f6e1a3-4bee-41c9-becf-265c22cc8713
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-9bd1407f-4d0f-4dc3-b0ac-dc5f92544bf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bd1407f-4d0f-4dc3-b0ac-dc5f92544bf5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bd1407f-4d0f-4dc3-b0ac-dc5f92544bf5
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-252b3e18-7836-47c9-98b3-b2502d44e4b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-252b3e18-7836-47c9-98b3-b2502d44e4b8
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-252b3e18-7836-47c9-98b3-b2502d44e4b8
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe67761b-9b24-4f87-ad00-adedf28cf80c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe67761b-9b24-4f87-ad00-adedf28cf80c
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe67761b-9b24-4f87-ad00-adedf28cf80c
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-2acc4e8e-d213-45cb-9f92-916f74ced71e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2acc4e8e-d213-45cb-9f92-916f74ced71e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2acc4e8e-d213-45cb-9f92-916f74ced71e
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc898184-bce3-497c-9111-afc77844d54c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc898184-bce3-497c-9111-afc77844d54c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc898184-bce3-497c-9111-afc77844d54c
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-352f8f89-0139-4ac2-a890-0a481baea81d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-352f8f89-0139-4ac2-a890-0a481baea81d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-352f8f89-0139-4ac2-a890-0a481baea81d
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-19ec3874-d4fa-41b5-bb4e-768c81af40b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19ec3874-d4fa-41b5-bb4e-768c81af40b5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-19ec3874-d4fa-41b5-bb4e-768c81af40b5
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a0e1672-9d2a-4fed-986c-f0d66afbb0b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a0e1672-9d2a-4fed-986c-f0d66afbb0b5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a0e1672-9d2a-4fed-986c-f0d66afbb0b5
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f0ec144-6b6e-4519-818c-466c79186a6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f0ec144-6b6e-4519-818c-466c79186a6c
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f0ec144-6b6e-4519-818c-466c79186a6c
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-5db8f1b7-ab0f-4cff-8352-6228c812282a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5db8f1b7-ab0f-4cff-8352-6228c812282a
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5db8f1b7-ab0f-4cff-8352-6228c812282a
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-410117f1-ce09-4dfe-bba5-b830724b573a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-410117f1-ce09-4dfe-bba5-b830724b573a
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-410117f1-ce09-4dfe-bba5-b830724b573a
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-b14f4328-0752-46b1-8a07-06f913dff895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b14f4328-0752-46b1-8a07-06f913dff895
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b14f4328-0752-46b1-8a07-06f913dff895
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-789c370e-bf12-4975-b6a3-08b86023e717

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-789c370e-bf12-4975-b6a3-08b86023e717
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-789c370e-bf12-4975-b6a3-08b86023e717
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-adbaf227-f4d1-42c1-b140-15af86f81ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adbaf227-f4d1-42c1-b140-15af86f81ba4
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-adbaf227-f4d1-42c1-b140-15af86f81ba4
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-01ef849c-4d93-4b19-94a3-45c45064d711

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01ef849c-4d93-4b19-94a3-45c45064d711
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-01ef849c-4d93-4b19-94a3-45c45064d711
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-3cc085f2-1c11-44d9-8971-9a8bdd2ab61a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cc085f2-1c11-44d9-8971-9a8bdd2ab61a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cc085f2-1c11-44d9-8971-9a8bdd2ab61a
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-562a4c2a-cf49-430f-ad9b-61eb61731ce6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-562a4c2a-cf49-430f-ad9b-61eb61731ce6
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-562a4c2a-cf49-430f-ad9b-61eb61731ce6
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-d828320a-8782-45a1-951f-cea732a0f87e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d828320a-8782-45a1-951f-cea732a0f87e
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d828320a-8782-45a1-951f-cea732a0f87e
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-b5d61318-03d4-4d5a-a1e9-e883480df2c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5d61318-03d4-4d5a-a1e9-e883480df2c2
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5d61318-03d4-4d5a-a1e9-e883480df2c2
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-27cdb07f-0b1a-482b-ad59-ad96fa866cc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27cdb07f-0b1a-482b-ad59-ad96fa866cc1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-27cdb07f-0b1a-482b-ad59-ad96fa866cc1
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-eb632aba-6733-4308-b1a5-20f45c635610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb632aba-6733-4308-b1a5-20f45c635610
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb632aba-6733-4308-b1a5-20f45c635610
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-39ab3e8a-911c-48d4-94be-7ff829f0a410

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39ab3e8a-911c-48d4-94be-7ff829f0a410
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-39ab3e8a-911c-48d4-94be-7ff829f0a410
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-3d25801c-e3d9-4291-abac-4ce066fa3490

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d25801c-e3d9-4291-abac-4ce066fa3490
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d25801c-e3d9-4291-abac-4ce066fa3490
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-927e74f9-81d2-4cb4-9795-b5a94a808928

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-927e74f9-81d2-4cb4-9795-b5a94a808928
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-927e74f9-81d2-4cb4-9795-b5a94a808928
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb2dfd5a-e635-4e47-a9bb-a70b17562655

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb2dfd5a-e635-4e47-a9bb-a70b17562655
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb2dfd5a-e635-4e47-a9bb-a70b17562655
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-f7978bce-1196-4d98-88ff-d0df7b15890a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7978bce-1196-4d98-88ff-d0df7b15890a
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7978bce-1196-4d98-88ff-d0df7b15890a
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-04678654-399b-4d34-9249-ab227a66f26f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04678654-399b-4d34-9249-ab227a66f26f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-04678654-399b-4d34-9249-ab227a66f26f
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-35fa075e-413e-417f-be20-635cdd66bb44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35fa075e-413e-417f-be20-635cdd66bb44
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-35fa075e-413e-417f-be20-635cdd66bb44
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-eedd9c71-9953-48a8-b9ac-c224db7faa3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eedd9c71-9953-48a8-b9ac-c224db7faa3a
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-eedd9c71-9953-48a8-b9ac-c224db7faa3a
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef264fde-a309-4aba-bc51-5332bfbaef5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef264fde-a309-4aba-bc51-5332bfbaef5c
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef264fde-a309-4aba-bc51-5332bfbaef5c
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-9536ab85-f0b4-4d97-8ebf-e26817470d7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9536ab85-f0b4-4d97-8ebf-e26817470d7f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9536ab85-f0b4-4d97-8ebf-e26817470d7f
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8347bd5-dbda-49d7-a419-6d87676388ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8347bd5-dbda-49d7-a419-6d87676388ef
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8347bd5-dbda-49d7-a419-6d87676388ef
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-bac260f4-481c-47d9-a1f9-8c2f45c0bcc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bac260f4-481c-47d9-a1f9-8c2f45c0bcc7
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bac260f4-481c-47d9-a1f9-8c2f45c0bcc7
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc1282cf-5346-4445-85b1-accbc8b47766

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc1282cf-5346-4445-85b1-accbc8b47766
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc1282cf-5346-4445-85b1-accbc8b47766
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-64be3349-55a6-4f71-bf7d-6aac28c44ced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64be3349-55a6-4f71-bf7d-6aac28c44ced
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-64be3349-55a6-4f71-bf7d-6aac28c44ced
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b64d695-f3f7-43cf-9a8b-f8f5221576b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b64d695-f3f7-43cf-9a8b-f8f5221576b7
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b64d695-f3f7-43cf-9a8b-f8f5221576b7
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-90f71794-f787-4080-9502-fac16e5239e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90f71794-f787-4080-9502-fac16e5239e6
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-90f71794-f787-4080-9502-fac16e5239e6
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-d210cfa6-8008-48a1-be99-a7c2500f29cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d210cfa6-8008-48a1-be99-a7c2500f29cc
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d210cfa6-8008-48a1-be99-a7c2500f29cc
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-11c10b39-a3d1-4546-b93e-dcec378952f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11c10b39-a3d1-4546-b93e-dcec378952f5
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-11c10b39-a3d1-4546-b93e-dcec378952f5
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a18eeef-bbc6-4d46-886c-1ce4090fc711

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a18eeef-bbc6-4d46-886c-1ce4090fc711
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a18eeef-bbc6-4d46-886c-1ce4090fc711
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-b59d73f2-e6cb-4ff3-a601-ee2b1c72a27d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b59d73f2-e6cb-4ff3-a601-ee2b1c72a27d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b59d73f2-e6cb-4ff3-a601-ee2b1c72a27d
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-9dce22ff-750f-4ac0-877d-df4acf0ffe5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dce22ff-750f-4ac0-877d-df4acf0ffe5e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9dce22ff-750f-4ac0-877d-df4acf0ffe5e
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-2548554a-33b7-4298-9f34-fc327bcc5789

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2548554a-33b7-4298-9f34-fc327bcc5789
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2548554a-33b7-4298-9f34-fc327bcc5789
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-a3bfe883-4109-4e42-9945-c155da2510fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3bfe883-4109-4e42-9945-c155da2510fe
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3bfe883-4109-4e42-9945-c155da2510fe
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-7fd8dea4-c0d0-4616-ae99-b10e5642d7d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fd8dea4-c0d0-4616-ae99-b10e5642d7d9
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fd8dea4-c0d0-4616-ae99-b10e5642d7d9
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-21e54e5a-9fcd-4fc7-9f03-f586c2849e15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21e54e5a-9fcd-4fc7-9f03-f586c2849e15
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-21e54e5a-9fcd-4fc7-9f03-f586c2849e15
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-652325a8-ef1d-47ab-b3e7-02c578ed3f84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-652325a8-ef1d-47ab-b3e7-02c578ed3f84
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-652325a8-ef1d-47ab-b3e7-02c578ed3f84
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-49e5ff83-a0ae-4547-9480-7b390c0ae120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49e5ff83-a0ae-4547-9480-7b390c0ae120
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-49e5ff83-a0ae-4547-9480-7b390c0ae120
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-be9e5781-a232-42fd-bac5-61d42979e78b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be9e5781-a232-42fd-bac5-61d42979e78b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-be9e5781-a232-42fd-bac5-61d42979e78b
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef83af90-6c84-4778-a8e6-62f4c853109c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef83af90-6c84-4778-a8e6-62f4c853109c
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef83af90-6c84-4778-a8e6-62f4c853109c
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-c93f7d00-a36b-47d4-83c9-12ef7a735acb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c93f7d00-a36b-47d4-83c9-12ef7a735acb
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c93f7d00-a36b-47d4-83c9-12ef7a735acb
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b55fe6e-facd-48df-b6e8-69d1246b0a45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b55fe6e-facd-48df-b6e8-69d1246b0a45
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b55fe6e-facd-48df-b6e8-69d1246b0a45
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-32e18126-a78c-4a44-8836-456cc12a963a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32e18126-a78c-4a44-8836-456cc12a963a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-32e18126-a78c-4a44-8836-456cc12a963a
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-52f45c93-7c73-448f-8b85-5aea92da3e2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52f45c93-7c73-448f-8b85-5aea92da3e2a
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52f45c93-7c73-448f-8b85-5aea92da3e2a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-52f45c93-7c73-448f-8b85-5aea92da3e2a"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-03869da9-f689-41b8-a062-920cf662d482

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03869da9-f689-41b8-a062-920cf662d482
Content-Type: application/json

--- request body ---
{"handle":"qa-6d90bc58d69b","password":"****"}

--- response: 429 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03869da9-f689-41b8-a062-920cf662d482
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-03869da9-f689-41b8-a062-920cf662d482"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-9e2bbe4e-bb98-4eaf-a2cf-505152ef9913

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e2bbe4e-bb98-4eaf-a2cf-505152ef9913
Content-Type: application/json

--- request body ---
{"handle":"qa-940ae78b4be6","displayName":"QA 940ae78b4be6","password":"****","region":"eu"}

--- response: 429 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e2bbe4e-bb98-4eaf-a2cf-505152ef9913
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-9e2bbe4e-bb98-4eaf-a2cf-505152ef9913"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-74663561-3fba-4f24-9d0f-b74090a887a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74663561-3fba-4f24-9d0f-b74090a887a8
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74663561-3fba-4f24-9d0f-b74090a887a8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-74663561-3fba-4f24-9d0f-b74090a887a8"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-8737d14d-259c-4d4d-9ba0-59abe7022ef7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8737d14d-259c-4d4d-9ba0-59abe7022ef7
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8737d14d-259c-4d4d-9ba0-59abe7022ef7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8737d14d-259c-4d4d-9ba0-59abe7022ef7"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ebaca9a-beaa-4caf-a6d8-27b8f03a09ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ebaca9a-beaa-4caf-a6d8-27b8f03a09ec
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ebaca9a-beaa-4caf-a6d8-27b8f03a09ec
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8ebaca9a-beaa-4caf-a6d8-27b8f03a09ec"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-6d90bc58d69b
correlation: qa-8efa1cc3-0bd5-4f74-9646-c702bc406026

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8efa1cc3-0bd5-4f74-9646-c702bc406026
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8efa1cc3-0bd5-4f74-9646-c702bc406026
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-6d90bc58d69b","correlationId":"qa-8efa1cc3-0bd5-4f74-9646-c702bc406026"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-93cca68a-b0ee-4634-9717-086009b770ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93cca68a-b0ee-4634-9717-086009b770ee
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6d90bc58d69b","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93cca68a-b0ee-4634-9717-086009b770ee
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-93cca68a-b0ee-4634-9717-086009b770ee"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-4f9e77df-cab0-490d-af7e-5b801aae2792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f9e77df-cab0-490d-af7e-5b801aae2792
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f9e77df-cab0-490d-af7e-5b801aae2792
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-4f9e77df-cab0-490d-af7e-5b801aae2792"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8
correlation: qa-24461477-5db6-4929-99ef-09b3be13d09c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24461477-5db6-4929-99ef-09b3be13d09c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24461477-5db6-4929-99ef-09b3be13d09c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8","correlationId":"qa-24461477-5db6-4929-99ef-09b3be13d09c"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8/messages
correlation: qa-a01189b1-9468-4c65-a54d-b8e9b103e907

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a01189b1-9468-4c65-a54d-b8e9b103e907
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a01189b1-9468-4c65-a54d-b8e9b103e907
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8/messages","correlationId":"qa-a01189b1-9468-4c65-a54d-b8e9b103e907"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8/messages
correlation: qa-2ebae176-78b4-4bdb-bc49-c03fbfedd3ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ebae176-78b4-4bdb-bc49-c03fbfedd3ab
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ebae176-78b4-4bdb-bc49-c03fbfedd3ab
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8/messages","correlationId":"qa-2ebae176-78b4-4bdb-bc49-c03fbfedd3ab"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8/read
correlation: qa-04134cba-9d29-439a-b957-ce26d4b32141

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04134cba-9d29-439a-b957-ce26d4b32141
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04134cba-9d29-439a-b957-ce26d4b32141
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8/read","correlationId":"qa-04134cba-9d29-439a-b957-ce26d4b32141"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8/close
correlation: qa-443fc1aa-d601-463b-b6da-78844089a6a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-443fc1aa-d601-463b-b6da-78844089a6a4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-443fc1aa-d601-463b-b6da-78844089a6a4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_2a63551b-6354-496a-9196-1d49b6a715d8/close","correlationId":"qa-443fc1aa-d601-463b-b6da-78844089a6a4"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-c6bfbf6a-f2da-4ada-ab29-8dac8a40f66e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6bfbf6a-f2da-4ada-ab29-8dac8a40f66e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6bfbf6a-f2da-4ada-ab29-8dac8a40f66e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-c6bfbf6a-f2da-4ada-ab29-8dac8a40f66e"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-0ba6a5e4-6d9b-4feb-85b7-9011f34b8879

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ba6a5e4-6d9b-4feb-85b7-9011f34b8879
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ba6a5e4-6d9b-4feb-85b7-9011f34b8879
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-0ba6a5e4-6d9b-4feb-85b7-9011f34b8879"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1807671b-3a6f-4741-acee-ade762ce8fc7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-dba05e7ec2754ba3b00a4e9cb4a7bb84
X-Correlation-Id: qa-1807671b-3a6f-4741-acee-ade762ce8fc7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1807671b-3a6f-4741-acee-ade762ce8fc7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-1807671b-3a6f-4741-acee-ade762ce8fc7"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-bc0be30d-4fff-48a3-aa0b-beeb044b19b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc0be30d-4fff-48a3-aa0b-beeb044b19b0
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc0be30d-4fff-48a3-aa0b-beeb044b19b0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-bc0be30d-4fff-48a3-aa0b-beeb044b19b0"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e365c03-f269-4668-a047-bd34892dbc52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e365c03-f269-4668-a047-bd34892dbc52
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e365c03-f269-4668-a047-bd34892dbc52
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6e365c03-f269-4668-a047-bd34892dbc52"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-0665179c-c7a4-42a0-b50d-b183df7762c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0665179c-c7a4-42a0-b50d-b183df7762c2
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0665179c-c7a4-42a0-b50d-b183df7762c2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0665179c-c7a4-42a0-b50d-b183df7762c2"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-ecf98f1a-75cd-4427-bde5-33910c84efdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecf98f1a-75cd-4427-bde5-33910c84efdb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ecf98f1a-75cd-4427-bde5-33910c84efdb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ecf98f1a-75cd-4427-bde5-33910c84efdb"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-eb700772-501e-4608-8a51-6b830b7e0283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb700772-501e-4608-8a51-6b830b7e0283
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb700772-501e-4608-8a51-6b830b7e0283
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-eb700772-501e-4608-8a51-6b830b7e0283"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-39164a56-598f-4c52-8f0d-26881886cde2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39164a56-598f-4c52-8f0d-26881886cde2
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39164a56-598f-4c52-8f0d-26881886cde2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-39164a56-598f-4c52-8f0d-26881886cde2"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-97c7b23a-7ede-474d-8872-823ba146d886

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c7b23a-7ede-474d-8872-823ba146d886
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97c7b23a-7ede-474d-8872-823ba146d886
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-97c7b23a-7ede-474d-8872-823ba146d886"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-98e266c3-4216-4336-bebc-d9aebab7df33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98e266c3-4216-4336-bebc-d9aebab7df33
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-98e266c3-4216-4336-bebc-d9aebab7df33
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-98e266c3-4216-4336-bebc-d9aebab7df33"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-4812e882-f003-4e8c-a84b-36d06af5b8e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4812e882-f003-4e8c-a84b-36d06af5b8e2
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4812e882-f003-4e8c-a84b-36d06af5b8e2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4812e882-f003-4e8c-a84b-36d06af5b8e2"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-65968fad-3068-4dbd-8f4e-95bdd755cf3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65968fad-3068-4dbd-8f4e-95bdd755cf3f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65968fad-3068-4dbd-8f4e-95bdd755cf3f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-65968fad-3068-4dbd-8f4e-95bdd755cf3f"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-66cf3eca-f9d8-4227-9a60-1f02aaa64330

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66cf3eca-f9d8-4227-9a60-1f02aaa64330
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66cf3eca-f9d8-4227-9a60-1f02aaa64330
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-66cf3eca-f9d8-4227-9a60-1f02aaa64330"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-c4170b17-7947-4a74-be9c-dd76aaa10df3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4170b17-7947-4a74-be9c-dd76aaa10df3
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4170b17-7947-4a74-be9c-dd76aaa10df3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c4170b17-7947-4a74-be9c-dd76aaa10df3"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9b9fa99-c492-4ce4-91d7-4bb3709ad6f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9b9fa99-c492-4ce4-91d7-4bb3709ad6f9
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9b9fa99-c492-4ce4-91d7-4bb3709ad6f9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c9b9fa99-c492-4ce4-91d7-4bb3709ad6f9"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-7ba17903-eb12-43d1-b5f2-abef24fec187

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ba17903-eb12-43d1-b5f2-abef24fec187
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ba17903-eb12-43d1-b5f2-abef24fec187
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7ba17903-eb12-43d1-b5f2-abef24fec187"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-a867f99c-381f-4cba-88de-2bf47fe674a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a867f99c-381f-4cba-88de-2bf47fe674a0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a867f99c-381f-4cba-88de-2bf47fe674a0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a867f99c-381f-4cba-88de-2bf47fe674a0"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2aa3781-ec2b-4b01-a777-7eeacda1378b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2aa3781-ec2b-4b01-a777-7eeacda1378b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2aa3781-ec2b-4b01-a777-7eeacda1378b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b2aa3781-ec2b-4b01-a777-7eeacda1378b"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-5e88960a-22da-4145-b67d-1f0ece6fcde1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e88960a-22da-4145-b67d-1f0ece6fcde1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e88960a-22da-4145-b67d-1f0ece6fcde1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5e88960a-22da-4145-b67d-1f0ece6fcde1"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-55ca36da-ddea-4d95-8ab0-9372717608a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55ca36da-ddea-4d95-8ab0-9372717608a3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-55ca36da-ddea-4d95-8ab0-9372717608a3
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

{"id":"acc_effb074a-e632-4969-87dc-06e694782e82","handle":"qa-6d90bc58d69b","displayName":"QA 6d90bc58d69b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.861044235Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-ba7ea50e-9999-4b2b-bd27-1e032a99e0a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba7ea50e-9999-4b2b-bd27-1e032a99e0a9
Content-Type: application/json

--- request body ---
{"handle":"qa-2092e5cff308","password":"****"}

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba7ea50e-9999-4b2b-bd27-1e032a99e0a9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a15d631d-46a0-47a7-a5c7-5ae766b6e9e7"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b55f9c6c-fa9e-48df-8f70-7f89db1ed9ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b55f9c6c-fa9e-48df-8f70-7f89db1ed9ff
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b55f9c6c-fa9e-48df-8f70-7f89db1ed9ff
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
correlation: qa-2db8cbc8-ae0c-4a24-86d8-5799ad26e425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2db8cbc8-ae0c-4a24-86d8-5799ad26e425
Content-Type: application/json

--- request body ---
{"handle":"qa-2092e5cff308","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2db8cbc8-ae0c-4a24-86d8-5799ad26e425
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2db8cbc8-ae0c-4a24-86d8-5799ad26e425"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-322d2abd-b3f8-4168-ae23-60c590002ff0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-322d2abd-b3f8-4168-ae23-60c590002ff0
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-322d2abd-b3f8-4168-ae23-60c590002ff0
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
correlation: qa-dfaaf656-796c-456f-b00a-8748100e7805

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfaaf656-796c-456f-b00a-8748100e7805
Content-Type: application/json

--- request body ---
{"handle":"qa-6d90bc58d69b","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfaaf656-796c-456f-b00a-8748100e7805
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfaaf656-796c-456f-b00a-8748100e7805"}
```
