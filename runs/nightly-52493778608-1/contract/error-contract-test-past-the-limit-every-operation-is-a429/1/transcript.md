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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-7fcaf8a9-403a-4a1a-baca-a3c1a5a03287` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-197579b9-1571-4e2b-8f20-691e85ebfaf7` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-a092b6f3-174a-4259-b30f-e56c3c0d1972` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-d8abfac6-f424-4d5a-9289-3d8dd8b22678` |
| 5 | `GET /v1/accounts/me` | 200 | 19 | `qa-175f154d-7ad6-426d-8a18-966dd1619220` |
| 6 | `GET /v1/accounts/me` | 200 | 23 | `qa-2c014664-4585-4b17-a702-163f980ecfce` |
| 7 | `GET /v1/accounts/me` | 200 | 11 | `qa-c8a51ceb-94c3-48cd-887c-71411862e829` |
| 8 | `GET /v1/accounts/me` | 200 | 11 | `qa-d2d6114f-ec17-4761-be44-93635a43d24e` |
| 9 | `GET /v1/accounts/me` | 200 | 5 | `qa-1da287b3-2039-4777-b05e-75be9a4fa0dd` |
| 10 | `GET /v1/accounts/me` | 200 | 13 | `qa-edf194bb-cce2-4cf9-a543-32ca71cc737a` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-20f238a5-9365-4192-a7bb-00f78d7195ae` |
| 12 | `GET /v1/accounts/me` | 200 | 14 | `qa-339e01f4-4e8b-446d-9938-5eb57a1a920a` |
| 13 | `GET /v1/accounts/me` | 200 | 15 | `qa-3cff818e-d11f-41f3-ab4c-13d81fa53fcb` |
| 14 | `GET /v1/accounts/me` | 200 | 10 | `qa-d00bc533-abe8-4b30-86f2-fd5fef2b73e1` |
| 15 | `GET /v1/accounts/me` | 200 | 7 | `qa-96951555-2c69-405d-8774-ba800b1dabde` |
| 16 | `GET /v1/accounts/me` | 200 | 17 | `qa-fa277f90-2c98-477a-898d-17e869c36862` |
| 17 | `GET /v1/accounts/me` | 200 | 11 | `qa-f03ed2f9-0b20-446a-82fc-58edb9ccb57b` |
| 18 | `GET /v1/accounts/me` | 200 | 20 | `qa-439ff265-21a7-452a-a69c-291d4c5fb30e` |
| 19 | `GET /v1/accounts/me` | 200 | 29 | `qa-b748f5d5-79a6-495a-ac20-adb81d015f47` |
| 20 | `GET /v1/accounts/me` | 200 | 20 | `qa-71e05d4c-cf0d-45d6-9e4b-37e14a07d986` |
| 21 | `GET /v1/accounts/me` | 200 | 11 | `qa-8a099c1f-0eba-41b4-a5fb-5898d5675e9f` |
| 22 | `GET /v1/accounts/me` | 200 | 17 | `qa-68ad7214-c56a-456a-894d-9b865c7c97e0` |
| 23 | `GET /v1/accounts/me` | 200 | 11 | `qa-35440eaa-a0c3-4004-b435-80ffce9bed2c` |
| 24 | `GET /v1/accounts/me` | 200 | 8 | `qa-84af4d7e-a103-4cf0-8433-19875fb63f5f` |
| 25 | `GET /v1/accounts/me` | 200 | 11 | `qa-a68fa335-fb69-4942-aaac-e9294357a125` |
| 26 | `GET /v1/accounts/me` | 200 | 9 | `qa-6d598570-d8a9-452a-b30d-73e4d25f303d` |
| 27 | `GET /v1/accounts/me` | 200 | 11 | `qa-91253b23-f8bb-4a33-88d8-eca13f86851a` |
| 28 | `GET /v1/accounts/me` | 200 | 48 | `qa-201cbe80-4bf7-4b74-9b54-7055d1ee7b5e` |
| 29 | `GET /v1/accounts/me` | 200 | 36 | `qa-63244f31-17c8-4457-a213-bbb9c058d9c3` |
| 30 | `GET /v1/accounts/me` | 200 | 12 | `qa-de00db18-4a67-4d24-936f-a7419f1abc00` |
| 31 | `GET /v1/accounts/me` | 200 | 17 | `qa-3527315c-cc99-46d1-93fd-273417b76fd8` |
| 32 | `GET /v1/accounts/me` | 200 | 9 | `qa-bc67a94a-e8e4-4ca8-9d63-d1118c5f84a4` |
| 33 | `GET /v1/accounts/me` | 200 | 39 | `qa-b5711fbf-9982-4431-8e51-5ae703d8a6ec` |
| 34 | `GET /v1/accounts/me` | 200 | 10 | `qa-5fbef77f-c1b7-439b-8b5c-16ad24eb029c` |
| 35 | `GET /v1/accounts/me` | 200 | 12 | `qa-41861dd0-136f-40ea-ace7-a241f18358c9` |
| 36 | `GET /v1/accounts/me` | 200 | 10 | `qa-4acf7b85-2bce-475f-9837-2f5eba1fd683` |
| 37 | `GET /v1/accounts/me` | 200 | 11 | `qa-bbd30827-6b7f-41fc-97cc-51d313e16909` |
| 38 | `GET /v1/accounts/me` | 200 | 4 | `qa-08dcd3cf-4be1-49dc-bad5-8ab3ff8bdc46` |
| 39 | `GET /v1/accounts/me` | 200 | 8 | `qa-134279a3-0549-4395-a431-ca1fa92e81ee` |
| 40 | `GET /v1/accounts/me` | 200 | 5 | `qa-8b0bf821-cedf-44a1-bf63-305c162414ad` |
| 41 | `GET /v1/accounts/me` | 200 | 4 | `qa-ba09fda9-1a8c-4605-9d6e-408c2e1f798e` |
| 42 | `GET /v1/accounts/me` | 200 | 3 | `qa-6c25c5fa-a373-4e08-abd3-12661b86ec36` |
| 43 | `GET /v1/accounts/me` | 200 | 5 | `qa-88619333-5de1-4eab-8cf7-c83e81a36d4f` |
| 44 | `GET /v1/accounts/me` | 200 | 8 | `qa-aae35f03-923b-41bb-b93d-fa5dfb2543b8` |
| 45 | `GET /v1/accounts/me` | 200 | 5 | `qa-9c84d7a1-a68b-489e-8daf-e5e44df0b20d` |
| 46 | `GET /v1/accounts/me` | 200 | 7 | `qa-105eb899-9f56-4a02-92df-4bef11be6734` |
| 47 | `GET /v1/accounts/me` | 200 | 7 | `qa-9d774afc-d2b9-44f8-95ff-19eefeecb6e8` |
| 48 | `GET /v1/accounts/me` | 200 | 9 | `qa-62d77186-1d1f-4911-bf80-612f39bd1a11` |
| 49 | `GET /v1/accounts/me` | 200 | 9 | `qa-029521e3-2061-4852-9416-886554dbb64b` |
| 50 | `GET /v1/accounts/me` | 200 | 11 | `qa-824b41c7-a9df-4562-a99f-9b55b7d32dc8` |
| 51 | `GET /v1/accounts/me` | 200 | 8 | `qa-5aeda8ed-5f75-4f0c-9a46-e5ab0b69fd31` |
| 52 | `GET /v1/accounts/me` | 200 | 3 | `qa-aa318124-3d5c-411c-94f3-8cbe58a9e669` |
| 53 | `GET /v1/accounts/me` | 200 | 4 | `qa-a30647c2-5728-42aa-8ac7-5bfe988f514e` |
| 54 | `GET /v1/accounts/me` | 200 | 17 | `qa-cbec829d-f9ae-4cfe-ac99-23f3ab1f10c3` |
| 55 | `GET /v1/accounts/me` | 200 | 13 | `qa-e7e3d6f6-0d24-43f3-b1cf-48725dee005e` |
| 56 | `GET /v1/accounts/me` | 200 | 10 | `qa-ea64f1af-081c-4762-bcf1-c63a0c7aa9b5` |
| 57 | `GET /v1/accounts/me` | 200 | 12 | `qa-081e67e1-8cc9-4148-9b06-c37b4fcf4c67` |
| 58 | `GET /v1/accounts/me` | 200 | 18 | `qa-6a2450fe-3b6c-43df-b989-0f8d940f128c` |
| 59 | `GET /v1/accounts/me` | 200 | 13 | `qa-ed3768e2-1530-4d7c-98fe-ba76cc7f896e` |
| 60 | `GET /v1/accounts/me` | 200 | 11 | `qa-7292e27e-78d1-4a0c-9a35-5e48dc3255bd` |
| 61 | `GET /v1/accounts/me` | 200 | 12 | `qa-ce8f237d-499a-49fb-bded-3c743bfab69c` |
| 62 | `GET /v1/accounts/me` | 200 | 9 | `qa-0514a7a8-bd97-427e-85e0-1cddd598863e` |
| 63 | `GET /v1/accounts/me` | 200 | 22 | `qa-c6f25824-9b19-40c6-811c-45db79bf4918` |
| 64 | `GET /v1/accounts/me` | 429 | 9 | `qa-5867fef9-5404-4010-8444-6987d8a6fefe` |
| 65 | `POST /v1/auth/token` | 429 | 9 | `qa-f123e547-6894-48c3-b1fb-1cf1ca6cc357` |
| 66 | `POST /v1/accounts` | 429 | 5 | `qa-d5366bdf-ac71-464e-9c2d-b0d2d32cad88` |
| 67 | `GET /v1/accounts/me` | 429 | 8 | `qa-b664ab03-2412-49a9-9a6f-0ee032fbf825` |
| 68 | `PATCH /v1/accounts/me` | 429 | 11 | `qa-a86b55bd-481c-4b90-b41f-a304d9501b29` |
| 69 | `DELETE /v1/accounts/me` | 429 | 5 | `qa-03d08e47-ea9e-4f64-92d0-edc89d95864a` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 18 | `qa-f17b6c83-0af6-446f-9544-0b7d3dc09dc3` |
| 71 | `POST /v1/conversations` | 429 | 7 | `qa-66711800-bb46-4c3d-9eb6-f9b067ecc375` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-ec7b390b-bd0d-4c3d-bfca-7bd22f8f6550` |
| 73 | `GET /v1/conversations/{id}` | 429 | 9 | `qa-2c3c7cc2-639b-41be-9315-18420ad94c0f` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-994d6420-baef-4a19-87a1-17aced068566` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-2dad7a24-2e0e-495c-b083-be75d2714450` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-8a0f9b12-8212-463d-bcfa-01b9282c4d6e` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-51dd245a-dc40-427e-8b69-fc37543a2d8a` |
| 78 | `GET /v1/credits/balance` | 429 | 5 | `qa-5d13c802-fa3e-4241-85be-2073dfca02e8` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-ee2f21b9-5e57-4a3a-b97a-f30f63e89843` |
| 80 | `POST /v1/credits/purchases` | 429 | 4 | `qa-3c684c50-015a-462e-a65e-2f5c381af501` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-4b7bc373-8076-4175-a444-8f964dfb9227` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-77d3ccc4-26ce-4acc-946a-3dc120509b06` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-244c0464-e9b5-4a71-97d4-e861841a2a5f` |
| 84 | `GET /v1/accounts/me` | 429 | 7 | `qa-455102cc-37c8-4ca6-961f-6f4fb561b573` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-6b4867ae-ee21-46bf-8300-d6d6a288e5ce` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-2cf460a7-1999-488a-95de-a7b3e06964e8` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-65a82ff2-38ba-4362-900b-9ce69e93e11b` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-edb5fae0-2983-4dc4-9f78-8d276bfe95c7` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-87da4941-41b2-4f0c-8130-60f4fbef12da` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-7cfccab6-6cb3-4dd1-83eb-22851ede1b7e` |
| 91 | `GET /v1/accounts/me` | 429 | 4 | `qa-75ce99b9-434d-47e9-9946-4c99591bc643` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-f0df6f64-d46b-45c1-9abe-c9056f774587` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-884c2283-2d4e-494f-8b9e-921ca5a963a3` |
| 94 | `GET /v1/accounts/me` | 429 | 4 | `qa-fe214c02-9516-4fee-957f-b02581c78743` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-517bfdcf-e380-41c2-8b67-c1a455e1e1da` |
| 96 | `GET /v1/accounts/me` | 429 | 4 | `qa-8241fe83-9030-4af1-91d7-ad23e8215b4a` |
| 97 | `GET /v1/accounts/me` | 200 | 8 | `qa-b2185295-f684-4ccc-a3e2-c88f1219d6f0` |
| 98 | `POST /v1/auth/token` | 200 | 9 | `qa-a9e046ab-8d44-4c84-81b1-8f924f0763d1` |
| 99 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-4be88092-669d-4034-a41f-56294f956357` |
| 100 | `POST /v1/auth/token` | 401 | 6 | `qa-a8d638e1-d319-4946-bfba-d51ad0784611` |
| 101 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-401f2255-c6ec-4f95-8dc2-ca376bf13a01` |
| 102 | `POST /v1/auth/token` | 401 | 3 | `qa-c4dc2d3f-47bc-4b7b-8794-df31079966be` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7fcaf8a9-403a-4a1a-baca-a3c1a5a03287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fcaf8a9-403a-4a1a-baca-a3c1a5a03287
Content-Type: application/json

--- request body ---
{"handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fcaf8a9-403a-4a1a-baca-a3c1a5a03287
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Location: /v1/accounts/qa-bc8afe39babf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-197579b9-1571-4e2b-8f20-691e85ebfaf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-197579b9-1571-4e2b-8f20-691e85ebfaf7
Content-Type: application/json

--- request body ---
{"handle":"qa-66d6477c9e3a","displayName":"QA 66d6477c9e3a","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-197579b9-1571-4e2b-8f20-691e85ebfaf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Location: /v1/accounts/qa-66d6477c9e3a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0976e243-3a27-4bdc-ae43-e2f894df5769","handle":"qa-66d6477c9e3a","displayName":"QA 66d6477c9e3a","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.742668872Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a092b6f3-174a-4259-b30f-e56c3c0d1972

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a092b6f3-174a-4259-b30f-e56c3c0d1972
Content-Type: application/json

--- request body ---
{"handle":"qa-bc8afe39babf","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a092b6f3-174a-4259-b30f-e56c3c0d1972
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d8abfac6-f424-4d5a-9289-3d8dd8b22678

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8abfac6-f424-4d5a-9289-3d8dd8b22678
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-66d6477c9e3a","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8abfac6-f424-4d5a-9289-3d8dd8b22678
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
Location: /v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9","subject":"Error contract","status":"open","region":"eu","participants":["qa-bc8afe39babf","qa-66d6477c9e3a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.830810060Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-175f154d-7ad6-426d-8a18-966dd1619220

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-175f154d-7ad6-426d-8a18-966dd1619220
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-175f154d-7ad6-426d-8a18-966dd1619220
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c014664-4585-4b17-a702-163f980ecfce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c014664-4585-4b17-a702-163f980ecfce
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c014664-4585-4b17-a702-163f980ecfce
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8a51ceb-94c3-48cd-887c-71411862e829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8a51ceb-94c3-48cd-887c-71411862e829
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8a51ceb-94c3-48cd-887c-71411862e829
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-d2d6114f-ec17-4761-be44-93635a43d24e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2d6114f-ec17-4761-be44-93635a43d24e
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2d6114f-ec17-4761-be44-93635a43d24e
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-1da287b3-2039-4777-b05e-75be9a4fa0dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1da287b3-2039-4777-b05e-75be9a4fa0dd
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1da287b3-2039-4777-b05e-75be9a4fa0dd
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-edf194bb-cce2-4cf9-a543-32ca71cc737a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edf194bb-cce2-4cf9-a543-32ca71cc737a
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-edf194bb-cce2-4cf9-a543-32ca71cc737a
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-20f238a5-9365-4192-a7bb-00f78d7195ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20f238a5-9365-4192-a7bb-00f78d7195ae
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-20f238a5-9365-4192-a7bb-00f78d7195ae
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-339e01f4-4e8b-446d-9938-5eb57a1a920a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-339e01f4-4e8b-446d-9938-5eb57a1a920a
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-339e01f4-4e8b-446d-9938-5eb57a1a920a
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-3cff818e-d11f-41f3-ab4c-13d81fa53fcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cff818e-d11f-41f3-ab4c-13d81fa53fcb
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cff818e-d11f-41f3-ab4c-13d81fa53fcb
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-d00bc533-abe8-4b30-86f2-fd5fef2b73e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d00bc533-abe8-4b30-86f2-fd5fef2b73e1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d00bc533-abe8-4b30-86f2-fd5fef2b73e1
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-96951555-2c69-405d-8774-ba800b1dabde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96951555-2c69-405d-8774-ba800b1dabde
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-96951555-2c69-405d-8774-ba800b1dabde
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa277f90-2c98-477a-898d-17e869c36862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa277f90-2c98-477a-898d-17e869c36862
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa277f90-2c98-477a-898d-17e869c36862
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-f03ed2f9-0b20-446a-82fc-58edb9ccb57b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f03ed2f9-0b20-446a-82fc-58edb9ccb57b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f03ed2f9-0b20-446a-82fc-58edb9ccb57b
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-439ff265-21a7-452a-a69c-291d4c5fb30e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-439ff265-21a7-452a-a69c-291d4c5fb30e
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-439ff265-21a7-452a-a69c-291d4c5fb30e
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-b748f5d5-79a6-495a-ac20-adb81d015f47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b748f5d5-79a6-495a-ac20-adb81d015f47
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b748f5d5-79a6-495a-ac20-adb81d015f47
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-71e05d4c-cf0d-45d6-9e4b-37e14a07d986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71e05d4c-cf0d-45d6-9e4b-37e14a07d986
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-71e05d4c-cf0d-45d6-9e4b-37e14a07d986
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a099c1f-0eba-41b4-a5fb-5898d5675e9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a099c1f-0eba-41b4-a5fb-5898d5675e9f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a099c1f-0eba-41b4-a5fb-5898d5675e9f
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-68ad7214-c56a-456a-894d-9b865c7c97e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68ad7214-c56a-456a-894d-9b865c7c97e0
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-68ad7214-c56a-456a-894d-9b865c7c97e0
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-35440eaa-a0c3-4004-b435-80ffce9bed2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35440eaa-a0c3-4004-b435-80ffce9bed2c
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-35440eaa-a0c3-4004-b435-80ffce9bed2c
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-84af4d7e-a103-4cf0-8433-19875fb63f5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84af4d7e-a103-4cf0-8433-19875fb63f5f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-84af4d7e-a103-4cf0-8433-19875fb63f5f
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-a68fa335-fb69-4942-aaac-e9294357a125

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68fa335-fb69-4942-aaac-e9294357a125
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a68fa335-fb69-4942-aaac-e9294357a125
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d598570-d8a9-452a-b30d-73e4d25f303d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d598570-d8a9-452a-b30d-73e4d25f303d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d598570-d8a9-452a-b30d-73e4d25f303d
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-91253b23-f8bb-4a33-88d8-eca13f86851a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91253b23-f8bb-4a33-88d8-eca13f86851a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-91253b23-f8bb-4a33-88d8-eca13f86851a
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-201cbe80-4bf7-4b74-9b54-7055d1ee7b5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-201cbe80-4bf7-4b74-9b54-7055d1ee7b5e
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-201cbe80-4bf7-4b74-9b54-7055d1ee7b5e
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-63244f31-17c8-4457-a213-bbb9c058d9c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63244f31-17c8-4457-a213-bbb9c058d9c3
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-63244f31-17c8-4457-a213-bbb9c058d9c3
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-de00db18-4a67-4d24-936f-a7419f1abc00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de00db18-4a67-4d24-936f-a7419f1abc00
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-de00db18-4a67-4d24-936f-a7419f1abc00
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-3527315c-cc99-46d1-93fd-273417b76fd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3527315c-cc99-46d1-93fd-273417b76fd8
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3527315c-cc99-46d1-93fd-273417b76fd8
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc67a94a-e8e4-4ca8-9d63-d1118c5f84a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc67a94a-e8e4-4ca8-9d63-d1118c5f84a4
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc67a94a-e8e4-4ca8-9d63-d1118c5f84a4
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-b5711fbf-9982-4431-8e51-5ae703d8a6ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5711fbf-9982-4431-8e51-5ae703d8a6ec
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5711fbf-9982-4431-8e51-5ae703d8a6ec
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-5fbef77f-c1b7-439b-8b5c-16ad24eb029c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fbef77f-c1b7-439b-8b5c-16ad24eb029c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fbef77f-c1b7-439b-8b5c-16ad24eb029c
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-41861dd0-136f-40ea-ace7-a241f18358c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41861dd0-136f-40ea-ace7-a241f18358c9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-41861dd0-136f-40ea-ace7-a241f18358c9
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-4acf7b85-2bce-475f-9837-2f5eba1fd683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4acf7b85-2bce-475f-9837-2f5eba1fd683
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4acf7b85-2bce-475f-9837-2f5eba1fd683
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbd30827-6b7f-41fc-97cc-51d313e16909

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbd30827-6b7f-41fc-97cc-51d313e16909
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbd30827-6b7f-41fc-97cc-51d313e16909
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-08dcd3cf-4be1-49dc-bad5-8ab3ff8bdc46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08dcd3cf-4be1-49dc-bad5-8ab3ff8bdc46
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-08dcd3cf-4be1-49dc-bad5-8ab3ff8bdc46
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-134279a3-0549-4395-a431-ca1fa92e81ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-134279a3-0549-4395-a431-ca1fa92e81ee
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-134279a3-0549-4395-a431-ca1fa92e81ee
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b0bf821-cedf-44a1-bf63-305c162414ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b0bf821-cedf-44a1-bf63-305c162414ad
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b0bf821-cedf-44a1-bf63-305c162414ad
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba09fda9-1a8c-4605-9d6e-408c2e1f798e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba09fda9-1a8c-4605-9d6e-408c2e1f798e
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba09fda9-1a8c-4605-9d6e-408c2e1f798e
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c25c5fa-a373-4e08-abd3-12661b86ec36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c25c5fa-a373-4e08-abd3-12661b86ec36
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c25c5fa-a373-4e08-abd3-12661b86ec36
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-88619333-5de1-4eab-8cf7-c83e81a36d4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88619333-5de1-4eab-8cf7-c83e81a36d4f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-88619333-5de1-4eab-8cf7-c83e81a36d4f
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-aae35f03-923b-41bb-b93d-fa5dfb2543b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aae35f03-923b-41bb-b93d-fa5dfb2543b8
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-aae35f03-923b-41bb-b93d-fa5dfb2543b8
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c84d7a1-a68b-489e-8daf-e5e44df0b20d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c84d7a1-a68b-489e-8daf-e5e44df0b20d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c84d7a1-a68b-489e-8daf-e5e44df0b20d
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-105eb899-9f56-4a02-92df-4bef11be6734

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-105eb899-9f56-4a02-92df-4bef11be6734
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-105eb899-9f56-4a02-92df-4bef11be6734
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-9d774afc-d2b9-44f8-95ff-19eefeecb6e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d774afc-d2b9-44f8-95ff-19eefeecb6e8
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d774afc-d2b9-44f8-95ff-19eefeecb6e8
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-62d77186-1d1f-4911-bf80-612f39bd1a11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62d77186-1d1f-4911-bf80-612f39bd1a11
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-62d77186-1d1f-4911-bf80-612f39bd1a11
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-029521e3-2061-4852-9416-886554dbb64b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-029521e3-2061-4852-9416-886554dbb64b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-029521e3-2061-4852-9416-886554dbb64b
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-824b41c7-a9df-4562-a99f-9b55b7d32dc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-824b41c7-a9df-4562-a99f-9b55b7d32dc8
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-824b41c7-a9df-4562-a99f-9b55b7d32dc8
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-5aeda8ed-5f75-4f0c-9a46-e5ab0b69fd31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5aeda8ed-5f75-4f0c-9a46-e5ab0b69fd31
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5aeda8ed-5f75-4f0c-9a46-e5ab0b69fd31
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa318124-3d5c-411c-94f3-8cbe58a9e669

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa318124-3d5c-411c-94f3-8cbe58a9e669
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa318124-3d5c-411c-94f3-8cbe58a9e669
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-a30647c2-5728-42aa-8ac7-5bfe988f514e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a30647c2-5728-42aa-8ac7-5bfe988f514e
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a30647c2-5728-42aa-8ac7-5bfe988f514e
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-cbec829d-f9ae-4cfe-ac99-23f3ab1f10c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbec829d-f9ae-4cfe-ac99-23f3ab1f10c3
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbec829d-f9ae-4cfe-ac99-23f3ab1f10c3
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7e3d6f6-0d24-43f3-b1cf-48725dee005e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7e3d6f6-0d24-43f3-b1cf-48725dee005e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7e3d6f6-0d24-43f3-b1cf-48725dee005e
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea64f1af-081c-4762-bcf1-c63a0c7aa9b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea64f1af-081c-4762-bcf1-c63a0c7aa9b5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea64f1af-081c-4762-bcf1-c63a0c7aa9b5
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-081e67e1-8cc9-4148-9b06-c37b4fcf4c67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-081e67e1-8cc9-4148-9b06-c37b4fcf4c67
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-081e67e1-8cc9-4148-9b06-c37b4fcf4c67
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a2450fe-3b6c-43df-b989-0f8d940f128c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a2450fe-3b6c-43df-b989-0f8d940f128c
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a2450fe-3b6c-43df-b989-0f8d940f128c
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed3768e2-1530-4d7c-98fe-ba76cc7f896e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed3768e2-1530-4d7c-98fe-ba76cc7f896e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed3768e2-1530-4d7c-98fe-ba76cc7f896e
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-7292e27e-78d1-4a0c-9a35-5e48dc3255bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7292e27e-78d1-4a0c-9a35-5e48dc3255bd
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7292e27e-78d1-4a0c-9a35-5e48dc3255bd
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce8f237d-499a-49fb-bded-3c743bfab69c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce8f237d-499a-49fb-bded-3c743bfab69c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce8f237d-499a-49fb-bded-3c743bfab69c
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-0514a7a8-bd97-427e-85e0-1cddd598863e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0514a7a8-bd97-427e-85e0-1cddd598863e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0514a7a8-bd97-427e-85e0-1cddd598863e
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6f25824-9b19-40c6-811c-45db79bf4918

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6f25824-9b19-40c6-811c-45db79bf4918
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6f25824-9b19-40c6-811c-45db79bf4918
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-5867fef9-5404-4010-8444-6987d8a6fefe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5867fef9-5404-4010-8444-6987d8a6fefe
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5867fef9-5404-4010-8444-6987d8a6fefe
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5867fef9-5404-4010-8444-6987d8a6fefe"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-f123e547-6894-48c3-b1fb-1cf1ca6cc357

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f123e547-6894-48c3-b1fb-1cf1ca6cc357
Content-Type: application/json

--- request body ---
{"handle":"qa-bc8afe39babf","password":"****"}

--- response: 429 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f123e547-6894-48c3-b1fb-1cf1ca6cc357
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-f123e547-6894-48c3-b1fb-1cf1ca6cc357"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-d5366bdf-ac71-464e-9c2d-b0d2d32cad88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5366bdf-ac71-464e-9c2d-b0d2d32cad88
Content-Type: application/json

--- request body ---
{"handle":"qa-0bfd9b35f1b2","displayName":"QA 0bfd9b35f1b2","password":"****","region":"eu"}

--- response: 429 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5366bdf-ac71-464e-9c2d-b0d2d32cad88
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-d5366bdf-ac71-464e-9c2d-b0d2d32cad88"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-b664ab03-2412-49a9-9a6f-0ee032fbf825

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b664ab03-2412-49a9-9a6f-0ee032fbf825
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b664ab03-2412-49a9-9a6f-0ee032fbf825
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b664ab03-2412-49a9-9a6f-0ee032fbf825"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-a86b55bd-481c-4b90-b41f-a304d9501b29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a86b55bd-481c-4b90-b41f-a304d9501b29
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a86b55bd-481c-4b90-b41f-a304d9501b29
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a86b55bd-481c-4b90-b41f-a304d9501b29"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-03d08e47-ea9e-4f64-92d0-edc89d95864a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03d08e47-ea9e-4f64-92d0-edc89d95864a
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03d08e47-ea9e-4f64-92d0-edc89d95864a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-03d08e47-ea9e-4f64-92d0-edc89d95864a"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-bc8afe39babf
correlation: qa-f17b6c83-0af6-446f-9544-0b7d3dc09dc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f17b6c83-0af6-446f-9544-0b7d3dc09dc3
Content-Type: application/json

--- response: 429 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f17b6c83-0af6-446f-9544-0b7d3dc09dc3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-bc8afe39babf","correlationId":"qa-f17b6c83-0af6-446f-9544-0b7d3dc09dc3"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-66711800-bb46-4c3d-9eb6-f9b067ecc375

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66711800-bb46-4c3d-9eb6-f9b067ecc375
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bc8afe39babf","subject":"Probe","message":"Hi"}

--- response: 429 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66711800-bb46-4c3d-9eb6-f9b067ecc375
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-66711800-bb46-4c3d-9eb6-f9b067ecc375"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-ec7b390b-bd0d-4c3d-bfca-7bd22f8f6550

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec7b390b-bd0d-4c3d-bfca-7bd22f8f6550
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec7b390b-bd0d-4c3d-bfca-7bd22f8f6550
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-ec7b390b-bd0d-4c3d-bfca-7bd22f8f6550"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9
correlation: qa-2c3c7cc2-639b-41be-9315-18420ad94c0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c3c7cc2-639b-41be-9315-18420ad94c0f
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c3c7cc2-639b-41be-9315-18420ad94c0f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9","correlationId":"qa-2c3c7cc2-639b-41be-9315-18420ad94c0f"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9/messages
correlation: qa-994d6420-baef-4a19-87a1-17aced068566

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-994d6420-baef-4a19-87a1-17aced068566
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-994d6420-baef-4a19-87a1-17aced068566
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9/messages","correlationId":"qa-994d6420-baef-4a19-87a1-17aced068566"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9/messages
correlation: qa-2dad7a24-2e0e-495c-b083-be75d2714450

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dad7a24-2e0e-495c-b083-be75d2714450
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2dad7a24-2e0e-495c-b083-be75d2714450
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9/messages","correlationId":"qa-2dad7a24-2e0e-495c-b083-be75d2714450"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9/read
correlation: qa-8a0f9b12-8212-463d-bcfa-01b9282c4d6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a0f9b12-8212-463d-bcfa-01b9282c4d6e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a0f9b12-8212-463d-bcfa-01b9282c4d6e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9/read","correlationId":"qa-8a0f9b12-8212-463d-bcfa-01b9282c4d6e"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9/close
correlation: qa-51dd245a-dc40-427e-8b69-fc37543a2d8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51dd245a-dc40-427e-8b69-fc37543a2d8a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51dd245a-dc40-427e-8b69-fc37543a2d8a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_e73b4ad2-e1f2-4ac9-a980-98980ae84be9/close","correlationId":"qa-51dd245a-dc40-427e-8b69-fc37543a2d8a"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-5d13c802-fa3e-4241-85be-2073dfca02e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d13c802-fa3e-4241-85be-2073dfca02e8
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d13c802-fa3e-4241-85be-2073dfca02e8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-5d13c802-fa3e-4241-85be-2073dfca02e8"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ee2f21b9-5e57-4a3a-b97a-f30f63e89843

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee2f21b9-5e57-4a3a-b97a-f30f63e89843
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ee2f21b9-5e57-4a3a-b97a-f30f63e89843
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-ee2f21b9-5e57-4a3a-b97a-f30f63e89843"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3c684c50-015a-462e-a65e-2f5c381af501

--- request headers ---
Accept: application/json
Idempotency-Key: qa-240392f8446344959a9af12008866a59
X-Correlation-Id: qa-3c684c50-015a-462e-a65e-2f5c381af501
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c684c50-015a-462e-a65e-2f5c381af501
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-3c684c50-015a-462e-a65e-2f5c381af501"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-4b7bc373-8076-4175-a444-8f964dfb9227

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b7bc373-8076-4175-a444-8f964dfb9227
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b7bc373-8076-4175-a444-8f964dfb9227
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-4b7bc373-8076-4175-a444-8f964dfb9227"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-77d3ccc4-26ce-4acc-946a-3dc120509b06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77d3ccc4-26ce-4acc-946a-3dc120509b06
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77d3ccc4-26ce-4acc-946a-3dc120509b06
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-77d3ccc4-26ce-4acc-946a-3dc120509b06"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-244c0464-e9b5-4a71-97d4-e861841a2a5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-244c0464-e9b5-4a71-97d4-e861841a2a5f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-244c0464-e9b5-4a71-97d4-e861841a2a5f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-244c0464-e9b5-4a71-97d4-e861841a2a5f"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-455102cc-37c8-4ca6-961f-6f4fb561b573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-455102cc-37c8-4ca6-961f-6f4fb561b573
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-455102cc-37c8-4ca6-961f-6f4fb561b573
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-455102cc-37c8-4ca6-961f-6f4fb561b573"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-6b4867ae-ee21-46bf-8300-d6d6a288e5ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b4867ae-ee21-46bf-8300-d6d6a288e5ce
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b4867ae-ee21-46bf-8300-d6d6a288e5ce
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6b4867ae-ee21-46bf-8300-d6d6a288e5ce"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-2cf460a7-1999-488a-95de-a7b3e06964e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cf460a7-1999-488a-95de-a7b3e06964e8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2cf460a7-1999-488a-95de-a7b3e06964e8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2cf460a7-1999-488a-95de-a7b3e06964e8"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-65a82ff2-38ba-4362-900b-9ce69e93e11b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65a82ff2-38ba-4362-900b-9ce69e93e11b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65a82ff2-38ba-4362-900b-9ce69e93e11b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-65a82ff2-38ba-4362-900b-9ce69e93e11b"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-edb5fae0-2983-4dc4-9f78-8d276bfe95c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edb5fae0-2983-4dc4-9f78-8d276bfe95c7
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edb5fae0-2983-4dc4-9f78-8d276bfe95c7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-edb5fae0-2983-4dc4-9f78-8d276bfe95c7"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-87da4941-41b2-4f0c-8130-60f4fbef12da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87da4941-41b2-4f0c-8130-60f4fbef12da
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87da4941-41b2-4f0c-8130-60f4fbef12da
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-87da4941-41b2-4f0c-8130-60f4fbef12da"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-7cfccab6-6cb3-4dd1-83eb-22851ede1b7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cfccab6-6cb3-4dd1-83eb-22851ede1b7e
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7cfccab6-6cb3-4dd1-83eb-22851ede1b7e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7cfccab6-6cb3-4dd1-83eb-22851ede1b7e"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-75ce99b9-434d-47e9-9946-4c99591bc643

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75ce99b9-434d-47e9-9946-4c99591bc643
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75ce99b9-434d-47e9-9946-4c99591bc643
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-75ce99b9-434d-47e9-9946-4c99591bc643"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0df6f64-d46b-45c1-9abe-c9056f774587

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0df6f64-d46b-45c1-9abe-c9056f774587
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0df6f64-d46b-45c1-9abe-c9056f774587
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f0df6f64-d46b-45c1-9abe-c9056f774587"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-884c2283-2d4e-494f-8b9e-921ca5a963a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-884c2283-2d4e-494f-8b9e-921ca5a963a3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-884c2283-2d4e-494f-8b9e-921ca5a963a3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-884c2283-2d4e-494f-8b9e-921ca5a963a3"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe214c02-9516-4fee-957f-b02581c78743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe214c02-9516-4fee-957f-b02581c78743
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe214c02-9516-4fee-957f-b02581c78743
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fe214c02-9516-4fee-957f-b02581c78743"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-517bfdcf-e380-41c2-8b67-c1a455e1e1da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-517bfdcf-e380-41c2-8b67-c1a455e1e1da
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-517bfdcf-e380-41c2-8b67-c1a455e1e1da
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-517bfdcf-e380-41c2-8b67-c1a455e1e1da"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-8241fe83-9030-4af1-91d7-ad23e8215b4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8241fe83-9030-4af1-91d7-ad23e8215b4a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8241fe83-9030-4af1-91d7-ad23e8215b4a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8241fe83-9030-4af1-91d7-ad23e8215b4a"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2185295-f684-4ccc-a3e2-c88f1219d6f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2185295-f684-4ccc-a3e2-c88f1219d6f0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2185295-f684-4ccc-a3e2-c88f1219d6f0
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

{"id":"acc_38717473-2e51-4076-95f1-bb368bbcb8c8","handle":"qa-bc8afe39babf","displayName":"QA bc8afe39babf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.692561142Z"}
```

