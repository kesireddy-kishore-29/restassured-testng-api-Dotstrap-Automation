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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-3b252965-6cc7-4ff8-a795-1695979de581` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-e9de0346-64f0-4900-b8ee-c567dd632cbc` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-9a220ad0-c1ac-4040-8400-92ae0d4a4f7a` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-00cdf5e6-9d8a-4314-b984-143645ea5c70` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-55dbb5d5-749e-4e09-9b8b-dab921019d9b` |
| 6 | `GET /v1/accounts/me` | 200 | 39 | `qa-5c51649e-01d7-4428-a6b7-0588d5a20c0c` |
| 7 | `GET /v1/accounts/me` | 200 | 22 | `qa-92759a37-b30d-4a99-8438-edbf4c353bba` |
| 8 | `GET /v1/accounts/me` | 200 | 13 | `qa-47b88966-afeb-4401-a1e6-42550331ee74` |
| 9 | `GET /v1/accounts/me` | 200 | 17 | `qa-084e008f-d6aa-4d89-8cbb-1011721fb341` |
| 10 | `GET /v1/accounts/me` | 200 | 7 | `qa-38809fc8-0b87-458d-8469-a84dbfe4eaa6` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-ef920ce2-6889-4975-86f6-8b1fa0c79cab` |
| 12 | `GET /v1/accounts/me` | 200 | 7 | `qa-23a993de-3b2f-44e5-8a86-8f7ddf367da8` |
| 13 | `GET /v1/accounts/me` | 200 | 13 | `qa-48b8cca5-1001-4ea0-bb31-d499ae53d3d0` |
| 14 | `GET /v1/accounts/me` | 200 | 25 | `qa-3e9143b8-c5ca-4de0-a92e-8160ac8dbe17` |
| 15 | `GET /v1/accounts/me` | 200 | 25 | `qa-33781851-082d-4509-88d8-3e4e2d531074` |
| 16 | `GET /v1/accounts/me` | 200 | 16 | `qa-7f341f95-9239-4006-be9e-6c0d3e5b82ca` |
| 17 | `GET /v1/accounts/me` | 200 | 10 | `qa-5a1b3998-f481-457d-88ed-531b8a2e3315` |
| 18 | `GET /v1/accounts/me` | 200 | 29 | `qa-fcab0662-e648-4430-85d4-f4efc30980fd` |
| 19 | `GET /v1/accounts/me` | 200 | 12 | `qa-a1bdab14-3195-46ef-a376-fc37bdba5c8d` |
| 20 | `GET /v1/accounts/me` | 200 | 17 | `qa-01630110-a2a4-46f7-8b6a-d558850d3499` |
| 21 | `GET /v1/accounts/me` | 200 | 25 | `qa-9eb07f77-6018-4acb-b946-9fd32e9eb351` |
| 22 | `GET /v1/accounts/me` | 200 | 8 | `qa-645c34f2-8f11-4002-97f7-d09886f5f7fc` |
| 23 | `GET /v1/accounts/me` | 200 | 14 | `qa-502cae91-db13-4085-9dbd-bcd90b417efc` |
| 24 | `GET /v1/accounts/me` | 200 | 17 | `qa-b9a6ef25-33f0-4b7a-b5ed-28b3d81e3169` |
| 25 | `GET /v1/accounts/me` | 200 | 7 | `qa-9cd79a40-5e92-4687-9af8-22c49622021f` |
| 26 | `GET /v1/accounts/me` | 200 | 21 | `qa-09bd0aa9-4b35-45ab-b94f-738c0cc875ae` |
| 27 | `GET /v1/accounts/me` | 200 | 14 | `qa-ceb1607b-afb1-4cd1-ba00-c2dc213e4b0f` |
| 28 | `GET /v1/accounts/me` | 200 | 8 | `qa-e82fe4bb-b3c4-4c49-9cb6-2b464414a064` |
| 29 | `GET /v1/accounts/me` | 200 | 3 | `qa-08f828aa-8e62-4d54-b601-bbede0085a6c` |
| 30 | `GET /v1/accounts/me` | 200 | 36 | `qa-0c05ff09-4215-43f4-8d44-a88deb44157a` |
| 31 | `GET /v1/accounts/me` | 200 | 36 | `qa-9844326f-d7a2-4378-a3e7-5a894e015c34` |
| 32 | `GET /v1/accounts/me` | 200 | 9 | `qa-655835d7-8ed4-42b8-8083-cd33aa94dbca` |
| 33 | `GET /v1/accounts/me` | 200 | 9 | `qa-10d82e4c-92bf-4375-acba-b25e59abd145` |
| 34 | `GET /v1/accounts/me` | 200 | 5 | `qa-a818315d-905e-4207-a23c-ac7f5bf1671c` |
| 35 | `GET /v1/accounts/me` | 200 | 8 | `qa-590fefc3-40a7-4bdd-b5e0-e4868d1e97fb` |
| 36 | `GET /v1/accounts/me` | 200 | 5 | `qa-1ed2adb9-4dca-4bef-a8e2-8aa6fc548bfc` |
| 37 | `GET /v1/accounts/me` | 200 | 5 | `qa-15056e11-2347-4213-a197-0daae7e16c08` |
| 38 | `GET /v1/accounts/me` | 200 | 18 | `qa-140a695c-4d62-4654-9ff4-15dae29a79b2` |
| 39 | `GET /v1/accounts/me` | 200 | 5 | `qa-7eeee62c-e875-4d41-8316-616038d49c63` |
| 40 | `GET /v1/accounts/me` | 200 | 6 | `qa-90ebad95-b584-4556-9e19-86f9bda4f8b0` |
| 41 | `GET /v1/accounts/me` | 200 | 9 | `qa-33acb330-6329-4edf-b046-35403f2e7334` |
| 42 | `GET /v1/accounts/me` | 200 | 5 | `qa-407e75d9-f3ae-4e65-aaf5-34cfcff30312` |
| 43 | `GET /v1/accounts/me` | 200 | 12 | `qa-20b5833a-ee04-4352-89d8-54ee335fa340` |
| 44 | `GET /v1/accounts/me` | 200 | 9 | `qa-02b3e37b-a084-48f4-9cf1-717833c99390` |
| 45 | `GET /v1/accounts/me` | 200 | 12 | `qa-c420ac49-f1a6-4698-be5a-dfc2d6ac794b` |
| 46 | `GET /v1/accounts/me` | 200 | 9 | `qa-043c9c21-358b-45f6-b604-b8e481501015` |
| 47 | `GET /v1/accounts/me` | 200 | 10 | `qa-a2f35935-ae1d-4ed2-b322-f3fbdc1dcef9` |
| 48 | `GET /v1/accounts/me` | 200 | 2 | `qa-c13519e8-fa45-4c06-9b7e-a3210695b118` |
| 49 | `GET /v1/accounts/me` | 200 | 2 | `qa-0c8469ec-6d13-4c81-83db-d80cb2d9f9d0` |
| 50 | `GET /v1/accounts/me` | 200 | 3 | `qa-5dc20fa8-518a-4721-83d5-35a419ea20d7` |
| 51 | `GET /v1/accounts/me` | 200 | 2 | `qa-b033bfcb-bbfb-4509-bc39-4afb9596d543` |
| 52 | `GET /v1/accounts/me` | 200 | 3 | `qa-6e37b653-9976-4d1d-9a81-87f883b53c7f` |
| 53 | `GET /v1/accounts/me` | 200 | 3 | `qa-98ea46d7-a762-470f-8c83-08030dc7e77d` |
| 54 | `GET /v1/accounts/me` | 200 | 13 | `qa-6e1aa08a-7ea4-4935-a792-e8244b854439` |
| 55 | `GET /v1/accounts/me` | 200 | 10 | `qa-54e44829-0b69-40fc-8e42-88fbf606d8a1` |
| 56 | `GET /v1/accounts/me` | 200 | 9 | `qa-0f76e466-a8aa-417b-80c3-6f1b5467093b` |
| 57 | `GET /v1/accounts/me` | 200 | 5 | `qa-6f64d64c-5fe8-4c07-8580-0fe7d50d61f6` |
| 58 | `GET /v1/accounts/me` | 200 | 10 | `qa-940b9bf1-ff7d-442e-95ac-9de6c604435a` |
| 59 | `GET /v1/accounts/me` | 200 | 15 | `qa-632c75b2-ea2a-41e3-9ff0-201138b20cb3` |
| 60 | `GET /v1/accounts/me` | 200 | 12 | `qa-51c9222a-98b4-4207-9d66-554d62176b7b` |
| 61 | `GET /v1/accounts/me` | 200 | 10 | `qa-411d634f-3b64-4ff9-a81a-a73afc9d2aac` |
| 62 | `GET /v1/accounts/me` | 200 | 4 | `qa-6b08c385-6c91-499d-a91f-374393abe3a1` |
| 63 | `GET /v1/accounts/me` | 200 | 10 | `qa-1081ff61-6376-4e7a-8bde-f525175c981f` |
| 64 | `GET /v1/accounts/me` | 429 | 11 | `qa-f68f1337-8a01-47cc-bc52-5aaf983db7ee` |
| 65 | `POST /v1/auth/token` | 429 | 7 | `qa-9ded8a9c-10bd-4899-9372-6d69060bfded` |
| 66 | `POST /v1/accounts` | 429 | 6 | `qa-6f6829dd-4b17-4bc2-88bc-c58f4b3bda8d` |
| 67 | `GET /v1/accounts/me` | 429 | 10 | `qa-d1cc4030-74bd-42e5-958a-d30e1af9f36b` |
| 68 | `PATCH /v1/accounts/me` | 429 | 10 | `qa-ca434f3b-ac48-4eb3-b8c3-2ebd540022bf` |
| 69 | `DELETE /v1/accounts/me` | 429 | 2 | `qa-a401e278-56ca-43b6-917d-b97fce91de0b` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 4 | `qa-5eca524d-3232-487c-8da4-a77d62783549` |
| 71 | `POST /v1/conversations` | 429 | 6 | `qa-88334989-15ef-4b0e-8495-5f934e45cd45` |
| 72 | `GET /v1/conversations` | 429 | 5 | `qa-90026ea3-055a-4407-a9a5-a37f71c751d2` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-2199d32c-45d2-4f40-923a-2a9408597864` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 5 | `qa-0e1c270d-883e-4abc-9bb4-5450f9cab479` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 2 | `qa-5d786e1c-617d-43eb-bb09-da4f37a6fc47` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 3 | `qa-147cf5c0-554c-4360-9885-23bb051fa4d8` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 2 | `qa-ceefd533-03d5-41f6-b0f2-26722d22cc1f` |
| 78 | `GET /v1/credits/balance` | 429 | 2 | `qa-8c121648-df31-43a7-a841-d56298fc725f` |
| 79 | `GET /v1/credits/ledger` | 429 | 2 | `qa-d15032df-3d5a-4861-bfb8-4b0a11dddcd3` |
| 80 | `POST /v1/credits/purchases` | 429 | 2 | `qa-f80ae280-53a9-4d9b-b13c-e1209e04fa02` |
| 81 | `GET /v1/admin/stats` | 429 | 2 | `qa-4f473115-9b20-4c1e-bd65-9ec892f9136b` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-97e96e37-ddd9-4520-8bef-08ea0f610c1f` |
| 83 | `GET /v1/accounts/me` | 429 | 7 | `qa-129d0ae3-fd49-43a2-887d-dc27dc2c6a92` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-88486882-57cf-4c8a-b1c6-bbe0b82d54a0` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-2e436fcf-161e-45f0-a29d-4e3175c91e64` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-11cae9b4-b7da-4083-9bcb-fa0922b851a6` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-837b7074-e991-40e0-afba-e80d621248ce` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-dc545c08-241e-4a76-a7bf-04f69cb2a835` |
| 89 | `GET /v1/accounts/me` | 429 | 4 | `qa-446337a3-b473-448e-8327-f1b120f05b46` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-7aff15db-7e27-4dfb-ad90-26685de12415` |
| 91 | `GET /v1/accounts/me` | 429 | 4 | `qa-11e9c4bb-8b96-43e3-a52c-fbd3a72bf985` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-4e148ef1-4592-4c9f-98ad-e7e8b6f9ed4d` |
| 93 | `GET /v1/accounts/me` | 429 | 6 | `qa-fb20e2d0-bbab-46fb-b643-f42f3682b5fa` |
| 94 | `GET /v1/accounts/me` | 429 | 7 | `qa-788eb8d0-f0db-4fdc-85e7-aec64c74a3eb` |
| 95 | `GET /v1/accounts/me` | 429 | 5 | `qa-7bee15f7-29a4-4c37-ba8c-5e43c0cab7b7` |
| 96 | `GET /v1/accounts/me` | 429 | 5 | `qa-445648d8-42db-441e-ad10-de1e2b3c2091` |
| 97 | `GET /v1/accounts/me` | 429 | 5 | `qa-bd279b57-d873-4726-8003-7ab7eb61c023` |
| 98 | `GET /v1/accounts/me` | 200 | 6 | `qa-a570eed9-e368-48c9-9628-653e5ce2a71c` |
| 99 | `POST /v1/auth/token` | 200 | 7 | `qa-163f503e-3def-4157-9b2b-7c54e8ee6cbc` |
| 100 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-bf9e24e0-7ea1-452c-851d-a374cc864fd4` |
| 101 | `POST /v1/auth/token` | 401 | 4 | `qa-fa16afec-5692-44d4-945e-828b51cea587` |
| 102 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-3918c48d-1148-4b3a-98ed-b5b7e0ceac96` |
| 103 | `POST /v1/auth/token` | 401 | 2 | `qa-60150372-cff4-4bbd-a36f-6b1b3b8cae18` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3b252965-6cc7-4ff8-a795-1695979de581

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b252965-6cc7-4ff8-a795-1695979de581
Content-Type: application/json

--- request body ---
{"handle":"qa-216226d1a320","displayName":"QA 216226d1a320","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b252965-6cc7-4ff8-a795-1695979de581
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Location: /v1/accounts/qa-216226d1a320
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e9de0346-64f0-4900-b8ee-c567dd632cbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9de0346-64f0-4900-b8ee-c567dd632cbc
Content-Type: application/json

--- request body ---
{"handle":"qa-c57cef4f15e0","displayName":"QA c57cef4f15e0","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9de0346-64f0-4900-b8ee-c567dd632cbc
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
Location: /v1/accounts/qa-c57cef4f15e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_222d4de3-0578-406b-8f6b-97bb6485d23c","handle":"qa-c57cef4f15e0","displayName":"QA c57cef4f15e0","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.871672528Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9a220ad0-c1ac-4040-8400-92ae0d4a4f7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a220ad0-c1ac-4040-8400-92ae0d4a4f7a
Content-Type: application/json

--- request body ---
{"handle":"qa-216226d1a320","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a220ad0-c1ac-4040-8400-92ae0d4a4f7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e104eca-e198-4177-9d5a-8777823670a3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-00cdf5e6-9d8a-4314-b984-143645ea5c70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00cdf5e6-9d8a-4314-b984-143645ea5c70
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c57cef4f15e0","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-00cdf5e6-9d8a-4314-b984-143645ea5c70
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
Location: /v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5a4ae949-8a50-4464-9482-220c28765ae9","subject":"Error contract","status":"open","region":"eu","participants":["qa-216226d1a320","qa-c57cef4f15e0"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.940783539Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-55dbb5d5-749e-4e09-9b8b-dab921019d9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55dbb5d5-749e-4e09-9b8b-dab921019d9b
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-55dbb5d5-749e-4e09-9b8b-dab921019d9b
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c51649e-01d7-4428-a6b7-0588d5a20c0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c51649e-01d7-4428-a6b7-0588d5a20c0c
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c51649e-01d7-4428-a6b7-0588d5a20c0c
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-92759a37-b30d-4a99-8438-edbf4c353bba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92759a37-b30d-4a99-8438-edbf4c353bba
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-92759a37-b30d-4a99-8438-edbf4c353bba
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-47b88966-afeb-4401-a1e6-42550331ee74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47b88966-afeb-4401-a1e6-42550331ee74
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-47b88966-afeb-4401-a1e6-42550331ee74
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-084e008f-d6aa-4d89-8cbb-1011721fb341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-084e008f-d6aa-4d89-8cbb-1011721fb341
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-084e008f-d6aa-4d89-8cbb-1011721fb341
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-38809fc8-0b87-458d-8469-a84dbfe4eaa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38809fc8-0b87-458d-8469-a84dbfe4eaa6
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-38809fc8-0b87-458d-8469-a84dbfe4eaa6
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef920ce2-6889-4975-86f6-8b1fa0c79cab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef920ce2-6889-4975-86f6-8b1fa0c79cab
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef920ce2-6889-4975-86f6-8b1fa0c79cab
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-23a993de-3b2f-44e5-8a86-8f7ddf367da8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23a993de-3b2f-44e5-8a86-8f7ddf367da8
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-23a993de-3b2f-44e5-8a86-8f7ddf367da8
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-48b8cca5-1001-4ea0-bb31-d499ae53d3d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48b8cca5-1001-4ea0-bb31-d499ae53d3d0
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-48b8cca5-1001-4ea0-bb31-d499ae53d3d0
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-3e9143b8-c5ca-4de0-a92e-8160ac8dbe17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e9143b8-c5ca-4de0-a92e-8160ac8dbe17
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e9143b8-c5ca-4de0-a92e-8160ac8dbe17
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-33781851-082d-4509-88d8-3e4e2d531074

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33781851-082d-4509-88d8-3e4e2d531074
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-33781851-082d-4509-88d8-3e4e2d531074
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f341f95-9239-4006-be9e-6c0d3e5b82ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f341f95-9239-4006-be9e-6c0d3e5b82ca
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f341f95-9239-4006-be9e-6c0d3e5b82ca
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a1b3998-f481-457d-88ed-531b8a2e3315

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a1b3998-f481-457d-88ed-531b8a2e3315
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a1b3998-f481-457d-88ed-531b8a2e3315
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-fcab0662-e648-4430-85d4-f4efc30980fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcab0662-e648-4430-85d4-f4efc30980fd
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcab0662-e648-4430-85d4-f4efc30980fd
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1bdab14-3195-46ef-a376-fc37bdba5c8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1bdab14-3195-46ef-a376-fc37bdba5c8d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1bdab14-3195-46ef-a376-fc37bdba5c8d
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-01630110-a2a4-46f7-8b6a-d558850d3499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01630110-a2a4-46f7-8b6a-d558850d3499
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-01630110-a2a4-46f7-8b6a-d558850d3499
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-9eb07f77-6018-4acb-b946-9fd32e9eb351

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9eb07f77-6018-4acb-b946-9fd32e9eb351
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-9eb07f77-6018-4acb-b946-9fd32e9eb351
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-645c34f2-8f11-4002-97f7-d09886f5f7fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-645c34f2-8f11-4002-97f7-d09886f5f7fc
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-645c34f2-8f11-4002-97f7-d09886f5f7fc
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-502cae91-db13-4085-9dbd-bcd90b417efc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-502cae91-db13-4085-9dbd-bcd90b417efc
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-502cae91-db13-4085-9dbd-bcd90b417efc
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9a6ef25-33f0-4b7a-b5ed-28b3d81e3169

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9a6ef25-33f0-4b7a-b5ed-28b3d81e3169
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9a6ef25-33f0-4b7a-b5ed-28b3d81e3169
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-9cd79a40-5e92-4687-9af8-22c49622021f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cd79a40-5e92-4687-9af8-22c49622021f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cd79a40-5e92-4687-9af8-22c49622021f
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-09bd0aa9-4b35-45ab-b94f-738c0cc875ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09bd0aa9-4b35-45ab-b94f-738c0cc875ae
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-09bd0aa9-4b35-45ab-b94f-738c0cc875ae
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-ceb1607b-afb1-4cd1-ba00-c2dc213e4b0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceb1607b-afb1-4cd1-ba00-c2dc213e4b0f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ceb1607b-afb1-4cd1-ba00-c2dc213e4b0f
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-e82fe4bb-b3c4-4c49-9cb6-2b464414a064

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e82fe4bb-b3c4-4c49-9cb6-2b464414a064
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e82fe4bb-b3c4-4c49-9cb6-2b464414a064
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-08f828aa-8e62-4d54-b601-bbede0085a6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08f828aa-8e62-4d54-b601-bbede0085a6c
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-08f828aa-8e62-4d54-b601-bbede0085a6c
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c05ff09-4215-43f4-8d44-a88deb44157a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c05ff09-4215-43f4-8d44-a88deb44157a
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c05ff09-4215-43f4-8d44-a88deb44157a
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-9844326f-d7a2-4378-a3e7-5a894e015c34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9844326f-d7a2-4378-a3e7-5a894e015c34
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-9844326f-d7a2-4378-a3e7-5a894e015c34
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-655835d7-8ed4-42b8-8083-cd33aa94dbca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-655835d7-8ed4-42b8-8083-cd33aa94dbca
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-655835d7-8ed4-42b8-8083-cd33aa94dbca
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-10d82e4c-92bf-4375-acba-b25e59abd145

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d82e4c-92bf-4375-acba-b25e59abd145
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-10d82e4c-92bf-4375-acba-b25e59abd145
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-a818315d-905e-4207-a23c-ac7f5bf1671c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a818315d-905e-4207-a23c-ac7f5bf1671c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a818315d-905e-4207-a23c-ac7f5bf1671c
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-590fefc3-40a7-4bdd-b5e0-e4868d1e97fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-590fefc3-40a7-4bdd-b5e0-e4868d1e97fb
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-590fefc3-40a7-4bdd-b5e0-e4868d1e97fb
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ed2adb9-4dca-4bef-a8e2-8aa6fc548bfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ed2adb9-4dca-4bef-a8e2-8aa6fc548bfc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ed2adb9-4dca-4bef-a8e2-8aa6fc548bfc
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-15056e11-2347-4213-a197-0daae7e16c08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15056e11-2347-4213-a197-0daae7e16c08
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-15056e11-2347-4213-a197-0daae7e16c08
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-140a695c-4d62-4654-9ff4-15dae29a79b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-140a695c-4d62-4654-9ff4-15dae29a79b2
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-140a695c-4d62-4654-9ff4-15dae29a79b2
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-7eeee62c-e875-4d41-8316-616038d49c63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eeee62c-e875-4d41-8316-616038d49c63
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7eeee62c-e875-4d41-8316-616038d49c63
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-90ebad95-b584-4556-9e19-86f9bda4f8b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90ebad95-b584-4556-9e19-86f9bda4f8b0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-90ebad95-b584-4556-9e19-86f9bda4f8b0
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-33acb330-6329-4edf-b046-35403f2e7334

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33acb330-6329-4edf-b046-35403f2e7334
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-33acb330-6329-4edf-b046-35403f2e7334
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-407e75d9-f3ae-4e65-aaf5-34cfcff30312

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-407e75d9-f3ae-4e65-aaf5-34cfcff30312
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-407e75d9-f3ae-4e65-aaf5-34cfcff30312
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-20b5833a-ee04-4352-89d8-54ee335fa340

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20b5833a-ee04-4352-89d8-54ee335fa340
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-20b5833a-ee04-4352-89d8-54ee335fa340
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-02b3e37b-a084-48f4-9cf1-717833c99390

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b3e37b-a084-48f4-9cf1-717833c99390
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-02b3e37b-a084-48f4-9cf1-717833c99390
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-c420ac49-f1a6-4698-be5a-dfc2d6ac794b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c420ac49-f1a6-4698-be5a-dfc2d6ac794b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c420ac49-f1a6-4698-be5a-dfc2d6ac794b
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-043c9c21-358b-45f6-b604-b8e481501015

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-043c9c21-358b-45f6-b604-b8e481501015
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-043c9c21-358b-45f6-b604-b8e481501015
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-a2f35935-ae1d-4ed2-b322-f3fbdc1dcef9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2f35935-ae1d-4ed2-b322-f3fbdc1dcef9
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2f35935-ae1d-4ed2-b322-f3fbdc1dcef9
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-c13519e8-fa45-4c06-9b7e-a3210695b118

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c13519e8-fa45-4c06-9b7e-a3210695b118
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c13519e8-fa45-4c06-9b7e-a3210695b118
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c8469ec-6d13-4c81-83db-d80cb2d9f9d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c8469ec-6d13-4c81-83db-d80cb2d9f9d0
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c8469ec-6d13-4c81-83db-d80cb2d9f9d0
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-5dc20fa8-518a-4721-83d5-35a419ea20d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dc20fa8-518a-4721-83d5-35a419ea20d7
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dc20fa8-518a-4721-83d5-35a419ea20d7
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-b033bfcb-bbfb-4509-bc39-4afb9596d543

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b033bfcb-bbfb-4509-bc39-4afb9596d543
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b033bfcb-bbfb-4509-bc39-4afb9596d543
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e37b653-9976-4d1d-9a81-87f883b53c7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e37b653-9976-4d1d-9a81-87f883b53c7f
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e37b653-9976-4d1d-9a81-87f883b53c7f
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-98ea46d7-a762-470f-8c83-08030dc7e77d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98ea46d7-a762-470f-8c83-08030dc7e77d
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-98ea46d7-a762-470f-8c83-08030dc7e77d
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e1aa08a-7ea4-4935-a792-e8244b854439

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e1aa08a-7ea4-4935-a792-e8244b854439
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e1aa08a-7ea4-4935-a792-e8244b854439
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-54e44829-0b69-40fc-8e42-88fbf606d8a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54e44829-0b69-40fc-8e42-88fbf606d8a1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-54e44829-0b69-40fc-8e42-88fbf606d8a1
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f76e466-a8aa-417b-80c3-6f1b5467093b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f76e466-a8aa-417b-80c3-6f1b5467093b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f76e466-a8aa-417b-80c3-6f1b5467093b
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f64d64c-5fe8-4c07-8580-0fe7d50d61f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f64d64c-5fe8-4c07-8580-0fe7d50d61f6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f64d64c-5fe8-4c07-8580-0fe7d50d61f6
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-940b9bf1-ff7d-442e-95ac-9de6c604435a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-940b9bf1-ff7d-442e-95ac-9de6c604435a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-940b9bf1-ff7d-442e-95ac-9de6c604435a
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-632c75b2-ea2a-41e3-9ff0-201138b20cb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-632c75b2-ea2a-41e3-9ff0-201138b20cb3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-632c75b2-ea2a-41e3-9ff0-201138b20cb3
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-51c9222a-98b4-4207-9d66-554d62176b7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51c9222a-98b4-4207-9d66-554d62176b7b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-51c9222a-98b4-4207-9d66-554d62176b7b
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-411d634f-3b64-4ff9-a81a-a73afc9d2aac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-411d634f-3b64-4ff9-a81a-a73afc9d2aac
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-411d634f-3b64-4ff9-a81a-a73afc9d2aac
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-6b08c385-6c91-499d-a91f-374393abe3a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b08c385-6c91-499d-a91f-374393abe3a1
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b08c385-6c91-499d-a91f-374393abe3a1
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-1081ff61-6376-4e7a-8bde-f525175c981f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1081ff61-6376-4e7a-8bde-f525175c981f
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-1081ff61-6376-4e7a-8bde-f525175c981f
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-f68f1337-8a01-47cc-bc52-5aaf983db7ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f68f1337-8a01-47cc-bc52-5aaf983db7ee
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f68f1337-8a01-47cc-bc52-5aaf983db7ee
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f68f1337-8a01-47cc-bc52-5aaf983db7ee"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-9ded8a9c-10bd-4899-9372-6d69060bfded

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ded8a9c-10bd-4899-9372-6d69060bfded
Content-Type: application/json

--- request body ---
{"handle":"qa-216226d1a320","password":"****"}

--- response: 429 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ded8a9c-10bd-4899-9372-6d69060bfded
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-9ded8a9c-10bd-4899-9372-6d69060bfded"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-6f6829dd-4b17-4bc2-88bc-c58f4b3bda8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f6829dd-4b17-4bc2-88bc-c58f4b3bda8d
Content-Type: application/json

--- request body ---
{"handle":"qa-845a62631ffa","displayName":"QA 845a62631ffa","password":"****","region":"eu"}

--- response: 429 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f6829dd-4b17-4bc2-88bc-c58f4b3bda8d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-6f6829dd-4b17-4bc2-88bc-c58f4b3bda8d"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1cc4030-74bd-42e5-958a-d30e1af9f36b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1cc4030-74bd-42e5-958a-d30e1af9f36b
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1cc4030-74bd-42e5-958a-d30e1af9f36b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d1cc4030-74bd-42e5-958a-d30e1af9f36b"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ca434f3b-ac48-4eb3-b8c3-2ebd540022bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca434f3b-ac48-4eb3-b8c3-2ebd540022bf
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca434f3b-ac48-4eb3-b8c3-2ebd540022bf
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ca434f3b-ac48-4eb3-b8c3-2ebd540022bf"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a401e278-56ca-43b6-917d-b97fce91de0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a401e278-56ca-43b6-917d-b97fce91de0b
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a401e278-56ca-43b6-917d-b97fce91de0b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a401e278-56ca-43b6-917d-b97fce91de0b"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-216226d1a320
correlation: qa-5eca524d-3232-487c-8da4-a77d62783549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eca524d-3232-487c-8da4-a77d62783549
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5eca524d-3232-487c-8da4-a77d62783549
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-216226d1a320","correlationId":"qa-5eca524d-3232-487c-8da4-a77d62783549"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-88334989-15ef-4b0e-8495-5f934e45cd45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88334989-15ef-4b0e-8495-5f934e45cd45
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-216226d1a320","subject":"Probe","message":"Hi"}

--- response: 429 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88334989-15ef-4b0e-8495-5f934e45cd45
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-88334989-15ef-4b0e-8495-5f934e45cd45"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-90026ea3-055a-4407-a9a5-a37f71c751d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90026ea3-055a-4407-a9a5-a37f71c751d2
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90026ea3-055a-4407-a9a5-a37f71c751d2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-90026ea3-055a-4407-a9a5-a37f71c751d2"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9
correlation: qa-2199d32c-45d2-4f40-923a-2a9408597864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2199d32c-45d2-4f40-923a-2a9408597864
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2199d32c-45d2-4f40-923a-2a9408597864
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9","correlationId":"qa-2199d32c-45d2-4f40-923a-2a9408597864"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9/messages
correlation: qa-0e1c270d-883e-4abc-9bb4-5450f9cab479

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e1c270d-883e-4abc-9bb4-5450f9cab479
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e1c270d-883e-4abc-9bb4-5450f9cab479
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9/messages","correlationId":"qa-0e1c270d-883e-4abc-9bb4-5450f9cab479"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9/messages
correlation: qa-5d786e1c-617d-43eb-bb09-da4f37a6fc47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d786e1c-617d-43eb-bb09-da4f37a6fc47
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d786e1c-617d-43eb-bb09-da4f37a6fc47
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9/messages","correlationId":"qa-5d786e1c-617d-43eb-bb09-da4f37a6fc47"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9/read
correlation: qa-147cf5c0-554c-4360-9885-23bb051fa4d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-147cf5c0-554c-4360-9885-23bb051fa4d8
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-147cf5c0-554c-4360-9885-23bb051fa4d8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9/read","correlationId":"qa-147cf5c0-554c-4360-9885-23bb051fa4d8"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9/close
correlation: qa-ceefd533-03d5-41f6-b0f2-26722d22cc1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceefd533-03d5-41f6-b0f2-26722d22cc1f
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceefd533-03d5-41f6-b0f2-26722d22cc1f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5a4ae949-8a50-4464-9482-220c28765ae9/close","correlationId":"qa-ceefd533-03d5-41f6-b0f2-26722d22cc1f"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-8c121648-df31-43a7-a841-d56298fc725f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c121648-df31-43a7-a841-d56298fc725f
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c121648-df31-43a7-a841-d56298fc725f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-8c121648-df31-43a7-a841-d56298fc725f"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d15032df-3d5a-4861-bfb8-4b0a11dddcd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d15032df-3d5a-4861-bfb8-4b0a11dddcd3
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d15032df-3d5a-4861-bfb8-4b0a11dddcd3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-d15032df-3d5a-4861-bfb8-4b0a11dddcd3"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f80ae280-53a9-4d9b-b13c-e1209e04fa02

--- request headers ---
Accept: application/json
Idempotency-Key: qa-708e3f13df7b435ca90ad94647040f84
X-Correlation-Id: qa-f80ae280-53a9-4d9b-b13c-e1209e04fa02
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f80ae280-53a9-4d9b-b13c-e1209e04fa02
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-f80ae280-53a9-4d9b-b13c-e1209e04fa02"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-4f473115-9b20-4c1e-bd65-9ec892f9136b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f473115-9b20-4c1e-bd65-9ec892f9136b
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f473115-9b20-4c1e-bd65-9ec892f9136b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-4f473115-9b20-4c1e-bd65-9ec892f9136b"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-97e96e37-ddd9-4520-8bef-08ea0f610c1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97e96e37-ddd9-4520-8bef-08ea0f610c1f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97e96e37-ddd9-4520-8bef-08ea0f610c1f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-97e96e37-ddd9-4520-8bef-08ea0f610c1f"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-129d0ae3-fd49-43a2-887d-dc27dc2c6a92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-129d0ae3-fd49-43a2-887d-dc27dc2c6a92
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-129d0ae3-fd49-43a2-887d-dc27dc2c6a92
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-129d0ae3-fd49-43a2-887d-dc27dc2c6a92"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-88486882-57cf-4c8a-b1c6-bbe0b82d54a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88486882-57cf-4c8a-b1c6-bbe0b82d54a0
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88486882-57cf-4c8a-b1c6-bbe0b82d54a0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-88486882-57cf-4c8a-b1c6-bbe0b82d54a0"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e436fcf-161e-45f0-a29d-4e3175c91e64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e436fcf-161e-45f0-a29d-4e3175c91e64
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e436fcf-161e-45f0-a29d-4e3175c91e64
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2e436fcf-161e-45f0-a29d-4e3175c91e64"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-11cae9b4-b7da-4083-9bcb-fa0922b851a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11cae9b4-b7da-4083-9bcb-fa0922b851a6
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11cae9b4-b7da-4083-9bcb-fa0922b851a6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-11cae9b4-b7da-4083-9bcb-fa0922b851a6"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-837b7074-e991-40e0-afba-e80d621248ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-837b7074-e991-40e0-afba-e80d621248ce
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-837b7074-e991-40e0-afba-e80d621248ce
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-837b7074-e991-40e0-afba-e80d621248ce"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc545c08-241e-4a76-a7bf-04f69cb2a835

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc545c08-241e-4a76-a7bf-04f69cb2a835
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc545c08-241e-4a76-a7bf-04f69cb2a835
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dc545c08-241e-4a76-a7bf-04f69cb2a835"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-446337a3-b473-448e-8327-f1b120f05b46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-446337a3-b473-448e-8327-f1b120f05b46
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-446337a3-b473-448e-8327-f1b120f05b46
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-446337a3-b473-448e-8327-f1b120f05b46"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-7aff15db-7e27-4dfb-ad90-26685de12415

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aff15db-7e27-4dfb-ad90-26685de12415
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7aff15db-7e27-4dfb-ad90-26685de12415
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7aff15db-7e27-4dfb-ad90-26685de12415"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-11e9c4bb-8b96-43e3-a52c-fbd3a72bf985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11e9c4bb-8b96-43e3-a52c-fbd3a72bf985
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11e9c4bb-8b96-43e3-a52c-fbd3a72bf985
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-11e9c4bb-8b96-43e3-a52c-fbd3a72bf985"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e148ef1-4592-4c9f-98ad-e7e8b6f9ed4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e148ef1-4592-4c9f-98ad-e7e8b6f9ed4d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e148ef1-4592-4c9f-98ad-e7e8b6f9ed4d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4e148ef1-4592-4c9f-98ad-e7e8b6f9ed4d"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb20e2d0-bbab-46fb-b643-f42f3682b5fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb20e2d0-bbab-46fb-b643-f42f3682b5fa
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb20e2d0-bbab-46fb-b643-f42f3682b5fa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fb20e2d0-bbab-46fb-b643-f42f3682b5fa"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-788eb8d0-f0db-4fdc-85e7-aec64c74a3eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-788eb8d0-f0db-4fdc-85e7-aec64c74a3eb
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-788eb8d0-f0db-4fdc-85e7-aec64c74a3eb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-788eb8d0-f0db-4fdc-85e7-aec64c74a3eb"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-7bee15f7-29a4-4c37-ba8c-5e43c0cab7b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bee15f7-29a4-4c37-ba8c-5e43c0cab7b7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7bee15f7-29a4-4c37-ba8c-5e43c0cab7b7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7bee15f7-29a4-4c37-ba8c-5e43c0cab7b7"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-445648d8-42db-441e-ad10-de1e2b3c2091

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-445648d8-42db-441e-ad10-de1e2b3c2091
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-445648d8-42db-441e-ad10-de1e2b3c2091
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-445648d8-42db-441e-ad10-de1e2b3c2091"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd279b57-d873-4726-8003-7ab7eb61c023

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd279b57-d873-4726-8003-7ab7eb61c023
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd279b57-d873-4726-8003-7ab7eb61c023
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bd279b57-d873-4726-8003-7ab7eb61c023"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-a570eed9-e368-48c9-9628-653e5ce2a71c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a570eed9-e368-48c9-9628-653e5ce2a71c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a570eed9-e368-48c9-9628-653e5ce2a71c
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

{"id":"acc_5e104eca-e198-4177-9d5a-8777823670a3","handle":"qa-216226d1a320","displayName":"QA 216226d1a320","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.838951735Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-163f503e-3def-4157-9b2b-7c54e8ee6cbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-163f503e-3def-4157-9b2b-7c54e8ee6cbc
Content-Type: application/json

--- request body ---
{"handle":"qa-c57cef4f15e0","password":"****"}

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-163f503e-3def-4157-9b2b-7c54e8ee6cbc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_222d4de3-0578-406b-8f6b-97bb6485d23c"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf9e24e0-7ea1-452c-851d-a374cc864fd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf9e24e0-7ea1-452c-851d-a374cc864fd4
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 02 Jan 2027 09:20:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf9e24e0-7ea1-452c-851d-a374cc864fd4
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
correlation: qa-fa16afec-5692-44d4-945e-828b51cea587

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa16afec-5692-44d4-945e-828b51cea587
Content-Type: application/json

--- request body ---
{"handle":"qa-c57cef4f15e0","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa16afec-5692-44d4-945e-828b51cea587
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa16afec-5692-44d4-945e-828b51cea587"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3918c48d-1148-4b3a-98ed-b5b7e0ceac96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3918c48d-1148-4b3a-98ed-b5b7e0ceac96
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3918c48d-1148-4b3a-98ed-b5b7e0ceac96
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
correlation: qa-60150372-cff4-4bbd-a36f-6b1b3b8cae18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60150372-cff4-4bbd-a36f-6b1b3b8cae18
Content-Type: application/json

--- request body ---
{"handle":"qa-216226d1a320","password":"****"}

--- response: 401 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60150372-cff4-4bbd-a36f-6b1b3b8cae18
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-60150372-cff4-4bbd-a36f-6b1b3b8cae18"}
```
