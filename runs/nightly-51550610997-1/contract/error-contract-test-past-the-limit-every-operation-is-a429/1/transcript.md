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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-89e47728-775e-4b71-bd5c-0a97f93ed141` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-305d9cd3-a84b-408a-8da1-9602e59a5e8a` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-73916f26-ec00-492b-90d0-0d3367c72e3d` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-b6d86130-62d3-4efe-b754-4b18bd76ad4f` |
| 5 | `GET /v1/accounts/me` | 200 | 9 | `qa-7f9fbc62-228d-4bd0-ae8a-24a1c4ca05d9` |
| 6 | `GET /v1/accounts/me` | 200 | 11 | `qa-00a078d2-294f-4ba6-aec8-cee1c62f597a` |
| 7 | `GET /v1/accounts/me` | 200 | 21 | `qa-2444e584-a991-4b49-86dd-a6778d018be3` |
| 8 | `GET /v1/accounts/me` | 200 | 19 | `qa-5a067a21-02f3-46ef-b84e-6303982d5626` |
| 9 | `GET /v1/accounts/me` | 200 | 13 | `qa-bf52d469-43a5-4180-894d-0232f6d7c802` |
| 10 | `GET /v1/accounts/me` | 200 | 21 | `qa-eb65c64f-1e46-4a15-958e-9095c3276707` |
| 11 | `GET /v1/accounts/me` | 200 | 18 | `qa-0cb069dd-6dac-4fa4-8763-264420ab8bdd` |
| 12 | `GET /v1/accounts/me` | 200 | 31 | `qa-6bee3cc1-d385-4b69-b9de-bd23ff29e509` |
| 13 | `GET /v1/accounts/me` | 200 | 31 | `qa-fc426589-1747-4b9d-91a1-ed5c562ab608` |
| 14 | `GET /v1/accounts/me` | 200 | 25 | `qa-9c08ae79-884d-4731-8bf1-0f587623c083` |
| 15 | `GET /v1/accounts/me` | 200 | 19 | `qa-0d0dae31-d6e2-4cf1-97df-af63956d9f9a` |
| 16 | `GET /v1/accounts/me` | 200 | 12 | `qa-64bbca87-274e-4d39-8a16-364ff71b64e4` |
| 17 | `GET /v1/accounts/me` | 200 | 8 | `qa-1bf7d324-0cfb-4b25-a624-7b6dc0344fa7` |
| 18 | `GET /v1/accounts/me` | 200 | 16 | `qa-7b2e293c-e665-4b8a-8e84-a1443b610eb8` |
| 19 | `GET /v1/accounts/me` | 200 | 27 | `qa-f0640bdc-cf9a-4098-aef6-eba9ca5234fc` |
| 20 | `GET /v1/accounts/me` | 200 | 28 | `qa-66c7bf14-e057-40e7-807a-a9f3ce36d324` |
| 21 | `GET /v1/accounts/me` | 200 | 21 | `qa-c0bcef39-6733-4e4b-8202-e5ee52cecf90` |
| 22 | `GET /v1/accounts/me` | 200 | 6 | `qa-61b7cb53-764d-4dc7-8673-6f60e8beef19` |
| 23 | `GET /v1/accounts/me` | 200 | 20 | `qa-6d3c87f3-5785-47f9-91a2-9e565ee12c14` |
| 24 | `GET /v1/accounts/me` | 200 | 12 | `qa-e032d3ba-6956-448a-a7d0-f86d1a46466c` |
| 25 | `GET /v1/accounts/me` | 200 | 16 | `qa-a758a712-d2c3-4783-85c7-a2c68a0b43ba` |
| 26 | `GET /v1/accounts/me` | 200 | 17 | `qa-7e81ef0d-a2db-4e1c-9338-82f99b364d6f` |
| 27 | `GET /v1/accounts/me` | 200 | 7 | `qa-74492de0-dc5f-4ef8-ac63-c81a08d3c100` |
| 28 | `GET /v1/accounts/me` | 200 | 15 | `qa-ee6ce6cb-5f3b-4986-922a-989ba9025687` |
| 29 | `GET /v1/accounts/me` | 200 | 13 | `qa-27aca764-6eaf-453e-a963-5b27bcb1a621` |
| 30 | `GET /v1/accounts/me` | 200 | 8 | `qa-274494a6-917d-49a4-a149-b8b74c84d0d5` |
| 31 | `GET /v1/accounts/me` | 200 | 41 | `qa-fc05bee9-5a6a-43d7-b4d1-d17c2c269cfd` |
| 32 | `GET /v1/accounts/me` | 200 | 78 | `qa-645ee9d3-0a8e-4ed5-86a1-3ff8199cf8cf` |
| 33 | `GET /v1/accounts/me` | 200 | 28 | `qa-0d42a67f-22d2-4b65-8444-bd1b79d05579` |
| 34 | `GET /v1/accounts/me` | 200 | 21 | `qa-c3dfab58-3a02-48c5-8ad8-52e7fdebfaca` |
| 35 | `GET /v1/accounts/me` | 200 | 13 | `qa-ec5188eb-f189-4a28-b890-db26e77112e4` |
| 36 | `GET /v1/accounts/me` | 200 | 16 | `qa-a6d17319-f241-4bbf-9708-a1a1e9dcbe26` |
| 37 | `GET /v1/accounts/me` | 200 | 15 | `qa-22828f34-a3fa-4ac4-b581-9612a09b6804` |
| 38 | `GET /v1/accounts/me` | 200 | 12 | `qa-97995b1d-63af-4e72-8bbb-b440cb06397f` |
| 39 | `GET /v1/accounts/me` | 200 | 10 | `qa-15d6799e-bc2e-4718-9e27-51574d2142a2` |
| 40 | `GET /v1/accounts/me` | 200 | 16 | `qa-1cfeed91-4524-4b2e-86c4-4953d27ca5ff` |
| 41 | `GET /v1/accounts/me` | 200 | 11 | `qa-a2089a32-6459-47b5-a731-7fbeed2ce434` |
| 42 | `GET /v1/accounts/me` | 200 | 7 | `qa-898dd40e-c61a-4807-b32b-7e167dc152c9` |
| 43 | `GET /v1/accounts/me` | 200 | 19 | `qa-2a2c9b00-1059-4859-9fe8-178246ef4d75` |
| 44 | `GET /v1/accounts/me` | 200 | 8 | `qa-dda902de-9e18-4c53-a26b-df6c4071fcae` |
| 45 | `GET /v1/accounts/me` | 200 | 5 | `qa-05327230-dd0a-4476-bfd0-5babc0289b45` |
| 46 | `GET /v1/accounts/me` | 200 | 12 | `qa-24847e5e-0513-4034-bd82-5dab647fbe21` |
| 47 | `GET /v1/accounts/me` | 200 | 6 | `qa-71e531ab-39da-40f5-9447-fb4f4449b787` |
| 48 | `GET /v1/accounts/me` | 200 | 3 | `qa-e7477e14-c182-4d99-a903-19c595f65bd8` |
| 49 | `GET /v1/accounts/me` | 200 | 5 | `qa-a1a677ec-ee38-4946-afd1-b56be3856ad0` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-ceaf247e-fd30-4bdf-a59a-70c6cc526de4` |
| 51 | `GET /v1/accounts/me` | 200 | 4 | `qa-4358e8fd-88af-4c42-9d9b-c5bf89875af9` |
| 52 | `GET /v1/accounts/me` | 200 | 14 | `qa-d657d28d-c48b-4ea2-97fe-2155755388c6` |
| 53 | `GET /v1/accounts/me` | 200 | 12 | `qa-8a1b639a-1055-4f1a-9910-c955e0d366ec` |
| 54 | `GET /v1/accounts/me` | 200 | 21 | `qa-ba3298c5-c6f5-4407-9d60-befd025df4e6` |
| 55 | `GET /v1/accounts/me` | 200 | 3 | `qa-bba66954-cbe3-4489-810e-6eec02ae5170` |
| 56 | `GET /v1/accounts/me` | 200 | 7 | `qa-c3702188-50b7-42f7-bdd9-e6f5b3a4533e` |
| 57 | `GET /v1/accounts/me` | 200 | 8 | `qa-bb76f148-5b8c-4abb-b90f-e6a7c403110c` |
| 58 | `GET /v1/accounts/me` | 200 | 13 | `qa-d7f8059e-3f9e-4fa6-a510-2498eb209a65` |
| 59 | `GET /v1/accounts/me` | 200 | 12 | `qa-4fd9861d-0e26-4a99-98aa-7f26c86e76eb` |
| 60 | `GET /v1/accounts/me` | 200 | 8 | `qa-99bf00bd-d8e1-458e-a75f-212395443265` |
| 61 | `GET /v1/accounts/me` | 200 | 9 | `qa-c906b241-b7f2-40f3-b8ea-8fc6c17ab6a5` |
| 62 | `GET /v1/accounts/me` | 200 | 12 | `qa-27b67793-a3e2-449d-bcb5-e69179a88475` |
| 63 | `GET /v1/accounts/me` | 200 | 3 | `qa-1ebb21ed-51ef-40bd-b1a3-999eee0e5d34` |
| 64 | `GET /v1/accounts/me` | 429 | 3 | `qa-965981d7-d4a5-42ad-9dd4-b3631e45e0fc` |
| 65 | `POST /v1/auth/token` | 429 | 18 | `qa-8473e073-b9e5-42de-b91f-7b6f6deed1eb` |
| 66 | `POST /v1/accounts` | 429 | 7 | `qa-e947ab62-48ab-40ed-976b-af3c8af417b1` |
| 67 | `GET /v1/accounts/me` | 429 | 8 | `qa-8fdd25e4-32b3-4c7a-b6d9-0c1901b36267` |
| 68 | `PATCH /v1/accounts/me` | 429 | 3 | `qa-82a57a2b-87b1-41d0-a641-81a9bc8a2cdc` |
| 69 | `DELETE /v1/accounts/me` | 429 | 4 | `qa-6a5914c9-6eb1-4f03-b81f-c72714957ced` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 13 | `qa-c3232ace-dd09-41ee-b7c7-ba5883038509` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-6b2e05c3-5165-448f-afaf-9d3dba9bcb9d` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-3813661a-11bf-466d-a537-3f45592a800e` |
| 73 | `GET /v1/conversations/{id}` | 429 | 6 | `qa-8c08c2d1-09ad-4459-9190-271e043eb500` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 3 | `qa-b473f1b2-ece2-40f9-bb6e-fba197de6d14` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 6 | `qa-9be7de47-b361-41a2-bf52-15dd09f4ed40` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 3 | `qa-c1088dce-3ab7-4bdf-80b7-ca3fb804c8b1` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 3 | `qa-ac70ebd6-225e-4505-9311-86b962c11f06` |
| 78 | `GET /v1/credits/balance` | 429 | 6 | `qa-5eccbea8-b657-4c6a-9df5-d8f6107c2c58` |
| 79 | `GET /v1/credits/ledger` | 429 | 3 | `qa-1fb59cb8-ac9a-44f5-b7fe-e2af4b8072fe` |
| 80 | `POST /v1/credits/purchases` | 429 | 2 | `qa-dac9cd4d-b647-405c-aeec-c4d776cf3ca0` |
| 81 | `GET /v1/admin/stats` | 429 | 3 | `qa-c2345aba-d480-4c46-bb7c-cbd08da47b27` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-6a9026f1-1142-408a-b020-839b5f3ad6bd` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-9a7afa68-fcef-4e82-a736-a36d27fa041e` |
| 84 | `GET /v1/accounts/me` | 429 | 4 | `qa-79ad580d-bf62-4f11-8ba4-787b7d2f0ed1` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-3a2e0a93-8c0f-4dca-9e39-eba5829d37b4` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-4534783c-8b33-4854-abd0-76afdcaa0d76` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-8fa644aa-5cf4-4e56-9c26-7426fec4dceb` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-29d90329-d9ba-4a15-b479-741431e9a887` |
| 89 | `GET /v1/accounts/me` | 429 | 4 | `qa-1ec717b3-874e-4c22-a23b-347367b014ea` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-2f12a11b-fc8c-4131-88ce-9b81993740a0` |
| 91 | `GET /v1/accounts/me` | 429 | 5 | `qa-6dd33dd8-fc9b-4a6c-afdb-53866aae488b` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-48f196b1-4225-402a-a5c6-d79a4799b55f` |
| 93 | `GET /v1/accounts/me` | 429 | 5 | `qa-4e513134-dd44-4b98-9878-4a4abc37ee3c` |
| 94 | `GET /v1/accounts/me` | 429 | 4 | `qa-4af6cef5-46ad-4063-be1a-237807001cb4` |
| 95 | `GET /v1/accounts/me` | 429 | 5 | `qa-f1d6b46d-f6dc-4e73-b5b5-1522d1b59b86` |
| 96 | `GET /v1/accounts/me` | 429 | 6 | `qa-d0578583-7f90-4cf1-960b-fa31c6df92f6` |
| 97 | `GET /v1/accounts/me` | 200 | 4 | `qa-d36df32b-7329-4445-bc6c-31c08b350b05` |
| 98 | `POST /v1/auth/token` | 200 | 9 | `qa-1fba1971-3037-47b8-a0bb-8060e1b3ebcf` |
| 99 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-b1384d85-c078-47e2-a355-bad82549a64e` |
| 100 | `POST /v1/auth/token` | 401 | 4 | `qa-461a28e0-0ded-4e6a-a7d2-ec9aaf6edc91` |
| 101 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-36330f9e-a806-482a-9712-fba7c5f943c4` |
| 102 | `POST /v1/auth/token` | 401 | 4 | `qa-6a9cb082-371e-4c5c-a48d-4267b6049632` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-89e47728-775e-4b71-bd5c-0a97f93ed141

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89e47728-775e-4b71-bd5c-0a97f93ed141
Content-Type: application/json

--- request body ---
{"handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-89e47728-775e-4b71-bd5c-0a97f93ed141
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Location: /v1/accounts/qa-98c6ce385bd4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-305d9cd3-a84b-408a-8da1-9602e59a5e8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-305d9cd3-a84b-408a-8da1-9602e59a5e8a
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a2356fc0fb","displayName":"QA e4a2356fc0fb","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-305d9cd3-a84b-408a-8da1-9602e59a5e8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Location: /v1/accounts/qa-e4a2356fc0fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4a49d02-2261-470f-ab0a-7fb60785a219","handle":"qa-e4a2356fc0fb","displayName":"QA e4a2356fc0fb","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.119849777Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-73916f26-ec00-492b-90d0-0d3367c72e3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73916f26-ec00-492b-90d0-0d3367c72e3d
Content-Type: application/json

--- request body ---
{"handle":"qa-98c6ce385bd4","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-73916f26-ec00-492b-90d0-0d3367c72e3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b6d86130-62d3-4efe-b754-4b18bd76ad4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6d86130-62d3-4efe-b754-4b18bd76ad4f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e4a2356fc0fb","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6d86130-62d3-4efe-b754-4b18bd76ad4f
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
Location: /v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_947bb55b-2f9f-4e87-9948-c918953f9359","subject":"Error contract","status":"open","region":"eu","participants":["qa-98c6ce385bd4","qa-e4a2356fc0fb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.196787648Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f9fbc62-228d-4bd0-ae8a-24a1c4ca05d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f9fbc62-228d-4bd0-ae8a-24a1c4ca05d9
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f9fbc62-228d-4bd0-ae8a-24a1c4ca05d9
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-00a078d2-294f-4ba6-aec8-cee1c62f597a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00a078d2-294f-4ba6-aec8-cee1c62f597a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-00a078d2-294f-4ba6-aec8-cee1c62f597a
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-2444e584-a991-4b49-86dd-a6778d018be3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2444e584-a991-4b49-86dd-a6778d018be3
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2444e584-a991-4b49-86dd-a6778d018be3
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a067a21-02f3-46ef-b84e-6303982d5626

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a067a21-02f3-46ef-b84e-6303982d5626
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a067a21-02f3-46ef-b84e-6303982d5626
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf52d469-43a5-4180-894d-0232f6d7c802

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf52d469-43a5-4180-894d-0232f6d7c802
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf52d469-43a5-4180-894d-0232f6d7c802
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-eb65c64f-1e46-4a15-958e-9095c3276707

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb65c64f-1e46-4a15-958e-9095c3276707
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb65c64f-1e46-4a15-958e-9095c3276707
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-0cb069dd-6dac-4fa4-8763-264420ab8bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cb069dd-6dac-4fa4-8763-264420ab8bdd
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cb069dd-6dac-4fa4-8763-264420ab8bdd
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-6bee3cc1-d385-4b69-b9de-bd23ff29e509

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bee3cc1-d385-4b69-b9de-bd23ff29e509
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bee3cc1-d385-4b69-b9de-bd23ff29e509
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc426589-1747-4b9d-91a1-ed5c562ab608

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc426589-1747-4b9d-91a1-ed5c562ab608
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc426589-1747-4b9d-91a1-ed5c562ab608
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c08ae79-884d-4731-8bf1-0f587623c083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c08ae79-884d-4731-8bf1-0f587623c083
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c08ae79-884d-4731-8bf1-0f587623c083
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d0dae31-d6e2-4cf1-97df-af63956d9f9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d0dae31-d6e2-4cf1-97df-af63956d9f9a
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d0dae31-d6e2-4cf1-97df-af63956d9f9a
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-64bbca87-274e-4d39-8a16-364ff71b64e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64bbca87-274e-4d39-8a16-364ff71b64e4
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-64bbca87-274e-4d39-8a16-364ff71b64e4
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-1bf7d324-0cfb-4b25-a624-7b6dc0344fa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bf7d324-0cfb-4b25-a624-7b6dc0344fa7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bf7d324-0cfb-4b25-a624-7b6dc0344fa7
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b2e293c-e665-4b8a-8e84-a1443b610eb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b2e293c-e665-4b8a-8e84-a1443b610eb8
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b2e293c-e665-4b8a-8e84-a1443b610eb8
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0640bdc-cf9a-4098-aef6-eba9ca5234fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0640bdc-cf9a-4098-aef6-eba9ca5234fc
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0640bdc-cf9a-4098-aef6-eba9ca5234fc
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-66c7bf14-e057-40e7-807a-a9f3ce36d324

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66c7bf14-e057-40e7-807a-a9f3ce36d324
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-66c7bf14-e057-40e7-807a-a9f3ce36d324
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-c0bcef39-6733-4e4b-8202-e5ee52cecf90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0bcef39-6733-4e4b-8202-e5ee52cecf90
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0bcef39-6733-4e4b-8202-e5ee52cecf90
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-61b7cb53-764d-4dc7-8673-6f60e8beef19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61b7cb53-764d-4dc7-8673-6f60e8beef19
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-61b7cb53-764d-4dc7-8673-6f60e8beef19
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d3c87f3-5785-47f9-91a2-9e565ee12c14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d3c87f3-5785-47f9-91a2-9e565ee12c14
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d3c87f3-5785-47f9-91a2-9e565ee12c14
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-e032d3ba-6956-448a-a7d0-f86d1a46466c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e032d3ba-6956-448a-a7d0-f86d1a46466c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e032d3ba-6956-448a-a7d0-f86d1a46466c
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-a758a712-d2c3-4783-85c7-a2c68a0b43ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a758a712-d2c3-4783-85c7-a2c68a0b43ba
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a758a712-d2c3-4783-85c7-a2c68a0b43ba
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e81ef0d-a2db-4e1c-9338-82f99b364d6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e81ef0d-a2db-4e1c-9338-82f99b364d6f
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e81ef0d-a2db-4e1c-9338-82f99b364d6f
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-74492de0-dc5f-4ef8-ac63-c81a08d3c100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74492de0-dc5f-4ef8-ac63-c81a08d3c100
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-74492de0-dc5f-4ef8-ac63-c81a08d3c100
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-ee6ce6cb-5f3b-4986-922a-989ba9025687

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee6ce6cb-5f3b-4986-922a-989ba9025687
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee6ce6cb-5f3b-4986-922a-989ba9025687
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-27aca764-6eaf-453e-a963-5b27bcb1a621

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27aca764-6eaf-453e-a963-5b27bcb1a621
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-27aca764-6eaf-453e-a963-5b27bcb1a621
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-274494a6-917d-49a4-a149-b8b74c84d0d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-274494a6-917d-49a4-a149-b8b74c84d0d5
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-274494a6-917d-49a4-a149-b8b74c84d0d5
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc05bee9-5a6a-43d7-b4d1-d17c2c269cfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc05bee9-5a6a-43d7-b4d1-d17c2c269cfd
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc05bee9-5a6a-43d7-b4d1-d17c2c269cfd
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-645ee9d3-0a8e-4ed5-86a1-3ff8199cf8cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-645ee9d3-0a8e-4ed5-86a1-3ff8199cf8cf
Content-Type: application/json

--- response: 200 in 78 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-645ee9d3-0a8e-4ed5-86a1-3ff8199cf8cf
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d42a67f-22d2-4b65-8444-bd1b79d05579

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d42a67f-22d2-4b65-8444-bd1b79d05579
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d42a67f-22d2-4b65-8444-bd1b79d05579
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3dfab58-3a02-48c5-8ad8-52e7fdebfaca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3dfab58-3a02-48c5-8ad8-52e7fdebfaca
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3dfab58-3a02-48c5-8ad8-52e7fdebfaca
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec5188eb-f189-4a28-b890-db26e77112e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec5188eb-f189-4a28-b890-db26e77112e4
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec5188eb-f189-4a28-b890-db26e77112e4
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6d17319-f241-4bbf-9708-a1a1e9dcbe26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6d17319-f241-4bbf-9708-a1a1e9dcbe26
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6d17319-f241-4bbf-9708-a1a1e9dcbe26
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-22828f34-a3fa-4ac4-b581-9612a09b6804

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22828f34-a3fa-4ac4-b581-9612a09b6804
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-22828f34-a3fa-4ac4-b581-9612a09b6804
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-97995b1d-63af-4e72-8bbb-b440cb06397f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97995b1d-63af-4e72-8bbb-b440cb06397f
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-97995b1d-63af-4e72-8bbb-b440cb06397f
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-15d6799e-bc2e-4718-9e27-51574d2142a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15d6799e-bc2e-4718-9e27-51574d2142a2
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-15d6799e-bc2e-4718-9e27-51574d2142a2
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-1cfeed91-4524-4b2e-86c4-4953d27ca5ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cfeed91-4524-4b2e-86c4-4953d27ca5ff
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cfeed91-4524-4b2e-86c4-4953d27ca5ff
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-a2089a32-6459-47b5-a731-7fbeed2ce434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2089a32-6459-47b5-a731-7fbeed2ce434
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2089a32-6459-47b5-a731-7fbeed2ce434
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-898dd40e-c61a-4807-b32b-7e167dc152c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-898dd40e-c61a-4807-b32b-7e167dc152c9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-898dd40e-c61a-4807-b32b-7e167dc152c9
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a2c9b00-1059-4859-9fe8-178246ef4d75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a2c9b00-1059-4859-9fe8-178246ef4d75
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a2c9b00-1059-4859-9fe8-178246ef4d75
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-dda902de-9e18-4c53-a26b-df6c4071fcae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dda902de-9e18-4c53-a26b-df6c4071fcae
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-dda902de-9e18-4c53-a26b-df6c4071fcae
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-05327230-dd0a-4476-bfd0-5babc0289b45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05327230-dd0a-4476-bfd0-5babc0289b45
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-05327230-dd0a-4476-bfd0-5babc0289b45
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-24847e5e-0513-4034-bd82-5dab647fbe21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24847e5e-0513-4034-bd82-5dab647fbe21
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-24847e5e-0513-4034-bd82-5dab647fbe21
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-71e531ab-39da-40f5-9447-fb4f4449b787

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71e531ab-39da-40f5-9447-fb4f4449b787
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-71e531ab-39da-40f5-9447-fb4f4449b787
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7477e14-c182-4d99-a903-19c595f65bd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7477e14-c182-4d99-a903-19c595f65bd8
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7477e14-c182-4d99-a903-19c595f65bd8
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1a677ec-ee38-4946-afd1-b56be3856ad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1a677ec-ee38-4946-afd1-b56be3856ad0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1a677ec-ee38-4946-afd1-b56be3856ad0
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-ceaf247e-fd30-4bdf-a59a-70c6cc526de4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceaf247e-fd30-4bdf-a59a-70c6cc526de4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ceaf247e-fd30-4bdf-a59a-70c6cc526de4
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-4358e8fd-88af-4c42-9d9b-c5bf89875af9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4358e8fd-88af-4c42-9d9b-c5bf89875af9
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4358e8fd-88af-4c42-9d9b-c5bf89875af9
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-d657d28d-c48b-4ea2-97fe-2155755388c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d657d28d-c48b-4ea2-97fe-2155755388c6
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d657d28d-c48b-4ea2-97fe-2155755388c6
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a1b639a-1055-4f1a-9910-c955e0d366ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a1b639a-1055-4f1a-9910-c955e0d366ec
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a1b639a-1055-4f1a-9910-c955e0d366ec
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba3298c5-c6f5-4407-9d60-befd025df4e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba3298c5-c6f5-4407-9d60-befd025df4e6
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba3298c5-c6f5-4407-9d60-befd025df4e6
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-bba66954-cbe3-4489-810e-6eec02ae5170

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bba66954-cbe3-4489-810e-6eec02ae5170
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-bba66954-cbe3-4489-810e-6eec02ae5170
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3702188-50b7-42f7-bdd9-e6f5b3a4533e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3702188-50b7-42f7-bdd9-e6f5b3a4533e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3702188-50b7-42f7-bdd9-e6f5b3a4533e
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb76f148-5b8c-4abb-b90f-e6a7c403110c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb76f148-5b8c-4abb-b90f-e6a7c403110c
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb76f148-5b8c-4abb-b90f-e6a7c403110c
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7f8059e-3f9e-4fa6-a510-2498eb209a65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7f8059e-3f9e-4fa6-a510-2498eb209a65
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7f8059e-3f9e-4fa6-a510-2498eb209a65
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-4fd9861d-0e26-4a99-98aa-7f26c86e76eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fd9861d-0e26-4a99-98aa-7f26c86e76eb
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fd9861d-0e26-4a99-98aa-7f26c86e76eb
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-99bf00bd-d8e1-458e-a75f-212395443265

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99bf00bd-d8e1-458e-a75f-212395443265
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-99bf00bd-d8e1-458e-a75f-212395443265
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-c906b241-b7f2-40f3-b8ea-8fc6c17ab6a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c906b241-b7f2-40f3-b8ea-8fc6c17ab6a5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c906b241-b7f2-40f3-b8ea-8fc6c17ab6a5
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-27b67793-a3e2-449d-bcb5-e69179a88475

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27b67793-a3e2-449d-bcb5-e69179a88475
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-27b67793-a3e2-449d-bcb5-e69179a88475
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ebb21ed-51ef-40bd-b1a3-999eee0e5d34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ebb21ed-51ef-40bd-b1a3-999eee0e5d34
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ebb21ed-51ef-40bd-b1a3-999eee0e5d34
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-965981d7-d4a5-42ad-9dd4-b3631e45e0fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-965981d7-d4a5-42ad-9dd4-b3631e45e0fc
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-965981d7-d4a5-42ad-9dd4-b3631e45e0fc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-965981d7-d4a5-42ad-9dd4-b3631e45e0fc"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-8473e073-b9e5-42de-b91f-7b6f6deed1eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8473e073-b9e5-42de-b91f-7b6f6deed1eb
Content-Type: application/json

--- request body ---
{"handle":"qa-98c6ce385bd4","password":"****"}

--- response: 429 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8473e073-b9e5-42de-b91f-7b6f6deed1eb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-8473e073-b9e5-42de-b91f-7b6f6deed1eb"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-e947ab62-48ab-40ed-976b-af3c8af417b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e947ab62-48ab-40ed-976b-af3c8af417b1
Content-Type: application/json

--- request body ---
{"handle":"qa-f9e28f0d6817","displayName":"QA f9e28f0d6817","password":"****","region":"eu"}

--- response: 429 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e947ab62-48ab-40ed-976b-af3c8af417b1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-e947ab62-48ab-40ed-976b-af3c8af417b1"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-8fdd25e4-32b3-4c7a-b6d9-0c1901b36267

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fdd25e4-32b3-4c7a-b6d9-0c1901b36267
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fdd25e4-32b3-4c7a-b6d9-0c1901b36267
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8fdd25e4-32b3-4c7a-b6d9-0c1901b36267"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-82a57a2b-87b1-41d0-a641-81a9bc8a2cdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82a57a2b-87b1-41d0-a641-81a9bc8a2cdc
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82a57a2b-87b1-41d0-a641-81a9bc8a2cdc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-82a57a2b-87b1-41d0-a641-81a9bc8a2cdc"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a5914c9-6eb1-4f03-b81f-c72714957ced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a5914c9-6eb1-4f03-b81f-c72714957ced
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a5914c9-6eb1-4f03-b81f-c72714957ced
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6a5914c9-6eb1-4f03-b81f-c72714957ced"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-98c6ce385bd4
correlation: qa-c3232ace-dd09-41ee-b7c7-ba5883038509

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3232ace-dd09-41ee-b7c7-ba5883038509
Content-Type: application/json

--- response: 429 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3232ace-dd09-41ee-b7c7-ba5883038509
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-98c6ce385bd4","correlationId":"qa-c3232ace-dd09-41ee-b7c7-ba5883038509"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-6b2e05c3-5165-448f-afaf-9d3dba9bcb9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b2e05c3-5165-448f-afaf-9d3dba9bcb9d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-98c6ce385bd4","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b2e05c3-5165-448f-afaf-9d3dba9bcb9d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-6b2e05c3-5165-448f-afaf-9d3dba9bcb9d"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-3813661a-11bf-466d-a537-3f45592a800e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3813661a-11bf-466d-a537-3f45592a800e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3813661a-11bf-466d-a537-3f45592a800e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-3813661a-11bf-466d-a537-3f45592a800e"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359
correlation: qa-8c08c2d1-09ad-4459-9190-271e043eb500

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c08c2d1-09ad-4459-9190-271e043eb500
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c08c2d1-09ad-4459-9190-271e043eb500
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359","correlationId":"qa-8c08c2d1-09ad-4459-9190-271e043eb500"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359/messages
correlation: qa-b473f1b2-ece2-40f9-bb6e-fba197de6d14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b473f1b2-ece2-40f9-bb6e-fba197de6d14
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b473f1b2-ece2-40f9-bb6e-fba197de6d14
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359/messages","correlationId":"qa-b473f1b2-ece2-40f9-bb6e-fba197de6d14"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359/messages
correlation: qa-9be7de47-b361-41a2-bf52-15dd09f4ed40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be7de47-b361-41a2-bf52-15dd09f4ed40
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9be7de47-b361-41a2-bf52-15dd09f4ed40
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359/messages","correlationId":"qa-9be7de47-b361-41a2-bf52-15dd09f4ed40"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359/read
correlation: qa-c1088dce-3ab7-4bdf-80b7-ca3fb804c8b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1088dce-3ab7-4bdf-80b7-ca3fb804c8b1
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1088dce-3ab7-4bdf-80b7-ca3fb804c8b1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359/read","correlationId":"qa-c1088dce-3ab7-4bdf-80b7-ca3fb804c8b1"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359/close
correlation: qa-ac70ebd6-225e-4505-9311-86b962c11f06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac70ebd6-225e-4505-9311-86b962c11f06
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac70ebd6-225e-4505-9311-86b962c11f06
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_947bb55b-2f9f-4e87-9948-c918953f9359/close","correlationId":"qa-ac70ebd6-225e-4505-9311-86b962c11f06"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-5eccbea8-b657-4c6a-9df5-d8f6107c2c58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eccbea8-b657-4c6a-9df5-d8f6107c2c58
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5eccbea8-b657-4c6a-9df5-d8f6107c2c58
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-5eccbea8-b657-4c6a-9df5-d8f6107c2c58"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-1fb59cb8-ac9a-44f5-b7fe-e2af4b8072fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fb59cb8-ac9a-44f5-b7fe-e2af4b8072fe
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1fb59cb8-ac9a-44f5-b7fe-e2af4b8072fe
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-1fb59cb8-ac9a-44f5-b7fe-e2af4b8072fe"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dac9cd4d-b647-405c-aeec-c4d776cf3ca0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-864b2f816b024529aea3a0d7f99bcdf7
X-Correlation-Id: qa-dac9cd4d-b647-405c-aeec-c4d776cf3ca0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 2 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dac9cd4d-b647-405c-aeec-c4d776cf3ca0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-dac9cd4d-b647-405c-aeec-c4d776cf3ca0"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-c2345aba-d480-4c46-bb7c-cbd08da47b27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2345aba-d480-4c46-bb7c-cbd08da47b27
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2345aba-d480-4c46-bb7c-cbd08da47b27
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-c2345aba-d480-4c46-bb7c-cbd08da47b27"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a9026f1-1142-408a-b020-839b5f3ad6bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a9026f1-1142-408a-b020-839b5f3ad6bd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a9026f1-1142-408a-b020-839b5f3ad6bd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6a9026f1-1142-408a-b020-839b5f3ad6bd"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a7afa68-fcef-4e82-a736-a36d27fa041e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a7afa68-fcef-4e82-a736-a36d27fa041e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a7afa68-fcef-4e82-a736-a36d27fa041e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9a7afa68-fcef-4e82-a736-a36d27fa041e"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-79ad580d-bf62-4f11-8ba4-787b7d2f0ed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79ad580d-bf62-4f11-8ba4-787b7d2f0ed1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79ad580d-bf62-4f11-8ba4-787b7d2f0ed1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-79ad580d-bf62-4f11-8ba4-787b7d2f0ed1"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a2e0a93-8c0f-4dca-9e39-eba5829d37b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a2e0a93-8c0f-4dca-9e39-eba5829d37b4
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a2e0a93-8c0f-4dca-9e39-eba5829d37b4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3a2e0a93-8c0f-4dca-9e39-eba5829d37b4"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-4534783c-8b33-4854-abd0-76afdcaa0d76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4534783c-8b33-4854-abd0-76afdcaa0d76
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4534783c-8b33-4854-abd0-76afdcaa0d76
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4534783c-8b33-4854-abd0-76afdcaa0d76"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-8fa644aa-5cf4-4e56-9c26-7426fec4dceb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fa644aa-5cf4-4e56-9c26-7426fec4dceb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fa644aa-5cf4-4e56-9c26-7426fec4dceb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8fa644aa-5cf4-4e56-9c26-7426fec4dceb"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-29d90329-d9ba-4a15-b479-741431e9a887

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29d90329-d9ba-4a15-b479-741431e9a887
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29d90329-d9ba-4a15-b479-741431e9a887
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-29d90329-d9ba-4a15-b479-741431e9a887"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ec717b3-874e-4c22-a23b-347367b014ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ec717b3-874e-4c22-a23b-347367b014ea
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ec717b3-874e-4c22-a23b-347367b014ea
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1ec717b3-874e-4c22-a23b-347367b014ea"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f12a11b-fc8c-4131-88ce-9b81993740a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f12a11b-fc8c-4131-88ce-9b81993740a0
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f12a11b-fc8c-4131-88ce-9b81993740a0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2f12a11b-fc8c-4131-88ce-9b81993740a0"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-6dd33dd8-fc9b-4a6c-afdb-53866aae488b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dd33dd8-fc9b-4a6c-afdb-53866aae488b
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6dd33dd8-fc9b-4a6c-afdb-53866aae488b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6dd33dd8-fc9b-4a6c-afdb-53866aae488b"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-48f196b1-4225-402a-a5c6-d79a4799b55f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48f196b1-4225-402a-a5c6-d79a4799b55f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48f196b1-4225-402a-a5c6-d79a4799b55f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-48f196b1-4225-402a-a5c6-d79a4799b55f"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e513134-dd44-4b98-9878-4a4abc37ee3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e513134-dd44-4b98-9878-4a4abc37ee3c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e513134-dd44-4b98-9878-4a4abc37ee3c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4e513134-dd44-4b98-9878-4a4abc37ee3c"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-4af6cef5-46ad-4063-be1a-237807001cb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4af6cef5-46ad-4063-be1a-237807001cb4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4af6cef5-46ad-4063-be1a-237807001cb4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4af6cef5-46ad-4063-be1a-237807001cb4"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1d6b46d-f6dc-4e73-b5b5-1522d1b59b86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1d6b46d-f6dc-4e73-b5b5-1522d1b59b86
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1d6b46d-f6dc-4e73-b5b5-1522d1b59b86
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f1d6b46d-f6dc-4e73-b5b5-1522d1b59b86"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0578583-7f90-4cf1-960b-fa31c6df92f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0578583-7f90-4cf1-960b-fa31c6df92f6
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0578583-7f90-4cf1-960b-fa31c6df92f6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d0578583-7f90-4cf1-960b-fa31c6df92f6"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-d36df32b-7329-4445-bc6c-31c08b350b05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d36df32b-7329-4445-bc6c-31c08b350b05
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-d36df32b-7329-4445-bc6c-31c08b350b05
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

{"id":"acc_42c359fa-ff8a-4267-8870-c85a3fa8ff67","handle":"qa-98c6ce385bd4","displayName":"QA 98c6ce385bd4","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.058636831Z"}
```

