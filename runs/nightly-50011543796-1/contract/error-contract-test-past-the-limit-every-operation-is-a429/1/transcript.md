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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-126d7520-f347-43c7-98d1-cf6e4c37fe80` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-e64fd95f-c856-4746-925b-38c460106f2d` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-9d8bbe5f-b303-4fc9-918d-838900ad2269` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-a6216cbf-a473-4cf5-bf26-f949343bff84` |
| 5 | `GET /v1/accounts/me` | 200 | 19 | `qa-1745cc05-a553-4bec-808a-6df3e39d3384` |
| 6 | `GET /v1/accounts/me` | 200 | 28 | `qa-40be6953-eaed-4817-b277-06460cff224e` |
| 7 | `GET /v1/accounts/me` | 200 | 23 | `qa-bbdb5dfb-4060-4cb0-a782-4334c6c8cab3` |
| 8 | `GET /v1/accounts/me` | 200 | 21 | `qa-ec0f18c9-119e-451c-a6d2-c1121846ef65` |
| 9 | `GET /v1/accounts/me` | 200 | 15 | `qa-75b309ad-9f3d-415c-8f4b-128ebd05a429` |
| 10 | `GET /v1/accounts/me` | 200 | 17 | `qa-27065911-caf4-4cb9-a6f8-ff6eab9ff8c3` |
| 11 | `GET /v1/accounts/me` | 200 | 18 | `qa-32bb7d0a-4565-4e1a-8d4a-77e15baa6508` |
| 12 | `GET /v1/accounts/me` | 200 | 17 | `qa-49e57682-de47-4fd5-8972-5ddc3fd0dd19` |
| 13 | `GET /v1/accounts/me` | 200 | 35 | `qa-04165390-7d5f-4b31-8101-e17babbdf0a9` |
| 14 | `GET /v1/accounts/me` | 200 | 27 | `qa-40ec71aa-a7f1-4db2-a804-0371b84cfcca` |
| 15 | `GET /v1/accounts/me` | 200 | 16 | `qa-ed079884-7824-4713-b636-5afe9f1ebf6c` |
| 16 | `GET /v1/accounts/me` | 200 | 8 | `qa-315234fe-1862-4629-9043-d07c63705486` |
| 17 | `GET /v1/accounts/me` | 200 | 22 | `qa-2dcf6ee6-8559-48cb-83fb-23adf5222c8b` |
| 18 | `GET /v1/accounts/me` | 200 | 12 | `qa-abab34df-cb99-4579-a02e-a1f87e814f0d` |
| 19 | `GET /v1/accounts/me` | 200 | 15 | `qa-2bc4f504-418b-4c78-9c66-52baa9927b51` |
| 20 | `GET /v1/accounts/me` | 200 | 20 | `qa-f004213e-87d2-44bd-b451-1ab4b2c92e72` |
| 21 | `GET /v1/accounts/me` | 200 | 21 | `qa-984373d0-88f7-4542-8b0f-75ef16ea9c14` |
| 22 | `GET /v1/accounts/me` | 200 | 26 | `qa-a5dd98ef-4bac-4155-b932-e1b2ca9014d7` |
| 23 | `GET /v1/accounts/me` | 200 | 21 | `qa-c64c0765-d44b-43b3-a048-882ec0a341ba` |
| 24 | `GET /v1/accounts/me` | 200 | 18 | `qa-195172bd-801f-43e6-bdf4-ee18e6ebd813` |
| 25 | `GET /v1/accounts/me` | 200 | 28 | `qa-417643c9-905a-4855-93af-11b09e283592` |
| 26 | `GET /v1/accounts/me` | 200 | 22 | `qa-b301f6dc-61a7-41e9-84c0-8f886d16dc6f` |
| 27 | `GET /v1/accounts/me` | 200 | 10 | `qa-434d6f08-d98c-4318-bd1e-34bfebc3d7f0` |
| 28 | `GET /v1/accounts/me` | 200 | 24 | `qa-14976c3d-5d8a-4184-bb0b-0d25a020c4c1` |
| 29 | `GET /v1/accounts/me` | 200 | 16 | `qa-b9bb00d2-aff7-4cc3-9836-9969f82da6a6` |
| 30 | `GET /v1/accounts/me` | 200 | 15 | `qa-e131f8b6-86ed-4047-96c2-70f83fbdfa5f` |
| 31 | `GET /v1/accounts/me` | 200 | 17 | `qa-bf151df5-6992-4f1d-a602-1261323a5d40` |
| 32 | `GET /v1/accounts/me` | 200 | 11 | `qa-ee6e9e60-4fa3-47af-a738-1fc11fb54dc0` |
| 33 | `GET /v1/accounts/me` | 200 | 28 | `qa-b67044a8-c431-4285-bb3a-de6b7dd7d101` |
| 34 | `GET /v1/accounts/me` | 200 | 12 | `qa-a8329b48-900a-4805-8f8e-99d436d538f7` |
| 35 | `GET /v1/accounts/me` | 200 | 25 | `qa-1d6f558f-f66f-4894-ab2e-4c51983bc5bf` |
| 36 | `GET /v1/accounts/me` | 200 | 20 | `qa-44ff29b9-a042-4fac-a907-d869ddfe4dce` |
| 37 | `GET /v1/accounts/me` | 200 | 14 | `qa-4663c50b-b1b0-4e75-8f3a-5492780bbb63` |
| 38 | `GET /v1/accounts/me` | 200 | 19 | `qa-4899bfec-9dc5-461b-8600-5095bbc12bff` |
| 39 | `GET /v1/accounts/me` | 200 | 10 | `qa-c3c000df-33c6-42a9-b252-3fbbc9617841` |
| 40 | `GET /v1/accounts/me` | 200 | 25 | `qa-c7db7c56-f67c-46b7-bca1-c15367b431c5` |
| 41 | `GET /v1/accounts/me` | 200 | 23 | `qa-3ed7d599-d98a-4957-b8f6-be97b8bb4de9` |
| 42 | `GET /v1/accounts/me` | 200 | 14 | `qa-1cb291b7-01ee-4425-b7a4-79a03a0dbe82` |
| 43 | `GET /v1/accounts/me` | 200 | 14 | `qa-af685ab9-366c-42ed-8759-41963a05ac4c` |
| 44 | `GET /v1/accounts/me` | 200 | 19 | `qa-8e31545e-9bc6-41df-bd11-43357db94169` |
| 45 | `GET /v1/accounts/me` | 200 | 9 | `qa-0fb17b39-a2ff-4284-926c-2ea9ac429424` |
| 46 | `GET /v1/accounts/me` | 200 | 9 | `qa-2cc3d4c4-131e-43f8-80d4-a7ae0fb8805a` |
| 47 | `GET /v1/accounts/me` | 200 | 13 | `qa-a0305df2-e83f-4aea-9dd6-de858d4dde44` |
| 48 | `GET /v1/accounts/me` | 200 | 35 | `qa-e28abbd8-bc6d-4af3-9bcb-cefebeba8340` |
| 49 | `GET /v1/accounts/me` | 200 | 20 | `qa-027d4c9a-5066-4865-ab6f-a006cccbd12b` |
| 50 | `GET /v1/accounts/me` | 200 | 15 | `qa-32f640f7-77dd-45a2-bdaa-9f62a0b2e242` |
| 51 | `GET /v1/accounts/me` | 200 | 17 | `qa-33173cfe-2cb4-4106-b30d-f6a770e63b0c` |
| 52 | `GET /v1/accounts/me` | 200 | 14 | `qa-135dfbea-4573-4ebc-8dda-e09208b22699` |
| 53 | `GET /v1/accounts/me` | 200 | 19 | `qa-d14b8fae-b55f-4fc8-8c9f-e0e8e6abe6e4` |
| 54 | `GET /v1/accounts/me` | 200 | 14 | `qa-354cbeb7-0a25-4d82-a8d2-0b9bf83238d1` |
| 55 | `GET /v1/accounts/me` | 200 | 14 | `qa-1612c3e0-dc75-4c46-a5b5-f47a65e38097` |
| 56 | `GET /v1/accounts/me` | 200 | 14 | `qa-aa2a4a87-ad58-480c-81d7-c9268790f284` |
| 57 | `GET /v1/accounts/me` | 200 | 6 | `qa-22392c79-7c16-4ddc-a6e0-737526690ea2` |
| 58 | `GET /v1/accounts/me` | 200 | 11 | `qa-688d0a5f-9700-44ba-89d1-dd77dc28dc40` |
| 59 | `GET /v1/accounts/me` | 200 | 19 | `qa-d6394682-8f3b-4bc4-bb84-3d723e9dc823` |
| 60 | `GET /v1/accounts/me` | 200 | 18 | `qa-65f70d0b-bebb-42aa-b79a-ba387f621bf1` |
| 61 | `GET /v1/accounts/me` | 200 | 19 | `qa-66b77d38-de8a-4cf2-b384-91702a67a4bb` |
| 62 | `GET /v1/accounts/me` | 200 | 15 | `qa-38deb195-9ac5-4a4d-97ad-367d53243716` |
| 63 | `GET /v1/accounts/me` | 200 | 10 | `qa-fa44f886-d7f1-4d20-9c8b-0d64a93e2a2c` |
| 64 | `GET /v1/accounts/me` | 429 | 7 | `qa-4248c92c-c28d-43c8-b468-71bf155b1a67` |
| 65 | `POST /v1/auth/token` | 429 | 25 | `qa-e37a8110-2495-41f6-aa28-8e35f589f92d` |
| 66 | `POST /v1/accounts` | 429 | 39 | `qa-b254448a-8eb0-4bc4-9a96-1c9f2c6dde4d` |
| 67 | `GET /v1/accounts/me` | 429 | 8 | `qa-daacb52c-d576-4e80-9510-c2dd5b5c6c71` |
| 68 | `PATCH /v1/accounts/me` | 429 | 7 | `qa-34cb0931-14b7-48b3-a58c-a314fe286cba` |
| 69 | `DELETE /v1/accounts/me` | 429 | 3 | `qa-25e04f99-b1be-42e5-8e7d-94e281649d6b` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 7 | `qa-1ebf2f9d-135a-4c3f-afa2-1bac40da27d4` |
| 71 | `POST /v1/conversations` | 429 | 5 | `qa-1dd7e2b3-536f-4ad8-a9ac-ce5d70c1aca5` |
| 72 | `GET /v1/conversations` | 429 | 5 | `qa-e1a67a35-81c6-4685-8210-902bc6dc4d39` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-5bb72bc9-2395-4b30-9045-386c3cf3c6aa` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 6 | `qa-4bdb0268-df09-4164-8346-c093087a248b` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 5 | `qa-7f2a2dc4-cfe1-448d-aab1-fa452568335c` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-853b394b-1e6b-493d-88bc-34b66b7c3019` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-ff7b2f1b-ebfb-4fb7-bec0-119472c55440` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-1e2a9f04-4d68-4920-a348-ebc4c09ec54d` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-8b0665f8-af0a-49f8-b217-4256a45fd716` |
| 80 | `POST /v1/credits/purchases` | 429 | 4 | `qa-504f2fdc-01a6-45c8-8657-79f6f5a62364` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-417853c9-0aa1-4518-b862-02acc8e271ee` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-361f7b6e-98d5-4250-b23f-407d01eaf610` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-a0e7035f-a89e-46dc-a20e-c735681ed1c1` |
| 84 | `GET /v1/accounts/me` | 429 | 4 | `qa-726719b2-931b-441f-99c3-a4ba33949dd0` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-30557890-0d05-40a2-9532-952f6829ea27` |
| 86 | `GET /v1/accounts/me` | 429 | 4 | `qa-193f59a4-b4df-4c7a-a54a-7a4bff7b426e` |
| 87 | `GET /v1/accounts/me` | 429 | 4 | `qa-fabf3735-6810-44d1-9dc2-0bd32f614235` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-1c949832-1ad0-4b8c-8aac-174d0d633d06` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-818ae18e-2a88-4a41-a5ee-e8f8d31b0b77` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-13fcce04-902d-44a7-8251-03adf8d84f7c` |
| 91 | `GET /v1/accounts/me` | 429 | 4 | `qa-dd061c91-22c3-41b7-9b76-a42dccd33f37` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-65044347-138d-41fc-b748-fae7870aa5da` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-d3521ca0-5676-4f7e-9784-dc1cd3aacd05` |
| 94 | `GET /v1/accounts/me` | 429 | 5 | `qa-045ae840-eccf-4fa5-9598-735346241950` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-08279f30-a270-4926-86b8-d81c941daa36` |
| 96 | `GET /v1/accounts/me` | 200 | 4 | `qa-b80c3525-e36c-4bd5-a904-b5dc4efb4111` |
| 97 | `POST /v1/auth/token` | 200 | 11 | `qa-d6888927-f62d-482f-9bd0-d4f88c2c28d8` |
| 98 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-52c080ba-2e64-49da-820e-c333eade6fc3` |
| 99 | `POST /v1/auth/token` | 401 | 5 | `qa-78c6b3c2-3f6c-4374-b6e3-c73544b2cb6b` |
| 100 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-14d6a76c-27dc-4001-9b0a-b0939c1bf21f` |
| 101 | `POST /v1/auth/token` | 401 | 8 | `qa-81a01c06-0b3b-4d9b-85f2-f397e8b73699` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-126d7520-f347-43c7-98d1-cf6e4c37fe80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-126d7520-f347-43c7-98d1-cf6e4c37fe80
Content-Type: application/json

--- request body ---
{"handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-126d7520-f347-43c7-98d1-cf6e4c37fe80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 7
Location: /v1/accounts/qa-f3a7ed6f88aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e64fd95f-c856-4746-925b-38c460106f2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e64fd95f-c856-4746-925b-38c460106f2d
Content-Type: application/json

--- request body ---
{"handle":"qa-bcdc6424e79c","displayName":"QA bcdc6424e79c","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-e64fd95f-c856-4746-925b-38c460106f2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Location: /v1/accounts/qa-bcdc6424e79c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_990f001c-b24e-4f94-ace4-d1ef7ed0514f","handle":"qa-bcdc6424e79c","displayName":"QA bcdc6424e79c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.327201792Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9d8bbe5f-b303-4fc9-918d-838900ad2269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d8bbe5f-b303-4fc9-918d-838900ad2269
Content-Type: application/json

--- request body ---
{"handle":"qa-f3a7ed6f88aa","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d8bbe5f-b303-4fc9-918d-838900ad2269
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c291245-69f9-46e6-a115-c7620f484c02"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a6216cbf-a473-4cf5-bf26-f949343bff84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6216cbf-a473-4cf5-bf26-f949343bff84
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bcdc6424e79c","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6216cbf-a473-4cf5-bf26-f949343bff84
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
Location: /v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1044dc36-272e-45ba-9a53-11d14cc7831d","subject":"Error contract","status":"open","region":"eu","participants":["qa-f3a7ed6f88aa","qa-bcdc6424e79c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.411925703Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-1745cc05-a553-4bec-808a-6df3e39d3384

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1745cc05-a553-4bec-808a-6df3e39d3384
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-1745cc05-a553-4bec-808a-6df3e39d3384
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-40be6953-eaed-4817-b277-06460cff224e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40be6953-eaed-4817-b277-06460cff224e
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-40be6953-eaed-4817-b277-06460cff224e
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbdb5dfb-4060-4cb0-a782-4334c6c8cab3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbdb5dfb-4060-4cb0-a782-4334c6c8cab3
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbdb5dfb-4060-4cb0-a782-4334c6c8cab3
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec0f18c9-119e-451c-a6d2-c1121846ef65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec0f18c9-119e-451c-a6d2-c1121846ef65
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec0f18c9-119e-451c-a6d2-c1121846ef65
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-75b309ad-9f3d-415c-8f4b-128ebd05a429

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75b309ad-9f3d-415c-8f4b-128ebd05a429
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-75b309ad-9f3d-415c-8f4b-128ebd05a429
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-27065911-caf4-4cb9-a6f8-ff6eab9ff8c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27065911-caf4-4cb9-a6f8-ff6eab9ff8c3
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-27065911-caf4-4cb9-a6f8-ff6eab9ff8c3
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-32bb7d0a-4565-4e1a-8d4a-77e15baa6508

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32bb7d0a-4565-4e1a-8d4a-77e15baa6508
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-32bb7d0a-4565-4e1a-8d4a-77e15baa6508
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-49e57682-de47-4fd5-8972-5ddc3fd0dd19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49e57682-de47-4fd5-8972-5ddc3fd0dd19
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-49e57682-de47-4fd5-8972-5ddc3fd0dd19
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-04165390-7d5f-4b31-8101-e17babbdf0a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04165390-7d5f-4b31-8101-e17babbdf0a9
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-04165390-7d5f-4b31-8101-e17babbdf0a9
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-40ec71aa-a7f1-4db2-a804-0371b84cfcca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40ec71aa-a7f1-4db2-a804-0371b84cfcca
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-40ec71aa-a7f1-4db2-a804-0371b84cfcca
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed079884-7824-4713-b636-5afe9f1ebf6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed079884-7824-4713-b636-5afe9f1ebf6c
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed079884-7824-4713-b636-5afe9f1ebf6c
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-315234fe-1862-4629-9043-d07c63705486

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-315234fe-1862-4629-9043-d07c63705486
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-315234fe-1862-4629-9043-d07c63705486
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-2dcf6ee6-8559-48cb-83fb-23adf5222c8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dcf6ee6-8559-48cb-83fb-23adf5222c8b
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dcf6ee6-8559-48cb-83fb-23adf5222c8b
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-abab34df-cb99-4579-a02e-a1f87e814f0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abab34df-cb99-4579-a02e-a1f87e814f0d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-abab34df-cb99-4579-a02e-a1f87e814f0d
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-2bc4f504-418b-4c78-9c66-52baa9927b51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc4f504-418b-4c78-9c66-52baa9927b51
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bc4f504-418b-4c78-9c66-52baa9927b51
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-f004213e-87d2-44bd-b451-1ab4b2c92e72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f004213e-87d2-44bd-b451-1ab4b2c92e72
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f004213e-87d2-44bd-b451-1ab4b2c92e72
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-984373d0-88f7-4542-8b0f-75ef16ea9c14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-984373d0-88f7-4542-8b0f-75ef16ea9c14
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-984373d0-88f7-4542-8b0f-75ef16ea9c14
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5dd98ef-4bac-4155-b932-e1b2ca9014d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5dd98ef-4bac-4155-b932-e1b2ca9014d7
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5dd98ef-4bac-4155-b932-e1b2ca9014d7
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-c64c0765-d44b-43b3-a048-882ec0a341ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c64c0765-d44b-43b3-a048-882ec0a341ba
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c64c0765-d44b-43b3-a048-882ec0a341ba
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-195172bd-801f-43e6-bdf4-ee18e6ebd813

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-195172bd-801f-43e6-bdf4-ee18e6ebd813
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-195172bd-801f-43e6-bdf4-ee18e6ebd813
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-417643c9-905a-4855-93af-11b09e283592

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-417643c9-905a-4855-93af-11b09e283592
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-417643c9-905a-4855-93af-11b09e283592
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-b301f6dc-61a7-41e9-84c0-8f886d16dc6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b301f6dc-61a7-41e9-84c0-8f886d16dc6f
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b301f6dc-61a7-41e9-84c0-8f886d16dc6f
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-434d6f08-d98c-4318-bd1e-34bfebc3d7f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-434d6f08-d98c-4318-bd1e-34bfebc3d7f0
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-434d6f08-d98c-4318-bd1e-34bfebc3d7f0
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-14976c3d-5d8a-4184-bb0b-0d25a020c4c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14976c3d-5d8a-4184-bb0b-0d25a020c4c1
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-14976c3d-5d8a-4184-bb0b-0d25a020c4c1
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9bb00d2-aff7-4cc3-9836-9969f82da6a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9bb00d2-aff7-4cc3-9836-9969f82da6a6
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9bb00d2-aff7-4cc3-9836-9969f82da6a6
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-e131f8b6-86ed-4047-96c2-70f83fbdfa5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e131f8b6-86ed-4047-96c2-70f83fbdfa5f
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e131f8b6-86ed-4047-96c2-70f83fbdfa5f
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf151df5-6992-4f1d-a602-1261323a5d40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf151df5-6992-4f1d-a602-1261323a5d40
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf151df5-6992-4f1d-a602-1261323a5d40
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-ee6e9e60-4fa3-47af-a738-1fc11fb54dc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee6e9e60-4fa3-47af-a738-1fc11fb54dc0
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee6e9e60-4fa3-47af-a738-1fc11fb54dc0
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-b67044a8-c431-4285-bb3a-de6b7dd7d101

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67044a8-c431-4285-bb3a-de6b7dd7d101
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b67044a8-c431-4285-bb3a-de6b7dd7d101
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8329b48-900a-4805-8f8e-99d436d538f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8329b48-900a-4805-8f8e-99d436d538f7
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8329b48-900a-4805-8f8e-99d436d538f7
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d6f558f-f66f-4894-ab2e-4c51983bc5bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d6f558f-f66f-4894-ab2e-4c51983bc5bf
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d6f558f-f66f-4894-ab2e-4c51983bc5bf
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-44ff29b9-a042-4fac-a907-d869ddfe4dce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44ff29b9-a042-4fac-a907-d869ddfe4dce
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-44ff29b9-a042-4fac-a907-d869ddfe4dce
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-4663c50b-b1b0-4e75-8f3a-5492780bbb63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4663c50b-b1b0-4e75-8f3a-5492780bbb63
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4663c50b-b1b0-4e75-8f3a-5492780bbb63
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-4899bfec-9dc5-461b-8600-5095bbc12bff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4899bfec-9dc5-461b-8600-5095bbc12bff
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4899bfec-9dc5-461b-8600-5095bbc12bff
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3c000df-33c6-42a9-b252-3fbbc9617841

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3c000df-33c6-42a9-b252-3fbbc9617841
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3c000df-33c6-42a9-b252-3fbbc9617841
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-c7db7c56-f67c-46b7-bca1-c15367b431c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7db7c56-f67c-46b7-bca1-c15367b431c5
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7db7c56-f67c-46b7-bca1-c15367b431c5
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ed7d599-d98a-4957-b8f6-be97b8bb4de9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ed7d599-d98a-4957-b8f6-be97b8bb4de9
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ed7d599-d98a-4957-b8f6-be97b8bb4de9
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-1cb291b7-01ee-4425-b7a4-79a03a0dbe82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cb291b7-01ee-4425-b7a4-79a03a0dbe82
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cb291b7-01ee-4425-b7a4-79a03a0dbe82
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-af685ab9-366c-42ed-8759-41963a05ac4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af685ab9-366c-42ed-8759-41963a05ac4c
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-af685ab9-366c-42ed-8759-41963a05ac4c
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e31545e-9bc6-41df-bd11-43357db94169

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e31545e-9bc6-41df-bd11-43357db94169
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e31545e-9bc6-41df-bd11-43357db94169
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-0fb17b39-a2ff-4284-926c-2ea9ac429424

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fb17b39-a2ff-4284-926c-2ea9ac429424
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fb17b39-a2ff-4284-926c-2ea9ac429424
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-2cc3d4c4-131e-43f8-80d4-a7ae0fb8805a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cc3d4c4-131e-43f8-80d4-a7ae0fb8805a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cc3d4c4-131e-43f8-80d4-a7ae0fb8805a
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-a0305df2-e83f-4aea-9dd6-de858d4dde44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0305df2-e83f-4aea-9dd6-de858d4dde44
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0305df2-e83f-4aea-9dd6-de858d4dde44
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-e28abbd8-bc6d-4af3-9bcb-cefebeba8340

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e28abbd8-bc6d-4af3-9bcb-cefebeba8340
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e28abbd8-bc6d-4af3-9bcb-cefebeba8340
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-027d4c9a-5066-4865-ab6f-a006cccbd12b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-027d4c9a-5066-4865-ab6f-a006cccbd12b
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-027d4c9a-5066-4865-ab6f-a006cccbd12b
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-32f640f7-77dd-45a2-bdaa-9f62a0b2e242

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32f640f7-77dd-45a2-bdaa-9f62a0b2e242
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-32f640f7-77dd-45a2-bdaa-9f62a0b2e242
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-33173cfe-2cb4-4106-b30d-f6a770e63b0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33173cfe-2cb4-4106-b30d-f6a770e63b0c
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-33173cfe-2cb4-4106-b30d-f6a770e63b0c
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-135dfbea-4573-4ebc-8dda-e09208b22699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-135dfbea-4573-4ebc-8dda-e09208b22699
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-135dfbea-4573-4ebc-8dda-e09208b22699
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-d14b8fae-b55f-4fc8-8c9f-e0e8e6abe6e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d14b8fae-b55f-4fc8-8c9f-e0e8e6abe6e4
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d14b8fae-b55f-4fc8-8c9f-e0e8e6abe6e4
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-354cbeb7-0a25-4d82-a8d2-0b9bf83238d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-354cbeb7-0a25-4d82-a8d2-0b9bf83238d1
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-354cbeb7-0a25-4d82-a8d2-0b9bf83238d1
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-1612c3e0-dc75-4c46-a5b5-f47a65e38097

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1612c3e0-dc75-4c46-a5b5-f47a65e38097
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-1612c3e0-dc75-4c46-a5b5-f47a65e38097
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa2a4a87-ad58-480c-81d7-c9268790f284

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa2a4a87-ad58-480c-81d7-c9268790f284
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa2a4a87-ad58-480c-81d7-c9268790f284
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-22392c79-7c16-4ddc-a6e0-737526690ea2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22392c79-7c16-4ddc-a6e0-737526690ea2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-22392c79-7c16-4ddc-a6e0-737526690ea2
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-688d0a5f-9700-44ba-89d1-dd77dc28dc40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-688d0a5f-9700-44ba-89d1-dd77dc28dc40
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-688d0a5f-9700-44ba-89d1-dd77dc28dc40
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6394682-8f3b-4bc4-bb84-3d723e9dc823

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6394682-8f3b-4bc4-bb84-3d723e9dc823
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6394682-8f3b-4bc4-bb84-3d723e9dc823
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-65f70d0b-bebb-42aa-b79a-ba387f621bf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65f70d0b-bebb-42aa-b79a-ba387f621bf1
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-65f70d0b-bebb-42aa-b79a-ba387f621bf1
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-66b77d38-de8a-4cf2-b384-91702a67a4bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66b77d38-de8a-4cf2-b384-91702a67a4bb
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-66b77d38-de8a-4cf2-b384-91702a67a4bb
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-38deb195-9ac5-4a4d-97ad-367d53243716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38deb195-9ac5-4a4d-97ad-367d53243716
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-38deb195-9ac5-4a4d-97ad-367d53243716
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa44f886-d7f1-4d20-9c8b-0d64a93e2a2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa44f886-d7f1-4d20-9c8b-0d64a93e2a2c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa44f886-d7f1-4d20-9c8b-0d64a93e2a2c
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-4248c92c-c28d-43c8-b468-71bf155b1a67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4248c92c-c28d-43c8-b468-71bf155b1a67
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4248c92c-c28d-43c8-b468-71bf155b1a67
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4248c92c-c28d-43c8-b468-71bf155b1a67"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-e37a8110-2495-41f6-aa28-8e35f589f92d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e37a8110-2495-41f6-aa28-8e35f589f92d
Content-Type: application/json

--- request body ---
{"handle":"qa-f3a7ed6f88aa","password":"****"}

--- response: 429 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e37a8110-2495-41f6-aa28-8e35f589f92d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/auth/token","correlationId":"qa-e37a8110-2495-41f6-aa28-8e35f589f92d"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-b254448a-8eb0-4bc4-9a96-1c9f2c6dde4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b254448a-8eb0-4bc4-9a96-1c9f2c6dde4d
Content-Type: application/json

--- request body ---
{"handle":"qa-23c34cb88a48","displayName":"QA 23c34cb88a48","password":"****","region":"eu"}

--- response: 429 in 39 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b254448a-8eb0-4bc4-9a96-1c9f2c6dde4d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts","correlationId":"qa-b254448a-8eb0-4bc4-9a96-1c9f2c6dde4d"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-daacb52c-d576-4e80-9510-c2dd5b5c6c71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daacb52c-d576-4e80-9510-c2dd5b5c6c71
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-daacb52c-d576-4e80-9510-c2dd5b5c6c71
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-daacb52c-d576-4e80-9510-c2dd5b5c6c71"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-34cb0931-14b7-48b3-a58c-a314fe286cba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34cb0931-14b7-48b3-a58c-a314fe286cba
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 7 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34cb0931-14b7-48b3-a58c-a314fe286cba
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-34cb0931-14b7-48b3-a58c-a314fe286cba"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25e04f99-b1be-42e5-8e7d-94e281649d6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25e04f99-b1be-42e5-8e7d-94e281649d6b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25e04f99-b1be-42e5-8e7d-94e281649d6b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-25e04f99-b1be-42e5-8e7d-94e281649d6b"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-f3a7ed6f88aa
correlation: qa-1ebf2f9d-135a-4c3f-afa2-1bac40da27d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ebf2f9d-135a-4c3f-afa2-1bac40da27d4
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ebf2f9d-135a-4c3f-afa2-1bac40da27d4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-f3a7ed6f88aa","correlationId":"qa-1ebf2f9d-135a-4c3f-afa2-1bac40da27d4"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-1dd7e2b3-536f-4ad8-a9ac-ce5d70c1aca5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dd7e2b3-536f-4ad8-a9ac-ce5d70c1aca5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f3a7ed6f88aa","subject":"Probe","message":"Hi"}

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1dd7e2b3-536f-4ad8-a9ac-ce5d70c1aca5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-1dd7e2b3-536f-4ad8-a9ac-ce5d70c1aca5"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-e1a67a35-81c6-4685-8210-902bc6dc4d39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1a67a35-81c6-4685-8210-902bc6dc4d39
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1a67a35-81c6-4685-8210-902bc6dc4d39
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-e1a67a35-81c6-4685-8210-902bc6dc4d39"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d
correlation: qa-5bb72bc9-2395-4b30-9045-386c3cf3c6aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bb72bc9-2395-4b30-9045-386c3cf3c6aa
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bb72bc9-2395-4b30-9045-386c3cf3c6aa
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d","correlationId":"qa-5bb72bc9-2395-4b30-9045-386c3cf3c6aa"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d/messages
correlation: qa-4bdb0268-df09-4164-8346-c093087a248b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bdb0268-df09-4164-8346-c093087a248b
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4bdb0268-df09-4164-8346-c093087a248b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d/messages","correlationId":"qa-4bdb0268-df09-4164-8346-c093087a248b"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d/messages
correlation: qa-7f2a2dc4-cfe1-448d-aab1-fa452568335c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f2a2dc4-cfe1-448d-aab1-fa452568335c
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f2a2dc4-cfe1-448d-aab1-fa452568335c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d/messages","correlationId":"qa-7f2a2dc4-cfe1-448d-aab1-fa452568335c"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d/read
correlation: qa-853b394b-1e6b-493d-88bc-34b66b7c3019

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-853b394b-1e6b-493d-88bc-34b66b7c3019
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-853b394b-1e6b-493d-88bc-34b66b7c3019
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d/read","correlationId":"qa-853b394b-1e6b-493d-88bc-34b66b7c3019"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d/close
correlation: qa-ff7b2f1b-ebfb-4fb7-bec0-119472c55440

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff7b2f1b-ebfb-4fb7-bec0-119472c55440
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff7b2f1b-ebfb-4fb7-bec0-119472c55440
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1044dc36-272e-45ba-9a53-11d14cc7831d/close","correlationId":"qa-ff7b2f1b-ebfb-4fb7-bec0-119472c55440"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-1e2a9f04-4d68-4920-a348-ebc4c09ec54d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e2a9f04-4d68-4920-a348-ebc4c09ec54d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e2a9f04-4d68-4920-a348-ebc4c09ec54d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-1e2a9f04-4d68-4920-a348-ebc4c09ec54d"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8b0665f8-af0a-49f8-b217-4256a45fd716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b0665f8-af0a-49f8-b217-4256a45fd716
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b0665f8-af0a-49f8-b217-4256a45fd716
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-8b0665f8-af0a-49f8-b217-4256a45fd716"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-504f2fdc-01a6-45c8-8657-79f6f5a62364

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d8d85999ef7047f2aa8432c73ce6e110
X-Correlation-Id: qa-504f2fdc-01a6-45c8-8657-79f6f5a62364
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-504f2fdc-01a6-45c8-8657-79f6f5a62364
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-504f2fdc-01a6-45c8-8657-79f6f5a62364"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-417853c9-0aa1-4518-b862-02acc8e271ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-417853c9-0aa1-4518-b862-02acc8e271ee
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-417853c9-0aa1-4518-b862-02acc8e271ee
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-417853c9-0aa1-4518-b862-02acc8e271ee"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-361f7b6e-98d5-4250-b23f-407d01eaf610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-361f7b6e-98d5-4250-b23f-407d01eaf610
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-361f7b6e-98d5-4250-b23f-407d01eaf610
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-361f7b6e-98d5-4250-b23f-407d01eaf610"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-a0e7035f-a89e-46dc-a20e-c735681ed1c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0e7035f-a89e-46dc-a20e-c735681ed1c1
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 17 Dec 2026 08:36:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0e7035f-a89e-46dc-a20e-c735681ed1c1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a0e7035f-a89e-46dc-a20e-c735681ed1c1"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-726719b2-931b-441f-99c3-a4ba33949dd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-726719b2-931b-441f-99c3-a4ba33949dd0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-726719b2-931b-441f-99c3-a4ba33949dd0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-726719b2-931b-441f-99c3-a4ba33949dd0"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-30557890-0d05-40a2-9532-952f6829ea27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30557890-0d05-40a2-9532-952f6829ea27
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30557890-0d05-40a2-9532-952f6829ea27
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-30557890-0d05-40a2-9532-952f6829ea27"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-193f59a4-b4df-4c7a-a54a-7a4bff7b426e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-193f59a4-b4df-4c7a-a54a-7a4bff7b426e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-193f59a4-b4df-4c7a-a54a-7a4bff7b426e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-193f59a4-b4df-4c7a-a54a-7a4bff7b426e"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-fabf3735-6810-44d1-9dc2-0bd32f614235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fabf3735-6810-44d1-9dc2-0bd32f614235
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fabf3735-6810-44d1-9dc2-0bd32f614235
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fabf3735-6810-44d1-9dc2-0bd32f614235"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c949832-1ad0-4b8c-8aac-174d0d633d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c949832-1ad0-4b8c-8aac-174d0d633d06
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c949832-1ad0-4b8c-8aac-174d0d633d06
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1c949832-1ad0-4b8c-8aac-174d0d633d06"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-818ae18e-2a88-4a41-a5ee-e8f8d31b0b77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-818ae18e-2a88-4a41-a5ee-e8f8d31b0b77
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 17 Dec 2026 08:36:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-818ae18e-2a88-4a41-a5ee-e8f8d31b0b77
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-818ae18e-2a88-4a41-a5ee-e8f8d31b0b77"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-13fcce04-902d-44a7-8251-03adf8d84f7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13fcce04-902d-44a7-8251-03adf8d84f7c
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 17 Dec 2026 08:36:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13fcce04-902d-44a7-8251-03adf8d84f7c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-13fcce04-902d-44a7-8251-03adf8d84f7c"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd061c91-22c3-41b7-9b76-a42dccd33f37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd061c91-22c3-41b7-9b76-a42dccd33f37
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd061c91-22c3-41b7-9b76-a42dccd33f37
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dd061c91-22c3-41b7-9b76-a42dccd33f37"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-65044347-138d-41fc-b748-fae7870aa5da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65044347-138d-41fc-b748-fae7870aa5da
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 17 Dec 2026 08:36:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65044347-138d-41fc-b748-fae7870aa5da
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-65044347-138d-41fc-b748-fae7870aa5da"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3521ca0-5676-4f7e-9784-dc1cd3aacd05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3521ca0-5676-4f7e-9784-dc1cd3aacd05
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3521ca0-5676-4f7e-9784-dc1cd3aacd05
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d3521ca0-5676-4f7e-9784-dc1cd3aacd05"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-045ae840-eccf-4fa5-9598-735346241950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-045ae840-eccf-4fa5-9598-735346241950
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-045ae840-eccf-4fa5-9598-735346241950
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-045ae840-eccf-4fa5-9598-735346241950"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-08279f30-a270-4926-86b8-d81c941daa36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08279f30-a270-4926-86b8-d81c941daa36
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08279f30-a270-4926-86b8-d81c941daa36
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-08279f30-a270-4926-86b8-d81c941daa36"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-b80c3525-e36c-4bd5-a904-b5dc4efb4111

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b80c3525-e36c-4bd5-a904-b5dc4efb4111
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b80c3525-e36c-4bd5-a904-b5dc4efb4111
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

{"id":"acc_1c291245-69f9-46e6-a115-c7620f484c02","handle":"qa-f3a7ed6f88aa","displayName":"QA f3a7ed6f88aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.272502583Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-d6888927-f62d-482f-9bd0-d4f88c2c28d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6888927-f62d-482f-9bd0-d4f88c2c28d8
Content-Type: application/json

--- request body ---
{"handle":"qa-bcdc6424e79c","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:36:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6888927-f62d-482f-9bd0-d4f88c2c28d8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_990f001c-b24e-4f94-ace4-d1ef7ed0514f"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52c080ba-2e64-49da-820e-c333eade6fc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52c080ba-2e64-49da-820e-c333eade6fc3
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52c080ba-2e64-49da-820e-c333eade6fc3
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
correlation: qa-78c6b3c2-3f6c-4374-b6e3-c73544b2cb6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78c6b3c2-3f6c-4374-b6e3-c73544b2cb6b
Content-Type: application/json

--- request body ---
{"handle":"qa-bcdc6424e79c","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78c6b3c2-3f6c-4374-b6e3-c73544b2cb6b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78c6b3c2-3f6c-4374-b6e3-c73544b2cb6b"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-14d6a76c-27dc-4001-9b0a-b0939c1bf21f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14d6a76c-27dc-4001-9b0a-b0939c1bf21f
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-14d6a76c-27dc-4001-9b0a-b0939c1bf21f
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
correlation: qa-81a01c06-0b3b-4d9b-85f2-f397e8b73699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81a01c06-0b3b-4d9b-85f2-f397e8b73699
Content-Type: application/json

--- request body ---
{"handle":"qa-f3a7ed6f88aa","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 17 Dec 2026 08:36:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81a01c06-0b3b-4d9b-85f2-f397e8b73699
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81a01c06-0b3b-4d9b-85f2-f397e8b73699"}
```
