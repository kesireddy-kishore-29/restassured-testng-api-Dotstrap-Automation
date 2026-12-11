# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 82 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 481 | `qa-3c089c9e-3f2d-4e94-afa0-c6afb2929aed` |
| 2 | `POST /v1/auth/token` | 200 | 78 | `qa-31477bd8-4c0c-444f-8082-6867282c909c` |
| 3 | `GET /v1/accounts/me` | 200 | 32 | `qa-4edeff48-a22b-4232-95f0-c4be81402386` |
| 4 | `GET /v1/accounts/me` | 200 | 10 | `qa-c38e8840-93e2-4a9d-b657-66b90354d098` |
| 5 | `GET /v1/accounts/me` | 200 | 26 | `qa-46c32be0-4d6e-4507-bd6c-35951fa6e79c` |
| 6 | `GET /v1/accounts/me` | 200 | 36 | `qa-fa4eb2a1-179f-4c73-86ce-80632821ca73` |
| 7 | `GET /v1/accounts/me` | 200 | 18 | `qa-476a45d0-e5ea-477a-8c9e-49f56680c801` |
| 8 | `GET /v1/accounts/me` | 200 | 19 | `qa-c6a47ef9-ab8c-4d24-9a06-4c41f76344f9` |
| 9 | `GET /v1/accounts/me` | 200 | 15 | `qa-88220f34-3383-470a-b8c4-d87771ef4807` |
| 10 | `GET /v1/accounts/me` | 200 | 52 | `qa-df4c115b-a0ae-49d8-9fab-d6757cd277e3` |
| 11 | `GET /v1/accounts/me` | 200 | 13 | `qa-a06d679f-eaa0-47ab-ba7f-4c3f41cfaf0d` |
| 12 | `GET /v1/accounts/me` | 200 | 22 | `qa-98dbf8aa-d62b-4cc0-bee5-4e58619b7fc1` |
| 13 | `GET /v1/accounts/me` | 200 | 17 | `qa-f9d1f607-2a2b-492d-9ac9-bb1f3e7ce712` |
| 14 | `GET /v1/accounts/me` | 200 | 17 | `qa-fc80f666-3534-4fbc-bbfb-0bfbd7836c9f` |
| 15 | `GET /v1/accounts/me` | 200 | 16 | `qa-187b1f2c-713d-4f99-b5b3-5de6534adbc2` |
| 16 | `GET /v1/accounts/me` | 200 | 13 | `qa-8339424f-288f-4f4b-88fd-f6e292ea044c` |
| 17 | `GET /v1/accounts/me` | 200 | 17 | `qa-ccccbc82-75a9-4689-8725-25dba7aca2a2` |
| 18 | `GET /v1/accounts/me` | 200 | 13 | `qa-5a89b1c5-5d9f-4ab9-8acb-d50df78f541c` |
| 19 | `GET /v1/accounts/me` | 200 | 11 | `qa-a57ef9b7-8f98-4816-8d73-f9bb70a77de2` |
| 20 | `GET /v1/accounts/me` | 200 | 26 | `qa-fdbb328f-c2b0-4c7c-8dfe-7630b99484c5` |
| 21 | `GET /v1/accounts/me` | 200 | 23 | `qa-b0b88802-c987-4a45-a783-f5c69609b62c` |
| 22 | `GET /v1/accounts/me` | 200 | 14 | `qa-ffbfac11-9b81-4ab6-91eb-2aeca87d756c` |
| 23 | `GET /v1/accounts/me` | 200 | 9 | `qa-3779561d-e0b6-4180-81a4-ab5e334abf2e` |
| 24 | `GET /v1/accounts/me` | 200 | 9 | `qa-4a5681ce-a5ff-40fa-9e50-043700296fd2` |
| 25 | `GET /v1/accounts/me` | 200 | 8 | `qa-618a6bc7-a8f8-46aa-a192-5415926c237a` |
| 26 | `GET /v1/accounts/me` | 200 | 13 | `qa-bc353002-8607-4be8-85f0-ab17ba94bbf0` |
| 27 | `GET /v1/accounts/me` | 200 | 14 | `qa-16ccc73d-5f49-43c1-a999-6ba946a710f4` |
| 28 | `GET /v1/accounts/me` | 200 | 12 | `qa-c09405ea-471e-45b2-b5b0-f6feb870c438` |
| 29 | `GET /v1/accounts/me` | 200 | 8 | `qa-099455a0-12d1-4e80-8abc-358953dd6986` |
| 30 | `GET /v1/accounts/me` | 200 | 7 | `qa-8eea0f5c-1dd9-401f-95bd-c5830c33fbd3` |
| 31 | `GET /v1/accounts/me` | 200 | 13 | `qa-e01cec60-2078-45c9-82f3-3ac5ad775975` |
| 32 | `GET /v1/accounts/me` | 200 | 13 | `qa-8ccf9536-e095-4a25-8710-10a10f382b51` |
| 33 | `GET /v1/accounts/me` | 200 | 9 | `qa-7cddbac6-d125-4939-b6e0-8638da9f6711` |
| 34 | `GET /v1/accounts/me` | 200 | 8 | `qa-69146f48-f903-4b72-9738-e7cd03ae5b2f` |
| 35 | `GET /v1/accounts/me` | 200 | 12 | `qa-44ddc886-8742-4cca-acb6-45c3c8d72774` |
| 36 | `GET /v1/accounts/me` | 200 | 10 | `qa-19817f87-e58a-467d-bd5d-79119542b753` |
| 37 | `GET /v1/accounts/me` | 200 | 17 | `qa-e5b08af6-61cd-4141-bfac-18832c74803b` |
| 38 | `GET /v1/accounts/me` | 200 | 14 | `qa-67b1b875-c3e6-4678-82e6-052d848754a6` |
| 39 | `GET /v1/accounts/me` | 200 | 20 | `qa-3dca7849-166a-4bbd-bfd2-e73304551725` |
| 40 | `GET /v1/accounts/me` | 200 | 15 | `qa-fcf41eaf-2896-42d8-82b3-3d378f66f2b9` |
| 41 | `GET /v1/accounts/me` | 200 | 15 | `qa-a670b668-5eaf-4722-a6c1-2ddcf6e8c46a` |
| 42 | `GET /v1/accounts/me` | 200 | 6 | `qa-f14d8a41-93cb-4637-a426-1f491074f7ca` |
| 43 | `GET /v1/accounts/me` | 200 | 5 | `qa-40571a6c-fa30-45de-8861-6f8ed9e442ba` |
| 44 | `GET /v1/accounts/me` | 200 | 6 | `qa-3501861f-b62f-488d-b361-1b2b9a159f37` |
| 45 | `GET /v1/accounts/me` | 200 | 5 | `qa-c41d24d8-3d78-43f4-a74e-76b1acfa5505` |
| 46 | `GET /v1/accounts/me` | 200 | 6 | `qa-221f8764-a1f5-4144-bc1e-944f0527fefe` |
| 47 | `GET /v1/accounts/me` | 200 | 5 | `qa-248776b8-94e7-40c5-a14b-3f90194fec85` |
| 48 | `GET /v1/accounts/me` | 200 | 7 | `qa-9a5565f6-c48b-4ecf-b7ed-701a7dfc3644` |
| 49 | `GET /v1/accounts/me` | 200 | 9 | `qa-95a21dfb-cc66-4acc-a059-4c6606df3441` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-60bf12bf-904e-40a0-aaba-4d150b29b399` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-30bd00e8-a31a-4560-84fc-d88f1c4f50d5` |
| 52 | `GET /v1/accounts/me` | 200 | 7 | `qa-d2ca2773-b526-489b-8104-ee55f32bae8c` |
| 53 | `GET /v1/accounts/me` | 200 | 5 | `qa-66a8800f-b317-498c-a1b2-b7c8045eecb0` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-f6ec5814-311b-447d-964b-9f8662ceb22d` |
| 55 | `GET /v1/accounts/me` | 200 | 6 | `qa-a38a0b29-9b39-42c1-8670-038f93e9c499` |
| 56 | `GET /v1/accounts/me` | 200 | 7 | `qa-d2e0b2d0-c682-451c-b8cf-3556a55eae71` |
| 57 | `GET /v1/accounts/me` | 200 | 13 | `qa-f0024909-bbcf-4cf7-b44a-02adabf04db8` |
| 58 | `GET /v1/accounts/me` | 200 | 11 | `qa-cd12c0b7-ce3d-4063-ac2f-1886303733b1` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-37a5ca64-97b5-4b30-8e37-8e3f26f28ecf` |
| 60 | `GET /v1/accounts/me` | 200 | 10 | `qa-10a633b8-00c1-4803-be9e-00d12918560c` |
| 61 | `GET /v1/accounts/me` | 200 | 4 | `qa-ee7e1acd-aa5e-42d3-9d7e-07a1752cbfb2` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-3f87080f-0910-469c-9443-6389b0501bcf` |
| 63 | `GET /v1/accounts/me` | 429 | 6 | `qa-d8de9a6e-d4e1-441e-b0ab-8221e6e1aa9a` |
| 64 | `GET /v1/accounts/me` | 429 | 7 | `qa-42837198-312e-467a-a51e-ddfb3b3f3de3` |
| 65 | `GET /v1/accounts/me` | 429 | 5 | `qa-86e497fe-2aba-4fea-9f73-947b878ba358` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-d9cb96dc-bf07-46b1-993b-e4cad5c45642` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-ccaa25cc-5248-42ee-9fdc-84bcfbf4a999` |
| 68 | `GET /v1/accounts/me` | 429 | 5 | `qa-c639f819-5941-44ce-91a4-643e65fafde9` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-7d8eb2b6-ab03-4da4-b75a-2b71195502e5` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-610f2063-1539-45bc-bf78-681ca528652f` |
| 71 | `GET /v1/accounts/me` | 429 | 7 | `qa-a03cd599-97ec-4d3d-858a-c14eb3ed5175` |
| 72 | `GET /v1/accounts/me` | 429 | 5 | `qa-c0641345-91eb-4b92-b5c3-408051513b98` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-a3f7dfbc-d094-4451-833a-a01a3e733a64` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-04e1cf54-f241-41ee-9ab7-2f6dc19ae8b2` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-80d47482-fda9-4bbe-af16-c6922285d8da` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-289cf277-ca40-41d4-84b3-5d29efc035aa` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-928cc76c-84ec-4f48-926a-f5bb5b3aa294` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-4839e4df-00ff-46cb-83ae-ac7f616d6140` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-7f290111-4531-4674-9f3c-844425ba8557` |
| 80 | `GET /v1/accounts/me` | 200 | 5 | `qa-dcf7510a-8e71-4930-abfd-1766ab829bce` |
| 81 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-9b349eb5-5352-484f-86e6-8f29bb6095cf` |
| 82 | `POST /v1/auth/token` | 401 | 4 | `qa-d0c1f893-578c-45f1-b4a0-7c30a672e8e3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3c089c9e-3f2d-4e94-afa0-c6afb2929aed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c089c9e-3f2d-4e94-afa0-c6afb2929aed
Content-Type: application/json

