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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-51766f9c-0c6b-42ce-a67e-faef39cc94d8` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-367f26ed-be4c-4f7e-bdae-5dd79c6784ec` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-ca85a11e-d7c3-4ad1-bfe3-580474e57dfc` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-3f611193-dd22-4124-914b-ee8889efb3f1` |
| 5 | `GET /v1/accounts/me` | 200 | 22 | `qa-486ba3f8-2226-47a5-8ad9-1d653d00efcd` |
| 6 | `GET /v1/accounts/me` | 200 | 22 | `qa-f3d8b6e2-e066-43f2-bad0-c111a4483aad` |
| 7 | `GET /v1/accounts/me` | 200 | 17 | `qa-8e0c69fa-6edd-4b70-a87e-62312565ed27` |
| 8 | `GET /v1/accounts/me` | 200 | 45 | `qa-2b2c0c8a-8bcd-4b89-b0b2-6d5423966b2c` |
| 9 | `GET /v1/accounts/me` | 200 | 31 | `qa-b2d2c3d9-dd4e-46b2-bc99-1930d0d0b60b` |
| 10 | `GET /v1/accounts/me` | 200 | 19 | `qa-150933b1-f094-424c-924b-f03567dcefd9` |
| 11 | `GET /v1/accounts/me` | 200 | 14 | `qa-2c09a669-7bf9-48e1-9488-336d287a89e6` |
| 12 | `GET /v1/accounts/me` | 200 | 28 | `qa-197a4d58-c123-449b-bb74-acedb5427c29` |
| 13 | `GET /v1/accounts/me` | 200 | 10 | `qa-f3b40390-c404-4ea8-a529-c8eb2f0d3e88` |
| 14 | `GET /v1/accounts/me` | 200 | 11 | `qa-dd72bff9-571c-4e7c-a95e-5ec3424a6070` |
| 15 | `GET /v1/accounts/me` | 200 | 40 | `qa-d052597f-098f-4313-8258-40c48d97c50a` |
| 16 | `GET /v1/accounts/me` | 200 | 24 | `qa-a2c7c0ff-7cd6-4378-bd31-ef505c4fa503` |
| 17 | `GET /v1/accounts/me` | 200 | 21 | `qa-d12a84a2-376b-4952-b180-ced1fa0397df` |
| 18 | `GET /v1/accounts/me` | 200 | 32 | `qa-3a476f17-561c-497e-9dd3-8c0907dca7bd` |
| 19 | `GET /v1/accounts/me` | 200 | 13 | `qa-f59cfcbc-459e-4c6a-af30-bb0df6821b16` |
| 20 | `GET /v1/accounts/me` | 200 | 12 | `qa-7b8a8773-ad5b-4af8-9ac1-4b2e74f01972` |
| 21 | `GET /v1/accounts/me` | 200 | 13 | `qa-7b15ccae-f05e-48a4-abec-e6e1d9e3959c` |
| 22 | `GET /v1/accounts/me` | 200 | 18 | `qa-a1e888b8-f169-4e06-9709-9f9fb4187bd8` |
| 23 | `GET /v1/accounts/me` | 200 | 28 | `qa-421888da-58e0-45ee-aabd-79cd2eea4d97` |
| 24 | `GET /v1/accounts/me` | 200 | 29 | `qa-769531e0-f9b5-4c3f-a33e-ef94a1acd27f` |
| 25 | `GET /v1/accounts/me` | 200 | 17 | `qa-84abfdf3-1b7a-4e22-89f4-bda2022b2a82` |
| 26 | `GET /v1/accounts/me` | 200 | 58 | `qa-c10f3cbe-7e1a-4ada-83e7-451abde962a6` |
| 27 | `GET /v1/accounts/me` | 200 | 39 | `qa-53de73fa-0280-4ddb-b981-238a4dc954cf` |
| 28 | `GET /v1/accounts/me` | 200 | 21 | `qa-54e7b3f1-1211-4124-88cf-57fac008a80c` |
| 29 | `GET /v1/accounts/me` | 200 | 28 | `qa-5d4dd099-5836-47a7-844e-26acf1702f90` |
| 30 | `GET /v1/accounts/me` | 200 | 9 | `qa-4883fcad-ca0e-4ed7-8ba3-7edfa0778cf7` |
| 31 | `GET /v1/accounts/me` | 200 | 14 | `qa-0339060e-0235-4a78-9712-a4ecd522e9c0` |
| 32 | `GET /v1/accounts/me` | 200 | 13 | `qa-c521f68e-d5e6-4035-8fe5-c4b7bfa320ff` |
| 33 | `GET /v1/accounts/me` | 200 | 18 | `qa-9e81402c-315c-4409-ab66-dd2b3c1d799b` |
| 34 | `GET /v1/accounts/me` | 200 | 23 | `qa-4499145a-3499-4868-8e9c-e2c9a0dc21a9` |
| 35 | `GET /v1/accounts/me` | 200 | 21 | `qa-23059691-8be7-4c15-a208-a795619f106e` |
| 36 | `GET /v1/accounts/me` | 200 | 13 | `qa-fd7c0496-1d3c-4801-85e1-06f3686198f2` |
| 37 | `GET /v1/accounts/me` | 200 | 25 | `qa-33ce735c-2bd9-4511-b038-7b2b63146fed` |
| 38 | `GET /v1/accounts/me` | 200 | 14 | `qa-e79f193d-9d00-4f33-92a8-820f79883e82` |
| 39 | `GET /v1/accounts/me` | 200 | 23 | `qa-c5e11f66-1c76-490a-bf0c-0f4af84f8466` |
| 40 | `GET /v1/accounts/me` | 200 | 20 | `qa-525c4632-f363-4486-bcc5-04544d96beeb` |
| 41 | `GET /v1/accounts/me` | 200 | 17 | `qa-63d000dc-84b8-415a-bca8-eca04abe702a` |
| 42 | `GET /v1/accounts/me` | 200 | 17 | `qa-b43d098c-6be2-4faf-a07c-e730c343576a` |
| 43 | `GET /v1/accounts/me` | 200 | 6 | `qa-fbcc230c-175d-4265-9cc3-5e9fe3815b7e` |
| 44 | `GET /v1/accounts/me` | 200 | 14 | `qa-cf6e8c3b-5c84-4c85-ab90-128238f154f3` |
| 45 | `GET /v1/accounts/me` | 200 | 9 | `qa-d2f1b179-05b1-4d07-95fd-6ee95bbf771b` |
| 46 | `GET /v1/accounts/me` | 200 | 13 | `qa-848ccd19-7972-4001-88f9-e552a2df2c86` |
| 47 | `GET /v1/accounts/me` | 200 | 12 | `qa-e6c767ba-9398-4036-a694-77c796366464` |
| 48 | `GET /v1/accounts/me` | 200 | 13 | `qa-f151090a-8cfc-48dd-85ff-06e4e14adbee` |
| 49 | `GET /v1/accounts/me` | 200 | 12 | `qa-7a22b20f-e9ee-4f0d-bbc3-95815a498485` |
| 50 | `GET /v1/accounts/me` | 200 | 14 | `qa-ec4f6810-79a3-45fc-817e-53b33d01ff77` |
| 51 | `GET /v1/accounts/me` | 200 | 12 | `qa-2902a017-a562-4916-adcf-25e17b01a739` |
| 52 | `GET /v1/accounts/me` | 200 | 3 | `qa-141602c0-c54c-4fbd-93ba-f4c1508d5c59` |
| 53 | `GET /v1/accounts/me` | 200 | 17 | `qa-8be39d86-f1ae-4ca0-9aab-342932f4efcf` |
| 54 | `GET /v1/accounts/me` | 200 | 15 | `qa-b0331816-1428-4694-ab1d-2bc1349730e1` |
| 55 | `GET /v1/accounts/me` | 200 | 8 | `qa-6ab2241e-8976-4b2f-acab-3a56fa146f50` |
| 56 | `GET /v1/accounts/me` | 200 | 8 | `qa-bc13a8ca-f892-413e-bfac-ce37b280ff64` |
| 57 | `GET /v1/accounts/me` | 200 | 19 | `qa-5f2e3e68-f062-44c7-8100-4845b0beb542` |
| 58 | `GET /v1/accounts/me` | 200 | 7 | `qa-5ef6f694-9e23-47ce-8b7c-1fd2fad76f91` |
| 59 | `GET /v1/accounts/me` | 200 | 8 | `qa-13c328f5-74cc-4b38-bbbb-1f17740d77f8` |
| 60 | `GET /v1/accounts/me` | 200 | 9 | `qa-6f91a4d7-2291-4bbe-a44e-64e87e19b932` |
| 61 | `GET /v1/accounts/me` | 200 | 6 | `qa-70dc8348-9e29-4ee5-9d95-793c017983fa` |
| 62 | `GET /v1/accounts/me` | 200 | 8 | `qa-39f9fa93-b035-43c4-a3d5-7e86ea39852e` |
| 63 | `GET /v1/accounts/me` | 200 | 9 | `qa-2273e978-5707-4af0-868e-eec219294989` |
| 64 | `GET /v1/accounts/me` | 429 | 10 | `qa-3dea390f-c251-4df5-82d7-1f11ff0ea80a` |
| 65 | `POST /v1/auth/token` | 429 | 8 | `qa-7a732387-9aa9-4975-bfe2-694057bebb0d` |
| 66 | `POST /v1/accounts` | 429 | 6 | `qa-55da7b68-25b2-4ea2-844a-125a1657e4fa` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-2ea4fe08-3f02-4721-adc1-48539f6af21d` |
| 68 | `PATCH /v1/accounts/me` | 429 | 5 | `qa-3d7196a2-db5b-47c8-b453-a4f53f8ab7ff` |
| 69 | `DELETE /v1/accounts/me` | 429 | 6 | `qa-9806b851-45f3-439b-9590-9c9bb5c4c414` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 6 | `qa-039b425c-4daf-415e-9f04-6920ca61d93d` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-53ef1746-081f-41a1-aac9-d4c059e98fd8` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-e0021c0c-5fa5-42d2-9b8e-3c4cd7a864e8` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-571fe064-2d77-4644-847a-4f54f91adf12` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 6 | `qa-d96f2d5b-86c0-4fa4-b101-db08627c4a6b` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 6 | `qa-01db8017-6c98-4dbf-901a-a9da13597e3d` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-2b512e56-989d-4e78-817e-7e7f7dd66e76` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-43550d72-3ac4-4248-aec4-87de33851a75` |
| 78 | `GET /v1/credits/balance` | 429 | 6 | `qa-43697cf5-9231-4e68-930c-25289a0d8460` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-4c07b2ad-bb69-4be7-b9b2-a90a26ea3b13` |
| 80 | `POST /v1/credits/purchases` | 429 | 5 | `qa-6ac17173-fc2b-4642-8acf-10537bbbdd75` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-a745ab18-819a-453a-9d60-cddc4a6c580c` |
| 82 | `GET /v1/accounts/me` | 429 | 5 | `qa-9b8dd364-938a-4696-9d0d-c75c09f4d49d` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-b7642ecc-9184-43db-8eef-98817142a387` |
| 84 | `GET /v1/accounts/me` | 429 | 4 | `qa-35e62ead-41c2-402f-9fbb-b7ea64b7e25b` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-af414870-7da3-466a-b097-158e33b8f475` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-e0d5c683-b7fa-4f93-a905-e9637b1fa42d` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-50e446e6-4217-464a-b5b1-2f405c9aae1c` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-60a478f5-de47-4523-9b61-921ea60fece3` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-177cf40a-9e57-42f1-9ba0-6100ded8c642` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-1e8267ef-52b6-4efd-b94f-a0da002bf331` |
| 91 | `GET /v1/accounts/me` | 429 | 5 | `qa-65b97b2b-a2a5-4431-b4ae-d44919660e26` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-3f8df4e2-31c4-4b47-924f-e6b536fc021c` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-efc5b88b-1dc6-4f40-af4b-a8cbfa1dea92` |
| 94 | `GET /v1/accounts/me` | 429 | 5 | `qa-79f34426-a325-4693-aca3-1cf782089a20` |
| 95 | `GET /v1/accounts/me` | 429 | 5 | `qa-bfb3b8b3-c7d6-4915-b99f-f30ff73739e5` |
| 96 | `GET /v1/accounts/me` | 200 | 5 | `qa-563ff192-0f4a-4696-85af-260c62336b10` |
| 97 | `POST /v1/auth/token` | 200 | 12 | `qa-88bd26bd-17d2-414c-b429-f9ec535b4127` |
| 98 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7d004b31-7458-4956-b40f-a64a0517d926` |
| 99 | `POST /v1/auth/token` | 401 | 7 | `qa-45d2b8ea-38b1-4e84-bff3-1e287f19253d` |
| 100 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-af58bbb9-4297-4f7b-ac9b-a034a678fa53` |
| 101 | `POST /v1/auth/token` | 401 | 5 | `qa-dcbaa084-1ef2-4816-bff7-c3e6029225cf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-51766f9c-0c6b-42ce-a67e-faef39cc94d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51766f9c-0c6b-42ce-a67e-faef39cc94d8
Content-Type: application/json

