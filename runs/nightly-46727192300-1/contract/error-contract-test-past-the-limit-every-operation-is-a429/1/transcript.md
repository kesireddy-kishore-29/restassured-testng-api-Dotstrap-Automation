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
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-5c5e417f-376f-466c-b555-a5f228bb919c` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-20d72958-e070-4ae6-be5d-59a338a7c9bb` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-4f40eb7a-0b5f-4063-a66a-3bee01b317eb` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-df4b433e-fc15-471c-8290-a726ead6e5a4` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-abe26c4f-3bbb-47e7-af28-f2b674489dd1` |
| 6 | `GET /v1/accounts/me` | 200 | 19 | `qa-47244bcc-4286-4699-a1e6-2b27b56834da` |
| 7 | `GET /v1/accounts/me` | 200 | 15 | `qa-f1b0f333-67ee-4b8a-af88-f1ed877123b4` |
| 8 | `GET /v1/accounts/me` | 200 | 23 | `qa-0c4574dd-a358-4828-817e-d39fa8969e16` |
| 9 | `GET /v1/accounts/me` | 200 | 17 | `qa-1d7eb35d-d35d-4750-875d-7ef3b464b34d` |
| 10 | `GET /v1/accounts/me` | 200 | 22 | `qa-c246f7e3-f3fa-49a0-9aa3-5933498307a1` |
| 11 | `GET /v1/accounts/me` | 200 | 21 | `qa-baf63c32-ef69-4036-b2dd-91d8346dc409` |
| 12 | `GET /v1/accounts/me` | 200 | 42 | `qa-3c72c5b8-d497-4a63-8a3b-9f247925c763` |
| 13 | `GET /v1/accounts/me` | 200 | 20 | `qa-8711f531-4496-4089-a227-6da1ed4e7c7e` |
| 14 | `GET /v1/accounts/me` | 200 | 50 | `qa-1e8d0617-5b54-44dc-94a0-25b5c0275fc2` |
| 15 | `GET /v1/accounts/me` | 200 | 21 | `qa-c9f84fac-68c1-437e-bc54-0c0b31fc7dad` |
| 16 | `GET /v1/accounts/me` | 200 | 30 | `qa-e28ae49e-9331-4a0d-b142-4f85168fcb96` |
| 17 | `GET /v1/accounts/me` | 200 | 20 | `qa-af7dc440-9aa6-4748-8032-cbd4c53d8049` |
| 18 | `GET /v1/accounts/me` | 200 | 23 | `qa-44c45d6f-89e8-4965-821a-d2b8cb7d35d5` |
| 19 | `GET /v1/accounts/me` | 200 | 16 | `qa-3c213d30-f5e7-4c03-a726-813b6a8eb19d` |
| 20 | `GET /v1/accounts/me` | 200 | 23 | `qa-f0468fea-56cb-4661-8a13-bc6dacaf8ed3` |
| 21 | `GET /v1/accounts/me` | 200 | 35 | `qa-683d3c66-652a-43e7-9de5-eebca4a1a9fc` |
| 22 | `GET /v1/accounts/me` | 200 | 27 | `qa-564d937f-8f9c-4e52-9f65-48fbeb2823e0` |
| 23 | `GET /v1/accounts/me` | 200 | 25 | `qa-c849c4b1-cafa-4194-b68d-21eced4d1577` |
| 24 | `GET /v1/accounts/me` | 200 | 35 | `qa-2b0b4ba5-5c01-416d-8f1c-4217b55edc2b` |
| 25 | `GET /v1/accounts/me` | 200 | 10 | `qa-350fd84d-00e4-4f24-9088-00f0b8899da5` |
| 26 | `GET /v1/accounts/me` | 200 | 49 | `qa-4efab1b3-a793-44d3-aa09-04f1b9b0bad7` |
| 27 | `GET /v1/accounts/me` | 200 | 26 | `qa-8adf8c7f-1228-41ab-938e-be800dea4a0e` |
| 28 | `GET /v1/accounts/me` | 200 | 27 | `qa-607facab-4ec2-4626-918b-6d45a1c36eb4` |
| 29 | `GET /v1/accounts/me` | 200 | 14 | `qa-3b41a725-5cb2-4302-b8b8-12719608b947` |
| 30 | `GET /v1/accounts/me` | 200 | 31 | `qa-a442f0d0-62bc-4a51-ab22-62f67236eee6` |
| 31 | `GET /v1/accounts/me` | 200 | 15 | `qa-d73e4352-fb1c-4455-8402-1d3599b6a21c` |
| 32 | `GET /v1/accounts/me` | 200 | 14 | `qa-2ac8728d-9b55-4e51-94b1-90d788889d26` |
| 33 | `GET /v1/accounts/me` | 200 | 15 | `qa-fc13c9e6-85c2-4b34-bbc2-71300b1a6bbc` |
| 34 | `GET /v1/accounts/me` | 200 | 23 | `qa-93022588-97b2-48d3-9bd3-97276dadf73d` |
| 35 | `GET /v1/accounts/me` | 200 | 12 | `qa-e59ab70e-8cd7-46a0-bfed-4949bfff891e` |
| 36 | `GET /v1/accounts/me` | 200 | 21 | `qa-8e8ad64e-d5c3-4e8a-acd4-44962c5e86ff` |
| 37 | `GET /v1/accounts/me` | 200 | 13 | `qa-cf1fb258-9572-44b0-8ff5-dd3547dee7a1` |
| 38 | `GET /v1/accounts/me` | 200 | 13 | `qa-a6a3b438-57ba-4b31-a539-b8e388c427e0` |
| 39 | `GET /v1/accounts/me` | 200 | 22 | `qa-b00e4331-9eb4-4b84-9761-b1dae9883cdc` |
| 40 | `GET /v1/accounts/me` | 200 | 11 | `qa-c57e49a0-3cf6-49f3-b9f6-588684ed94d8` |
| 41 | `GET /v1/accounts/me` | 200 | 17 | `qa-b2d275a9-c25d-41fd-9c62-e8b63a675efe` |
| 42 | `GET /v1/accounts/me` | 200 | 15 | `qa-662ee640-dc60-4f36-b90c-036b12ca6535` |
| 43 | `GET /v1/accounts/me` | 200 | 20 | `qa-a591b802-ecbf-4bc2-9a44-d936011aba81` |
| 44 | `GET /v1/accounts/me` | 200 | 17 | `qa-c9439979-a1e4-4623-ab1f-c747aa456acf` |
| 45 | `GET /v1/accounts/me` | 200 | 12 | `qa-8237b613-80aa-45cd-b460-33056d337635` |
| 46 | `GET /v1/accounts/me` | 200 | 7 | `qa-aa21edab-9d85-4361-9f0a-916d730344c7` |
| 47 | `GET /v1/accounts/me` | 200 | 8 | `qa-2bff9de4-7bbe-43f7-aac8-f57ff3ff958d` |
| 48 | `GET /v1/accounts/me` | 200 | 15 | `qa-154f254c-7aeb-47dc-a503-1780e28f34a4` |
| 49 | `GET /v1/accounts/me` | 200 | 8 | `qa-13f818bd-e6a9-4d05-9e65-2702ec7d2649` |
| 50 | `GET /v1/accounts/me` | 200 | 17 | `qa-6a6b1b68-931e-43ef-a9b5-c98d4e66c602` |
| 51 | `GET /v1/accounts/me` | 200 | 10 | `qa-5af545f2-fdf3-4b0b-9cae-bcb981f99093` |
| 52 | `GET /v1/accounts/me` | 200 | 18 | `qa-7d0e0100-c974-4f23-950e-28d2ffb8ee68` |
| 53 | `GET /v1/accounts/me` | 200 | 26 | `qa-1be9e2b5-9414-443f-8b61-e59a7eb84dec` |
| 54 | `GET /v1/accounts/me` | 200 | 21 | `qa-3485d293-5316-4193-ae4d-d448bbf2f49f` |
| 55 | `GET /v1/accounts/me` | 200 | 31 | `qa-174e727d-1873-46d8-9ace-ecd9a15df2b4` |
| 56 | `GET /v1/accounts/me` | 200 | 20 | `qa-a8fc3deb-fd8e-495c-af9d-a26b7cf10e49` |
| 57 | `GET /v1/accounts/me` | 200 | 21 | `qa-268a54f9-c220-4327-b076-8ae5ed0a5273` |
| 58 | `GET /v1/accounts/me` | 200 | 13 | `qa-a28196dd-4a35-4d1a-908d-8d9b711ae077` |
| 59 | `GET /v1/accounts/me` | 200 | 14 | `qa-61cfa41f-754e-4f0e-9cee-f42d84cd5cde` |
| 60 | `GET /v1/accounts/me` | 200 | 11 | `qa-fd559e11-ccfc-481d-bf88-23f7469d3ff1` |
| 61 | `GET /v1/accounts/me` | 200 | 14 | `qa-c686e8d9-2410-43fb-90b4-81dac1167ed4` |
| 62 | `GET /v1/accounts/me` | 200 | 12 | `qa-aeab1864-1102-490f-a91a-2b9a8d8f4e5e` |
| 63 | `GET /v1/accounts/me` | 200 | 6 | `qa-0157b84a-6763-4b9f-9cf0-2fd66994eb3b` |
| 64 | `GET /v1/accounts/me` | 429 | 6 | `qa-d3a8a48b-bad8-4be7-aa0d-8aa5494cfb41` |
| 65 | `POST /v1/auth/token` | 429 | 7 | `qa-44c820b9-d042-4e3b-94b5-851d49f17ba6` |
| 66 | `POST /v1/accounts` | 429 | 4 | `qa-a195886b-31e3-4a54-b8a2-17ff1dd6a267` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-0f18c6ad-5736-41f9-93dd-82bd9fd2e1cf` |
| 68 | `PATCH /v1/accounts/me` | 429 | 7 | `qa-e695aefb-0e66-4e09-95f7-65663fbef033` |
| 69 | `DELETE /v1/accounts/me` | 429 | 6 | `qa-fd2ef2b6-42bf-468b-ba7f-0eca617c0f85` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 7 | `qa-c1481918-5046-433a-9cc8-b98a7d3a3632` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-89ea2074-c188-42ff-94b2-0414433f71f0` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-f856b03a-7c3e-4693-8d84-2455643955ba` |
| 73 | `GET /v1/conversations/{id}` | 429 | 5 | `qa-d7007f26-cdb0-4d6d-8ffb-47e0e2f86c07` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 5 | `qa-a8edf1cc-cdb4-4715-b541-e8064edf859b` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-f49a5521-0066-45f1-bfe1-0f774a1cb55e` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-a3cde77c-5272-4c2c-ae7b-6065dc288916` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-7b520fef-a5fd-4ab9-aad2-7a41858ebf3a` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-6c88c618-4bd8-4995-ad99-281a391ae413` |
| 79 | `GET /v1/credits/ledger` | 429 | 3 | `qa-118c35a4-34f4-4545-91a8-b5bfe1fb5901` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-32104a08-8959-497c-a807-86424807976a` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-d2895744-03ad-4b5b-9799-26fa17c5cb1d` |
| 82 | `GET /v1/accounts/me` | 429 | 5 | `qa-46e2f683-e1af-4b81-96f7-b6067b3e7e8c` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-346f0a2e-383b-4256-ab63-153c6b5c0e69` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-3c2a8444-bf97-4519-bfd0-949c0ec502b3` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-d9f7674b-f30b-4026-80b1-f47165e7af22` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-2198143c-9719-4e54-9088-e7db7382e600` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-a26e8bdb-c9b7-4caa-8fa5-f2592cbeb5c2` |
| 88 | `GET /v1/accounts/me` | 429 | 6 | `qa-b1ddc39b-1c30-4dd1-b6f9-acc5a154aa99` |
| 89 | `GET /v1/accounts/me` | 429 | 4 | `qa-c371cf01-75af-42fa-9ecf-3b65594f2099` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-8efba9c1-30b9-4883-a80f-b1e2842d0b2e` |
| 91 | `GET /v1/accounts/me` | 429 | 4 | `qa-6c22a0da-517c-41ef-883f-5312db6a8e0c` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-5149235b-1f5d-4506-8c48-245b57bfdad6` |
| 93 | `GET /v1/accounts/me` | 429 | 5 | `qa-04dc35d5-95ec-4335-ae3b-edb13e0d6799` |
| 94 | `GET /v1/accounts/me` | 429 | 6 | `qa-bc155c98-2c7a-4bb8-9620-97fd7bf1c4d3` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-13928ad7-64f3-495f-8c8d-999e77d5727e` |
| 96 | `GET /v1/accounts/me` | 200 | 5 | `qa-bd514170-2c35-49ce-a4bd-6e7d8148c1a6` |
| 97 | `POST /v1/auth/token` | 200 | 13 | `qa-d3778ffb-4f48-42bf-8abe-cb38ff10071f` |
| 98 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b5e3010b-869d-4da9-8d75-15e67214a978` |
| 99 | `POST /v1/auth/token` | 401 | 5 | `qa-e5146d92-bab8-4ab3-a0f4-8bca2230a4e5` |
| 100 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-7bd62fd3-2515-4888-9705-6a8c5ca28c8b` |
| 101 | `POST /v1/auth/token` | 401 | 4 | `qa-9adf330e-93b8-406f-908e-98a87fdd45d3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5c5e417f-376f-466c-b555-a5f228bb919c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c5e417f-376f-466c-b555-a5f228bb919c
Content-Type: application/json

--- request body ---
{"handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c5e417f-376f-466c-b555-a5f228bb919c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 7
Location: /v1/accounts/qa-530b6c5064b8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-20d72958-e070-4ae6-be5d-59a338a7c9bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20d72958-e070-4ae6-be5d-59a338a7c9bb
Content-Type: application/json

--- request body ---
{"handle":"qa-d59e36d33d52","displayName":"QA d59e36d33d52","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-20d72958-e070-4ae6-be5d-59a338a7c9bb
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
Location: /v1/accounts/qa-d59e36d33d52
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f5fd17f-f730-4b9d-917a-2d2871fea5fb","handle":"qa-d59e36d33d52","displayName":"QA d59e36d33d52","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.185956610Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4f40eb7a-0b5f-4063-a66a-3bee01b317eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f40eb7a-0b5f-4063-a66a-3bee01b317eb
Content-Type: application/json

--- request body ---
{"handle":"qa-530b6c5064b8","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f40eb7a-0b5f-4063-a66a-3bee01b317eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7291ab23-7af3-452e-ac37-894413f62651"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-df4b433e-fc15-471c-8290-a726ead6e5a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df4b433e-fc15-471c-8290-a726ead6e5a4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d59e36d33d52","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-df4b433e-fc15-471c-8290-a726ead6e5a4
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
Location: /v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_34408f9c-6a7b-49ac-9582-bd659838acd8","subject":"Error contract","status":"open","region":"eu","participants":["qa-530b6c5064b8","qa-d59e36d33d52"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.265580740Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-abe26c4f-3bbb-47e7-af28-f2b674489dd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abe26c4f-3bbb-47e7-af28-f2b674489dd1
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-abe26c4f-3bbb-47e7-af28-f2b674489dd1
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-47244bcc-4286-4699-a1e6-2b27b56834da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47244bcc-4286-4699-a1e6-2b27b56834da
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-47244bcc-4286-4699-a1e6-2b27b56834da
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1b0f333-67ee-4b8a-af88-f1ed877123b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1b0f333-67ee-4b8a-af88-f1ed877123b4
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1b0f333-67ee-4b8a-af88-f1ed877123b4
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c4574dd-a358-4828-817e-d39fa8969e16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c4574dd-a358-4828-817e-d39fa8969e16
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c4574dd-a358-4828-817e-d39fa8969e16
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d7eb35d-d35d-4750-875d-7ef3b464b34d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d7eb35d-d35d-4750-875d-7ef3b464b34d
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d7eb35d-d35d-4750-875d-7ef3b464b34d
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-c246f7e3-f3fa-49a0-9aa3-5933498307a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c246f7e3-f3fa-49a0-9aa3-5933498307a1
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c246f7e3-f3fa-49a0-9aa3-5933498307a1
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-baf63c32-ef69-4036-b2dd-91d8346dc409

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baf63c32-ef69-4036-b2dd-91d8346dc409
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-baf63c32-ef69-4036-b2dd-91d8346dc409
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c72c5b8-d497-4a63-8a3b-9f247925c763

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c72c5b8-d497-4a63-8a3b-9f247925c763
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c72c5b8-d497-4a63-8a3b-9f247925c763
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-8711f531-4496-4089-a227-6da1ed4e7c7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8711f531-4496-4089-a227-6da1ed4e7c7e
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8711f531-4496-4089-a227-6da1ed4e7c7e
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e8d0617-5b54-44dc-94a0-25b5c0275fc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e8d0617-5b54-44dc-94a0-25b5c0275fc2
Content-Type: application/json

--- response: 200 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e8d0617-5b54-44dc-94a0-25b5c0275fc2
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9f84fac-68c1-437e-bc54-0c0b31fc7dad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9f84fac-68c1-437e-bc54-0c0b31fc7dad
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9f84fac-68c1-437e-bc54-0c0b31fc7dad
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-e28ae49e-9331-4a0d-b142-4f85168fcb96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e28ae49e-9331-4a0d-b142-4f85168fcb96
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e28ae49e-9331-4a0d-b142-4f85168fcb96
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-af7dc440-9aa6-4748-8032-cbd4c53d8049

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af7dc440-9aa6-4748-8032-cbd4c53d8049
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-af7dc440-9aa6-4748-8032-cbd4c53d8049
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-44c45d6f-89e8-4965-821a-d2b8cb7d35d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44c45d6f-89e8-4965-821a-d2b8cb7d35d5
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-44c45d6f-89e8-4965-821a-d2b8cb7d35d5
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c213d30-f5e7-4c03-a726-813b6a8eb19d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c213d30-f5e7-4c03-a726-813b6a8eb19d
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c213d30-f5e7-4c03-a726-813b6a8eb19d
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0468fea-56cb-4661-8a13-bc6dacaf8ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0468fea-56cb-4661-8a13-bc6dacaf8ed3
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0468fea-56cb-4661-8a13-bc6dacaf8ed3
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-683d3c66-652a-43e7-9de5-eebca4a1a9fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-683d3c66-652a-43e7-9de5-eebca4a1a9fc
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-683d3c66-652a-43e7-9de5-eebca4a1a9fc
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-564d937f-8f9c-4e52-9f65-48fbeb2823e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-564d937f-8f9c-4e52-9f65-48fbeb2823e0
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-564d937f-8f9c-4e52-9f65-48fbeb2823e0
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-c849c4b1-cafa-4194-b68d-21eced4d1577

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c849c4b1-cafa-4194-b68d-21eced4d1577
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c849c4b1-cafa-4194-b68d-21eced4d1577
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b0b4ba5-5c01-416d-8f1c-4217b55edc2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b0b4ba5-5c01-416d-8f1c-4217b55edc2b
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b0b4ba5-5c01-416d-8f1c-4217b55edc2b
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-350fd84d-00e4-4f24-9088-00f0b8899da5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-350fd84d-00e4-4f24-9088-00f0b8899da5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-350fd84d-00e4-4f24-9088-00f0b8899da5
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-4efab1b3-a793-44d3-aa09-04f1b9b0bad7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4efab1b3-a793-44d3-aa09-04f1b9b0bad7
Content-Type: application/json

--- response: 200 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4efab1b3-a793-44d3-aa09-04f1b9b0bad7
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-8adf8c7f-1228-41ab-938e-be800dea4a0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8adf8c7f-1228-41ab-938e-be800dea4a0e
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8adf8c7f-1228-41ab-938e-be800dea4a0e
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-607facab-4ec2-4626-918b-6d45a1c36eb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-607facab-4ec2-4626-918b-6d45a1c36eb4
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-607facab-4ec2-4626-918b-6d45a1c36eb4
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b41a725-5cb2-4302-b8b8-12719608b947

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b41a725-5cb2-4302-b8b8-12719608b947
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b41a725-5cb2-4302-b8b8-12719608b947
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-a442f0d0-62bc-4a51-ab22-62f67236eee6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a442f0d0-62bc-4a51-ab22-62f67236eee6
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-a442f0d0-62bc-4a51-ab22-62f67236eee6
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-d73e4352-fb1c-4455-8402-1d3599b6a21c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d73e4352-fb1c-4455-8402-1d3599b6a21c
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d73e4352-fb1c-4455-8402-1d3599b6a21c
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ac8728d-9b55-4e51-94b1-90d788889d26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ac8728d-9b55-4e51-94b1-90d788889d26
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ac8728d-9b55-4e51-94b1-90d788889d26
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc13c9e6-85c2-4b34-bbc2-71300b1a6bbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc13c9e6-85c2-4b34-bbc2-71300b1a6bbc
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc13c9e6-85c2-4b34-bbc2-71300b1a6bbc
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-93022588-97b2-48d3-9bd3-97276dadf73d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93022588-97b2-48d3-9bd3-97276dadf73d
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-93022588-97b2-48d3-9bd3-97276dadf73d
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-e59ab70e-8cd7-46a0-bfed-4949bfff891e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e59ab70e-8cd7-46a0-bfed-4949bfff891e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-e59ab70e-8cd7-46a0-bfed-4949bfff891e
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e8ad64e-d5c3-4e8a-acd4-44962c5e86ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e8ad64e-d5c3-4e8a-acd4-44962c5e86ff
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e8ad64e-d5c3-4e8a-acd4-44962c5e86ff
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf1fb258-9572-44b0-8ff5-dd3547dee7a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf1fb258-9572-44b0-8ff5-dd3547dee7a1
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf1fb258-9572-44b0-8ff5-dd3547dee7a1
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6a3b438-57ba-4b31-a539-b8e388c427e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6a3b438-57ba-4b31-a539-b8e388c427e0
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6a3b438-57ba-4b31-a539-b8e388c427e0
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-b00e4331-9eb4-4b84-9761-b1dae9883cdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b00e4331-9eb4-4b84-9761-b1dae9883cdc
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b00e4331-9eb4-4b84-9761-b1dae9883cdc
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-c57e49a0-3cf6-49f3-b9f6-588684ed94d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c57e49a0-3cf6-49f3-b9f6-588684ed94d8
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c57e49a0-3cf6-49f3-b9f6-588684ed94d8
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2d275a9-c25d-41fd-9c62-e8b63a675efe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d275a9-c25d-41fd-9c62-e8b63a675efe
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2d275a9-c25d-41fd-9c62-e8b63a675efe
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-662ee640-dc60-4f36-b90c-036b12ca6535

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-662ee640-dc60-4f36-b90c-036b12ca6535
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-662ee640-dc60-4f36-b90c-036b12ca6535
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-a591b802-ecbf-4bc2-9a44-d936011aba81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a591b802-ecbf-4bc2-9a44-d936011aba81
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-a591b802-ecbf-4bc2-9a44-d936011aba81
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9439979-a1e4-4623-ab1f-c747aa456acf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9439979-a1e4-4623-ab1f-c747aa456acf
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9439979-a1e4-4623-ab1f-c747aa456acf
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-8237b613-80aa-45cd-b460-33056d337635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8237b613-80aa-45cd-b460-33056d337635
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8237b613-80aa-45cd-b460-33056d337635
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa21edab-9d85-4361-9f0a-916d730344c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa21edab-9d85-4361-9f0a-916d730344c7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa21edab-9d85-4361-9f0a-916d730344c7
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-2bff9de4-7bbe-43f7-aac8-f57ff3ff958d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bff9de4-7bbe-43f7-aac8-f57ff3ff958d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bff9de4-7bbe-43f7-aac8-f57ff3ff958d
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-154f254c-7aeb-47dc-a503-1780e28f34a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-154f254c-7aeb-47dc-a503-1780e28f34a4
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-154f254c-7aeb-47dc-a503-1780e28f34a4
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-13f818bd-e6a9-4d05-9e65-2702ec7d2649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13f818bd-e6a9-4d05-9e65-2702ec7d2649
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-13f818bd-e6a9-4d05-9e65-2702ec7d2649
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a6b1b68-931e-43ef-a9b5-c98d4e66c602

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a6b1b68-931e-43ef-a9b5-c98d4e66c602
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a6b1b68-931e-43ef-a9b5-c98d4e66c602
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-5af545f2-fdf3-4b0b-9cae-bcb981f99093

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5af545f2-fdf3-4b0b-9cae-bcb981f99093
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5af545f2-fdf3-4b0b-9cae-bcb981f99093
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d0e0100-c974-4f23-950e-28d2ffb8ee68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d0e0100-c974-4f23-950e-28d2ffb8ee68
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d0e0100-c974-4f23-950e-28d2ffb8ee68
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-1be9e2b5-9414-443f-8b61-e59a7eb84dec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1be9e2b5-9414-443f-8b61-e59a7eb84dec
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1be9e2b5-9414-443f-8b61-e59a7eb84dec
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-3485d293-5316-4193-ae4d-d448bbf2f49f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3485d293-5316-4193-ae4d-d448bbf2f49f
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-3485d293-5316-4193-ae4d-d448bbf2f49f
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-174e727d-1873-46d8-9ace-ecd9a15df2b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-174e727d-1873-46d8-9ace-ecd9a15df2b4
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-174e727d-1873-46d8-9ace-ecd9a15df2b4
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8fc3deb-fd8e-495c-af9d-a26b7cf10e49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8fc3deb-fd8e-495c-af9d-a26b7cf10e49
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8fc3deb-fd8e-495c-af9d-a26b7cf10e49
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-268a54f9-c220-4327-b076-8ae5ed0a5273

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-268a54f9-c220-4327-b076-8ae5ed0a5273
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-268a54f9-c220-4327-b076-8ae5ed0a5273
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-a28196dd-4a35-4d1a-908d-8d9b711ae077

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a28196dd-4a35-4d1a-908d-8d9b711ae077
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a28196dd-4a35-4d1a-908d-8d9b711ae077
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-61cfa41f-754e-4f0e-9cee-f42d84cd5cde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61cfa41f-754e-4f0e-9cee-f42d84cd5cde
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-61cfa41f-754e-4f0e-9cee-f42d84cd5cde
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd559e11-ccfc-481d-bf88-23f7469d3ff1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd559e11-ccfc-481d-bf88-23f7469d3ff1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd559e11-ccfc-481d-bf88-23f7469d3ff1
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-c686e8d9-2410-43fb-90b4-81dac1167ed4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c686e8d9-2410-43fb-90b4-81dac1167ed4
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-c686e8d9-2410-43fb-90b4-81dac1167ed4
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-aeab1864-1102-490f-a91a-2b9a8d8f4e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aeab1864-1102-490f-a91a-2b9a8d8f4e5e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-aeab1864-1102-490f-a91a-2b9a8d8f4e5e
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-0157b84a-6763-4b9f-9cf0-2fd66994eb3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0157b84a-6763-4b9f-9cf0-2fd66994eb3b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-0157b84a-6763-4b9f-9cf0-2fd66994eb3b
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3a8a48b-bad8-4be7-aa0d-8aa5494cfb41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3a8a48b-bad8-4be7-aa0d-8aa5494cfb41
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3a8a48b-bad8-4be7-aa0d-8aa5494cfb41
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d3a8a48b-bad8-4be7-aa0d-8aa5494cfb41"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-44c820b9-d042-4e3b-94b5-851d49f17ba6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44c820b9-d042-4e3b-94b5-851d49f17ba6
Content-Type: application/json

--- request body ---
{"handle":"qa-530b6c5064b8","password":"****"}

--- response: 429 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44c820b9-d042-4e3b-94b5-851d49f17ba6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/auth/token","correlationId":"qa-44c820b9-d042-4e3b-94b5-851d49f17ba6"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-a195886b-31e3-4a54-b8a2-17ff1dd6a267

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a195886b-31e3-4a54-b8a2-17ff1dd6a267
Content-Type: application/json

--- request body ---
{"handle":"qa-c343eb1a9d54","displayName":"QA c343eb1a9d54","password":"****","region":"eu"}

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a195886b-31e3-4a54-b8a2-17ff1dd6a267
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts","correlationId":"qa-a195886b-31e3-4a54-b8a2-17ff1dd6a267"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f18c6ad-5736-41f9-93dd-82bd9fd2e1cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f18c6ad-5736-41f9-93dd-82bd9fd2e1cf
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f18c6ad-5736-41f9-93dd-82bd9fd2e1cf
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0f18c6ad-5736-41f9-93dd-82bd9fd2e1cf"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-e695aefb-0e66-4e09-95f7-65663fbef033

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e695aefb-0e66-4e09-95f7-65663fbef033
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e695aefb-0e66-4e09-95f7-65663fbef033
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e695aefb-0e66-4e09-95f7-65663fbef033"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd2ef2b6-42bf-468b-ba7f-0eca617c0f85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd2ef2b6-42bf-468b-ba7f-0eca617c0f85
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd2ef2b6-42bf-468b-ba7f-0eca617c0f85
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fd2ef2b6-42bf-468b-ba7f-0eca617c0f85"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-530b6c5064b8
correlation: qa-c1481918-5046-433a-9cc8-b98a7d3a3632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1481918-5046-433a-9cc8-b98a7d3a3632
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1481918-5046-433a-9cc8-b98a7d3a3632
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-530b6c5064b8","correlationId":"qa-c1481918-5046-433a-9cc8-b98a7d3a3632"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-89ea2074-c188-42ff-94b2-0414433f71f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89ea2074-c188-42ff-94b2-0414433f71f0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-530b6c5064b8","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89ea2074-c188-42ff-94b2-0414433f71f0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-89ea2074-c188-42ff-94b2-0414433f71f0"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-f856b03a-7c3e-4693-8d84-2455643955ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f856b03a-7c3e-4693-8d84-2455643955ba
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f856b03a-7c3e-4693-8d84-2455643955ba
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-f856b03a-7c3e-4693-8d84-2455643955ba"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8
correlation: qa-d7007f26-cdb0-4d6d-8ffb-47e0e2f86c07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7007f26-cdb0-4d6d-8ffb-47e0e2f86c07
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7007f26-cdb0-4d6d-8ffb-47e0e2f86c07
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8","correlationId":"qa-d7007f26-cdb0-4d6d-8ffb-47e0e2f86c07"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8/messages
correlation: qa-a8edf1cc-cdb4-4715-b541-e8064edf859b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8edf1cc-cdb4-4715-b541-e8064edf859b
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8edf1cc-cdb4-4715-b541-e8064edf859b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8/messages","correlationId":"qa-a8edf1cc-cdb4-4715-b541-e8064edf859b"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8/messages
correlation: qa-f49a5521-0066-45f1-bfe1-0f774a1cb55e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f49a5521-0066-45f1-bfe1-0f774a1cb55e
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f49a5521-0066-45f1-bfe1-0f774a1cb55e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8/messages","correlationId":"qa-f49a5521-0066-45f1-bfe1-0f774a1cb55e"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8/read
correlation: qa-a3cde77c-5272-4c2c-ae7b-6065dc288916

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3cde77c-5272-4c2c-ae7b-6065dc288916
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3cde77c-5272-4c2c-ae7b-6065dc288916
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8/read","correlationId":"qa-a3cde77c-5272-4c2c-ae7b-6065dc288916"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8/close
correlation: qa-7b520fef-a5fd-4ab9-aad2-7a41858ebf3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b520fef-a5fd-4ab9-aad2-7a41858ebf3a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b520fef-a5fd-4ab9-aad2-7a41858ebf3a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_34408f9c-6a7b-49ac-9582-bd659838acd8/close","correlationId":"qa-7b520fef-a5fd-4ab9-aad2-7a41858ebf3a"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-6c88c618-4bd8-4995-ad99-281a391ae413

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c88c618-4bd8-4995-ad99-281a391ae413
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c88c618-4bd8-4995-ad99-281a391ae413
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-6c88c618-4bd8-4995-ad99-281a391ae413"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-118c35a4-34f4-4545-91a8-b5bfe1fb5901

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-118c35a4-34f4-4545-91a8-b5bfe1fb5901
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-118c35a4-34f4-4545-91a8-b5bfe1fb5901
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-118c35a4-34f4-4545-91a8-b5bfe1fb5901"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-32104a08-8959-497c-a807-86424807976a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-aac02b7dc7be462baafcf1467b17f2c0
X-Correlation-Id: qa-32104a08-8959-497c-a807-86424807976a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-32104a08-8959-497c-a807-86424807976a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-32104a08-8959-497c-a807-86424807976a"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-d2895744-03ad-4b5b-9799-26fa17c5cb1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2895744-03ad-4b5b-9799-26fa17c5cb1d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2895744-03ad-4b5b-9799-26fa17c5cb1d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-d2895744-03ad-4b5b-9799-26fa17c5cb1d"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-46e2f683-e1af-4b81-96f7-b6067b3e7e8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46e2f683-e1af-4b81-96f7-b6067b3e7e8c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-46e2f683-e1af-4b81-96f7-b6067b3e7e8c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-46e2f683-e1af-4b81-96f7-b6067b3e7e8c"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-346f0a2e-383b-4256-ab63-153c6b5c0e69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-346f0a2e-383b-4256-ab63-153c6b5c0e69
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-346f0a2e-383b-4256-ab63-153c6b5c0e69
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-346f0a2e-383b-4256-ab63-153c6b5c0e69"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c2a8444-bf97-4519-bfd0-949c0ec502b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c2a8444-bf97-4519-bfd0-949c0ec502b3
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c2a8444-bf97-4519-bfd0-949c0ec502b3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3c2a8444-bf97-4519-bfd0-949c0ec502b3"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9f7674b-f30b-4026-80b1-f47165e7af22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9f7674b-f30b-4026-80b1-f47165e7af22
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d9f7674b-f30b-4026-80b1-f47165e7af22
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d9f7674b-f30b-4026-80b1-f47165e7af22"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-2198143c-9719-4e54-9088-e7db7382e600

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2198143c-9719-4e54-9088-e7db7382e600
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2198143c-9719-4e54-9088-e7db7382e600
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2198143c-9719-4e54-9088-e7db7382e600"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-a26e8bdb-c9b7-4caa-8fa5-f2592cbeb5c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a26e8bdb-c9b7-4caa-8fa5-f2592cbeb5c2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a26e8bdb-c9b7-4caa-8fa5-f2592cbeb5c2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a26e8bdb-c9b7-4caa-8fa5-f2592cbeb5c2"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-b1ddc39b-1c30-4dd1-b6f9-acc5a154aa99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1ddc39b-1c30-4dd1-b6f9-acc5a154aa99
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1ddc39b-1c30-4dd1-b6f9-acc5a154aa99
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b1ddc39b-1c30-4dd1-b6f9-acc5a154aa99"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-c371cf01-75af-42fa-9ecf-3b65594f2099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c371cf01-75af-42fa-9ecf-3b65594f2099
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c371cf01-75af-42fa-9ecf-3b65594f2099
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c371cf01-75af-42fa-9ecf-3b65594f2099"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-8efba9c1-30b9-4883-a80f-b1e2842d0b2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8efba9c1-30b9-4883-a80f-b1e2842d0b2e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8efba9c1-30b9-4883-a80f-b1e2842d0b2e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8efba9c1-30b9-4883-a80f-b1e2842d0b2e"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c22a0da-517c-41ef-883f-5312db6a8e0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c22a0da-517c-41ef-883f-5312db6a8e0c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c22a0da-517c-41ef-883f-5312db6a8e0c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6c22a0da-517c-41ef-883f-5312db6a8e0c"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-5149235b-1f5d-4506-8c48-245b57bfdad6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5149235b-1f5d-4506-8c48-245b57bfdad6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5149235b-1f5d-4506-8c48-245b57bfdad6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5149235b-1f5d-4506-8c48-245b57bfdad6"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-04dc35d5-95ec-4335-ae3b-edb13e0d6799

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04dc35d5-95ec-4335-ae3b-edb13e0d6799
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04dc35d5-95ec-4335-ae3b-edb13e0d6799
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-04dc35d5-95ec-4335-ae3b-edb13e0d6799"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc155c98-2c7a-4bb8-9620-97fd7bf1c4d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc155c98-2c7a-4bb8-9620-97fd7bf1c4d3
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc155c98-2c7a-4bb8-9620-97fd7bf1c4d3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bc155c98-2c7a-4bb8-9620-97fd7bf1c4d3"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-13928ad7-64f3-495f-8c8d-999e77d5727e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13928ad7-64f3-495f-8c8d-999e77d5727e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13928ad7-64f3-495f-8c8d-999e77d5727e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-13928ad7-64f3-495f-8c8d-999e77d5727e"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd514170-2c35-49ce-a4bd-6e7d8148c1a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd514170-2c35-49ce-a4bd-6e7d8148c1a6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd514170-2c35-49ce-a4bd-6e7d8148c1a6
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

{"id":"acc_7291ab23-7af3-452e-ac37-894413f62651","handle":"qa-530b6c5064b8","displayName":"QA 530b6c5064b8","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.092422047Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-d3778ffb-4f48-42bf-8abe-cb38ff10071f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3778ffb-4f48-42bf-8abe-cb38ff10071f
Content-Type: application/json

--- request body ---
{"handle":"qa-d59e36d33d52","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3778ffb-4f48-42bf-8abe-cb38ff10071f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f5fd17f-f730-4b9d-917a-2d2871fea5fb"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b5e3010b-869d-4da9-8d75-15e67214a978

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5e3010b-869d-4da9-8d75-15e67214a978
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b5e3010b-869d-4da9-8d75-15e67214a978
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
correlation: qa-e5146d92-bab8-4ab3-a0f4-8bca2230a4e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5146d92-bab8-4ab3-a0f4-8bca2230a4e5
Content-Type: application/json

--- request body ---
{"handle":"qa-d59e36d33d52","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5146d92-bab8-4ab3-a0f4-8bca2230a4e5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5146d92-bab8-4ab3-a0f4-8bca2230a4e5"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7bd62fd3-2515-4888-9705-6a8c5ca28c8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bd62fd3-2515-4888-9705-6a8c5ca28c8b
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7bd62fd3-2515-4888-9705-6a8c5ca28c8b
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
correlation: qa-9adf330e-93b8-406f-908e-98a87fdd45d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9adf330e-93b8-406f-908e-98a87fdd45d3
Content-Type: application/json

--- request body ---
{"handle":"qa-530b6c5064b8","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9adf330e-93b8-406f-908e-98a87fdd45d3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9adf330e-93b8-406f-908e-98a87fdd45d3"}
```