--- request body ---
{"handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","password":"****","region":"eu"}

--- response: 201 in 481 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c089c9e-3f2d-4e94-afa0-c6afb2929aed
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
Location: /v1/accounts/qa-089f25d249bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-31477bd8-4c0c-444f-8082-6867282c909c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31477bd8-4c0c-444f-8082-6867282c909c
Content-Type: application/json

--- request body ---
{"handle":"qa-089f25d249bf","password":"****"}

--- response: 200 in 78 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-31477bd8-4c0c-444f-8082-6867282c909c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-4edeff48-a22b-4232-95f0-c4be81402386

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4edeff48-a22b-4232-95f0-c4be81402386
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-4edeff48-a22b-4232-95f0-c4be81402386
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-c38e8840-93e2-4a9d-b657-66b90354d098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c38e8840-93e2-4a9d-b657-66b90354d098
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c38e8840-93e2-4a9d-b657-66b90354d098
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-46c32be0-4d6e-4507-bd6c-35951fa6e79c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46c32be0-4d6e-4507-bd6c-35951fa6e79c
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-46c32be0-4d6e-4507-bd6c-35951fa6e79c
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa4eb2a1-179f-4c73-86ce-80632821ca73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa4eb2a1-179f-4c73-86ce-80632821ca73
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa4eb2a1-179f-4c73-86ce-80632821ca73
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-476a45d0-e5ea-477a-8c9e-49f56680c801

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-476a45d0-e5ea-477a-8c9e-49f56680c801
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-476a45d0-e5ea-477a-8c9e-49f56680c801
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6a47ef9-ab8c-4d24-9a06-4c41f76344f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6a47ef9-ab8c-4d24-9a06-4c41f76344f9
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6a47ef9-ab8c-4d24-9a06-4c41f76344f9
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-88220f34-3383-470a-b8c4-d87771ef4807

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88220f34-3383-470a-b8c4-d87771ef4807
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-88220f34-3383-470a-b8c4-d87771ef4807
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-df4c115b-a0ae-49d8-9fab-d6757cd277e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df4c115b-a0ae-49d8-9fab-d6757cd277e3
Content-Type: application/json