--- request body ---
{"handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-51766f9c-0c6b-42ce-a67e-faef39cc94d8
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
Location: /v1/accounts/qa-29c2c75a1492
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-367f26ed-be4c-4f7e-bdae-5dd79c6784ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-367f26ed-be4c-4f7e-bdae-5dd79c6784ec
Content-Type: application/json

--- request body ---
{"handle":"qa-8b9016f0b08f","displayName":"QA 8b9016f0b08f","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-367f26ed-be4c-4f7e-bdae-5dd79c6784ec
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
Location: /v1/accounts/qa-8b9016f0b08f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3d8a57e-fdf6-4b95-8b3b-07e4ffaa2c81","handle":"qa-8b9016f0b08f","displayName":"QA 8b9016f0b08f","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.378546487Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ca85a11e-d7c3-4ad1-bfe3-580474e57dfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca85a11e-d7c3-4ad1-bfe3-580474e57dfc
Content-Type: application/json

--- request body ---
{"handle":"qa-29c2c75a1492","password":"****"}

--- response: 200 in 56 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca85a11e-d7c3-4ad1-bfe3-580474e57dfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b863feb3-44d1-462f-946f-b996270e01a0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3f611193-dd22-4124-914b-ee8889efb3f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f611193-dd22-4124-914b-ee8889efb3f1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8b9016f0b08f","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f611193-dd22-4124-914b-ee8889efb3f1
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
Location: /v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_54faa9f1-8564-4b02-a9df-b1c40265e388","subject":"Error contract","status":"open","region":"eu","participants":["qa-29c2c75a1492","qa-8b9016f0b08f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.522990732Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-486ba3f8-2226-47a5-8ad9-1d653d00efcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-486ba3f8-2226-47a5-8ad9-1d653d00efcd
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-486ba3f8-2226-47a5-8ad9-1d653d00efcd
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3d8b6e2-e066-43f2-bad0-c111a4483aad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3d8b6e2-e066-43f2-bad0-c111a4483aad
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3d8b6e2-e066-43f2-bad0-c111a4483aad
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e0c69fa-6edd-4b70-a87e-62312565ed27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e0c69fa-6edd-4b70-a87e-62312565ed27
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e0c69fa-6edd-4b70-a87e-62312565ed27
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b2c0c8a-8bcd-4b89-b0b2-6d5423966b2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b2c0c8a-8bcd-4b89-b0b2-6d5423966b2c
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b2c0c8a-8bcd-4b89-b0b2-6d5423966b2c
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2d2c3d9-dd4e-46b2-bc99-1930d0d0b60b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d2c3d9-dd4e-46b2-bc99-1930d0d0b60b
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2d2c3d9-dd4e-46b2-bc99-1930d0d0b60b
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-150933b1-f094-424c-924b-f03567dcefd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-150933b1-f094-424c-924b-f03567dcefd9
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-150933b1-f094-424c-924b-f03567dcefd9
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c09a669-7bf9-48e1-9488-336d287a89e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c09a669-7bf9-48e1-9488-336d287a89e6
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c09a669-7bf9-48e1-9488-336d287a89e6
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-197a4d58-c123-449b-bb74-acedb5427c29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-197a4d58-c123-449b-bb74-acedb5427c29
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-197a4d58-c123-449b-bb74-acedb5427c29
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3b40390-c404-4ea8-a529-c8eb2f0d3e88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3b40390-c404-4ea8-a529-c8eb2f0d3e88
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3b40390-c404-4ea8-a529-c8eb2f0d3e88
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd72bff9-571c-4e7c-a95e-5ec3424a6070

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd72bff9-571c-4e7c-a95e-5ec3424a6070
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd72bff9-571c-4e7c-a95e-5ec3424a6070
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-d052597f-098f-4313-8258-40c48d97c50a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d052597f-098f-4313-8258-40c48d97c50a
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-d052597f-098f-4313-8258-40c48d97c50a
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-a2c7c0ff-7cd6-4378-bd31-ef505c4fa503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2c7c0ff-7cd6-4378-bd31-ef505c4fa503
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2c7c0ff-7cd6-4378-bd31-ef505c4fa503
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-d12a84a2-376b-4952-b180-ced1fa0397df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d12a84a2-376b-4952-b180-ced1fa0397df
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-d12a84a2-376b-4952-b180-ced1fa0397df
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a476f17-561c-497e-9dd3-8c0907dca7bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a476f17-561c-497e-9dd3-8c0907dca7bd
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a476f17-561c-497e-9dd3-8c0907dca7bd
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-f59cfcbc-459e-4c6a-af30-bb0df6821b16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f59cfcbc-459e-4c6a-af30-bb0df6821b16
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-f59cfcbc-459e-4c6a-af30-bb0df6821b16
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b8a8773-ad5b-4af8-9ac1-4b2e74f01972

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b8a8773-ad5b-4af8-9ac1-4b2e74f01972
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b8a8773-ad5b-4af8-9ac1-4b2e74f01972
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b15ccae-f05e-48a4-abec-e6e1d9e3959c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b15ccae-f05e-48a4-abec-e6e1d9e3959c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b15ccae-f05e-48a4-abec-e6e1d9e3959c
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1e888b8-f169-4e06-9709-9f9fb4187bd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1e888b8-f169-4e06-9709-9f9fb4187bd8
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1e888b8-f169-4e06-9709-9f9fb4187bd8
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-421888da-58e0-45ee-aabd-79cd2eea4d97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-421888da-58e0-45ee-aabd-79cd2eea4d97
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-421888da-58e0-45ee-aabd-79cd2eea4d97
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-769531e0-f9b5-4c3f-a33e-ef94a1acd27f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-769531e0-f9b5-4c3f-a33e-ef94a1acd27f
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-769531e0-f9b5-4c3f-a33e-ef94a1acd27f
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-84abfdf3-1b7a-4e22-89f4-bda2022b2a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84abfdf3-1b7a-4e22-89f4-bda2022b2a82
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-84abfdf3-1b7a-4e22-89f4-bda2022b2a82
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-c10f3cbe-7e1a-4ada-83e7-451abde962a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c10f3cbe-7e1a-4ada-83e7-451abde962a6
Content-Type: application/json

--- response: 200 in 58 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c10f3cbe-7e1a-4ada-83e7-451abde962a6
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-53de73fa-0280-4ddb-b981-238a4dc954cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53de73fa-0280-4ddb-b981-238a4dc954cf
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-53de73fa-0280-4ddb-b981-238a4dc954cf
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-54e7b3f1-1211-4124-88cf-57fac008a80c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54e7b3f1-1211-4124-88cf-57fac008a80c
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-54e7b3f1-1211-4124-88cf-57fac008a80c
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d4dd099-5836-47a7-844e-26acf1702f90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d4dd099-5836-47a7-844e-26acf1702f90
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d4dd099-5836-47a7-844e-26acf1702f90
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-4883fcad-ca0e-4ed7-8ba3-7edfa0778cf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4883fcad-ca0e-4ed7-8ba3-7edfa0778cf7
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4883fcad-ca0e-4ed7-8ba3-7edfa0778cf7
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-0339060e-0235-4a78-9712-a4ecd522e9c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0339060e-0235-4a78-9712-a4ecd522e9c0
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0339060e-0235-4a78-9712-a4ecd522e9c0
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-c521f68e-d5e6-4035-8fe5-c4b7bfa320ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c521f68e-d5e6-4035-8fe5-c4b7bfa320ff
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c521f68e-d5e6-4035-8fe5-c4b7bfa320ff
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e81402c-315c-4409-ab66-dd2b3c1d799b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e81402c-315c-4409-ab66-dd2b3c1d799b
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e81402c-315c-4409-ab66-dd2b3c1d799b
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-4499145a-3499-4868-8e9c-e2c9a0dc21a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4499145a-3499-4868-8e9c-e2c9a0dc21a9
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4499145a-3499-4868-8e9c-e2c9a0dc21a9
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-23059691-8be7-4c15-a208-a795619f106e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23059691-8be7-4c15-a208-a795619f106e
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-23059691-8be7-4c15-a208-a795619f106e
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd7c0496-1d3c-4801-85e1-06f3686198f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd7c0496-1d3c-4801-85e1-06f3686198f2
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd7c0496-1d3c-4801-85e1-06f3686198f2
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-33ce735c-2bd9-4511-b038-7b2b63146fed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33ce735c-2bd9-4511-b038-7b2b63146fed
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-33ce735c-2bd9-4511-b038-7b2b63146fed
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-e79f193d-9d00-4f33-92a8-820f79883e82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e79f193d-9d00-4f33-92a8-820f79883e82
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e79f193d-9d00-4f33-92a8-820f79883e82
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-c5e11f66-1c76-490a-bf0c-0f4af84f8466

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5e11f66-1c76-490a-bf0c-0f4af84f8466
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5e11f66-1c76-490a-bf0c-0f4af84f8466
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-525c4632-f363-4486-bcc5-04544d96beeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-525c4632-f363-4486-bcc5-04544d96beeb
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-525c4632-f363-4486-bcc5-04544d96beeb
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-63d000dc-84b8-415a-bca8-eca04abe702a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63d000dc-84b8-415a-bca8-eca04abe702a
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-63d000dc-84b8-415a-bca8-eca04abe702a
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-b43d098c-6be2-4faf-a07c-e730c343576a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b43d098c-6be2-4faf-a07c-e730c343576a
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b43d098c-6be2-4faf-a07c-e730c343576a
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-fbcc230c-175d-4265-9cc3-5e9fe3815b7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbcc230c-175d-4265-9cc3-5e9fe3815b7e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbcc230c-175d-4265-9cc3-5e9fe3815b7e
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf6e8c3b-5c84-4c85-ab90-128238f154f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf6e8c3b-5c84-4c85-ab90-128238f154f3
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf6e8c3b-5c84-4c85-ab90-128238f154f3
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-d2f1b179-05b1-4d07-95fd-6ee95bbf771b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2f1b179-05b1-4d07-95fd-6ee95bbf771b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2f1b179-05b1-4d07-95fd-6ee95bbf771b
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-848ccd19-7972-4001-88f9-e552a2df2c86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-848ccd19-7972-4001-88f9-e552a2df2c86
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-848ccd19-7972-4001-88f9-e552a2df2c86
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6c767ba-9398-4036-a694-77c796366464

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6c767ba-9398-4036-a694-77c796366464
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6c767ba-9398-4036-a694-77c796366464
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-f151090a-8cfc-48dd-85ff-06e4e14adbee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f151090a-8cfc-48dd-85ff-06e4e14adbee
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f151090a-8cfc-48dd-85ff-06e4e14adbee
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a22b20f-e9ee-4f0d-bbc3-95815a498485

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a22b20f-e9ee-4f0d-bbc3-95815a498485
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a22b20f-e9ee-4f0d-bbc3-95815a498485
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec4f6810-79a3-45fc-817e-53b33d01ff77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec4f6810-79a3-45fc-817e-53b33d01ff77
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec4f6810-79a3-45fc-817e-53b33d01ff77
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-2902a017-a562-4916-adcf-25e17b01a739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2902a017-a562-4916-adcf-25e17b01a739
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-2902a017-a562-4916-adcf-25e17b01a739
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-141602c0-c54c-4fbd-93ba-f4c1508d5c59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-141602c0-c54c-4fbd-93ba-f4c1508d5c59
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-141602c0-c54c-4fbd-93ba-f4c1508d5c59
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-8be39d86-f1ae-4ca0-9aab-342932f4efcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8be39d86-f1ae-4ca0-9aab-342932f4efcf
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8be39d86-f1ae-4ca0-9aab-342932f4efcf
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-b0331816-1428-4694-ab1d-2bc1349730e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0331816-1428-4694-ab1d-2bc1349730e1
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0331816-1428-4694-ab1d-2bc1349730e1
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ab2241e-8976-4b2f-acab-3a56fa146f50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ab2241e-8976-4b2f-acab-3a56fa146f50
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ab2241e-8976-4b2f-acab-3a56fa146f50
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc13a8ca-f892-413e-bfac-ce37b280ff64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc13a8ca-f892-413e-bfac-ce37b280ff64
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc13a8ca-f892-413e-bfac-ce37b280ff64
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f2e3e68-f062-44c7-8100-4845b0beb542

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f2e3e68-f062-44c7-8100-4845b0beb542
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f2e3e68-f062-44c7-8100-4845b0beb542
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ef6f694-9e23-47ce-8b7c-1fd2fad76f91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ef6f694-9e23-47ce-8b7c-1fd2fad76f91
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ef6f694-9e23-47ce-8b7c-1fd2fad76f91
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-13c328f5-74cc-4b38-bbbb-1f17740d77f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13c328f5-74cc-4b38-bbbb-1f17740d77f8
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-13c328f5-74cc-4b38-bbbb-1f17740d77f8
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f91a4d7-2291-4bbe-a44e-64e87e19b932

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f91a4d7-2291-4bbe-a44e-64e87e19b932
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f91a4d7-2291-4bbe-a44e-64e87e19b932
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-70dc8348-9e29-4ee5-9d95-793c017983fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70dc8348-9e29-4ee5-9d95-793c017983fa
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-70dc8348-9e29-4ee5-9d95-793c017983fa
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-39f9fa93-b035-43c4-a3d5-7e86ea39852e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39f9fa93-b035-43c4-a3d5-7e86ea39852e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-39f9fa93-b035-43c4-a3d5-7e86ea39852e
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-2273e978-5707-4af0-868e-eec219294989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2273e978-5707-4af0-868e-eec219294989
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-2273e978-5707-4af0-868e-eec219294989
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-3dea390f-c251-4df5-82d7-1f11ff0ea80a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dea390f-c251-4df5-82d7-1f11ff0ea80a
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3dea390f-c251-4df5-82d7-1f11ff0ea80a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3dea390f-c251-4df5-82d7-1f11ff0ea80a"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-7a732387-9aa9-4975-bfe2-694057bebb0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a732387-9aa9-4975-bfe2-694057bebb0d
Content-Type: application/json

--- request body ---
{"handle":"qa-29c2c75a1492","password":"****"}

--- response: 429 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a732387-9aa9-4975-bfe2-694057bebb0d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-7a732387-9aa9-4975-bfe2-694057bebb0d"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-55da7b68-25b2-4ea2-844a-125a1657e4fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55da7b68-25b2-4ea2-844a-125a1657e4fa
Content-Type: application/json

--- request body ---
{"handle":"qa-a885f59c3663","displayName":"QA a885f59c3663","password":"****","region":"eu"}

--- response: 429 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55da7b68-25b2-4ea2-844a-125a1657e4fa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts","correlationId":"qa-55da7b68-25b2-4ea2-844a-125a1657e4fa"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ea4fe08-3f02-4721-adc1-48539f6af21d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ea4fe08-3f02-4721-adc1-48539f6af21d
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ea4fe08-3f02-4721-adc1-48539f6af21d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2ea4fe08-3f02-4721-adc1-48539f6af21d"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3d7196a2-db5b-47c8-b453-a4f53f8ab7ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d7196a2-db5b-47c8-b453-a4f53f8ab7ff
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d7196a2-db5b-47c8-b453-a4f53f8ab7ff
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3d7196a2-db5b-47c8-b453-a4f53f8ab7ff"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9806b851-45f3-439b-9590-9c9bb5c4c414

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9806b851-45f3-439b-9590-9c9bb5c4c414
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9806b851-45f3-439b-9590-9c9bb5c4c414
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9806b851-45f3-439b-9590-9c9bb5c4c414"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-29c2c75a1492
correlation: qa-039b425c-4daf-415e-9f04-6920ca61d93d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-039b425c-4daf-415e-9f04-6920ca61d93d
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-039b425c-4daf-415e-9f04-6920ca61d93d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-29c2c75a1492","correlationId":"qa-039b425c-4daf-415e-9f04-6920ca61d93d"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-53ef1746-081f-41a1-aac9-d4c059e98fd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53ef1746-081f-41a1-aac9-d4c059e98fd8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-29c2c75a1492","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53ef1746-081f-41a1-aac9-d4c059e98fd8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-53ef1746-081f-41a1-aac9-d4c059e98fd8"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-e0021c0c-5fa5-42d2-9b8e-3c4cd7a864e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0021c0c-5fa5-42d2-9b8e-3c4cd7a864e8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0021c0c-5fa5-42d2-9b8e-3c4cd7a864e8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-e0021c0c-5fa5-42d2-9b8e-3c4cd7a864e8"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388
correlation: qa-571fe064-2d77-4644-847a-4f54f91adf12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-571fe064-2d77-4644-847a-4f54f91adf12
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-571fe064-2d77-4644-847a-4f54f91adf12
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388","correlationId":"qa-571fe064-2d77-4644-847a-4f54f91adf12"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388/messages
correlation: qa-d96f2d5b-86c0-4fa4-b101-db08627c4a6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d96f2d5b-86c0-4fa4-b101-db08627c4a6b
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d96f2d5b-86c0-4fa4-b101-db08627c4a6b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388/messages","correlationId":"qa-d96f2d5b-86c0-4fa4-b101-db08627c4a6b"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388/messages
correlation: qa-01db8017-6c98-4dbf-901a-a9da13597e3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01db8017-6c98-4dbf-901a-a9da13597e3d
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01db8017-6c98-4dbf-901a-a9da13597e3d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388/messages","correlationId":"qa-01db8017-6c98-4dbf-901a-a9da13597e3d"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388/read
correlation: qa-2b512e56-989d-4e78-817e-7e7f7dd66e76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b512e56-989d-4e78-817e-7e7f7dd66e76
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b512e56-989d-4e78-817e-7e7f7dd66e76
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388/read","correlationId":"qa-2b512e56-989d-4e78-817e-7e7f7dd66e76"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388/close
correlation: qa-43550d72-3ac4-4248-aec4-87de33851a75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43550d72-3ac4-4248-aec4-87de33851a75
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43550d72-3ac4-4248-aec4-87de33851a75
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_54faa9f1-8564-4b02-a9df-b1c40265e388/close","correlationId":"qa-43550d72-3ac4-4248-aec4-87de33851a75"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-43697cf5-9231-4e68-930c-25289a0d8460

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43697cf5-9231-4e68-930c-25289a0d8460
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43697cf5-9231-4e68-930c-25289a0d8460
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-43697cf5-9231-4e68-930c-25289a0d8460"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4c07b2ad-bb69-4be7-b9b2-a90a26ea3b13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c07b2ad-bb69-4be7-b9b2-a90a26ea3b13
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c07b2ad-bb69-4be7-b9b2-a90a26ea3b13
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-4c07b2ad-bb69-4be7-b9b2-a90a26ea3b13"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6ac17173-fc2b-4642-8acf-10537bbbdd75

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c9d5b1bac0fd4b46ad2a73f01e9490e7
X-Correlation-Id: qa-6ac17173-fc2b-4642-8acf-10537bbbdd75
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ac17173-fc2b-4642-8acf-10537bbbdd75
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-6ac17173-fc2b-4642-8acf-10537bbbdd75"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-a745ab18-819a-453a-9d60-cddc4a6c580c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a745ab18-819a-453a-9d60-cddc4a6c580c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a745ab18-819a-453a-9d60-cddc4a6c580c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-a745ab18-819a-453a-9d60-cddc4a6c580c"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b8dd364-938a-4696-9d0d-c75c09f4d49d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b8dd364-938a-4696-9d0d-c75c09f4d49d
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b8dd364-938a-4696-9d0d-c75c09f4d49d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9b8dd364-938a-4696-9d0d-c75c09f4d49d"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7642ecc-9184-43db-8eef-98817142a387

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7642ecc-9184-43db-8eef-98817142a387
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7642ecc-9184-43db-8eef-98817142a387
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b7642ecc-9184-43db-8eef-98817142a387"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-35e62ead-41c2-402f-9fbb-b7ea64b7e25b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35e62ead-41c2-402f-9fbb-b7ea64b7e25b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35e62ead-41c2-402f-9fbb-b7ea64b7e25b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-35e62ead-41c2-402f-9fbb-b7ea64b7e25b"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-af414870-7da3-466a-b097-158e33b8f475

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af414870-7da3-466a-b097-158e33b8f475
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af414870-7da3-466a-b097-158e33b8f475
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-af414870-7da3-466a-b097-158e33b8f475"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-e0d5c683-b7fa-4f93-a905-e9637b1fa42d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0d5c683-b7fa-4f93-a905-e9637b1fa42d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0d5c683-b7fa-4f93-a905-e9637b1fa42d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e0d5c683-b7fa-4f93-a905-e9637b1fa42d"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-50e446e6-4217-464a-b5b1-2f405c9aae1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50e446e6-4217-464a-b5b1-2f405c9aae1c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50e446e6-4217-464a-b5b1-2f405c9aae1c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-50e446e6-4217-464a-b5b1-2f405c9aae1c"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-60a478f5-de47-4523-9b61-921ea60fece3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60a478f5-de47-4523-9b61-921ea60fece3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60a478f5-de47-4523-9b61-921ea60fece3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-60a478f5-de47-4523-9b61-921ea60fece3"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-177cf40a-9e57-42f1-9ba0-6100ded8c642

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-177cf40a-9e57-42f1-9ba0-6100ded8c642
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 07 Dec 2026 11:44:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-177cf40a-9e57-42f1-9ba0-6100ded8c642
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-177cf40a-9e57-42f1-9ba0-6100ded8c642"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e8267ef-52b6-4efd-b94f-a0da002bf331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e8267ef-52b6-4efd-b94f-a0da002bf331
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 07 Dec 2026 11:44:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e8267ef-52b6-4efd-b94f-a0da002bf331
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1e8267ef-52b6-4efd-b94f-a0da002bf331"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-65b97b2b-a2a5-4431-b4ae-d44919660e26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65b97b2b-a2a5-4431-b4ae-d44919660e26
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65b97b2b-a2a5-4431-b4ae-d44919660e26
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-65b97b2b-a2a5-4431-b4ae-d44919660e26"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f8df4e2-31c4-4b47-924f-e6b536fc021c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f8df4e2-31c4-4b47-924f-e6b536fc021c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f8df4e2-31c4-4b47-924f-e6b536fc021c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3f8df4e2-31c4-4b47-924f-e6b536fc021c"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-efc5b88b-1dc6-4f40-af4b-a8cbfa1dea92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efc5b88b-1dc6-4f40-af4b-a8cbfa1dea92
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:45:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-efc5b88b-1dc6-4f40-af4b-a8cbfa1dea92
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-efc5b88b-1dc6-4f40-af4b-a8cbfa1dea92"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-79f34426-a325-4693-aca3-1cf782089a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79f34426-a325-4693-aca3-1cf782089a20
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79f34426-a325-4693-aca3-1cf782089a20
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-79f34426-a325-4693-aca3-1cf782089a20"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-bfb3b8b3-c7d6-4915-b99f-f30ff73739e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfb3b8b3-c7d6-4915-b99f-f30ff73739e5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfb3b8b3-c7d6-4915-b99f-f30ff73739e5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bfb3b8b3-c7d6-4915-b99f-f30ff73739e5"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-563ff192-0f4a-4696-85af-260c62336b10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-563ff192-0f4a-4696-85af-260c62336b10
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-563ff192-0f4a-4696-85af-260c62336b10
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

{"id":"acc_b863feb3-44d1-462f-946f-b996270e01a0","handle":"qa-29c2c75a1492","displayName":"QA 29c2c75a1492","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.323867087Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-88bd26bd-17d2-414c-b429-f9ec535b4127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88bd26bd-17d2-414c-b429-f9ec535b4127
Content-Type: application/json

--- request body ---
{"handle":"qa-8b9016f0b08f","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-88bd26bd-17d2-414c-b429-f9ec535b4127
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3d8a57e-fdf6-4b95-8b3b-07e4ffaa2c81"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7d004b31-7458-4956-b40f-a64a0517d926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d004b31-7458-4956-b40f-a64a0517d926
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7d004b31-7458-4956-b40f-a64a0517d926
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
correlation: qa-45d2b8ea-38b1-4e84-bff3-1e287f19253d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45d2b8ea-38b1-4e84-bff3-1e287f19253d
Content-Type: application/json

--- request body ---
{"handle":"qa-8b9016f0b08f","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45d2b8ea-38b1-4e84-bff3-1e287f19253d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-45d2b8ea-38b1-4e84-bff3-1e287f19253d"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af58bbb9-4297-4f7b-ac9b-a034a678fa53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af58bbb9-4297-4f7b-ac9b-a034a678fa53
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af58bbb9-4297-4f7b-ac9b-a034a678fa53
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
correlation: qa-dcbaa084-1ef2-4816-bff7-c3e6029225cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcbaa084-1ef2-4816-bff7-c3e6029225cf
Content-Type: application/json

--- request body ---
{"handle":"qa-29c2c75a1492","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dcbaa084-1ef2-4816-bff7-c3e6029225cf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dcbaa084-1ef2-4816-bff7-c3e6029225cf"}
```
