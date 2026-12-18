# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 83 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-25a3d080-9e4f-4610-8690-3e452b10ca10` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-634de7a7-5ca2-4c9d-a4b7-1188736ec2ac` |
| 3 | `GET /v1/accounts/me` | 200 | 11 | `qa-a95188a7-5fc1-4e15-8254-00477f1be3e5` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-20f1f46c-1401-4528-b664-2024b9e7032c` |
| 5 | `GET /v1/accounts/me` | 200 | 8 | `qa-072b787b-f63a-49e3-af9e-8cf2ceb72fee` |
| 6 | `GET /v1/accounts/me` | 200 | 9 | `qa-8a9f4406-aed8-44c0-912d-ff623178289b` |
| 7 | `GET /v1/accounts/me` | 200 | 9 | `qa-f12f8468-2121-4cfb-b971-8d4e0d49f225` |
| 8 | `GET /v1/accounts/me` | 200 | 8 | `qa-c7183acf-b4ea-44c9-b857-483fe605fb43` |
| 9 | `GET /v1/accounts/me` | 200 | 13 | `qa-020a2bb2-35e5-49c8-a35c-42a4ca4f0431` |
| 10 | `GET /v1/accounts/me` | 200 | 10 | `qa-8f02c17c-d05d-4e31-9e72-37b75b73ae5a` |
| 11 | `GET /v1/accounts/me` | 200 | 8 | `qa-38017756-2729-4110-aa5f-451ce12a0271` |
| 12 | `GET /v1/accounts/me` | 200 | 8 | `qa-5da41d8b-2483-4cf4-bee4-a6fce62b904a` |
| 13 | `GET /v1/accounts/me` | 200 | 12 | `qa-00359b0a-7202-42c5-821f-6e6a3b248345` |
| 14 | `GET /v1/accounts/me` | 200 | 8 | `qa-e4d8cc82-9291-4dd3-a6e4-c5ff21d532dd` |
| 15 | `GET /v1/accounts/me` | 200 | 8 | `qa-65e12683-7937-4206-ab2e-27f3035a9ba0` |
| 16 | `GET /v1/accounts/me` | 200 | 6 | `qa-e97f59e8-02b2-4bfa-b10e-d7845fc4fe01` |
| 17 | `GET /v1/accounts/me` | 200 | 7 | `qa-014317bc-8b83-4f4b-b8ba-4d2153292e16` |
| 18 | `GET /v1/accounts/me` | 200 | 6 | `qa-2b101be0-35e3-4977-ac3f-027af0f2a7bc` |
| 19 | `GET /v1/accounts/me` | 200 | 6 | `qa-f870bcb5-bf84-4095-a5f6-f8ab20517bab` |
| 20 | `GET /v1/accounts/me` | 200 | 6 | `qa-58042186-6047-4913-a9b1-7ee6860692af` |
| 21 | `GET /v1/accounts/me` | 200 | 7 | `qa-8e525a50-8ab7-49fd-88ff-e86772002c77` |
| 22 | `GET /v1/accounts/me` | 200 | 8 | `qa-7832649f-702c-4b1e-8d56-dff2aa8d9807` |
| 23 | `GET /v1/accounts/me` | 200 | 5 | `qa-36b9064b-600a-4ff9-9b4b-fd37e3b518dc` |
| 24 | `GET /v1/accounts/me` | 200 | 9 | `qa-fc694b3b-979c-4ec9-8b2d-a6a7ce66d1be` |
| 25 | `GET /v1/accounts/me` | 200 | 8 | `qa-501d7617-73c1-4706-95cf-6b5cd06d4f8e` |
| 26 | `GET /v1/accounts/me` | 200 | 9 | `qa-194f404d-75eb-42a3-bc99-8b2ddbdaca5b` |
| 27 | `GET /v1/accounts/me` | 200 | 7 | `qa-ff65a70f-7869-4255-8fb1-f2062c9c95f5` |
| 28 | `GET /v1/accounts/me` | 200 | 7 | `qa-3ea79262-055a-437b-acb6-b08880dfb6d4` |
| 29 | `GET /v1/accounts/me` | 200 | 6 | `qa-b4383cdb-0616-42df-b691-4da3c727cc16` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-b2522943-7618-472b-8195-5b8e2aef0f9d` |
| 31 | `GET /v1/accounts/me` | 200 | 10 | `qa-949cd0a2-7791-4252-95ea-f44e0f8af612` |
| 32 | `GET /v1/accounts/me` | 200 | 6 | `qa-8660a4d5-18f9-4829-ae9f-bcd20a479c50` |
| 33 | `GET /v1/accounts/me` | 200 | 5 | `qa-803beff4-e866-46d8-bed8-be89fd8d64a9` |
| 34 | `GET /v1/accounts/me` | 200 | 19 | `qa-3ba4a5f9-9ba7-4247-befe-f14ad1a1f639` |
| 35 | `GET /v1/accounts/me` | 200 | 6 | `qa-2940cdf6-98d2-42f2-8c23-c23a744099b2` |
| 36 | `GET /v1/accounts/me` | 200 | 10 | `qa-cf69bd2c-dcaa-4a0d-a9a8-231c5ee77156` |
| 37 | `GET /v1/accounts/me` | 200 | 13 | `qa-9ab80c37-73c8-4ac4-b7da-3115e57d8580` |
| 38 | `GET /v1/accounts/me` | 200 | 6 | `qa-fd9975d1-008a-47aa-ab0d-4ae829417441` |
| 39 | `GET /v1/accounts/me` | 200 | 6 | `qa-9b543753-8577-4fd9-b8b2-96767f036cd1` |
| 40 | `GET /v1/accounts/me` | 200 | 8 | `qa-4f5137d5-b01f-412f-9088-9284decc40a2` |
| 41 | `GET /v1/accounts/me` | 200 | 8 | `qa-fc16d4e1-4ad7-4fab-ae82-f5392e4d289a` |
| 42 | `GET /v1/accounts/me` | 200 | 8 | `qa-fc743f90-4c4d-44dc-98bf-d85a7e71de7f` |
| 43 | `GET /v1/accounts/me` | 200 | 15 | `qa-d90ca48b-845c-49ce-9f62-4590d52623a1` |
| 44 | `GET /v1/accounts/me` | 200 | 10 | `qa-56feb3b4-8764-4e40-a5ad-3bba048c8cf2` |
| 45 | `GET /v1/accounts/me` | 200 | 9 | `qa-b7b6926f-dad8-430f-bf40-20825442b16f` |
| 46 | `GET /v1/accounts/me` | 200 | 12 | `qa-6a31781a-5577-45b1-823a-11b612912448` |
| 47 | `GET /v1/accounts/me` | 200 | 8 | `qa-72f2b3c5-38c2-4779-88b2-89c594d14823` |
| 48 | `GET /v1/accounts/me` | 200 | 8 | `qa-ac28343b-ffab-4953-9438-a1ca11371e05` |
| 49 | `GET /v1/accounts/me` | 200 | 6 | `qa-44750eb2-1eec-4df4-95e6-19c6f6f8da6d` |
| 50 | `GET /v1/accounts/me` | 200 | 11 | `qa-0ea4d100-13f8-4388-918b-147890982084` |
| 51 | `GET /v1/accounts/me` | 200 | 13 | `qa-aec726ca-dd05-49e3-bc65-22b0d14a01fb` |
| 52 | `GET /v1/accounts/me` | 200 | 9 | `qa-9152891f-f68d-4028-8a6b-123ce7ad7086` |
| 53 | `GET /v1/accounts/me` | 200 | 7 | `qa-81f95e91-fbff-49f7-962b-df687bdc6ac8` |
| 54 | `GET /v1/accounts/me` | 200 | 12 | `qa-9373ba37-9cb7-42dc-9cdc-80b714c813a4` |
| 55 | `GET /v1/accounts/me` | 200 | 18 | `qa-56ade57c-0d96-45f7-8ad6-4acdd6f5bf6c` |
| 56 | `GET /v1/accounts/me` | 200 | 6 | `qa-26302b5e-3b7d-47fb-b4af-6730329af005` |
| 57 | `GET /v1/accounts/me` | 200 | 17 | `qa-9e085db3-fc8b-45f6-9a7c-4fefd19bae5d` |
| 58 | `GET /v1/accounts/me` | 200 | 7 | `qa-6ea8f1e0-66bd-4f58-bbb4-8ddbf95d3114` |
| 59 | `GET /v1/accounts/me` | 200 | 7 | `qa-5d64db42-c6b3-4d2b-8796-5daa20febebc` |
| 60 | `GET /v1/accounts/me` | 200 | 6 | `qa-c04e9b5d-4c91-488c-8dfd-e7b1d8356954` |
| 61 | `GET /v1/accounts/me` | 200 | 6 | `qa-27bd02c9-e9b4-4e2c-b234-2b2949d89f68` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-e0bba11d-f290-4ab7-876e-8d80b5639f22` |
| 63 | `GET /v1/accounts/me` | 429 | 5 | `qa-ae3220f4-4ace-4d40-a876-d8f74e57eb70` |
| 64 | `GET /v1/accounts/me` | 429 | 6 | `qa-a79b602e-0fb0-48d2-ae04-2dba043765eb` |
| 65 | `GET /v1/accounts/me` | 429 | 5 | `qa-a95a36f9-45b4-4dd8-bf5a-53d25efe93bc` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-a5621fee-0a12-40fb-bb74-b36b2f6c9523` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-e2552396-9fbc-4e42-89f6-8dcd08218a85` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-480c6dc7-6c6a-439f-b922-b1129a36d25b` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-f0a2760d-683c-46ed-bb2c-25f099a24412` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-3b9fb012-f817-43f2-a79d-744125083c9b` |
| 71 | `GET /v1/accounts/me` | 429 | 6 | `qa-52357c49-77a2-4f5f-bd0e-257ad68321ac` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-95e9e777-834c-4186-8664-b8b40b35c592` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-116d98fa-ff59-44dd-84aa-555394c50783` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-52c3a530-415a-492e-bacd-f72d12fdafb4` |
| 75 | `GET /v1/accounts/me` | 429 | 6 | `qa-4fcf58c8-2474-4e39-8659-fb120c1b3dd6` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-17c8ff06-69ae-4f7b-bdc5-403b95fb94c0` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-007c8d53-544d-430c-989b-e8e82526b6e5` |
| 78 | `GET /v1/accounts/me` | 429 | 6 | `qa-692cc8be-f168-484b-924c-c144726f70d5` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-670fb276-65c8-4b23-8b1f-7fecb7ba19de` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-d835b0c7-ad8f-4c14-9c38-39089bdd04b9` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-2442ed60-3ecd-4313-afb5-842cb9989a5b` |
| 82 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-a44e09c5-a81b-4598-bf91-58d924d0ba05` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-4f3cd0d9-3864-400c-8983-5b409eb3feea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-25a3d080-9e4f-4610-8690-3e452b10ca10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25a3d080-9e4f-4610-8690-3e452b10ca10
Content-Type: application/json

--- request body ---
{"handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-25a3d080-9e4f-4610-8690-3e452b10ca10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-9af64a5d4edd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-634de7a7-5ca2-4c9d-a4b7-1188736ec2ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-634de7a7-5ca2-4c9d-a4b7-1188736ec2ac
Content-Type: application/json

--- request body ---
{"handle":"qa-9af64a5d4edd","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-634de7a7-5ca2-4c9d-a4b7-1188736ec2ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_db8b0196-8932-415c-9013-75322196b482"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-a95188a7-5fc1-4e15-8254-00477f1be3e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a95188a7-5fc1-4e15-8254-00477f1be3e5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a95188a7-5fc1-4e15-8254-00477f1be3e5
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-20f1f46c-1401-4528-b664-2024b9e7032c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20f1f46c-1401-4528-b664-2024b9e7032c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-20f1f46c-1401-4528-b664-2024b9e7032c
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-072b787b-f63a-49e3-af9e-8cf2ceb72fee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-072b787b-f63a-49e3-af9e-8cf2ceb72fee
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-072b787b-f63a-49e3-af9e-8cf2ceb72fee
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a9f4406-aed8-44c0-912d-ff623178289b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a9f4406-aed8-44c0-912d-ff623178289b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a9f4406-aed8-44c0-912d-ff623178289b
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-f12f8468-2121-4cfb-b971-8d4e0d49f225

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f12f8468-2121-4cfb-b971-8d4e0d49f225
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f12f8468-2121-4cfb-b971-8d4e0d49f225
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-c7183acf-b4ea-44c9-b857-483fe605fb43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7183acf-b4ea-44c9-b857-483fe605fb43
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7183acf-b4ea-44c9-b857-483fe605fb43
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-020a2bb2-35e5-49c8-a35c-42a4ca4f0431

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-020a2bb2-35e5-49c8-a35c-42a4ca4f0431
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-020a2bb2-35e5-49c8-a35c-42a4ca4f0431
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f02c17c-d05d-4e31-9e72-37b75b73ae5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f02c17c-d05d-4e31-9e72-37b75b73ae5a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f02c17c-d05d-4e31-9e72-37b75b73ae5a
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-38017756-2729-4110-aa5f-451ce12a0271

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38017756-2729-4110-aa5f-451ce12a0271
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-38017756-2729-4110-aa5f-451ce12a0271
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-5da41d8b-2483-4cf4-bee4-a6fce62b904a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5da41d8b-2483-4cf4-bee4-a6fce62b904a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-5da41d8b-2483-4cf4-bee4-a6fce62b904a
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-00359b0a-7202-42c5-821f-6e6a3b248345

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00359b0a-7202-42c5-821f-6e6a3b248345
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-00359b0a-7202-42c5-821f-6e6a3b248345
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4d8cc82-9291-4dd3-a6e4-c5ff21d532dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4d8cc82-9291-4dd3-a6e4-c5ff21d532dd
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4d8cc82-9291-4dd3-a6e4-c5ff21d532dd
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-65e12683-7937-4206-ab2e-27f3035a9ba0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65e12683-7937-4206-ab2e-27f3035a9ba0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-65e12683-7937-4206-ab2e-27f3035a9ba0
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-e97f59e8-02b2-4bfa-b10e-d7845fc4fe01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e97f59e8-02b2-4bfa-b10e-d7845fc4fe01
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e97f59e8-02b2-4bfa-b10e-d7845fc4fe01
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-014317bc-8b83-4f4b-b8ba-4d2153292e16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-014317bc-8b83-4f4b-b8ba-4d2153292e16
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-014317bc-8b83-4f4b-b8ba-4d2153292e16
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b101be0-35e3-4977-ac3f-027af0f2a7bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b101be0-35e3-4977-ac3f-027af0f2a7bc
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b101be0-35e3-4977-ac3f-027af0f2a7bc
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-f870bcb5-bf84-4095-a5f6-f8ab20517bab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f870bcb5-bf84-4095-a5f6-f8ab20517bab
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f870bcb5-bf84-4095-a5f6-f8ab20517bab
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-58042186-6047-4913-a9b1-7ee6860692af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58042186-6047-4913-a9b1-7ee6860692af
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-58042186-6047-4913-a9b1-7ee6860692af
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e525a50-8ab7-49fd-88ff-e86772002c77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e525a50-8ab7-49fd-88ff-e86772002c77
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e525a50-8ab7-49fd-88ff-e86772002c77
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-7832649f-702c-4b1e-8d56-dff2aa8d9807

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7832649f-702c-4b1e-8d56-dff2aa8d9807
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7832649f-702c-4b1e-8d56-dff2aa8d9807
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-36b9064b-600a-4ff9-9b4b-fd37e3b518dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36b9064b-600a-4ff9-9b4b-fd37e3b518dc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-36b9064b-600a-4ff9-9b4b-fd37e3b518dc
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc694b3b-979c-4ec9-8b2d-a6a7ce66d1be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc694b3b-979c-4ec9-8b2d-a6a7ce66d1be
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc694b3b-979c-4ec9-8b2d-a6a7ce66d1be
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-501d7617-73c1-4706-95cf-6b5cd06d4f8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-501d7617-73c1-4706-95cf-6b5cd06d4f8e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-501d7617-73c1-4706-95cf-6b5cd06d4f8e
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-194f404d-75eb-42a3-bc99-8b2ddbdaca5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-194f404d-75eb-42a3-bc99-8b2ddbdaca5b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-194f404d-75eb-42a3-bc99-8b2ddbdaca5b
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-ff65a70f-7869-4255-8fb1-f2062c9c95f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff65a70f-7869-4255-8fb1-f2062c9c95f5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff65a70f-7869-4255-8fb1-f2062c9c95f5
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ea79262-055a-437b-acb6-b08880dfb6d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ea79262-055a-437b-acb6-b08880dfb6d4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ea79262-055a-437b-acb6-b08880dfb6d4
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4383cdb-0616-42df-b691-4da3c727cc16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4383cdb-0616-42df-b691-4da3c727cc16
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4383cdb-0616-42df-b691-4da3c727cc16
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2522943-7618-472b-8195-5b8e2aef0f9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2522943-7618-472b-8195-5b8e2aef0f9d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2522943-7618-472b-8195-5b8e2aef0f9d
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-949cd0a2-7791-4252-95ea-f44e0f8af612

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-949cd0a2-7791-4252-95ea-f44e0f8af612
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-949cd0a2-7791-4252-95ea-f44e0f8af612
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-8660a4d5-18f9-4829-ae9f-bcd20a479c50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8660a4d5-18f9-4829-ae9f-bcd20a479c50
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8660a4d5-18f9-4829-ae9f-bcd20a479c50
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-803beff4-e866-46d8-bed8-be89fd8d64a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-803beff4-e866-46d8-bed8-be89fd8d64a9
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-803beff4-e866-46d8-bed8-be89fd8d64a9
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ba4a5f9-9ba7-4247-befe-f14ad1a1f639

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ba4a5f9-9ba7-4247-befe-f14ad1a1f639
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ba4a5f9-9ba7-4247-befe-f14ad1a1f639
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-2940cdf6-98d2-42f2-8c23-c23a744099b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2940cdf6-98d2-42f2-8c23-c23a744099b2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2940cdf6-98d2-42f2-8c23-c23a744099b2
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf69bd2c-dcaa-4a0d-a9a8-231c5ee77156

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf69bd2c-dcaa-4a0d-a9a8-231c5ee77156
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf69bd2c-dcaa-4a0d-a9a8-231c5ee77156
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ab80c37-73c8-4ac4-b7da-3115e57d8580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ab80c37-73c8-4ac4-b7da-3115e57d8580
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ab80c37-73c8-4ac4-b7da-3115e57d8580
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd9975d1-008a-47aa-ab0d-4ae829417441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd9975d1-008a-47aa-ab0d-4ae829417441
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd9975d1-008a-47aa-ab0d-4ae829417441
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b543753-8577-4fd9-b8b2-96767f036cd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b543753-8577-4fd9-b8b2-96767f036cd1
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b543753-8577-4fd9-b8b2-96767f036cd1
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f5137d5-b01f-412f-9088-9284decc40a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f5137d5-b01f-412f-9088-9284decc40a2
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f5137d5-b01f-412f-9088-9284decc40a2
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc16d4e1-4ad7-4fab-ae82-f5392e4d289a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc16d4e1-4ad7-4fab-ae82-f5392e4d289a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc16d4e1-4ad7-4fab-ae82-f5392e4d289a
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc743f90-4c4d-44dc-98bf-d85a7e71de7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc743f90-4c4d-44dc-98bf-d85a7e71de7f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc743f90-4c4d-44dc-98bf-d85a7e71de7f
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-d90ca48b-845c-49ce-9f62-4590d52623a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d90ca48b-845c-49ce-9f62-4590d52623a1
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d90ca48b-845c-49ce-9f62-4590d52623a1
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-56feb3b4-8764-4e40-a5ad-3bba048c8cf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56feb3b4-8764-4e40-a5ad-3bba048c8cf2
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-56feb3b4-8764-4e40-a5ad-3bba048c8cf2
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7b6926f-dad8-430f-bf40-20825442b16f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7b6926f-dad8-430f-bf40-20825442b16f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7b6926f-dad8-430f-bf40-20825442b16f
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a31781a-5577-45b1-823a-11b612912448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a31781a-5577-45b1-823a-11b612912448
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a31781a-5577-45b1-823a-11b612912448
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-72f2b3c5-38c2-4779-88b2-89c594d14823

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f2b3c5-38c2-4779-88b2-89c594d14823
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-72f2b3c5-38c2-4779-88b2-89c594d14823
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac28343b-ffab-4953-9438-a1ca11371e05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac28343b-ffab-4953-9438-a1ca11371e05
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac28343b-ffab-4953-9438-a1ca11371e05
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-44750eb2-1eec-4df4-95e6-19c6f6f8da6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44750eb2-1eec-4df4-95e6-19c6f6f8da6d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-44750eb2-1eec-4df4-95e6-19c6f6f8da6d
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-0ea4d100-13f8-4388-918b-147890982084

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ea4d100-13f8-4388-918b-147890982084
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ea4d100-13f8-4388-918b-147890982084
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-aec726ca-dd05-49e3-bc65-22b0d14a01fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aec726ca-dd05-49e3-bc65-22b0d14a01fb
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-aec726ca-dd05-49e3-bc65-22b0d14a01fb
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-9152891f-f68d-4028-8a6b-123ce7ad7086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9152891f-f68d-4028-8a6b-123ce7ad7086
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9152891f-f68d-4028-8a6b-123ce7ad7086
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-81f95e91-fbff-49f7-962b-df687bdc6ac8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81f95e91-fbff-49f7-962b-df687bdc6ac8
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-81f95e91-fbff-49f7-962b-df687bdc6ac8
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-9373ba37-9cb7-42dc-9cdc-80b714c813a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9373ba37-9cb7-42dc-9cdc-80b714c813a4
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9373ba37-9cb7-42dc-9cdc-80b714c813a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-56ade57c-0d96-45f7-8ad6-4acdd6f5bf6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56ade57c-0d96-45f7-8ad6-4acdd6f5bf6c
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-56ade57c-0d96-45f7-8ad6-4acdd6f5bf6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-26302b5e-3b7d-47fb-b4af-6730329af005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26302b5e-3b7d-47fb-b4af-6730329af005
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-26302b5e-3b7d-47fb-b4af-6730329af005
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e085db3-fc8b-45f6-9a7c-4fefd19bae5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e085db3-fc8b-45f6-9a7c-4fefd19bae5d
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e085db3-fc8b-45f6-9a7c-4fefd19bae5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ea8f1e0-66bd-4f58-bbb4-8ddbf95d3114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ea8f1e0-66bd-4f58-bbb4-8ddbf95d3114
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ea8f1e0-66bd-4f58-bbb4-8ddbf95d3114
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d64db42-c6b3-4d2b-8796-5daa20febebc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d64db42-c6b3-4d2b-8796-5daa20febebc
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d64db42-c6b3-4d2b-8796-5daa20febebc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-c04e9b5d-4c91-488c-8dfd-e7b1d8356954

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c04e9b5d-4c91-488c-8dfd-e7b1d8356954
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c04e9b5d-4c91-488c-8dfd-e7b1d8356954
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-27bd02c9-e9b4-4e2c-b234-2b2949d89f68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27bd02c9-e9b4-4e2c-b234-2b2949d89f68
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-27bd02c9-e9b4-4e2c-b234-2b2949d89f68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-e0bba11d-f290-4ab7-876e-8d80b5639f22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0bba11d-f290-4ab7-876e-8d80b5639f22
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0bba11d-f290-4ab7-876e-8d80b5639f22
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae3220f4-4ace-4d40-a876-d8f74e57eb70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae3220f4-4ace-4d40-a876-d8f74e57eb70
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae3220f4-4ace-4d40-a876-d8f74e57eb70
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ae3220f4-4ace-4d40-a876-d8f74e57eb70"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-a79b602e-0fb0-48d2-ae04-2dba043765eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a79b602e-0fb0-48d2-ae04-2dba043765eb
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a79b602e-0fb0-48d2-ae04-2dba043765eb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a79b602e-0fb0-48d2-ae04-2dba043765eb"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-a95a36f9-45b4-4dd8-bf5a-53d25efe93bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a95a36f9-45b4-4dd8-bf5a-53d25efe93bc
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a95a36f9-45b4-4dd8-bf5a-53d25efe93bc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a95a36f9-45b4-4dd8-bf5a-53d25efe93bc"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5621fee-0a12-40fb-bb74-b36b2f6c9523

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5621fee-0a12-40fb-bb74-b36b2f6c9523
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5621fee-0a12-40fb-bb74-b36b2f6c9523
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a5621fee-0a12-40fb-bb74-b36b2f6c9523"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2552396-9fbc-4e42-89f6-8dcd08218a85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2552396-9fbc-4e42-89f6-8dcd08218a85
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2552396-9fbc-4e42-89f6-8dcd08218a85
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e2552396-9fbc-4e42-89f6-8dcd08218a85"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-480c6dc7-6c6a-439f-b922-b1129a36d25b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-480c6dc7-6c6a-439f-b922-b1129a36d25b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-480c6dc7-6c6a-439f-b922-b1129a36d25b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-480c6dc7-6c6a-439f-b922-b1129a36d25b"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0a2760d-683c-46ed-bb2c-25f099a24412

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0a2760d-683c-46ed-bb2c-25f099a24412
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0a2760d-683c-46ed-bb2c-25f099a24412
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f0a2760d-683c-46ed-bb2c-25f099a24412"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b9fb012-f817-43f2-a79d-744125083c9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b9fb012-f817-43f2-a79d-744125083c9b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b9fb012-f817-43f2-a79d-744125083c9b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3b9fb012-f817-43f2-a79d-744125083c9b"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-52357c49-77a2-4f5f-bd0e-257ad68321ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52357c49-77a2-4f5f-bd0e-257ad68321ac
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52357c49-77a2-4f5f-bd0e-257ad68321ac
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-52357c49-77a2-4f5f-bd0e-257ad68321ac"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-95e9e777-834c-4186-8664-b8b40b35c592

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95e9e777-834c-4186-8664-b8b40b35c592
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95e9e777-834c-4186-8664-b8b40b35c592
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-95e9e777-834c-4186-8664-b8b40b35c592"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-116d98fa-ff59-44dd-84aa-555394c50783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-116d98fa-ff59-44dd-84aa-555394c50783
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-116d98fa-ff59-44dd-84aa-555394c50783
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-116d98fa-ff59-44dd-84aa-555394c50783"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-52c3a530-415a-492e-bacd-f72d12fdafb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52c3a530-415a-492e-bacd-f72d12fdafb4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52c3a530-415a-492e-bacd-f72d12fdafb4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-52c3a530-415a-492e-bacd-f72d12fdafb4"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-4fcf58c8-2474-4e39-8659-fb120c1b3dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fcf58c8-2474-4e39-8659-fb120c1b3dd6
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4fcf58c8-2474-4e39-8659-fb120c1b3dd6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4fcf58c8-2474-4e39-8659-fb120c1b3dd6"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-17c8ff06-69ae-4f7b-bdc5-403b95fb94c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17c8ff06-69ae-4f7b-bdc5-403b95fb94c0
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17c8ff06-69ae-4f7b-bdc5-403b95fb94c0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-17c8ff06-69ae-4f7b-bdc5-403b95fb94c0"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-007c8d53-544d-430c-989b-e8e82526b6e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-007c8d53-544d-430c-989b-e8e82526b6e5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-007c8d53-544d-430c-989b-e8e82526b6e5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-007c8d53-544d-430c-989b-e8e82526b6e5"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-692cc8be-f168-484b-924c-c144726f70d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-692cc8be-f168-484b-924c-c144726f70d5
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-692cc8be-f168-484b-924c-c144726f70d5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-692cc8be-f168-484b-924c-c144726f70d5"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-670fb276-65c8-4b23-8b1f-7fecb7ba19de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-670fb276-65c8-4b23-8b1f-7fecb7ba19de
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-670fb276-65c8-4b23-8b1f-7fecb7ba19de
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-670fb276-65c8-4b23-8b1f-7fecb7ba19de"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-d835b0c7-ad8f-4c14-9c38-39089bdd04b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d835b0c7-ad8f-4c14-9c38-39089bdd04b9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d835b0c7-ad8f-4c14-9c38-39089bdd04b9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d835b0c7-ad8f-4c14-9c38-39089bdd04b9"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-2442ed60-3ecd-4313-afb5-842cb9989a5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2442ed60-3ecd-4313-afb5-842cb9989a5b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2442ed60-3ecd-4313-afb5-842cb9989a5b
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

{"id":"acc_db8b0196-8932-415c-9013-75322196b482","handle":"qa-9af64a5d4edd","displayName":"QA 9af64a5d4edd","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.193594807Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a44e09c5-a81b-4598-bf91-58d924d0ba05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a44e09c5-a81b-4598-bf91-58d924d0ba05
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a44e09c5-a81b-4598-bf91-58d924d0ba05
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

## 83. POST /v1/auth/token

```text
#83 POST http://localhost:7070/v1/auth/token
correlation: qa-4f3cd0d9-3864-400c-8983-5b409eb3feea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f3cd0d9-3864-400c-8983-5b409eb3feea
Content-Type: application/json

--- request body ---
{"handle":"qa-9af64a5d4edd","password":"****"}

--- response: 401 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f3cd0d9-3864-400c-8983-5b409eb3feea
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f3cd0d9-3864-400c-8983-5b409eb3feea"}
```