--- response: 200 in 52 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-df4c115b-a0ae-49d8-9fab-d6757cd277e3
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-a06d679f-eaa0-47ab-ba7f-4c3f41cfaf0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a06d679f-eaa0-47ab-ba7f-4c3f41cfaf0d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a06d679f-eaa0-47ab-ba7f-4c3f41cfaf0d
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-98dbf8aa-d62b-4cc0-bee5-4e58619b7fc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98dbf8aa-d62b-4cc0-bee5-4e58619b7fc1
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-98dbf8aa-d62b-4cc0-bee5-4e58619b7fc1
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-f9d1f607-2a2b-492d-9ac9-bb1f3e7ce712

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9d1f607-2a2b-492d-9ac9-bb1f3e7ce712
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9d1f607-2a2b-492d-9ac9-bb1f3e7ce712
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc80f666-3534-4fbc-bbfb-0bfbd7836c9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc80f666-3534-4fbc-bbfb-0bfbd7836c9f
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc80f666-3534-4fbc-bbfb-0bfbd7836c9f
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-187b1f2c-713d-4f99-b5b3-5de6534adbc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-187b1f2c-713d-4f99-b5b3-5de6534adbc2
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-187b1f2c-713d-4f99-b5b3-5de6534adbc2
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-8339424f-288f-4f4b-88fd-f6e292ea044c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8339424f-288f-4f4b-88fd-f6e292ea044c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8339424f-288f-4f4b-88fd-f6e292ea044c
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-ccccbc82-75a9-4689-8725-25dba7aca2a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccccbc82-75a9-4689-8725-25dba7aca2a2
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccccbc82-75a9-4689-8725-25dba7aca2a2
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a89b1c5-5d9f-4ab9-8acb-d50df78f541c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a89b1c5-5d9f-4ab9-8acb-d50df78f541c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a89b1c5-5d9f-4ab9-8acb-d50df78f541c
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-a57ef9b7-8f98-4816-8d73-f9bb70a77de2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a57ef9b7-8f98-4816-8d73-f9bb70a77de2
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a57ef9b7-8f98-4816-8d73-f9bb70a77de2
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdbb328f-c2b0-4c7c-8dfe-7630b99484c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdbb328f-c2b0-4c7c-8dfe-7630b99484c5
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdbb328f-c2b0-4c7c-8dfe-7630b99484c5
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-b0b88802-c987-4a45-a783-f5c69609b62c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0b88802-c987-4a45-a783-f5c69609b62c
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0b88802-c987-4a45-a783-f5c69609b62c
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-ffbfac11-9b81-4ab6-91eb-2aeca87d756c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffbfac11-9b81-4ab6-91eb-2aeca87d756c
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffbfac11-9b81-4ab6-91eb-2aeca87d756c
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-3779561d-e0b6-4180-81a4-ab5e334abf2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3779561d-e0b6-4180-81a4-ab5e334abf2e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-3779561d-e0b6-4180-81a4-ab5e334abf2e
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a5681ce-a5ff-40fa-9e50-043700296fd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a5681ce-a5ff-40fa-9e50-043700296fd2
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a5681ce-a5ff-40fa-9e50-043700296fd2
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-618a6bc7-a8f8-46aa-a192-5415926c237a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-618a6bc7-a8f8-46aa-a192-5415926c237a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-618a6bc7-a8f8-46aa-a192-5415926c237a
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc353002-8607-4be8-85f0-ab17ba94bbf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc353002-8607-4be8-85f0-ab17ba94bbf0
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc353002-8607-4be8-85f0-ab17ba94bbf0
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-16ccc73d-5f49-43c1-a999-6ba946a710f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16ccc73d-5f49-43c1-a999-6ba946a710f4
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-16ccc73d-5f49-43c1-a999-6ba946a710f4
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-c09405ea-471e-45b2-b5b0-f6feb870c438

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c09405ea-471e-45b2-b5b0-f6feb870c438
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c09405ea-471e-45b2-b5b0-f6feb870c438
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-099455a0-12d1-4e80-8abc-358953dd6986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-099455a0-12d1-4e80-8abc-358953dd6986
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-099455a0-12d1-4e80-8abc-358953dd6986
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-8eea0f5c-1dd9-401f-95bd-c5830c33fbd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eea0f5c-1dd9-401f-95bd-c5830c33fbd3
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8eea0f5c-1dd9-401f-95bd-c5830c33fbd3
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-e01cec60-2078-45c9-82f3-3ac5ad775975

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e01cec60-2078-45c9-82f3-3ac5ad775975
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e01cec60-2078-45c9-82f3-3ac5ad775975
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ccf9536-e095-4a25-8710-10a10f382b51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ccf9536-e095-4a25-8710-10a10f382b51
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ccf9536-e095-4a25-8710-10a10f382b51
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-7cddbac6-d125-4939-b6e0-8638da9f6711

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cddbac6-d125-4939-b6e0-8638da9f6711
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cddbac6-d125-4939-b6e0-8638da9f6711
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-69146f48-f903-4b72-9738-e7cd03ae5b2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69146f48-f903-4b72-9738-e7cd03ae5b2f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-69146f48-f903-4b72-9738-e7cd03ae5b2f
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-44ddc886-8742-4cca-acb6-45c3c8d72774

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44ddc886-8742-4cca-acb6-45c3c8d72774
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-44ddc886-8742-4cca-acb6-45c3c8d72774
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-19817f87-e58a-467d-bd5d-79119542b753

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19817f87-e58a-467d-bd5d-79119542b753
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-19817f87-e58a-467d-bd5d-79119542b753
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5b08af6-61cd-4141-bfac-18832c74803b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5b08af6-61cd-4141-bfac-18832c74803b
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5b08af6-61cd-4141-bfac-18832c74803b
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-67b1b875-c3e6-4678-82e6-052d848754a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67b1b875-c3e6-4678-82e6-052d848754a6
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-67b1b875-c3e6-4678-82e6-052d848754a6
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-3dca7849-166a-4bbd-bfd2-e73304551725

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dca7849-166a-4bbd-bfd2-e73304551725
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3dca7849-166a-4bbd-bfd2-e73304551725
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-fcf41eaf-2896-42d8-82b3-3d378f66f2b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcf41eaf-2896-42d8-82b3-3d378f66f2b9
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcf41eaf-2896-42d8-82b3-3d378f66f2b9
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-a670b668-5eaf-4722-a6c1-2ddcf6e8c46a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a670b668-5eaf-4722-a6c1-2ddcf6e8c46a
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a670b668-5eaf-4722-a6c1-2ddcf6e8c46a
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-f14d8a41-93cb-4637-a426-1f491074f7ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f14d8a41-93cb-4637-a426-1f491074f7ca
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f14d8a41-93cb-4637-a426-1f491074f7ca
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-40571a6c-fa30-45de-8861-6f8ed9e442ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40571a6c-fa30-45de-8861-6f8ed9e442ba
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-40571a6c-fa30-45de-8861-6f8ed9e442ba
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-3501861f-b62f-488d-b361-1b2b9a159f37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3501861f-b62f-488d-b361-1b2b9a159f37
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3501861f-b62f-488d-b361-1b2b9a159f37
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-c41d24d8-3d78-43f4-a74e-76b1acfa5505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c41d24d8-3d78-43f4-a74e-76b1acfa5505
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c41d24d8-3d78-43f4-a74e-76b1acfa5505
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-221f8764-a1f5-4144-bc1e-944f0527fefe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-221f8764-a1f5-4144-bc1e-944f0527fefe
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-221f8764-a1f5-4144-bc1e-944f0527fefe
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-248776b8-94e7-40c5-a14b-3f90194fec85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-248776b8-94e7-40c5-a14b-3f90194fec85
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-248776b8-94e7-40c5-a14b-3f90194fec85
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a5565f6-c48b-4ecf-b7ed-701a7dfc3644

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a5565f6-c48b-4ecf-b7ed-701a7dfc3644
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a5565f6-c48b-4ecf-b7ed-701a7dfc3644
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-95a21dfb-cc66-4acc-a059-4c6606df3441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95a21dfb-cc66-4acc-a059-4c6606df3441
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-95a21dfb-cc66-4acc-a059-4c6606df3441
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-60bf12bf-904e-40a0-aaba-4d150b29b399

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60bf12bf-904e-40a0-aaba-4d150b29b399
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-60bf12bf-904e-40a0-aaba-4d150b29b399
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-30bd00e8-a31a-4560-84fc-d88f1c4f50d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30bd00e8-a31a-4560-84fc-d88f1c4f50d5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-30bd00e8-a31a-4560-84fc-d88f1c4f50d5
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-d2ca2773-b526-489b-8104-ee55f32bae8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2ca2773-b526-489b-8104-ee55f32bae8c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2ca2773-b526-489b-8104-ee55f32bae8c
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-66a8800f-b317-498c-a1b2-b7c8045eecb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66a8800f-b317-498c-a1b2-b7c8045eecb0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-66a8800f-b317-498c-a1b2-b7c8045eecb0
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-f6ec5814-311b-447d-964b-9f8662ceb22d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6ec5814-311b-447d-964b-9f8662ceb22d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6ec5814-311b-447d-964b-9f8662ceb22d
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-a38a0b29-9b39-42c1-8670-038f93e9c499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a38a0b29-9b39-42c1-8670-038f93e9c499
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a38a0b29-9b39-42c1-8670-038f93e9c499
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-d2e0b2d0-c682-451c-b8cf-3556a55eae71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2e0b2d0-c682-451c-b8cf-3556a55eae71
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2e0b2d0-c682-451c-b8cf-3556a55eae71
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0024909-bbcf-4cf7-b44a-02adabf04db8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0024909-bbcf-4cf7-b44a-02adabf04db8
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0024909-bbcf-4cf7-b44a-02adabf04db8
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd12c0b7-ce3d-4063-ac2f-1886303733b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd12c0b7-ce3d-4063-ac2f-1886303733b1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd12c0b7-ce3d-4063-ac2f-1886303733b1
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-37a5ca64-97b5-4b30-8e37-8e3f26f28ecf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37a5ca64-97b5-4b30-8e37-8e3f26f28ecf
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-37a5ca64-97b5-4b30-8e37-8e3f26f28ecf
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-10a633b8-00c1-4803-be9e-00d12918560c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10a633b8-00c1-4803-be9e-00d12918560c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-10a633b8-00c1-4803-be9e-00d12918560c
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-ee7e1acd-aa5e-42d3-9d7e-07a1752cbfb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee7e1acd-aa5e-42d3-9d7e-07a1752cbfb2
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee7e1acd-aa5e-42d3-9d7e-07a1752cbfb2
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f87080f-0910-469c-9443-6389b0501bcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f87080f-0910-469c-9443-6389b0501bcf
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f87080f-0910-469c-9443-6389b0501bcf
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-d8de9a6e-d4e1-441e-b0ab-8221e6e1aa9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8de9a6e-d4e1-441e-b0ab-8221e6e1aa9a
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8de9a6e-d4e1-441e-b0ab-8221e6e1aa9a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d8de9a6e-d4e1-441e-b0ab-8221e6e1aa9a"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-42837198-312e-467a-a51e-ddfb3b3f3de3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42837198-312e-467a-a51e-ddfb3b3f3de3
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42837198-312e-467a-a51e-ddfb3b3f3de3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-42837198-312e-467a-a51e-ddfb3b3f3de3"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-86e497fe-2aba-4fea-9f73-947b878ba358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86e497fe-2aba-4fea-9f73-947b878ba358
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86e497fe-2aba-4fea-9f73-947b878ba358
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-86e497fe-2aba-4fea-9f73-947b878ba358"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9cb96dc-bf07-46b1-993b-e4cad5c45642

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9cb96dc-bf07-46b1-993b-e4cad5c45642
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d9cb96dc-bf07-46b1-993b-e4cad5c45642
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d9cb96dc-bf07-46b1-993b-e4cad5c45642"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-ccaa25cc-5248-42ee-9fdc-84bcfbf4a999

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccaa25cc-5248-42ee-9fdc-84bcfbf4a999
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccaa25cc-5248-42ee-9fdc-84bcfbf4a999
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ccaa25cc-5248-42ee-9fdc-84bcfbf4a999"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-c639f819-5941-44ce-91a4-643e65fafde9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c639f819-5941-44ce-91a4-643e65fafde9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c639f819-5941-44ce-91a4-643e65fafde9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c639f819-5941-44ce-91a4-643e65fafde9"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d8eb2b6-ab03-4da4-b75a-2b71195502e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d8eb2b6-ab03-4da4-b75a-2b71195502e5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d8eb2b6-ab03-4da4-b75a-2b71195502e5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7d8eb2b6-ab03-4da4-b75a-2b71195502e5"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-610f2063-1539-45bc-bf78-681ca528652f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-610f2063-1539-45bc-bf78-681ca528652f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-610f2063-1539-45bc-bf78-681ca528652f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-610f2063-1539-45bc-bf78-681ca528652f"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-a03cd599-97ec-4d3d-858a-c14eb3ed5175

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a03cd599-97ec-4d3d-858a-c14eb3ed5175
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a03cd599-97ec-4d3d-858a-c14eb3ed5175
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a03cd599-97ec-4d3d-858a-c14eb3ed5175"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-c0641345-91eb-4b92-b5c3-408051513b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0641345-91eb-4b92-b5c3-408051513b98
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0641345-91eb-4b92-b5c3-408051513b98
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c0641345-91eb-4b92-b5c3-408051513b98"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-a3f7dfbc-d094-4451-833a-a01a3e733a64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3f7dfbc-d094-4451-833a-a01a3e733a64
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3f7dfbc-d094-4451-833a-a01a3e733a64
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a3f7dfbc-d094-4451-833a-a01a3e733a64"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-04e1cf54-f241-41ee-9ab7-2f6dc19ae8b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04e1cf54-f241-41ee-9ab7-2f6dc19ae8b2
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04e1cf54-f241-41ee-9ab7-2f6dc19ae8b2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-04e1cf54-f241-41ee-9ab7-2f6dc19ae8b2"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-80d47482-fda9-4bbe-af16-c6922285d8da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80d47482-fda9-4bbe-af16-c6922285d8da
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80d47482-fda9-4bbe-af16-c6922285d8da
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-80d47482-fda9-4bbe-af16-c6922285d8da"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-289cf277-ca40-41d4-84b3-5d29efc035aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-289cf277-ca40-41d4-84b3-5d29efc035aa
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-289cf277-ca40-41d4-84b3-5d29efc035aa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-289cf277-ca40-41d4-84b3-5d29efc035aa"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-928cc76c-84ec-4f48-926a-f5bb5b3aa294

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-928cc76c-84ec-4f48-926a-f5bb5b3aa294
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-928cc76c-84ec-4f48-926a-f5bb5b3aa294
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-928cc76c-84ec-4f48-926a-f5bb5b3aa294"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-4839e4df-00ff-46cb-83ae-ac7f616d6140

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4839e4df-00ff-46cb-83ae-ac7f616d6140
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4839e4df-00ff-46cb-83ae-ac7f616d6140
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4839e4df-00ff-46cb-83ae-ac7f616d6140"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f290111-4531-4674-9f3c-844425ba8557

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f290111-4531-4674-9f3c-844425ba8557
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f290111-4531-4674-9f3c-844425ba8557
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7f290111-4531-4674-9f3c-844425ba8557"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-dcf7510a-8e71-4930-abfd-1766ab829bce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcf7510a-8e71-4930-abfd-1766ab829bce
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:45:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcf7510a-8e71-4930-abfd-1766ab829bce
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

{"id":"acc_19f2e0a2-04db-4e84-88af-6f0e1ea14fbf","handle":"qa-089f25d249bf","displayName":"QA 089f25d249bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.260741992Z"}
```

## 81. DELETE /v1/accounts/me

```text
#81 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b349eb5-5352-484f-86e6-8f29bb6095cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b349eb5-5352-484f-86e6-8f29bb6095cf
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 07 Dec 2026 11:45:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b349eb5-5352-484f-86e6-8f29bb6095cf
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

## 82. POST /v1/auth/token

```text
#82 POST http://localhost:7070/v1/auth/token
correlation: qa-d0c1f893-578c-45f1-b4a0-7c30a672e8e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0c1f893-578c-45f1-b4a0-7c30a672e8e3
Content-Type: application/json

--- request body ---
{"handle":"qa-089f25d249bf","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 07 Dec 2026 11:45:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0c1f893-578c-45f1-b4a0-7c30a672e8e3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0c1f893-578c-45f1-b4a0-7c30a672e8e3"}
```
