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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-4f6dd97b-19a5-4f78-9d13-60caf99e73aa` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-e4a82ca1-e1b7-4e31-848f-f9e2a2e4474a` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-bd3a2cd0-2bdf-4027-9714-22012eacbb8e` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-56d11a3c-c306-4e21-9ea4-55d0fd69fb45` |
| 5 | `GET /v1/accounts/me` | 200 | 32 | `qa-b623b97f-d647-4664-9a52-89f7f0340263` |
| 6 | `GET /v1/accounts/me` | 200 | 22 | `qa-5098fc92-5530-4bbe-ad88-774ea711d0fa` |
| 7 | `GET /v1/accounts/me` | 200 | 22 | `qa-5bd5ec98-3178-4018-901e-89920518c584` |
| 8 | `GET /v1/accounts/me` | 200 | 12 | `qa-5025d460-74f5-4647-a779-2ec268bf6f0e` |
| 9 | `GET /v1/accounts/me` | 200 | 20 | `qa-27654f94-c6ec-4e20-9bbd-5d67a95d81eb` |
| 10 | `GET /v1/accounts/me` | 200 | 17 | `qa-1f344863-88aa-4754-8fe4-6c99966cf536` |
| 11 | `GET /v1/accounts/me` | 200 | 30 | `qa-599ae925-f860-4cb7-ba5e-1fb0da194bce` |
| 12 | `GET /v1/accounts/me` | 200 | 28 | `qa-162a649d-2b22-4149-86b8-60c807359b1a` |
| 13 | `GET /v1/accounts/me` | 200 | 22 | `qa-9477b17f-07c9-4079-a17d-3dc86cafc5cd` |
| 14 | `GET /v1/accounts/me` | 200 | 12 | `qa-8d951d73-b212-4953-bbc8-a6e481d32755` |
| 15 | `GET /v1/accounts/me` | 200 | 46 | `qa-58fee6bc-783f-48c0-a084-708e12f1c868` |
| 16 | `GET /v1/accounts/me` | 200 | 14 | `qa-aaf0d7c1-6ead-413a-9cae-5e5659a7f860` |
| 17 | `GET /v1/accounts/me` | 200 | 19 | `qa-fb5a6fd9-750f-42f5-ad16-1fba93dd1c25` |
| 18 | `GET /v1/accounts/me` | 200 | 41 | `qa-983b9c52-9272-4fe1-9730-cc161d7801ab` |
| 19 | `GET /v1/accounts/me` | 200 | 19 | `qa-5ad8bc07-52f1-46b0-8177-c1bbf5709549` |
| 20 | `GET /v1/accounts/me` | 200 | 20 | `qa-ca85817d-50fa-4e29-8fc1-4eb8fb07ec29` |
| 21 | `GET /v1/accounts/me` | 200 | 26 | `qa-a96a98bf-e309-4990-9246-68de576da927` |
| 22 | `GET /v1/accounts/me` | 200 | 19 | `qa-de349544-b0e3-4190-abc1-1f51a295a236` |
| 23 | `GET /v1/accounts/me` | 200 | 17 | `qa-45599d66-3090-40bd-9753-7047f7428d5e` |
| 24 | `GET /v1/accounts/me` | 200 | 25 | `qa-16f65e70-521a-4e69-9f64-ff88660e8ffa` |
| 25 | `GET /v1/accounts/me` | 200 | 19 | `qa-8ecb897d-62af-4de1-8e9c-266f4e3d4902` |
| 26 | `GET /v1/accounts/me` | 200 | 19 | `qa-94d33d82-eec2-4dbd-803b-d1d6ee2d4a4e` |
| 27 | `GET /v1/accounts/me` | 200 | 14 | `qa-c7ce1e8d-0a79-499e-b767-5e051eda87a5` |
| 28 | `GET /v1/accounts/me` | 200 | 13 | `qa-4dcf7b19-a553-49fa-bd35-cb5ba26f6a08` |
| 29 | `GET /v1/accounts/me` | 200 | 27 | `qa-17554ad9-64e4-4f56-a092-d42fe7b23a2a` |
| 30 | `GET /v1/accounts/me` | 200 | 17 | `qa-ecbc9cd5-3077-4a17-89bf-b85ae5e8ff66` |
| 31 | `GET /v1/accounts/me` | 200 | 16 | `qa-c4979d7c-a027-439a-8d02-b6c1956aea37` |
| 32 | `GET /v1/accounts/me` | 200 | 22 | `qa-84e8aeb9-f6e0-40ee-8d02-c90fb3dee61c` |
| 33 | `GET /v1/accounts/me` | 200 | 13 | `qa-57bd6a79-4638-4b6b-9cc8-8647484aac28` |
| 34 | `GET /v1/accounts/me` | 200 | 53 | `qa-38e9655a-d333-46b4-80b5-c665e56259ec` |
| 35 | `GET /v1/accounts/me` | 200 | 11 | `qa-acca57a3-1bd8-4a33-9e8f-a8065c251174` |
| 36 | `GET /v1/accounts/me` | 200 | 15 | `qa-91aaacb0-bf98-4b23-8f80-9e3fe64bdbba` |
| 37 | `GET /v1/accounts/me` | 200 | 12 | `qa-28e63b62-ff5c-42da-9d94-dccf4820ce68` |
| 38 | `GET /v1/accounts/me` | 200 | 19 | `qa-a8f6fd1e-b114-4e5d-a63c-813177c5d4f6` |
| 39 | `GET /v1/accounts/me` | 200 | 16 | `qa-1ae9a2b3-5129-43ce-a07b-f0529f90ba62` |
| 40 | `GET /v1/accounts/me` | 200 | 24 | `qa-b30ab1f8-8325-4bd4-b89a-309c8b37a125` |
| 41 | `GET /v1/accounts/me` | 200 | 19 | `qa-38138e27-7b59-424a-94e1-f30e3dade9ff` |
| 42 | `GET /v1/accounts/me` | 200 | 16 | `qa-4087f482-99d1-4919-b066-017242e9a99e` |
| 43 | `GET /v1/accounts/me` | 200 | 5 | `qa-84d9df26-5c14-4496-aa21-b34f5e20be20` |
| 44 | `GET /v1/accounts/me` | 200 | 5 | `qa-94609de1-67aa-4bf0-a2e7-6ae2f6b63a18` |
| 45 | `GET /v1/accounts/me` | 200 | 16 | `qa-17eba74c-dadd-4034-8eaf-06499a3639c2` |
| 46 | `GET /v1/accounts/me` | 200 | 8 | `qa-684fc8b8-004c-482d-885b-871a710ff58e` |
| 47 | `GET /v1/accounts/me` | 200 | 12 | `qa-3b41d1a9-db65-4945-aca0-e84121c78ced` |
| 48 | `GET /v1/accounts/me` | 200 | 10 | `qa-1905902d-e7cb-41c1-84a1-4803faa21155` |
| 49 | `GET /v1/accounts/me` | 200 | 8 | `qa-12db530c-bd7f-485a-8115-d622f081e002` |
| 50 | `GET /v1/accounts/me` | 200 | 22 | `qa-c5182d16-e1d8-40bc-bf57-cc1ac1cd8de7` |
| 51 | `GET /v1/accounts/me` | 200 | 15 | `qa-afec6ba4-fd97-4a21-9d4d-27fb9e9aadc9` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-0b40b954-5a54-4cd0-ad48-137335a793ca` |
| 53 | `GET /v1/accounts/me` | 200 | 11 | `qa-8c96df33-52d9-44b1-8dc4-6973c0e8be0a` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-3f47409e-6330-46a4-b1e0-9d8dfa9c212d` |
| 55 | `GET /v1/accounts/me` | 200 | 8 | `qa-269d5375-0ed3-4ce9-b5bb-52ddacd4b4ed` |
| 56 | `GET /v1/accounts/me` | 200 | 9 | `qa-85aaa821-0134-4831-b3db-37c6368dbcbd` |
| 57 | `GET /v1/accounts/me` | 200 | 4 | `qa-212f9781-5c4a-4c10-ae80-0ffbe21c429b` |
| 58 | `GET /v1/accounts/me` | 200 | 5 | `qa-6635321e-cf59-4d18-8dc5-a2201508a187` |
| 59 | `GET /v1/accounts/me` | 200 | 3 | `qa-6a56f495-ff31-4d6d-8323-8e9b20787bde` |
| 60 | `GET /v1/accounts/me` | 200 | 7 | `qa-695316b9-b7fc-4702-a55b-082da10e3489` |
| 61 | `GET /v1/accounts/me` | 200 | 5 | `qa-04f0de0a-1b98-4163-9d45-1e11f7f577f6` |
| 62 | `GET /v1/accounts/me` | 200 | 7 | `qa-d10e4d83-8db9-47b2-af61-d7e21bc80935` |
| 63 | `GET /v1/accounts/me` | 200 | 8 | `qa-745bf3c9-b6ec-40bf-811b-d7ed77a61ff5` |
| 64 | `GET /v1/accounts/me` | 429 | 4 | `qa-fbed405b-d29a-494a-aee9-dca5fbf68353` |
| 65 | `POST /v1/auth/token` | 429 | 20 | `qa-39830010-ef87-4c89-9ea9-fcacd07fa4e9` |
| 66 | `POST /v1/accounts` | 429 | 23 | `qa-799ccf6e-5b01-4cf4-b0a7-54093c253eb8` |
| 67 | `GET /v1/accounts/me` | 429 | 11 | `qa-8abd2ad2-2484-465b-a2ed-20aed6bbc504` |
| 68 | `PATCH /v1/accounts/me` | 429 | 6 | `qa-288416f9-db42-473f-9696-7c78c2eb3eef` |
| 69 | `DELETE /v1/accounts/me` | 429 | 10 | `qa-c5136558-5606-462c-8a6f-91dab22f3173` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 5 | `qa-716f3d76-570c-4e10-8849-4aeb97c419b1` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-69c6cd76-c8c3-42d4-a84c-8671cf1ba261` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-e28d16c2-1bb8-4680-acc9-3eaf995211ff` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-0155fa61-b530-447d-ba87-fb60c3ad8ebd` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-e51d2324-7d9e-4f92-bcf5-9b4f9bf8ee3e` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 5 | `qa-37b83107-291b-43ca-9edf-2c46aa68fdce` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 5 | `qa-a8e8a027-f30a-4bdc-b07f-8f53c84f5c3d` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 3 | `qa-e21be1f3-628a-4d5b-8c1d-7af0b879734a` |
| 78 | `GET /v1/credits/balance` | 429 | 5 | `qa-d520a4ba-fdcc-4e23-8bf4-a694436caa08` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-e8165777-2be9-4481-86d9-c6ab9491f721` |
| 80 | `POST /v1/credits/purchases` | 429 | 4 | `qa-6943bd77-d954-4a67-9868-13a2d24c1c37` |
| 81 | `GET /v1/admin/stats` | 429 | 5 | `qa-bed42094-eff5-4766-9829-ef7a40044d9c` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-2cc67c07-3950-4f44-b763-a83749b52174` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-ed12348a-4b72-4302-b4ea-86da9431ea25` |
| 84 | `GET /v1/accounts/me` | 429 | 5 | `qa-1d390abe-ba6a-43a6-9ec5-dca92404cefe` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-7ccb438f-6f5a-4f41-be57-6d2f1db26593` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-d46f9d1d-ec1b-49ef-8274-0d01e392ecb3` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-0e8f926f-4f9d-4126-934c-68efef571ea9` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-8b02b244-7542-46a3-8b52-4b7ea9bbbac3` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-e5bbf880-8c31-4e61-9311-909146aefbcc` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-7621c624-f993-4811-9355-d0b7510ce24c` |
| 91 | `GET /v1/accounts/me` | 429 | 5 | `qa-a74cb2b1-eb61-404d-a39c-86c4907168a6` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-aac3343d-90ac-4edd-a8a0-7ef5b2bdbe21` |
| 93 | `GET /v1/accounts/me` | 429 | 5 | `qa-9f612311-57c4-4f66-b1c7-d610a998a597` |
| 94 | `GET /v1/accounts/me` | 429 | 5 | `qa-4683d549-1993-477c-9931-b2fabec4e121` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-12924e1a-2ee5-4d95-bf26-7944bbae0ca9` |
| 96 | `GET /v1/accounts/me` | 200 | 5 | `qa-f5eecdbd-a95c-4f37-a2dd-a9bbc7ee6117` |
| 97 | `POST /v1/auth/token` | 200 | 17 | `qa-b63ee025-194e-493b-8ee7-4f7374e0fa9b` |
| 98 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-70080d55-956a-401d-8298-f7bd65ce4e55` |
| 99 | `POST /v1/auth/token` | 401 | 10 | `qa-b03a1ad8-96a1-4cd1-8b73-420e67cf51ef` |
| 100 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-c8c6f2c0-1a14-4569-a11f-f74d083b5d0f` |
| 101 | `POST /v1/auth/token` | 401 | 4 | `qa-16d91681-0185-4775-abbf-4d1df1117636` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4f6dd97b-19a5-4f78-9d13-60caf99e73aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f6dd97b-19a5-4f78-9d13-60caf99e73aa
Content-Type: application/json

--- request body ---
{"handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f6dd97b-19a5-4f78-9d13-60caf99e73aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Location: /v1/accounts/qa-ddcf78681ee3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e4a82ca1-e1b7-4e31-848f-f9e2a2e4474a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4a82ca1-e1b7-4e31-848f-f9e2a2e4474a
Content-Type: application/json

--- request body ---
{"handle":"qa-b13ab4741ec1","displayName":"QA b13ab4741ec1","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4a82ca1-e1b7-4e31-848f-f9e2a2e4474a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Location: /v1/accounts/qa-b13ab4741ec1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e192e68a-092d-4eb8-8da1-d51a5e0979b7","handle":"qa-b13ab4741ec1","displayName":"QA b13ab4741ec1","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.740105116Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bd3a2cd0-2bdf-4027-9714-22012eacbb8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd3a2cd0-2bdf-4027-9714-22012eacbb8e
Content-Type: application/json

--- request body ---
{"handle":"qa-ddcf78681ee3","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd3a2cd0-2bdf-4027-9714-22012eacbb8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-56d11a3c-c306-4e21-9ea4-55d0fd69fb45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56d11a3c-c306-4e21-9ea4-55d0fd69fb45
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b13ab4741ec1","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-56d11a3c-c306-4e21-9ea4-55d0fd69fb45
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
Location: /v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb","subject":"Error contract","status":"open","region":"eu","participants":["qa-ddcf78681ee3","qa-b13ab4741ec1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.834254396Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-b623b97f-d647-4664-9a52-89f7f0340263

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b623b97f-d647-4664-9a52-89f7f0340263
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-b623b97f-d647-4664-9a52-89f7f0340263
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-5098fc92-5530-4bbe-ad88-774ea711d0fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5098fc92-5530-4bbe-ad88-774ea711d0fa
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5098fc92-5530-4bbe-ad88-774ea711d0fa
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-5bd5ec98-3178-4018-901e-89920518c584

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bd5ec98-3178-4018-901e-89920518c584
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bd5ec98-3178-4018-901e-89920518c584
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-5025d460-74f5-4647-a779-2ec268bf6f0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5025d460-74f5-4647-a779-2ec268bf6f0e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5025d460-74f5-4647-a779-2ec268bf6f0e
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-27654f94-c6ec-4e20-9bbd-5d67a95d81eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27654f94-c6ec-4e20-9bbd-5d67a95d81eb
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-27654f94-c6ec-4e20-9bbd-5d67a95d81eb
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f344863-88aa-4754-8fe4-6c99966cf536

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f344863-88aa-4754-8fe4-6c99966cf536
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f344863-88aa-4754-8fe4-6c99966cf536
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-599ae925-f860-4cb7-ba5e-1fb0da194bce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-599ae925-f860-4cb7-ba5e-1fb0da194bce
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-599ae925-f860-4cb7-ba5e-1fb0da194bce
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-162a649d-2b22-4149-86b8-60c807359b1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-162a649d-2b22-4149-86b8-60c807359b1a
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-162a649d-2b22-4149-86b8-60c807359b1a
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-9477b17f-07c9-4079-a17d-3dc86cafc5cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9477b17f-07c9-4079-a17d-3dc86cafc5cd
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9477b17f-07c9-4079-a17d-3dc86cafc5cd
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d951d73-b212-4953-bbc8-a6e481d32755

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d951d73-b212-4953-bbc8-a6e481d32755
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d951d73-b212-4953-bbc8-a6e481d32755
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-58fee6bc-783f-48c0-a084-708e12f1c868

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58fee6bc-783f-48c0-a084-708e12f1c868
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-58fee6bc-783f-48c0-a084-708e12f1c868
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-aaf0d7c1-6ead-413a-9cae-5e5659a7f860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaf0d7c1-6ead-413a-9cae-5e5659a7f860
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaf0d7c1-6ead-413a-9cae-5e5659a7f860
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb5a6fd9-750f-42f5-ad16-1fba93dd1c25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb5a6fd9-750f-42f5-ad16-1fba93dd1c25
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb5a6fd9-750f-42f5-ad16-1fba93dd1c25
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-983b9c52-9272-4fe1-9730-cc161d7801ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-983b9c52-9272-4fe1-9730-cc161d7801ab
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-983b9c52-9272-4fe1-9730-cc161d7801ab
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ad8bc07-52f1-46b0-8177-c1bbf5709549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad8bc07-52f1-46b0-8177-c1bbf5709549
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ad8bc07-52f1-46b0-8177-c1bbf5709549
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca85817d-50fa-4e29-8fc1-4eb8fb07ec29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca85817d-50fa-4e29-8fc1-4eb8fb07ec29
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca85817d-50fa-4e29-8fc1-4eb8fb07ec29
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-a96a98bf-e309-4990-9246-68de576da927

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a96a98bf-e309-4990-9246-68de576da927
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a96a98bf-e309-4990-9246-68de576da927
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-de349544-b0e3-4190-abc1-1f51a295a236

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de349544-b0e3-4190-abc1-1f51a295a236
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-de349544-b0e3-4190-abc1-1f51a295a236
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-45599d66-3090-40bd-9753-7047f7428d5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45599d66-3090-40bd-9753-7047f7428d5e
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-45599d66-3090-40bd-9753-7047f7428d5e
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-16f65e70-521a-4e69-9f64-ff88660e8ffa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16f65e70-521a-4e69-9f64-ff88660e8ffa
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-16f65e70-521a-4e69-9f64-ff88660e8ffa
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ecb897d-62af-4de1-8e9c-266f4e3d4902

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ecb897d-62af-4de1-8e9c-266f4e3d4902
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ecb897d-62af-4de1-8e9c-266f4e3d4902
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-94d33d82-eec2-4dbd-803b-d1d6ee2d4a4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94d33d82-eec2-4dbd-803b-d1d6ee2d4a4e
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-94d33d82-eec2-4dbd-803b-d1d6ee2d4a4e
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-c7ce1e8d-0a79-499e-b767-5e051eda87a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ce1e8d-0a79-499e-b767-5e051eda87a5
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7ce1e8d-0a79-499e-b767-5e051eda87a5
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-4dcf7b19-a553-49fa-bd35-cb5ba26f6a08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dcf7b19-a553-49fa-bd35-cb5ba26f6a08
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dcf7b19-a553-49fa-bd35-cb5ba26f6a08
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-17554ad9-64e4-4f56-a092-d42fe7b23a2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17554ad9-64e4-4f56-a092-d42fe7b23a2a
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-17554ad9-64e4-4f56-a092-d42fe7b23a2a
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-ecbc9cd5-3077-4a17-89bf-b85ae5e8ff66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecbc9cd5-3077-4a17-89bf-b85ae5e8ff66
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecbc9cd5-3077-4a17-89bf-b85ae5e8ff66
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-c4979d7c-a027-439a-8d02-b6c1956aea37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4979d7c-a027-439a-8d02-b6c1956aea37
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4979d7c-a027-439a-8d02-b6c1956aea37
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-84e8aeb9-f6e0-40ee-8d02-c90fb3dee61c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84e8aeb9-f6e0-40ee-8d02-c90fb3dee61c
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-84e8aeb9-f6e0-40ee-8d02-c90fb3dee61c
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-57bd6a79-4638-4b6b-9cc8-8647484aac28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57bd6a79-4638-4b6b-9cc8-8647484aac28
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-57bd6a79-4638-4b6b-9cc8-8647484aac28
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-38e9655a-d333-46b4-80b5-c665e56259ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38e9655a-d333-46b4-80b5-c665e56259ec
Content-Type: application/json

--- response: 200 in 53 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-38e9655a-d333-46b4-80b5-c665e56259ec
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-acca57a3-1bd8-4a33-9e8f-a8065c251174

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acca57a3-1bd8-4a33-9e8f-a8065c251174
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-acca57a3-1bd8-4a33-9e8f-a8065c251174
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-91aaacb0-bf98-4b23-8f80-9e3fe64bdbba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91aaacb0-bf98-4b23-8f80-9e3fe64bdbba
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-91aaacb0-bf98-4b23-8f80-9e3fe64bdbba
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-28e63b62-ff5c-42da-9d94-dccf4820ce68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28e63b62-ff5c-42da-9d94-dccf4820ce68
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-28e63b62-ff5c-42da-9d94-dccf4820ce68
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8f6fd1e-b114-4e5d-a63c-813177c5d4f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8f6fd1e-b114-4e5d-a63c-813177c5d4f6
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8f6fd1e-b114-4e5d-a63c-813177c5d4f6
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ae9a2b3-5129-43ce-a07b-f0529f90ba62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ae9a2b3-5129-43ce-a07b-f0529f90ba62
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ae9a2b3-5129-43ce-a07b-f0529f90ba62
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-b30ab1f8-8325-4bd4-b89a-309c8b37a125

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b30ab1f8-8325-4bd4-b89a-309c8b37a125
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b30ab1f8-8325-4bd4-b89a-309c8b37a125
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-38138e27-7b59-424a-94e1-f30e3dade9ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38138e27-7b59-424a-94e1-f30e3dade9ff
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-38138e27-7b59-424a-94e1-f30e3dade9ff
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-4087f482-99d1-4919-b066-017242e9a99e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4087f482-99d1-4919-b066-017242e9a99e
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4087f482-99d1-4919-b066-017242e9a99e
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-84d9df26-5c14-4496-aa21-b34f5e20be20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84d9df26-5c14-4496-aa21-b34f5e20be20
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-84d9df26-5c14-4496-aa21-b34f5e20be20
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-94609de1-67aa-4bf0-a2e7-6ae2f6b63a18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94609de1-67aa-4bf0-a2e7-6ae2f6b63a18
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-94609de1-67aa-4bf0-a2e7-6ae2f6b63a18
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-17eba74c-dadd-4034-8eaf-06499a3639c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17eba74c-dadd-4034-8eaf-06499a3639c2
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-17eba74c-dadd-4034-8eaf-06499a3639c2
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-684fc8b8-004c-482d-885b-871a710ff58e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-684fc8b8-004c-482d-885b-871a710ff58e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-684fc8b8-004c-482d-885b-871a710ff58e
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b41d1a9-db65-4945-aca0-e84121c78ced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b41d1a9-db65-4945-aca0-e84121c78ced
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b41d1a9-db65-4945-aca0-e84121c78ced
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-1905902d-e7cb-41c1-84a1-4803faa21155

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1905902d-e7cb-41c1-84a1-4803faa21155
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1905902d-e7cb-41c1-84a1-4803faa21155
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-12db530c-bd7f-485a-8115-d622f081e002

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12db530c-bd7f-485a-8115-d622f081e002
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-12db530c-bd7f-485a-8115-d622f081e002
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-c5182d16-e1d8-40bc-bf57-cc1ac1cd8de7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5182d16-e1d8-40bc-bf57-cc1ac1cd8de7
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5182d16-e1d8-40bc-bf57-cc1ac1cd8de7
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-afec6ba4-fd97-4a21-9d4d-27fb9e9aadc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afec6ba4-fd97-4a21-9d4d-27fb9e9aadc9
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-afec6ba4-fd97-4a21-9d4d-27fb9e9aadc9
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b40b954-5a54-4cd0-ad48-137335a793ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b40b954-5a54-4cd0-ad48-137335a793ca
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b40b954-5a54-4cd0-ad48-137335a793ca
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-8c96df33-52d9-44b1-8dc4-6973c0e8be0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c96df33-52d9-44b1-8dc4-6973c0e8be0a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c96df33-52d9-44b1-8dc4-6973c0e8be0a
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f47409e-6330-46a4-b1e0-9d8dfa9c212d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f47409e-6330-46a4-b1e0-9d8dfa9c212d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f47409e-6330-46a4-b1e0-9d8dfa9c212d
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-269d5375-0ed3-4ce9-b5bb-52ddacd4b4ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-269d5375-0ed3-4ce9-b5bb-52ddacd4b4ed
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-269d5375-0ed3-4ce9-b5bb-52ddacd4b4ed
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-85aaa821-0134-4831-b3db-37c6368dbcbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85aaa821-0134-4831-b3db-37c6368dbcbd
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-85aaa821-0134-4831-b3db-37c6368dbcbd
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-212f9781-5c4a-4c10-ae80-0ffbe21c429b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-212f9781-5c4a-4c10-ae80-0ffbe21c429b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-212f9781-5c4a-4c10-ae80-0ffbe21c429b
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-6635321e-cf59-4d18-8dc5-a2201508a187

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6635321e-cf59-4d18-8dc5-a2201508a187
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6635321e-cf59-4d18-8dc5-a2201508a187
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a56f495-ff31-4d6d-8323-8e9b20787bde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a56f495-ff31-4d6d-8323-8e9b20787bde
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a56f495-ff31-4d6d-8323-8e9b20787bde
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-695316b9-b7fc-4702-a55b-082da10e3489

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-695316b9-b7fc-4702-a55b-082da10e3489
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-695316b9-b7fc-4702-a55b-082da10e3489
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-04f0de0a-1b98-4163-9d45-1e11f7f577f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04f0de0a-1b98-4163-9d45-1e11f7f577f6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-04f0de0a-1b98-4163-9d45-1e11f7f577f6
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-d10e4d83-8db9-47b2-af61-d7e21bc80935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d10e4d83-8db9-47b2-af61-d7e21bc80935
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d10e4d83-8db9-47b2-af61-d7e21bc80935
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-745bf3c9-b6ec-40bf-811b-d7ed77a61ff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-745bf3c9-b6ec-40bf-811b-d7ed77a61ff5
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-745bf3c9-b6ec-40bf-811b-d7ed77a61ff5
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-fbed405b-d29a-494a-aee9-dca5fbf68353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbed405b-d29a-494a-aee9-dca5fbf68353
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbed405b-d29a-494a-aee9-dca5fbf68353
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fbed405b-d29a-494a-aee9-dca5fbf68353"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-39830010-ef87-4c89-9ea9-fcacd07fa4e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39830010-ef87-4c89-9ea9-fcacd07fa4e9
Content-Type: application/json

--- request body ---
{"handle":"qa-ddcf78681ee3","password":"****"}

--- response: 429 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39830010-ef87-4c89-9ea9-fcacd07fa4e9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-39830010-ef87-4c89-9ea9-fcacd07fa4e9"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-799ccf6e-5b01-4cf4-b0a7-54093c253eb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-799ccf6e-5b01-4cf4-b0a7-54093c253eb8
Content-Type: application/json

--- request body ---
{"handle":"qa-3a28e658b0ce","displayName":"QA 3a28e658b0ce","password":"****","region":"eu"}

--- response: 429 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-799ccf6e-5b01-4cf4-b0a7-54093c253eb8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-799ccf6e-5b01-4cf4-b0a7-54093c253eb8"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-8abd2ad2-2484-465b-a2ed-20aed6bbc504

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8abd2ad2-2484-465b-a2ed-20aed6bbc504
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8abd2ad2-2484-465b-a2ed-20aed6bbc504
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8abd2ad2-2484-465b-a2ed-20aed6bbc504"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-288416f9-db42-473f-9696-7c78c2eb3eef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-288416f9-db42-473f-9696-7c78c2eb3eef
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-288416f9-db42-473f-9696-7c78c2eb3eef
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-288416f9-db42-473f-9696-7c78c2eb3eef"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c5136558-5606-462c-8a6f-91dab22f3173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5136558-5606-462c-8a6f-91dab22f3173
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5136558-5606-462c-8a6f-91dab22f3173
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c5136558-5606-462c-8a6f-91dab22f3173"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-ddcf78681ee3
correlation: qa-716f3d76-570c-4e10-8849-4aeb97c419b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-716f3d76-570c-4e10-8849-4aeb97c419b1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-716f3d76-570c-4e10-8849-4aeb97c419b1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-ddcf78681ee3","correlationId":"qa-716f3d76-570c-4e10-8849-4aeb97c419b1"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-69c6cd76-c8c3-42d4-a84c-8671cf1ba261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69c6cd76-c8c3-42d4-a84c-8671cf1ba261
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ddcf78681ee3","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69c6cd76-c8c3-42d4-a84c-8671cf1ba261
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-69c6cd76-c8c3-42d4-a84c-8671cf1ba261"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-e28d16c2-1bb8-4680-acc9-3eaf995211ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e28d16c2-1bb8-4680-acc9-3eaf995211ff
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e28d16c2-1bb8-4680-acc9-3eaf995211ff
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-e28d16c2-1bb8-4680-acc9-3eaf995211ff"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb
correlation: qa-0155fa61-b530-447d-ba87-fb60c3ad8ebd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0155fa61-b530-447d-ba87-fb60c3ad8ebd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0155fa61-b530-447d-ba87-fb60c3ad8ebd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb","correlationId":"qa-0155fa61-b530-447d-ba87-fb60c3ad8ebd"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb/messages
correlation: qa-e51d2324-7d9e-4f92-bcf5-9b4f9bf8ee3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e51d2324-7d9e-4f92-bcf5-9b4f9bf8ee3e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e51d2324-7d9e-4f92-bcf5-9b4f9bf8ee3e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb/messages","correlationId":"qa-e51d2324-7d9e-4f92-bcf5-9b4f9bf8ee3e"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb/messages
correlation: qa-37b83107-291b-43ca-9edf-2c46aa68fdce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37b83107-291b-43ca-9edf-2c46aa68fdce
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37b83107-291b-43ca-9edf-2c46aa68fdce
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb/messages","correlationId":"qa-37b83107-291b-43ca-9edf-2c46aa68fdce"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb/read
correlation: qa-a8e8a027-f30a-4bdc-b07f-8f53c84f5c3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8e8a027-f30a-4bdc-b07f-8f53c84f5c3d
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8e8a027-f30a-4bdc-b07f-8f53c84f5c3d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb/read","correlationId":"qa-a8e8a027-f30a-4bdc-b07f-8f53c84f5c3d"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb/close
correlation: qa-e21be1f3-628a-4d5b-8c1d-7af0b879734a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e21be1f3-628a-4d5b-8c1d-7af0b879734a
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e21be1f3-628a-4d5b-8c1d-7af0b879734a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_03665d0d-d8b0-4757-ae71-fd1ef96755fb/close","correlationId":"qa-e21be1f3-628a-4d5b-8c1d-7af0b879734a"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-d520a4ba-fdcc-4e23-8bf4-a694436caa08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d520a4ba-fdcc-4e23-8bf4-a694436caa08
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d520a4ba-fdcc-4e23-8bf4-a694436caa08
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-d520a4ba-fdcc-4e23-8bf4-a694436caa08"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-e8165777-2be9-4481-86d9-c6ab9491f721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8165777-2be9-4481-86d9-c6ab9491f721
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8165777-2be9-4481-86d9-c6ab9491f721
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-e8165777-2be9-4481-86d9-c6ab9491f721"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6943bd77-d954-4a67-9868-13a2d24c1c37

--- request headers ---
Accept: application/json
Idempotency-Key: qa-30982adce6f745258f7dea9e6adcfed8
X-Correlation-Id: qa-6943bd77-d954-4a67-9868-13a2d24c1c37
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6943bd77-d954-4a67-9868-13a2d24c1c37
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-6943bd77-d954-4a67-9868-13a2d24c1c37"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-bed42094-eff5-4766-9829-ef7a40044d9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bed42094-eff5-4766-9829-ef7a40044d9c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bed42094-eff5-4766-9829-ef7a40044d9c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-bed42094-eff5-4766-9829-ef7a40044d9c"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-2cc67c07-3950-4f44-b763-a83749b52174

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cc67c07-3950-4f44-b763-a83749b52174
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cc67c07-3950-4f44-b763-a83749b52174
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2cc67c07-3950-4f44-b763-a83749b52174"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed12348a-4b72-4302-b4ea-86da9431ea25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed12348a-4b72-4302-b4ea-86da9431ea25
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed12348a-4b72-4302-b4ea-86da9431ea25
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ed12348a-4b72-4302-b4ea-86da9431ea25"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d390abe-ba6a-43a6-9ec5-dca92404cefe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d390abe-ba6a-43a6-9ec5-dca92404cefe
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d390abe-ba6a-43a6-9ec5-dca92404cefe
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1d390abe-ba6a-43a6-9ec5-dca92404cefe"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-7ccb438f-6f5a-4f41-be57-6d2f1db26593

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ccb438f-6f5a-4f41-be57-6d2f1db26593
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ccb438f-6f5a-4f41-be57-6d2f1db26593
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7ccb438f-6f5a-4f41-be57-6d2f1db26593"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-d46f9d1d-ec1b-49ef-8274-0d01e392ecb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d46f9d1d-ec1b-49ef-8274-0d01e392ecb3
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d46f9d1d-ec1b-49ef-8274-0d01e392ecb3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d46f9d1d-ec1b-49ef-8274-0d01e392ecb3"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e8f926f-4f9d-4126-934c-68efef571ea9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e8f926f-4f9d-4126-934c-68efef571ea9
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e8f926f-4f9d-4126-934c-68efef571ea9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0e8f926f-4f9d-4126-934c-68efef571ea9"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b02b244-7542-46a3-8b52-4b7ea9bbbac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b02b244-7542-46a3-8b52-4b7ea9bbbac3
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b02b244-7542-46a3-8b52-4b7ea9bbbac3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8b02b244-7542-46a3-8b52-4b7ea9bbbac3"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5bbf880-8c31-4e61-9311-909146aefbcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5bbf880-8c31-4e61-9311-909146aefbcc
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5bbf880-8c31-4e61-9311-909146aefbcc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e5bbf880-8c31-4e61-9311-909146aefbcc"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-7621c624-f993-4811-9355-d0b7510ce24c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7621c624-f993-4811-9355-d0b7510ce24c
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7621c624-f993-4811-9355-d0b7510ce24c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7621c624-f993-4811-9355-d0b7510ce24c"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-a74cb2b1-eb61-404d-a39c-86c4907168a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a74cb2b1-eb61-404d-a39c-86c4907168a6
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a74cb2b1-eb61-404d-a39c-86c4907168a6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a74cb2b1-eb61-404d-a39c-86c4907168a6"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-aac3343d-90ac-4edd-a8a0-7ef5b2bdbe21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aac3343d-90ac-4edd-a8a0-7ef5b2bdbe21
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aac3343d-90ac-4edd-a8a0-7ef5b2bdbe21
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-aac3343d-90ac-4edd-a8a0-7ef5b2bdbe21"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f612311-57c4-4f66-b1c7-d610a998a597

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f612311-57c4-4f66-b1c7-d610a998a597
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f612311-57c4-4f66-b1c7-d610a998a597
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9f612311-57c4-4f66-b1c7-d610a998a597"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-4683d549-1993-477c-9931-b2fabec4e121

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4683d549-1993-477c-9931-b2fabec4e121
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4683d549-1993-477c-9931-b2fabec4e121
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4683d549-1993-477c-9931-b2fabec4e121"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-12924e1a-2ee5-4d95-bf26-7944bbae0ca9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12924e1a-2ee5-4d95-bf26-7944bbae0ca9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12924e1a-2ee5-4d95-bf26-7944bbae0ca9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-12924e1a-2ee5-4d95-bf26-7944bbae0ca9"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5eecdbd-a95c-4f37-a2dd-a9bbc7ee6117

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5eecdbd-a95c-4f37-a2dd-a9bbc7ee6117
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5eecdbd-a95c-4f37-a2dd-a9bbc7ee6117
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

{"id":"acc_1a5e220a-5ee8-4e63-929a-5ddf2bc7924c","handle":"qa-ddcf78681ee3","displayName":"QA ddcf78681ee3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.671770936Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-b63ee025-194e-493b-8ee7-4f7374e0fa9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b63ee025-194e-493b-8ee7-4f7374e0fa9b
Content-Type: application/json

--- request body ---
{"handle":"qa-b13ab4741ec1","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-b63ee025-194e-493b-8ee7-4f7374e0fa9b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e192e68a-092d-4eb8-8da1-d51a5e0979b7"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70080d55-956a-401d-8298-f7bd65ce4e55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70080d55-956a-401d-8298-f7bd65ce4e55
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70080d55-956a-401d-8298-f7bd65ce4e55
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
correlation: qa-b03a1ad8-96a1-4cd1-8b73-420e67cf51ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b03a1ad8-96a1-4cd1-8b73-420e67cf51ef
Content-Type: application/json

--- request body ---
{"handle":"qa-b13ab4741ec1","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b03a1ad8-96a1-4cd1-8b73-420e67cf51ef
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b03a1ad8-96a1-4cd1-8b73-420e67cf51ef"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8c6f2c0-1a14-4569-a11f-f74d083b5d0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8c6f2c0-1a14-4569-a11f-f74d083b5d0f
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8c6f2c0-1a14-4569-a11f-f74d083b5d0f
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
correlation: qa-16d91681-0185-4775-abbf-4d1df1117636

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16d91681-0185-4775-abbf-4d1df1117636
Content-Type: application/json

--- request body ---
{"handle":"qa-ddcf78681ee3","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16d91681-0185-4775-abbf-4d1df1117636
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16d91681-0185-4775-abbf-4d1df1117636"}
```