## 98. POST /v1/auth/token

```text
#98 POST http://localhost:7070/v1/auth/token
correlation: qa-1fba1971-3037-47b8-a0bb-8060e1b3ebcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fba1971-3037-47b8-a0bb-8060e1b3ebcf
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a2356fc0fb","password":"****"}

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fba1971-3037-47b8-a0bb-8060e1b3ebcf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4a49d02-2261-470f-ab0a-7fb60785a219"}
```

## 99. DELETE /v1/accounts/me

```text
#99 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b1384d85-c078-47e2-a355-bad82549a64e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1384d85-c078-47e2-a355-bad82549a64e
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b1384d85-c078-47e2-a355-bad82549a64e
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
correlation: qa-461a28e0-0ded-4e6a-a7d2-ec9aaf6edc91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-461a28e0-0ded-4e6a-a7d2-ec9aaf6edc91
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a2356fc0fb","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-461a28e0-0ded-4e6a-a7d2-ec9aaf6edc91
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-461a28e0-0ded-4e6a-a7d2-ec9aaf6edc91"}
```

## 101. DELETE /v1/accounts/me

```text
#101 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-36330f9e-a806-482a-9712-fba7c5f943c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36330f9e-a806-482a-9712-fba7c5f943c4
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-36330f9e-a806-482a-9712-fba7c5f943c4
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
correlation: qa-6a9cb082-371e-4c5c-a48d-4267b6049632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a9cb082-371e-4c5c-a48d-4267b6049632
Content-Type: application/json

--- request body ---
{"handle":"qa-98c6ce385bd4","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a9cb082-371e-4c5c-a48d-4267b6049632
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a9cb082-371e-4c5c-a48d-4267b6049632"}
```
