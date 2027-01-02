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
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-349dca54-4729-4edd-af3e-8096d6244b99` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-3adf3de4-8cad-4332-a889-8d15830dd2d6` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-926587c0-94bd-4f9d-81d8-c514f2fc23b5` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-2dffc2a3-c712-4c68-bb8d-4c037b1c3923` |
| 5 | `GET /v1/accounts/me` | 200 | 24 | `qa-eab23154-39ec-48d1-9a4a-e3101896fe50` |
| 6 | `GET /v1/accounts/me` | 200 | 22 | `qa-878d3151-3ada-4e3f-a5e7-5b8854df56cc` |
| 7 | `GET /v1/accounts/me` | 200 | 27 | `qa-ca6481d3-9f15-48c1-a7d0-a90aa871eac8` |
| 8 | `GET /v1/accounts/me` | 200 | 20 | `qa-479de35a-9f97-44ee-b8ca-2b9312069307` |
| 9 | `GET /v1/accounts/me` | 200 | 25 | `qa-91999a9b-8380-4c1d-bfd5-01c6b762d364` |
| 10 | `GET /v1/accounts/me` | 200 | 20 | `qa-b82b7b3a-4739-4353-bab7-4ff8e2c6cd9f` |
| 11 | `GET /v1/accounts/me` | 200 | 44 | `qa-1d9cc608-64d8-4d5b-98d3-1fa9070d0b4c` |
| 12 | `GET /v1/accounts/me` | 200 | 27 | `qa-8d16d71e-7adf-4610-9cf3-43106c952384` |
| 13 | `GET /v1/accounts/me` | 200 | 18 | `qa-0adffe3e-a982-45b7-865c-15c6233f9feb` |
| 14 | `GET /v1/accounts/me` | 200 | 20 | `qa-a90094a0-282a-463b-b81c-98488cedf9c0` |
| 15 | `GET /v1/accounts/me` | 200 | 29 | `qa-a41ccd8d-c1ac-4836-ad36-226053d56d2f` |
| 16 | `GET /v1/accounts/me` | 200 | 21 | `qa-ce4624b1-f655-4283-a285-b583451224d7` |
| 17 | `GET /v1/accounts/me` | 200 | 29 | `qa-22307f28-97ff-40f3-b2dd-f3c92b1432db` |
| 18 | `GET /v1/accounts/me` | 200 | 24 | `qa-2336209f-ecd6-427b-9071-f8013cbb815f` |
| 19 | `GET /v1/accounts/me` | 200 | 28 | `qa-a42634e2-dd15-4347-9ab0-13886bd5eae1` |
| 20 | `GET /v1/accounts/me` | 200 | 45 | `qa-33a88fa3-2fcf-42d1-835f-4deb0625848e` |
| 21 | `GET /v1/accounts/me` | 200 | 24 | `qa-4e048b16-6e0a-4136-bd25-82b500348963` |
| 22 | `GET /v1/accounts/me` | 200 | 23 | `qa-6f45762e-1cad-4dce-8260-1617f72f6988` |
| 23 | `GET /v1/accounts/me` | 200 | 48 | `qa-16641cba-280d-4672-9cb1-9c73da575da4` |
| 24 | `GET /v1/accounts/me` | 200 | 15 | `qa-2d1b2008-cc9c-403a-95a1-820bb4d184dc` |
| 25 | `GET /v1/accounts/me` | 200 | 13 | `qa-43ac4177-4dea-4542-acba-6041cc72c0d1` |
| 26 | `GET /v1/accounts/me` | 200 | 31 | `qa-bad8808d-3d6a-441b-9b3b-e412a08a7b56` |
| 27 | `GET /v1/accounts/me` | 200 | 53 | `qa-07265be4-6b92-479e-838d-fca69a1e8b3e` |
| 28 | `GET /v1/accounts/me` | 200 | 17 | `qa-9ec5a356-db9b-4e60-a3c1-0c0a992718d2` |
| 29 | `GET /v1/accounts/me` | 200 | 26 | `qa-bc222012-3951-439b-80f7-a6f4bc79f964` |
| 30 | `GET /v1/accounts/me` | 200 | 22 | `qa-93dd0f3e-e8cf-4d06-8f39-5621de612ade` |
| 31 | `GET /v1/accounts/me` | 200 | 25 | `qa-de5fc14e-3ed8-4d3a-9702-5143efb094a8` |
| 32 | `GET /v1/accounts/me` | 200 | 23 | `qa-65476e62-e940-4e6c-b762-91317ce0b5aa` |
| 33 | `GET /v1/accounts/me` | 200 | 32 | `qa-b67b9645-2b57-4429-8338-a3a97dd8e5f2` |
| 34 | `GET /v1/accounts/me` | 200 | 28 | `qa-c8ff4f2a-f583-464d-9452-7943b165221b` |
| 35 | `GET /v1/accounts/me` | 200 | 10 | `qa-440759d4-31d5-4843-98ea-97fba7a83e87` |
| 36 | `GET /v1/accounts/me` | 200 | 20 | `qa-283904e5-4c4e-4a84-96f1-363e97e1ec13` |
| 37 | `GET /v1/accounts/me` | 200 | 16 | `qa-49f9629c-cb6d-4236-8e57-14aa3a1af7dd` |
| 38 | `GET /v1/accounts/me` | 200 | 15 | `qa-9338072c-3717-4558-942f-f4476ff24a6d` |
| 39 | `GET /v1/accounts/me` | 200 | 13 | `qa-9bbdd798-e631-40a8-a36c-8c5c8c193e0d` |
| 40 | `GET /v1/accounts/me` | 200 | 8 | `qa-53fb8eb4-9fae-4f2a-b7fc-05f3bd98a6b3` |
| 41 | `GET /v1/accounts/me` | 200 | 20 | `qa-50d27cbe-f7e7-451b-9b69-bbb961d8ed50` |
| 42 | `GET /v1/accounts/me` | 200 | 12 | `qa-1bc48d22-ed64-4715-a200-d5ed7141456b` |
| 43 | `GET /v1/accounts/me` | 200 | 8 | `qa-b4d7ce8f-a05c-49f4-9025-0688aec08429` |
| 44 | `GET /v1/accounts/me` | 200 | 13 | `qa-84f7386d-a347-43b2-b7db-2fcff8cab2db` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-d2345102-8193-47dd-8557-73de2eb22d17` |
| 46 | `GET /v1/accounts/me` | 200 | 18 | `qa-e1f81e96-8f8b-401c-8a0d-137eb5cf09bb` |
| 47 | `GET /v1/accounts/me` | 200 | 12 | `qa-79a44eab-6cbf-4f97-86a4-92648fd8497a` |
| 48 | `GET /v1/accounts/me` | 200 | 15 | `qa-c3d6a629-8f1e-4ca2-8c8e-421afd6550f7` |
| 49 | `GET /v1/accounts/me` | 200 | 19 | `qa-6e652629-b65d-4729-85ed-6f51088738d5` |
| 50 | `GET /v1/accounts/me` | 200 | 20 | `qa-f19efd46-f809-41b2-b790-39cd8969c609` |
| 51 | `GET /v1/accounts/me` | 200 | 20 | `qa-971e06c8-bcf8-4bbe-8b1b-1efd238ec393` |
| 52 | `GET /v1/accounts/me` | 200 | 18 | `qa-3ae07224-dd67-4176-b509-6601775d75fb` |
| 53 | `GET /v1/accounts/me` | 200 | 22 | `qa-415ca6f7-0316-4fae-9fee-48230a72c97b` |
| 54 | `GET /v1/accounts/me` | 200 | 16 | `qa-03743ae5-900e-4abb-9b4b-d621bf22e53c` |
| 55 | `GET /v1/accounts/me` | 200 | 10 | `qa-da340370-2407-4f8c-b237-8202ba4fbc30` |
| 56 | `GET /v1/accounts/me` | 200 | 20 | `qa-a7045abc-ae9b-461e-a95e-286e7431d59f` |
| 57 | `GET /v1/accounts/me` | 200 | 5 | `qa-669611d2-032b-46a6-ba42-5944cb8c7993` |
| 58 | `GET /v1/accounts/me` | 200 | 9 | `qa-c064f18e-5792-4caf-b06f-4b4c3c022e04` |
| 59 | `GET /v1/accounts/me` | 200 | 7 | `qa-7e6d3bc0-d8c2-4467-9f77-a3ee2689bab1` |
| 60 | `GET /v1/accounts/me` | 200 | 9 | `qa-257f6710-e72b-44e0-bdb8-58c1d25fc53f` |
| 61 | `GET /v1/accounts/me` | 200 | 5 | `qa-0d623577-99e7-4b40-b8ba-8032b01a7e33` |
| 62 | `GET /v1/accounts/me` | 200 | 9 | `qa-e9f5e8a2-cab6-46f9-adf3-f103d0e3a076` |
| 63 | `GET /v1/accounts/me` | 200 | 9 | `qa-b72f4e9b-f956-4bb1-866b-aa9590304fd7` |
| 64 | `GET /v1/accounts/me` | 429 | 14 | `qa-a742927f-d18b-47bd-a30b-bb062deada41` |
| 65 | `POST /v1/auth/token` | 429 | 6 | `qa-b4eb6618-0081-4ab8-b706-4f38a0dab5f6` |
| 66 | `POST /v1/accounts` | 429 | 14 | `qa-09cf48e3-293d-4468-acbe-19384d0abcca` |
| 67 | `GET /v1/accounts/me` | 429 | 11 | `qa-00b32efb-6d9b-4a79-9e3e-e87cc3d638c8` |
| 68 | `PATCH /v1/accounts/me` | 429 | 5 | `qa-ea19c851-0d81-469f-9180-949ce9bd203d` |
| 69 | `DELETE /v1/accounts/me` | 429 | 7 | `qa-81fb180f-f05e-4780-a239-ad3f7bf5bbb8` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 6 | `qa-ac059866-225b-433e-95c7-23e6a9e436ea` |
| 71 | `POST /v1/conversations` | 429 | 9 | `qa-da4f7136-7eb0-4954-8e78-ec2ebfcab386` |
| 72 | `GET /v1/conversations` | 429 | 7 | `qa-31ec7a17-f342-4dc6-804e-8d20c8f5cd4b` |
| 73 | `GET /v1/conversations/{id}` | 429 | 9 | `qa-ed9edc84-d87f-4f40-a88c-e992b4dd5808` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-da364014-1446-4bf5-9955-b9b4523d6b69` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-e97e1982-8a0a-4118-9f95-99e9956064ef` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 5 | `qa-a3127080-1b7a-4ca2-8a8f-2d735d31271c` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-0c4d5b66-9b1a-4ed7-8091-967e27ca695b` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-e57b998f-4cfa-4916-8264-25a4175edf6d` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-16002762-6a25-474b-87c3-cada89a62fab` |
| 80 | `POST /v1/credits/purchases` | 429 | 6 | `qa-cc2f694b-f7bd-4ab6-b764-2de2e7f5b345` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-7b24b9a0-1ed7-4576-8d5f-42ec03cf023d` |
| 82 | `GET /v1/accounts/me` | 429 | 3 | `qa-1c90a173-ad71-439f-a771-90270ba7a878` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-49c897db-08e8-4911-83c4-7051ed8ad99b` |
| 84 | `GET /v1/accounts/me` | 429 | 5 | `qa-7a520342-71ec-4824-b3cb-342ab8da8580` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-5a79645e-3003-42d6-90aa-cc9e03352f5f` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-7d734b09-0368-4771-9289-beb2e9b8115f` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-e4c518fd-e2a7-47b1-b49f-9b0b704adf63` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-8845a696-ff8e-4b29-9048-03d696c4ded0` |
| 89 | `GET /v1/accounts/me` | 429 | 4 | `qa-ba9fa60a-5be2-4c7b-9dad-a18983d97434` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-6c67b99a-5d0d-4dbc-8ffc-723d34379f42` |
| 91 | `GET /v1/accounts/me` | 429 | 4 | `qa-343a381f-9753-4fc7-9c48-9e0c39f28f94` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-f34622cc-7472-4b80-b72b-e3b8c342037e` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-defc6f81-ca83-4329-8f17-046f762439f2` |
| 94 | `GET /v1/accounts/me` | 429 | 3 | `qa-4a6e8c5a-039e-4f04-9919-fad58b7d9a6b` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-cf3e8350-ea70-443a-b6d2-a7f31e006f64` |
| 96 | `GET /v1/accounts/me` | 200 | 4 | `qa-279cd628-e525-4390-9f61-4f7bc1e32173` |
| 97 | `POST /v1/auth/token` | 200 | 9 | `qa-2f3f3f3c-789f-4222-96e4-d2d5d416ff63` |
| 98 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-d2f2a9e8-0178-4837-9176-1db551cbe001` |
| 99 | `POST /v1/auth/token` | 401 | 5 | `qa-57cc112e-6631-4493-babc-e0e6de9d12c1` |
| 100 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ae0c0f19-27a5-4f79-adae-a77e7384afdf` |
| 101 | `POST /v1/auth/token` | 401 | 5 | `qa-4d63b6a8-31c0-47d2-86c6-b00f2281c57d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-349dca54-4729-4edd-af3e-8096d6244b99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-349dca54-4729-4edd-af3e-8096d6244b99
Content-Type: application/json

--- request body ---
{"handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-349dca54-4729-4edd-af3e-8096d6244b99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Location: /v1/accounts/qa-3359cccbe9e5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3adf3de4-8cad-4332-a889-8d15830dd2d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3adf3de4-8cad-4332-a889-8d15830dd2d6
Content-Type: application/json

--- request body ---
{"handle":"qa-2c706ef547ed","displayName":"QA 2c706ef547ed","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-3adf3de4-8cad-4332-a889-8d15830dd2d6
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
Location: /v1/accounts/qa-2c706ef547ed
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0039a788-4d9e-43ca-b76c-f8e77b2ad03d","handle":"qa-2c706ef547ed","displayName":"QA 2c706ef547ed","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.070184949Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-926587c0-94bd-4f9d-81d8-c514f2fc23b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-926587c0-94bd-4f9d-81d8-c514f2fc23b5
Content-Type: application/json

--- request body ---
{"handle":"qa-3359cccbe9e5","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-926587c0-94bd-4f9d-81d8-c514f2fc23b5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2dffc2a3-c712-4c68-bb8d-4c037b1c3923

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dffc2a3-c712-4c68-bb8d-4c037b1c3923
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2c706ef547ed","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dffc2a3-c712-4c68-bb8d-4c037b1c3923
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
Location: /v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621","subject":"Error contract","status":"open","region":"eu","participants":["qa-3359cccbe9e5","qa-2c706ef547ed"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.177003251Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-eab23154-39ec-48d1-9a4a-e3101896fe50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eab23154-39ec-48d1-9a4a-e3101896fe50
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-eab23154-39ec-48d1-9a4a-e3101896fe50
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-878d3151-3ada-4e3f-a5e7-5b8854df56cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-878d3151-3ada-4e3f-a5e7-5b8854df56cc
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-878d3151-3ada-4e3f-a5e7-5b8854df56cc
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca6481d3-9f15-48c1-a7d0-a90aa871eac8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca6481d3-9f15-48c1-a7d0-a90aa871eac8
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca6481d3-9f15-48c1-a7d0-a90aa871eac8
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-479de35a-9f97-44ee-b8ca-2b9312069307

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-479de35a-9f97-44ee-b8ca-2b9312069307
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-479de35a-9f97-44ee-b8ca-2b9312069307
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-91999a9b-8380-4c1d-bfd5-01c6b762d364

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91999a9b-8380-4c1d-bfd5-01c6b762d364
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-91999a9b-8380-4c1d-bfd5-01c6b762d364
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-b82b7b3a-4739-4353-bab7-4ff8e2c6cd9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b82b7b3a-4739-4353-bab7-4ff8e2c6cd9f
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b82b7b3a-4739-4353-bab7-4ff8e2c6cd9f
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d9cc608-64d8-4d5b-98d3-1fa9070d0b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d9cc608-64d8-4d5b-98d3-1fa9070d0b4c
Content-Type: application/json

--- response: 200 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d9cc608-64d8-4d5b-98d3-1fa9070d0b4c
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d16d71e-7adf-4610-9cf3-43106c952384

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d16d71e-7adf-4610-9cf3-43106c952384
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d16d71e-7adf-4610-9cf3-43106c952384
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-0adffe3e-a982-45b7-865c-15c6233f9feb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0adffe3e-a982-45b7-865c-15c6233f9feb
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-0adffe3e-a982-45b7-865c-15c6233f9feb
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-a90094a0-282a-463b-b81c-98488cedf9c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90094a0-282a-463b-b81c-98488cedf9c0
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a90094a0-282a-463b-b81c-98488cedf9c0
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-a41ccd8d-c1ac-4836-ad36-226053d56d2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a41ccd8d-c1ac-4836-ad36-226053d56d2f
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a41ccd8d-c1ac-4836-ad36-226053d56d2f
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce4624b1-f655-4283-a285-b583451224d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce4624b1-f655-4283-a285-b583451224d7
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce4624b1-f655-4283-a285-b583451224d7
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-22307f28-97ff-40f3-b2dd-f3c92b1432db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22307f28-97ff-40f3-b2dd-f3c92b1432db
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-22307f28-97ff-40f3-b2dd-f3c92b1432db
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-2336209f-ecd6-427b-9071-f8013cbb815f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2336209f-ecd6-427b-9071-f8013cbb815f
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2336209f-ecd6-427b-9071-f8013cbb815f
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-a42634e2-dd15-4347-9ab0-13886bd5eae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a42634e2-dd15-4347-9ab0-13886bd5eae1
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a42634e2-dd15-4347-9ab0-13886bd5eae1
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-33a88fa3-2fcf-42d1-835f-4deb0625848e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33a88fa3-2fcf-42d1-835f-4deb0625848e
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-33a88fa3-2fcf-42d1-835f-4deb0625848e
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e048b16-6e0a-4136-bd25-82b500348963

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e048b16-6e0a-4136-bd25-82b500348963
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e048b16-6e0a-4136-bd25-82b500348963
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f45762e-1cad-4dce-8260-1617f72f6988

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f45762e-1cad-4dce-8260-1617f72f6988
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f45762e-1cad-4dce-8260-1617f72f6988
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-16641cba-280d-4672-9cb1-9c73da575da4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16641cba-280d-4672-9cb1-9c73da575da4
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-16641cba-280d-4672-9cb1-9c73da575da4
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d1b2008-cc9c-403a-95a1-820bb4d184dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d1b2008-cc9c-403a-95a1-820bb4d184dc
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d1b2008-cc9c-403a-95a1-820bb4d184dc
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-43ac4177-4dea-4542-acba-6041cc72c0d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43ac4177-4dea-4542-acba-6041cc72c0d1
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-43ac4177-4dea-4542-acba-6041cc72c0d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 38
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-bad8808d-3d6a-441b-9b3b-e412a08a7b56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bad8808d-3d6a-441b-9b3b-e412a08a7b56
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bad8808d-3d6a-441b-9b3b-e412a08a7b56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 37
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-07265be4-6b92-479e-838d-fca69a1e8b3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07265be4-6b92-479e-838d-fca69a1e8b3e
Content-Type: application/json

--- response: 200 in 53 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-07265be4-6b92-479e-838d-fca69a1e8b3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 36
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ec5a356-db9b-4e60-a3c1-0c0a992718d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ec5a356-db9b-4e60-a3c1-0c0a992718d2
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ec5a356-db9b-4e60-a3c1-0c0a992718d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 35
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc222012-3951-439b-80f7-a6f4bc79f964

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc222012-3951-439b-80f7-a6f4bc79f964
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc222012-3951-439b-80f7-a6f4bc79f964
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 34
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-93dd0f3e-e8cf-4d06-8f39-5621de612ade

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93dd0f3e-e8cf-4d06-8f39-5621de612ade
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-93dd0f3e-e8cf-4d06-8f39-5621de612ade
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 33
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-de5fc14e-3ed8-4d3a-9702-5143efb094a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de5fc14e-3ed8-4d3a-9702-5143efb094a8
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-de5fc14e-3ed8-4d3a-9702-5143efb094a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 32
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-65476e62-e940-4e6c-b762-91317ce0b5aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65476e62-e940-4e6c-b762-91317ce0b5aa
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-65476e62-e940-4e6c-b762-91317ce0b5aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 31
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-b67b9645-2b57-4429-8338-a3a97dd8e5f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67b9645-2b57-4429-8338-a3a97dd8e5f2
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b67b9645-2b57-4429-8338-a3a97dd8e5f2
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8ff4f2a-f583-464d-9452-7943b165221b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8ff4f2a-f583-464d-9452-7943b165221b
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8ff4f2a-f583-464d-9452-7943b165221b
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-440759d4-31d5-4843-98ea-97fba7a83e87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-440759d4-31d5-4843-98ea-97fba7a83e87
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-440759d4-31d5-4843-98ea-97fba7a83e87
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-283904e5-4c4e-4a84-96f1-363e97e1ec13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-283904e5-4c4e-4a84-96f1-363e97e1ec13
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-283904e5-4c4e-4a84-96f1-363e97e1ec13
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-49f9629c-cb6d-4236-8e57-14aa3a1af7dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49f9629c-cb6d-4236-8e57-14aa3a1af7dd
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-49f9629c-cb6d-4236-8e57-14aa3a1af7dd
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-9338072c-3717-4558-942f-f4476ff24a6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9338072c-3717-4558-942f-f4476ff24a6d
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9338072c-3717-4558-942f-f4476ff24a6d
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-9bbdd798-e631-40a8-a36c-8c5c8c193e0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bbdd798-e631-40a8-a36c-8c5c8c193e0d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bbdd798-e631-40a8-a36c-8c5c8c193e0d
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-53fb8eb4-9fae-4f2a-b7fc-05f3bd98a6b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53fb8eb4-9fae-4f2a-b7fc-05f3bd98a6b3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-53fb8eb4-9fae-4f2a-b7fc-05f3bd98a6b3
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-50d27cbe-f7e7-451b-9b69-bbb961d8ed50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50d27cbe-f7e7-451b-9b69-bbb961d8ed50
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-50d27cbe-f7e7-451b-9b69-bbb961d8ed50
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-1bc48d22-ed64-4715-a200-d5ed7141456b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bc48d22-ed64-4715-a200-d5ed7141456b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bc48d22-ed64-4715-a200-d5ed7141456b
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4d7ce8f-a05c-49f4-9025-0688aec08429

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4d7ce8f-a05c-49f4-9025-0688aec08429
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4d7ce8f-a05c-49f4-9025-0688aec08429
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-84f7386d-a347-43b2-b7db-2fcff8cab2db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84f7386d-a347-43b2-b7db-2fcff8cab2db
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-84f7386d-a347-43b2-b7db-2fcff8cab2db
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-d2345102-8193-47dd-8557-73de2eb22d17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2345102-8193-47dd-8557-73de2eb22d17
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2345102-8193-47dd-8557-73de2eb22d17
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-e1f81e96-8f8b-401c-8a0d-137eb5cf09bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1f81e96-8f8b-401c-8a0d-137eb5cf09bb
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1f81e96-8f8b-401c-8a0d-137eb5cf09bb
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-79a44eab-6cbf-4f97-86a4-92648fd8497a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79a44eab-6cbf-4f97-86a4-92648fd8497a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-79a44eab-6cbf-4f97-86a4-92648fd8497a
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3d6a629-8f1e-4ca2-8c8e-421afd6550f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3d6a629-8f1e-4ca2-8c8e-421afd6550f7
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3d6a629-8f1e-4ca2-8c8e-421afd6550f7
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e652629-b65d-4729-85ed-6f51088738d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e652629-b65d-4729-85ed-6f51088738d5
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e652629-b65d-4729-85ed-6f51088738d5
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-f19efd46-f809-41b2-b790-39cd8969c609

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f19efd46-f809-41b2-b790-39cd8969c609
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f19efd46-f809-41b2-b790-39cd8969c609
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-971e06c8-bcf8-4bbe-8b1b-1efd238ec393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-971e06c8-bcf8-4bbe-8b1b-1efd238ec393
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-971e06c8-bcf8-4bbe-8b1b-1efd238ec393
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ae07224-dd67-4176-b509-6601775d75fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ae07224-dd67-4176-b509-6601775d75fb
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ae07224-dd67-4176-b509-6601775d75fb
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-415ca6f7-0316-4fae-9fee-48230a72c97b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-415ca6f7-0316-4fae-9fee-48230a72c97b
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-415ca6f7-0316-4fae-9fee-48230a72c97b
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-03743ae5-900e-4abb-9b4b-d621bf22e53c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03743ae5-900e-4abb-9b4b-d621bf22e53c
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-03743ae5-900e-4abb-9b4b-d621bf22e53c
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-da340370-2407-4f8c-b237-8202ba4fbc30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da340370-2407-4f8c-b237-8202ba4fbc30
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-da340370-2407-4f8c-b237-8202ba4fbc30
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7045abc-ae9b-461e-a95e-286e7431d59f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7045abc-ae9b-461e-a95e-286e7431d59f
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7045abc-ae9b-461e-a95e-286e7431d59f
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-669611d2-032b-46a6-ba42-5944cb8c7993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-669611d2-032b-46a6-ba42-5944cb8c7993
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-669611d2-032b-46a6-ba42-5944cb8c7993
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-c064f18e-5792-4caf-b06f-4b4c3c022e04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c064f18e-5792-4caf-b06f-4b4c3c022e04
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c064f18e-5792-4caf-b06f-4b4c3c022e04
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e6d3bc0-d8c2-4467-9f77-a3ee2689bab1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e6d3bc0-d8c2-4467-9f77-a3ee2689bab1
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e6d3bc0-d8c2-4467-9f77-a3ee2689bab1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-257f6710-e72b-44e0-bdb8-58c1d25fc53f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-257f6710-e72b-44e0-bdb8-58c1d25fc53f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-257f6710-e72b-44e0-bdb8-58c1d25fc53f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d623577-99e7-4b40-b8ba-8032b01a7e33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d623577-99e7-4b40-b8ba-8032b01a7e33
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d623577-99e7-4b40-b8ba-8032b01a7e33
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9f5e8a2-cab6-46f9-adf3-f103d0e3a076

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9f5e8a2-cab6-46f9-adf3-f103d0e3a076
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9f5e8a2-cab6-46f9-adf3-f103d0e3a076
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-b72f4e9b-f956-4bb1-866b-aa9590304fd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b72f4e9b-f956-4bb1-866b-aa9590304fd7
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b72f4e9b-f956-4bb1-866b-aa9590304fd7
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-a742927f-d18b-47bd-a30b-bb062deada41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a742927f-d18b-47bd-a30b-bb062deada41
Content-Type: application/json

--- response: 429 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a742927f-d18b-47bd-a30b-bb062deada41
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a742927f-d18b-47bd-a30b-bb062deada41"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-b4eb6618-0081-4ab8-b706-4f38a0dab5f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4eb6618-0081-4ab8-b706-4f38a0dab5f6
Content-Type: application/json

--- request body ---
{"handle":"qa-3359cccbe9e5","password":"****"}

--- response: 429 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4eb6618-0081-4ab8-b706-4f38a0dab5f6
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
Content-Length: 240

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/auth/token","correlationId":"qa-b4eb6618-0081-4ab8-b706-4f38a0dab5f6"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-09cf48e3-293d-4468-acbe-19384d0abcca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09cf48e3-293d-4468-acbe-19384d0abcca
Content-Type: application/json

--- request body ---
{"handle":"qa-fe0cc10c1a43","displayName":"QA fe0cc10c1a43","password":"****","region":"eu"}

--- response: 429 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09cf48e3-293d-4468-acbe-19384d0abcca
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts","correlationId":"qa-09cf48e3-293d-4468-acbe-19384d0abcca"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-00b32efb-6d9b-4a79-9e3e-e87cc3d638c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00b32efb-6d9b-4a79-9e3e-e87cc3d638c8
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00b32efb-6d9b-4a79-9e3e-e87cc3d638c8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-00b32efb-6d9b-4a79-9e3e-e87cc3d638c8"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ea19c851-0d81-469f-9180-949ce9bd203d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea19c851-0d81-469f-9180-949ce9bd203d
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea19c851-0d81-469f-9180-949ce9bd203d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ea19c851-0d81-469f-9180-949ce9bd203d"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-81fb180f-f05e-4780-a239-ad3f7bf5bbb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81fb180f-f05e-4780-a239-ad3f7bf5bbb8
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81fb180f-f05e-4780-a239-ad3f7bf5bbb8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-81fb180f-f05e-4780-a239-ad3f7bf5bbb8"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-3359cccbe9e5
correlation: qa-ac059866-225b-433e-95c7-23e6a9e436ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac059866-225b-433e-95c7-23e6a9e436ea
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac059866-225b-433e-95c7-23e6a9e436ea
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-3359cccbe9e5","correlationId":"qa-ac059866-225b-433e-95c7-23e6a9e436ea"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-da4f7136-7eb0-4954-8e78-ec2ebfcab386

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da4f7136-7eb0-4954-8e78-ec2ebfcab386
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3359cccbe9e5","subject":"Probe","message":"Hi"}

--- response: 429 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da4f7136-7eb0-4954-8e78-ec2ebfcab386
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-da4f7136-7eb0-4954-8e78-ec2ebfcab386"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-31ec7a17-f342-4dc6-804e-8d20c8f5cd4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31ec7a17-f342-4dc6-804e-8d20c8f5cd4b
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31ec7a17-f342-4dc6-804e-8d20c8f5cd4b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-31ec7a17-f342-4dc6-804e-8d20c8f5cd4b"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621
correlation: qa-ed9edc84-d87f-4f40-a88c-e992b4dd5808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed9edc84-d87f-4f40-a88c-e992b4dd5808
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed9edc84-d87f-4f40-a88c-e992b4dd5808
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621","correlationId":"qa-ed9edc84-d87f-4f40-a88c-e992b4dd5808"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621/messages
correlation: qa-da364014-1446-4bf5-9955-b9b4523d6b69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da364014-1446-4bf5-9955-b9b4523d6b69
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da364014-1446-4bf5-9955-b9b4523d6b69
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621/messages","correlationId":"qa-da364014-1446-4bf5-9955-b9b4523d6b69"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621/messages
correlation: qa-e97e1982-8a0a-4118-9f95-99e9956064ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e97e1982-8a0a-4118-9f95-99e9956064ef
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e97e1982-8a0a-4118-9f95-99e9956064ef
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621/messages","correlationId":"qa-e97e1982-8a0a-4118-9f95-99e9956064ef"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621/read
correlation: qa-a3127080-1b7a-4ca2-8a8f-2d735d31271c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3127080-1b7a-4ca2-8a8f-2d735d31271c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3127080-1b7a-4ca2-8a8f-2d735d31271c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621/read","correlationId":"qa-a3127080-1b7a-4ca2-8a8f-2d735d31271c"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621/close
correlation: qa-0c4d5b66-9b1a-4ed7-8091-967e27ca695b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c4d5b66-9b1a-4ed7-8091-967e27ca695b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c4d5b66-9b1a-4ed7-8091-967e27ca695b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_b1a1e387-0264-49de-ba9f-0b2caf9c7621/close","correlationId":"qa-0c4d5b66-9b1a-4ed7-8091-967e27ca695b"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-e57b998f-4cfa-4916-8264-25a4175edf6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e57b998f-4cfa-4916-8264-25a4175edf6d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e57b998f-4cfa-4916-8264-25a4175edf6d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-e57b998f-4cfa-4916-8264-25a4175edf6d"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-16002762-6a25-474b-87c3-cada89a62fab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16002762-6a25-474b-87c3-cada89a62fab
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16002762-6a25-474b-87c3-cada89a62fab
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-16002762-6a25-474b-87c3-cada89a62fab"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cc2f694b-f7bd-4ab6-b764-2de2e7f5b345

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ddbbf5a78e8948ac9d8a158790f704b0
X-Correlation-Id: qa-cc2f694b-f7bd-4ab6-b764-2de2e7f5b345
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc2f694b-f7bd-4ab6-b764-2de2e7f5b345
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-cc2f694b-f7bd-4ab6-b764-2de2e7f5b345"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-7b24b9a0-1ed7-4576-8d5f-42ec03cf023d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b24b9a0-1ed7-4576-8d5f-42ec03cf023d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b24b9a0-1ed7-4576-8d5f-42ec03cf023d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-7b24b9a0-1ed7-4576-8d5f-42ec03cf023d"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c90a173-ad71-439f-a771-90270ba7a878

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c90a173-ad71-439f-a771-90270ba7a878
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c90a173-ad71-439f-a771-90270ba7a878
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1c90a173-ad71-439f-a771-90270ba7a878"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-49c897db-08e8-4911-83c4-7051ed8ad99b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49c897db-08e8-4911-83c4-7051ed8ad99b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49c897db-08e8-4911-83c4-7051ed8ad99b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-49c897db-08e8-4911-83c4-7051ed8ad99b"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a520342-71ec-4824-b3cb-342ab8da8580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a520342-71ec-4824-b3cb-342ab8da8580
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a520342-71ec-4824-b3cb-342ab8da8580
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7a520342-71ec-4824-b3cb-342ab8da8580"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a79645e-3003-42d6-90aa-cc9e03352f5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a79645e-3003-42d6-90aa-cc9e03352f5f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a79645e-3003-42d6-90aa-cc9e03352f5f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5a79645e-3003-42d6-90aa-cc9e03352f5f"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d734b09-0368-4771-9289-beb2e9b8115f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d734b09-0368-4771-9289-beb2e9b8115f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d734b09-0368-4771-9289-beb2e9b8115f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7d734b09-0368-4771-9289-beb2e9b8115f"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4c518fd-e2a7-47b1-b49f-9b0b704adf63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4c518fd-e2a7-47b1-b49f-9b0b704adf63
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4c518fd-e2a7-47b1-b49f-9b0b704adf63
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e4c518fd-e2a7-47b1-b49f-9b0b704adf63"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-8845a696-ff8e-4b29-9048-03d696c4ded0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8845a696-ff8e-4b29-9048-03d696c4ded0
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8845a696-ff8e-4b29-9048-03d696c4ded0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8845a696-ff8e-4b29-9048-03d696c4ded0"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba9fa60a-5be2-4c7b-9dad-a18983d97434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba9fa60a-5be2-4c7b-9dad-a18983d97434
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba9fa60a-5be2-4c7b-9dad-a18983d97434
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ba9fa60a-5be2-4c7b-9dad-a18983d97434"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c67b99a-5d0d-4dbc-8ffc-723d34379f42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c67b99a-5d0d-4dbc-8ffc-723d34379f42
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c67b99a-5d0d-4dbc-8ffc-723d34379f42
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6c67b99a-5d0d-4dbc-8ffc-723d34379f42"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-343a381f-9753-4fc7-9c48-9e0c39f28f94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-343a381f-9753-4fc7-9c48-9e0c39f28f94
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-343a381f-9753-4fc7-9c48-9e0c39f28f94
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-343a381f-9753-4fc7-9c48-9e0c39f28f94"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-f34622cc-7472-4b80-b72b-e3b8c342037e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f34622cc-7472-4b80-b72b-e3b8c342037e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f34622cc-7472-4b80-b72b-e3b8c342037e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f34622cc-7472-4b80-b72b-e3b8c342037e"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-defc6f81-ca83-4329-8f17-046f762439f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-defc6f81-ca83-4329-8f17-046f762439f2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-defc6f81-ca83-4329-8f17-046f762439f2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-defc6f81-ca83-4329-8f17-046f762439f2"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a6e8c5a-039e-4f04-9919-fad58b7d9a6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a6e8c5a-039e-4f04-9919-fad58b7d9a6b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a6e8c5a-039e-4f04-9919-fad58b7d9a6b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4a6e8c5a-039e-4f04-9919-fad58b7d9a6b"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf3e8350-ea70-443a-b6d2-a7f31e006f64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf3e8350-ea70-443a-b6d2-a7f31e006f64
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf3e8350-ea70-443a-b6d2-a7f31e006f64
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cf3e8350-ea70-443a-b6d2-a7f31e006f64"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-279cd628-e525-4390-9f61-4f7bc1e32173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-279cd628-e525-4390-9f61-4f7bc1e32173
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-279cd628-e525-4390-9f61-4f7bc1e32173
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

{"id":"acc_f43ee6be-5e2e-406f-a962-7d3d9fefecfa","handle":"qa-3359cccbe9e5","displayName":"QA 3359cccbe9e5","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.017654785Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-2f3f3f3c-789f-4222-96e4-d2d5d416ff63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f3f3f3c-789f-4222-96e4-d2d5d416ff63
Content-Type: application/json

--- request body ---
{"handle":"qa-2c706ef547ed","password":"****"}

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f3f3f3c-789f-4222-96e4-d2d5d416ff63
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0039a788-4d9e-43ca-b76c-f8e77b2ad03d"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d2f2a9e8-0178-4837-9176-1db551cbe001

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2f2a9e8-0178-4837-9176-1db551cbe001
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d2f2a9e8-0178-4837-9176-1db551cbe001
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
correlation: qa-57cc112e-6631-4493-babc-e0e6de9d12c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57cc112e-6631-4493-babc-e0e6de9d12c1
Content-Type: application/json

--- request body ---
{"handle":"qa-2c706ef547ed","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-57cc112e-6631-4493-babc-e0e6de9d12c1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-57cc112e-6631-4493-babc-e0e6de9d12c1"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ae0c0f19-27a5-4f79-adae-a77e7384afdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae0c0f19-27a5-4f79-adae-a77e7384afdf
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ae0c0f19-27a5-4f79-adae-a77e7384afdf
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
correlation: qa-4d63b6a8-31c0-47d2-86c6-b00f2281c57d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d63b6a8-31c0-47d2-86c6-b00f2281c57d
Content-Type: application/json

--- request body ---
{"handle":"qa-3359cccbe9e5","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d63b6a8-31c0-47d2-86c6-b00f2281c57d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d63b6a8-31c0-47d2-86c6-b00f2281c57d"}
```