## 98. POST /v1/auth/token

```text
#98 POST http://localhost:7070/v1/auth/token
correlation: qa-a9e046ab-8d44-4c84-81b1-8f924f0763d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9e046ab-8d44-4c84-81b1-8f924f0763d1
Content-Type: application/json

--- request body ---
{"handle":"qa-66d6477c9e3a","password":"****"}

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9e046ab-8d44-4c84-81b1-8f924f0763d1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0976e243-3a27-4bdc-ae43-e2f894df5769"}
```

## 99. DELETE /v1/accounts/me

```text
#99 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4be88092-669d-4034-a41f-56294f956357

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4be88092-669d-4034-a41f-56294f956357
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4be88092-669d-4034-a41f-56294f956357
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
correlation: qa-a8d638e1-d319-4946-bfba-d51ad0784611

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8d638e1-d319-4946-bfba-d51ad0784611
Content-Type: application/json

--- request body ---
{"handle":"qa-66d6477c9e3a","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8d638e1-d319-4946-bfba-d51ad0784611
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8d638e1-d319-4946-bfba-d51ad0784611"}
```

## 101. DELETE /v1/accounts/me

```text
#101 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-401f2255-c6ec-4f95-8dc2-ca376bf13a01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-401f2255-c6ec-4f95-8dc2-ca376bf13a01
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-401f2255-c6ec-4f95-8dc2-ca376bf13a01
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
correlation: qa-c4dc2d3f-47bc-4b7b-8794-df31079966be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4dc2d3f-47bc-4b7b-8794-df31079966be
Content-Type: application/json

--- request body ---
{"handle":"qa-bc8afe39babf","password":"****"}

--- response: 401 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4dc2d3f-47bc-4b7b-8794-df31079966be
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c4dc2d3f-47bc-4b7b-8794-df31079966be"}
```
