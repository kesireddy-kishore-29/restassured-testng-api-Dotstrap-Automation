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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-232bf328-175a-4f3c-9108-ab63e0478287` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-e487d1eb-7ed3-4e2f-9cd2-f0c76e435c73` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-2c63245f-56a2-46cc-9e0a-150825347a8b` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-8d4f162d-d9f8-4c05-a2cc-f069cd178e37` |
| 5 | `GET /v1/accounts/me` | 200 | 12 | `qa-f21fb196-3f3a-4998-9fe2-baa9e17a1b65` |
| 6 | `GET /v1/accounts/me` | 200 | 31 | `qa-0fee59fe-5417-4c1c-8493-a137615a90ce` |
| 7 | `GET /v1/accounts/me` | 200 | 24 | `qa-e6c4cc14-d031-49ad-96a9-98ba6913e2b4` |
| 8 | `GET /v1/accounts/me` | 200 | 24 | `qa-1376487c-ed8c-460d-bebc-6ec68e95fa5c` |
| 9 | `GET /v1/accounts/me` | 200 | 20 | `qa-a9c3e1bd-a270-4d13-be7d-bd56d763ede8` |
| 10 | `GET /v1/accounts/me` | 200 | 28 | `qa-5d2d4963-829d-4468-9208-973e9e582df7` |
| 11 | `GET /v1/accounts/me` | 200 | 20 | `qa-4e1a80fa-e3e0-4e55-827a-4f3d5d89a95f` |
| 12 | `GET /v1/accounts/me` | 200 | 14 | `qa-017e859a-8db8-48cf-b5b4-ad182b6f787a` |
| 13 | `GET /v1/accounts/me` | 200 | 25 | `qa-d4f2d24d-f90d-473c-a8fc-191cf73a1d7a` |
| 14 | `GET /v1/accounts/me` | 200 | 23 | `qa-489d4efc-8152-4ee9-a0a1-b650b6a4d11c` |
| 15 | `GET /v1/accounts/me` | 200 | 25 | `qa-06910ac5-71c5-48b2-b657-7883ee6e22c0` |
| 16 | `GET /v1/accounts/me` | 200 | 28 | `qa-c9ca0761-059b-4842-8068-4210ded0edc4` |
| 17 | `GET /v1/accounts/me` | 200 | 13 | `qa-2a358236-c278-4a6c-9c01-aaf38a94bf2a` |
| 18 | `GET /v1/accounts/me` | 200 | 15 | `qa-abcf00a8-d93f-4bc3-9973-f7d5d5a5edd4` |
| 19 | `GET /v1/accounts/me` | 200 | 21 | `qa-439cebcd-d59f-4bfe-b306-82d67dda8aac` |
| 20 | `GET /v1/accounts/me` | 200 | 12 | `qa-231bc71a-90b2-4c52-b3f9-1c7ba31c47c3` |
| 21 | `GET /v1/accounts/me` | 200 | 4 | `qa-51df97af-c4c6-47c0-9286-f27c3ae8b4ca` |
| 22 | `GET /v1/accounts/me` | 200 | 24 | `qa-917d25d9-700e-4eb1-99d7-e30965b1bfa4` |
| 23 | `GET /v1/accounts/me` | 200 | 8 | `qa-8b31e8a1-47d7-4337-a330-629853d132e3` |
| 24 | `GET /v1/accounts/me` | 200 | 17 | `qa-2ad75925-63fd-480b-a114-b85f459de5af` |
| 25 | `GET /v1/accounts/me` | 200 | 24 | `qa-ec0d7749-a33f-4c4c-b4db-54200d905a07` |
| 26 | `GET /v1/accounts/me` | 200 | 22 | `qa-2882e02e-4e10-4700-9b00-449851dab5cd` |
| 27 | `GET /v1/accounts/me` | 200 | 15 | `qa-cb3b98f1-d933-4e5f-8a4e-ca9539cc1e95` |
| 28 | `GET /v1/accounts/me` | 200 | 24 | `qa-7ac9c0b3-8b2f-41f7-811a-966dbbf1f2bb` |
| 29 | `GET /v1/accounts/me` | 200 | 15 | `qa-18260254-75fa-4c40-bc06-c379d97575a3` |
| 30 | `GET /v1/accounts/me` | 200 | 23 | `qa-738b3582-3330-4dba-9735-b917b948747f` |
| 31 | `GET /v1/accounts/me` | 200 | 23 | `qa-7b0b37ae-dd77-4a2a-9452-78e1f36eb9a6` |
| 32 | `GET /v1/accounts/me` | 200 | 14 | `qa-083981e9-4219-4431-b076-5a5362b5182a` |
| 33 | `GET /v1/accounts/me` | 200 | 22 | `qa-7469a294-b326-4ede-988f-67b76223d3a8` |
| 34 | `GET /v1/accounts/me` | 200 | 12 | `qa-0c6d6a34-e0c3-45a7-b98c-213d461d1c02` |
| 35 | `GET /v1/accounts/me` | 200 | 57 | `qa-7256d3d2-2895-4194-bccf-ca177a55c57e` |
| 36 | `GET /v1/accounts/me` | 200 | 17 | `qa-c6f185fd-b066-4f70-91f9-51831c37759a` |
| 37 | `GET /v1/accounts/me` | 200 | 22 | `qa-97f706d2-e380-4227-a585-3e0e98b23984` |
| 38 | `GET /v1/accounts/me` | 200 | 21 | `qa-b9bc53fd-63b8-4072-a7a2-10d8a2cb4b99` |
| 39 | `GET /v1/accounts/me` | 200 | 14 | `qa-ad410385-141e-46a6-acd1-44f45ae58ef7` |
| 40 | `GET /v1/accounts/me` | 200 | 20 | `qa-d3840bf9-4679-4c48-aa44-fdcaf8c38100` |
| 41 | `GET /v1/accounts/me` | 200 | 14 | `qa-df3d05e6-f392-4202-a120-6d261a7c76ce` |
| 42 | `GET /v1/accounts/me` | 200 | 16 | `qa-c8149ef2-91f5-4899-9418-40d067790675` |
| 43 | `GET /v1/accounts/me` | 200 | 14 | `qa-9292172b-4d12-4704-9243-85ccac61e554` |
| 44 | `GET /v1/accounts/me` | 200 | 16 | `qa-ffd44115-d0d3-42cd-8292-4171be23a1e5` |
| 45 | `GET /v1/accounts/me` | 200 | 16 | `qa-264365eb-0e1b-4eba-be8c-15fd3c1889d7` |
| 46 | `GET /v1/accounts/me` | 200 | 19 | `qa-06a332d2-a2d0-4a54-8956-e89a7c0d2018` |
| 47 | `GET /v1/accounts/me` | 200 | 12 | `qa-0ffa0579-6748-4d70-9e2b-4bfe78399d75` |
| 48 | `GET /v1/accounts/me` | 200 | 9 | `qa-949405ea-6fdd-4e87-8507-3e0bdc00c1e4` |
| 49 | `GET /v1/accounts/me` | 200 | 4 | `qa-3acc0594-114c-4ba6-8fdd-f6d8bb77e753` |
| 50 | `GET /v1/accounts/me` | 200 | 5 | `qa-5c508fc0-231e-4446-a5a7-6b515c97289d` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-31bbaec9-de41-4144-bde7-6ebb81318cd0` |
| 52 | `GET /v1/accounts/me` | 200 | 13 | `qa-77393987-aa69-4efa-9c17-af6e38f36460` |
| 53 | `GET /v1/accounts/me` | 200 | 10 | `qa-3f48bccb-b8b8-41cf-b351-d4424869b7da` |
| 54 | `GET /v1/accounts/me` | 200 | 12 | `qa-e998d8e0-c0a3-46bc-affe-a744ac27b6cf` |
| 55 | `GET /v1/accounts/me` | 200 | 8 | `qa-832b4fb4-4205-4273-9ebc-0bc2fd9e221f` |
| 56 | `GET /v1/accounts/me` | 200 | 11 | `qa-28a1494a-3a59-4197-a3d6-9fc8b6cb1b2e` |
| 57 | `GET /v1/accounts/me` | 200 | 10 | `qa-c821c8b3-7a74-4660-9639-0beed661d721` |
| 58 | `GET /v1/accounts/me` | 200 | 8 | `qa-64dedaf9-c296-419c-8d68-f6d2abad3e3d` |
| 59 | `GET /v1/accounts/me` | 200 | 5 | `qa-ff2563e8-0b52-4783-b317-4f1ad8fd679d` |
| 60 | `GET /v1/accounts/me` | 200 | 6 | `qa-719c3f55-fff4-4e68-bf70-a3f20c9a487c` |
| 61 | `GET /v1/accounts/me` | 200 | 10 | `qa-5f421ae5-4208-47a9-ae3d-6c1059653689` |
| 62 | `GET /v1/accounts/me` | 200 | 7 | `qa-005d2995-b6b1-49c4-9b92-af0e9ac6b93c` |
| 63 | `GET /v1/accounts/me` | 200 | 10 | `qa-a9210c47-c6c0-4de0-aa64-2ddddf0e19b6` |
| 64 | `GET /v1/accounts/me` | 429 | 26 | `qa-6558a997-8a92-40ae-8dcf-d0875e8fae41` |
| 65 | `POST /v1/auth/token` | 429 | 13 | `qa-04869325-d3aa-40c2-aec1-af76b5fad397` |
| 66 | `POST /v1/accounts` | 429 | 7 | `qa-7ba6b443-4780-471e-825d-620d943d4547` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-0f9dabb0-a76e-4d20-95ff-5ff06cdafc28` |
| 68 | `PATCH /v1/accounts/me` | 429 | 8 | `qa-2e8bee3e-dccc-413d-8e6d-a2ea6de90104` |
| 69 | `DELETE /v1/accounts/me` | 429 | 4 | `qa-9f4e1b6d-48e0-47d6-9777-72a6706ad804` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 4 | `qa-8c5527cd-4a71-488d-8df0-341cdfd9f166` |
| 71 | `POST /v1/conversations` | 429 | 6 | `qa-3ed6d7e7-cddd-4d9a-b94f-fac7e1f6a19d` |
| 72 | `GET /v1/conversations` | 429 | 5 | `qa-77b74bc5-7f1d-4e09-91ba-782cd80b5382` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-27aa4016-b572-42b4-b41d-eac03eba9e00` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 5 | `qa-49df805a-b6f3-46d9-a1cc-2d44c96eedbb` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-f1ea071a-9f7a-474d-a000-edef66bc1768` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 4 | `qa-7f5c77f3-0b53-4ea5-b803-7aadcbc7003c` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 7 | `qa-e16feb6e-355e-4d77-8129-acb79aacd3d3` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-b2a45fa1-966e-409f-9d55-27377bd688a1` |
| 79 | `GET /v1/credits/ledger` | 429 | 6 | `qa-cb3a1abb-921b-4241-b887-0e13cbb2a357` |
| 80 | `POST /v1/credits/purchases` | 429 | 4 | `qa-cbb92a73-937a-419f-aa8c-b0743b811856` |
| 81 | `GET /v1/admin/stats` | 429 | 4 | `qa-d45d7bc6-8d33-452e-b648-630b8d6539e6` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-e4692b89-ce89-4c5e-917d-ae3b43f4bf20` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-b553a752-a32f-4420-be0c-9b0fec7302f1` |
| 84 | `GET /v1/accounts/me` | 429 | 5 | `qa-60e54886-7298-43ee-b92a-8420edea7999` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-dc6171fb-59d3-4ca0-bec2-61a4f786d93b` |
| 86 | `GET /v1/accounts/me` | 429 | 5 | `qa-67aff0c6-dab5-4916-9c9f-77d973f1e4a9` |
| 87 | `GET /v1/accounts/me` | 429 | 5 | `qa-7551b657-15b5-4388-87bd-06d3320c1547` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-bff83ebb-b273-40ab-b522-225fe0d9cc1f` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-c8161506-8c80-40dd-bdd9-f5eb52d5ed27` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-d3e41e88-e1cd-4250-93c0-5bcf305460fc` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-99e17640-ddf3-49a6-baab-66b486ec57c8` |
| 92 | `GET /v1/accounts/me` | 429 | 4 | `qa-528b4a50-a28e-4a86-91ec-b59c0bf4fa73` |
| 93 | `GET /v1/accounts/me` | 429 | 3 | `qa-abc53175-a662-4af7-a490-14382ec5ff1f` |
| 94 | `GET /v1/accounts/me` | 429 | 5 | `qa-384811a1-4931-4383-874e-f9862b84d250` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-2302e854-75a2-4956-a072-d1e80e9ec369` |
| 96 | `GET /v1/accounts/me` | 200 | 4 | `qa-e03b3eae-cef5-4fa4-a640-3bbdfdc4114b` |
| 97 | `POST /v1/auth/token` | 200 | 10 | `qa-942827d1-81e9-4ffd-af57-9fc3b81aea51` |
| 98 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-7002eab6-9662-40ed-8b6b-898b79b20406` |
| 99 | `POST /v1/auth/token` | 401 | 5 | `qa-2dd24fcd-01b7-4a10-8dde-e58546198353` |
| 100 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0dc19dd1-7bfd-4f69-9fea-5d0fc8fda76b` |
| 101 | `POST /v1/auth/token` | 401 | 5 | `qa-647475b3-8b43-4364-ba5f-34433f388222` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-232bf328-175a-4f3c-9108-ab63e0478287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-232bf328-175a-4f3c-9108-ab63e0478287
Content-Type: application/json

--- request body ---
{"handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-232bf328-175a-4f3c-9108-ab63e0478287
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
Location: /v1/accounts/qa-bfa3316c2303
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e487d1eb-7ed3-4e2f-9cd2-f0c76e435c73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e487d1eb-7ed3-4e2f-9cd2-f0c76e435c73
Content-Type: application/json

--- request body ---
{"handle":"qa-91db54f06950","displayName":"QA 91db54f06950","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e487d1eb-7ed3-4e2f-9cd2-f0c76e435c73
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
Location: /v1/accounts/qa-91db54f06950
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fb8c33f5-3dde-4b5e-8899-9cea147fb4a8","handle":"qa-91db54f06950","displayName":"QA 91db54f06950","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.991997620Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2c63245f-56a2-46cc-9e0a-150825347a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c63245f-56a2-46cc-9e0a-150825347a8b
Content-Type: application/json

--- request body ---
{"handle":"qa-bfa3316c2303","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c63245f-56a2-46cc-9e0a-150825347a8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8d4f162d-d9f8-4c05-a2cc-f069cd178e37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d4f162d-d9f8-4c05-a2cc-f069cd178e37
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-91db54f06950","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d4f162d-d9f8-4c05-a2cc-f069cd178e37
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
Location: /v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1e4d547f-db65-450c-bc66-48e894062864","subject":"Error contract","status":"open","region":"eu","participants":["qa-bfa3316c2303","qa-91db54f06950"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.125107555Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f21fb196-3f3a-4998-9fe2-baa9e17a1b65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f21fb196-3f3a-4998-9fe2-baa9e17a1b65
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f21fb196-3f3a-4998-9fe2-baa9e17a1b65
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-0fee59fe-5417-4c1c-8493-a137615a90ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fee59fe-5417-4c1c-8493-a137615a90ce
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fee59fe-5417-4c1c-8493-a137615a90ce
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6c4cc14-d031-49ad-96a9-98ba6913e2b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6c4cc14-d031-49ad-96a9-98ba6913e2b4
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6c4cc14-d031-49ad-96a9-98ba6913e2b4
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-1376487c-ed8c-460d-bebc-6ec68e95fa5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1376487c-ed8c-460d-bebc-6ec68e95fa5c
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1376487c-ed8c-460d-bebc-6ec68e95fa5c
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-a9c3e1bd-a270-4d13-be7d-bd56d763ede8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9c3e1bd-a270-4d13-be7d-bd56d763ede8
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9c3e1bd-a270-4d13-be7d-bd56d763ede8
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d2d4963-829d-4468-9208-973e9e582df7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d2d4963-829d-4468-9208-973e9e582df7
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d2d4963-829d-4468-9208-973e9e582df7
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e1a80fa-e3e0-4e55-827a-4f3d5d89a95f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e1a80fa-e3e0-4e55-827a-4f3d5d89a95f
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e1a80fa-e3e0-4e55-827a-4f3d5d89a95f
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-017e859a-8db8-48cf-b5b4-ad182b6f787a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-017e859a-8db8-48cf-b5b4-ad182b6f787a
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-017e859a-8db8-48cf-b5b4-ad182b6f787a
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4f2d24d-f90d-473c-a8fc-191cf73a1d7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4f2d24d-f90d-473c-a8fc-191cf73a1d7a
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4f2d24d-f90d-473c-a8fc-191cf73a1d7a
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-489d4efc-8152-4ee9-a0a1-b650b6a4d11c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-489d4efc-8152-4ee9-a0a1-b650b6a4d11c
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-489d4efc-8152-4ee9-a0a1-b650b6a4d11c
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-06910ac5-71c5-48b2-b657-7883ee6e22c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06910ac5-71c5-48b2-b657-7883ee6e22c0
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-06910ac5-71c5-48b2-b657-7883ee6e22c0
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9ca0761-059b-4842-8068-4210ded0edc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9ca0761-059b-4842-8068-4210ded0edc4
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9ca0761-059b-4842-8068-4210ded0edc4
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a358236-c278-4a6c-9c01-aaf38a94bf2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a358236-c278-4a6c-9c01-aaf38a94bf2a
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a358236-c278-4a6c-9c01-aaf38a94bf2a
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-abcf00a8-d93f-4bc3-9973-f7d5d5a5edd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abcf00a8-d93f-4bc3-9973-f7d5d5a5edd4
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-abcf00a8-d93f-4bc3-9973-f7d5d5a5edd4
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-439cebcd-d59f-4bfe-b306-82d67dda8aac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-439cebcd-d59f-4bfe-b306-82d67dda8aac
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-439cebcd-d59f-4bfe-b306-82d67dda8aac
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-231bc71a-90b2-4c52-b3f9-1c7ba31c47c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-231bc71a-90b2-4c52-b3f9-1c7ba31c47c3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-231bc71a-90b2-4c52-b3f9-1c7ba31c47c3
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-51df97af-c4c6-47c0-9286-f27c3ae8b4ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51df97af-c4c6-47c0-9286-f27c3ae8b4ca
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-51df97af-c4c6-47c0-9286-f27c3ae8b4ca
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-917d25d9-700e-4eb1-99d7-e30965b1bfa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-917d25d9-700e-4eb1-99d7-e30965b1bfa4
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-917d25d9-700e-4eb1-99d7-e30965b1bfa4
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b31e8a1-47d7-4337-a330-629853d132e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b31e8a1-47d7-4337-a330-629853d132e3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b31e8a1-47d7-4337-a330-629853d132e3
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ad75925-63fd-480b-a114-b85f459de5af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ad75925-63fd-480b-a114-b85f459de5af
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ad75925-63fd-480b-a114-b85f459de5af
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec0d7749-a33f-4c4c-b4db-54200d905a07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec0d7749-a33f-4c4c-b4db-54200d905a07
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec0d7749-a33f-4c4c-b4db-54200d905a07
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-2882e02e-4e10-4700-9b00-449851dab5cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2882e02e-4e10-4700-9b00-449851dab5cd
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2882e02e-4e10-4700-9b00-449851dab5cd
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-cb3b98f1-d933-4e5f-8a4e-ca9539cc1e95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb3b98f1-d933-4e5f-8a4e-ca9539cc1e95
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb3b98f1-d933-4e5f-8a4e-ca9539cc1e95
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-7ac9c0b3-8b2f-41f7-811a-966dbbf1f2bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ac9c0b3-8b2f-41f7-811a-966dbbf1f2bb
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ac9c0b3-8b2f-41f7-811a-966dbbf1f2bb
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-18260254-75fa-4c40-bc06-c379d97575a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18260254-75fa-4c40-bc06-c379d97575a3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-18260254-75fa-4c40-bc06-c379d97575a3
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-738b3582-3330-4dba-9735-b917b948747f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-738b3582-3330-4dba-9735-b917b948747f
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-738b3582-3330-4dba-9735-b917b948747f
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b0b37ae-dd77-4a2a-9452-78e1f36eb9a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b0b37ae-dd77-4a2a-9452-78e1f36eb9a6
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b0b37ae-dd77-4a2a-9452-78e1f36eb9a6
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-083981e9-4219-4431-b076-5a5362b5182a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-083981e9-4219-4431-b076-5a5362b5182a
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-083981e9-4219-4431-b076-5a5362b5182a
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-7469a294-b326-4ede-988f-67b76223d3a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7469a294-b326-4ede-988f-67b76223d3a8
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7469a294-b326-4ede-988f-67b76223d3a8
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c6d6a34-e0c3-45a7-b98c-213d461d1c02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c6d6a34-e0c3-45a7-b98c-213d461d1c02
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c6d6a34-e0c3-45a7-b98c-213d461d1c02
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-7256d3d2-2895-4194-bccf-ca177a55c57e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7256d3d2-2895-4194-bccf-ca177a55c57e
Content-Type: application/json

--- response: 200 in 57 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7256d3d2-2895-4194-bccf-ca177a55c57e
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6f185fd-b066-4f70-91f9-51831c37759a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6f185fd-b066-4f70-91f9-51831c37759a
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6f185fd-b066-4f70-91f9-51831c37759a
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-97f706d2-e380-4227-a585-3e0e98b23984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97f706d2-e380-4227-a585-3e0e98b23984
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-97f706d2-e380-4227-a585-3e0e98b23984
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9bc53fd-63b8-4072-a7a2-10d8a2cb4b99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9bc53fd-63b8-4072-a7a2-10d8a2cb4b99
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9bc53fd-63b8-4072-a7a2-10d8a2cb4b99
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad410385-141e-46a6-acd1-44f45ae58ef7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad410385-141e-46a6-acd1-44f45ae58ef7
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad410385-141e-46a6-acd1-44f45ae58ef7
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3840bf9-4679-4c48-aa44-fdcaf8c38100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3840bf9-4679-4c48-aa44-fdcaf8c38100
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3840bf9-4679-4c48-aa44-fdcaf8c38100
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-df3d05e6-f392-4202-a120-6d261a7c76ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df3d05e6-f392-4202-a120-6d261a7c76ce
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-df3d05e6-f392-4202-a120-6d261a7c76ce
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8149ef2-91f5-4899-9418-40d067790675

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8149ef2-91f5-4899-9418-40d067790675
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8149ef2-91f5-4899-9418-40d067790675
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-9292172b-4d12-4704-9243-85ccac61e554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9292172b-4d12-4704-9243-85ccac61e554
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9292172b-4d12-4704-9243-85ccac61e554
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-ffd44115-d0d3-42cd-8292-4171be23a1e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffd44115-d0d3-42cd-8292-4171be23a1e5
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffd44115-d0d3-42cd-8292-4171be23a1e5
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-264365eb-0e1b-4eba-be8c-15fd3c1889d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-264365eb-0e1b-4eba-be8c-15fd3c1889d7
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-264365eb-0e1b-4eba-be8c-15fd3c1889d7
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-06a332d2-a2d0-4a54-8956-e89a7c0d2018

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06a332d2-a2d0-4a54-8956-e89a7c0d2018
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-06a332d2-a2d0-4a54-8956-e89a7c0d2018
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-0ffa0579-6748-4d70-9e2b-4bfe78399d75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ffa0579-6748-4d70-9e2b-4bfe78399d75
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ffa0579-6748-4d70-9e2b-4bfe78399d75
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-949405ea-6fdd-4e87-8507-3e0bdc00c1e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-949405ea-6fdd-4e87-8507-3e0bdc00c1e4
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-949405ea-6fdd-4e87-8507-3e0bdc00c1e4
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-3acc0594-114c-4ba6-8fdd-f6d8bb77e753

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3acc0594-114c-4ba6-8fdd-f6d8bb77e753
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3acc0594-114c-4ba6-8fdd-f6d8bb77e753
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c508fc0-231e-4446-a5a7-6b515c97289d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c508fc0-231e-4446-a5a7-6b515c97289d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c508fc0-231e-4446-a5a7-6b515c97289d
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-31bbaec9-de41-4144-bde7-6ebb81318cd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31bbaec9-de41-4144-bde7-6ebb81318cd0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-31bbaec9-de41-4144-bde7-6ebb81318cd0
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-77393987-aa69-4efa-9c17-af6e38f36460

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77393987-aa69-4efa-9c17-af6e38f36460
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-77393987-aa69-4efa-9c17-af6e38f36460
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f48bccb-b8b8-41cf-b351-d4424869b7da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f48bccb-b8b8-41cf-b351-d4424869b7da
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f48bccb-b8b8-41cf-b351-d4424869b7da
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-e998d8e0-c0a3-46bc-affe-a744ac27b6cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e998d8e0-c0a3-46bc-affe-a744ac27b6cf
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e998d8e0-c0a3-46bc-affe-a744ac27b6cf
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-832b4fb4-4205-4273-9ebc-0bc2fd9e221f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-832b4fb4-4205-4273-9ebc-0bc2fd9e221f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-832b4fb4-4205-4273-9ebc-0bc2fd9e221f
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-28a1494a-3a59-4197-a3d6-9fc8b6cb1b2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28a1494a-3a59-4197-a3d6-9fc8b6cb1b2e
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-28a1494a-3a59-4197-a3d6-9fc8b6cb1b2e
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-c821c8b3-7a74-4660-9639-0beed661d721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c821c8b3-7a74-4660-9639-0beed661d721
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c821c8b3-7a74-4660-9639-0beed661d721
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-64dedaf9-c296-419c-8d68-f6d2abad3e3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64dedaf9-c296-419c-8d68-f6d2abad3e3d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-64dedaf9-c296-419c-8d68-f6d2abad3e3d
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-ff2563e8-0b52-4783-b317-4f1ad8fd679d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff2563e8-0b52-4783-b317-4f1ad8fd679d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff2563e8-0b52-4783-b317-4f1ad8fd679d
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-719c3f55-fff4-4e68-bf70-a3f20c9a487c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-719c3f55-fff4-4e68-bf70-a3f20c9a487c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-719c3f55-fff4-4e68-bf70-a3f20c9a487c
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f421ae5-4208-47a9-ae3d-6c1059653689

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f421ae5-4208-47a9-ae3d-6c1059653689
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f421ae5-4208-47a9-ae3d-6c1059653689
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-005d2995-b6b1-49c4-9b92-af0e9ac6b93c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-005d2995-b6b1-49c4-9b92-af0e9ac6b93c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-005d2995-b6b1-49c4-9b92-af0e9ac6b93c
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-a9210c47-c6c0-4de0-aa64-2ddddf0e19b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9210c47-c6c0-4de0-aa64-2ddddf0e19b6
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9210c47-c6c0-4de0-aa64-2ddddf0e19b6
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-6558a997-8a92-40ae-8dcf-d0875e8fae41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6558a997-8a92-40ae-8dcf-d0875e8fae41
Content-Type: application/json

--- response: 429 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6558a997-8a92-40ae-8dcf-d0875e8fae41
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6558a997-8a92-40ae-8dcf-d0875e8fae41"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-04869325-d3aa-40c2-aec1-af76b5fad397

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04869325-d3aa-40c2-aec1-af76b5fad397
Content-Type: application/json

--- request body ---
{"handle":"qa-bfa3316c2303","password":"****"}

--- response: 429 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04869325-d3aa-40c2-aec1-af76b5fad397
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-04869325-d3aa-40c2-aec1-af76b5fad397"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-7ba6b443-4780-471e-825d-620d943d4547

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ba6b443-4780-471e-825d-620d943d4547
Content-Type: application/json

--- request body ---
{"handle":"qa-e14dacc6d6f2","displayName":"QA e14dacc6d6f2","password":"****","region":"eu"}

--- response: 429 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ba6b443-4780-471e-825d-620d943d4547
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-7ba6b443-4780-471e-825d-620d943d4547"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f9dabb0-a76e-4d20-95ff-5ff06cdafc28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f9dabb0-a76e-4d20-95ff-5ff06cdafc28
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f9dabb0-a76e-4d20-95ff-5ff06cdafc28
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0f9dabb0-a76e-4d20-95ff-5ff06cdafc28"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2e8bee3e-dccc-413d-8e6d-a2ea6de90104

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e8bee3e-dccc-413d-8e6d-a2ea6de90104
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e8bee3e-dccc-413d-8e6d-a2ea6de90104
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2e8bee3e-dccc-413d-8e6d-a2ea6de90104"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9f4e1b6d-48e0-47d6-9777-72a6706ad804

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f4e1b6d-48e0-47d6-9777-72a6706ad804
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f4e1b6d-48e0-47d6-9777-72a6706ad804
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9f4e1b6d-48e0-47d6-9777-72a6706ad804"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-bfa3316c2303
correlation: qa-8c5527cd-4a71-488d-8df0-341cdfd9f166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c5527cd-4a71-488d-8df0-341cdfd9f166
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c5527cd-4a71-488d-8df0-341cdfd9f166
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/qa-bfa3316c2303","correlationId":"qa-8c5527cd-4a71-488d-8df0-341cdfd9f166"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-3ed6d7e7-cddd-4d9a-b94f-fac7e1f6a19d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ed6d7e7-cddd-4d9a-b94f-fac7e1f6a19d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bfa3316c2303","subject":"Probe","message":"Hi"}

--- response: 429 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ed6d7e7-cddd-4d9a-b94f-fac7e1f6a19d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-3ed6d7e7-cddd-4d9a-b94f-fac7e1f6a19d"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-77b74bc5-7f1d-4e09-91ba-782cd80b5382

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77b74bc5-7f1d-4e09-91ba-782cd80b5382
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77b74bc5-7f1d-4e09-91ba-782cd80b5382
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations","correlationId":"qa-77b74bc5-7f1d-4e09-91ba-782cd80b5382"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864
correlation: qa-27aa4016-b572-42b4-b41d-eac03eba9e00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27aa4016-b572-42b4-b41d-eac03eba9e00
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27aa4016-b572-42b4-b41d-eac03eba9e00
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864","correlationId":"qa-27aa4016-b572-42b4-b41d-eac03eba9e00"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864/messages
correlation: qa-49df805a-b6f3-46d9-a1cc-2d44c96eedbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49df805a-b6f3-46d9-a1cc-2d44c96eedbb
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49df805a-b6f3-46d9-a1cc-2d44c96eedbb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864/messages","correlationId":"qa-49df805a-b6f3-46d9-a1cc-2d44c96eedbb"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864/messages
correlation: qa-f1ea071a-9f7a-474d-a000-edef66bc1768

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1ea071a-9f7a-474d-a000-edef66bc1768
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1ea071a-9f7a-474d-a000-edef66bc1768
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864/messages","correlationId":"qa-f1ea071a-9f7a-474d-a000-edef66bc1768"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864/read
correlation: qa-7f5c77f3-0b53-4ea5-b803-7aadcbc7003c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f5c77f3-0b53-4ea5-b803-7aadcbc7003c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f5c77f3-0b53-4ea5-b803-7aadcbc7003c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864/read","correlationId":"qa-7f5c77f3-0b53-4ea5-b803-7aadcbc7003c"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864/close
correlation: qa-e16feb6e-355e-4d77-8129-acb79aacd3d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e16feb6e-355e-4d77-8129-acb79aacd3d3
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e16feb6e-355e-4d77-8129-acb79aacd3d3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_1e4d547f-db65-450c-bc66-48e894062864/close","correlationId":"qa-e16feb6e-355e-4d77-8129-acb79aacd3d3"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-b2a45fa1-966e-409f-9d55-27377bd688a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2a45fa1-966e-409f-9d55-27377bd688a1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2a45fa1-966e-409f-9d55-27377bd688a1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-b2a45fa1-966e-409f-9d55-27377bd688a1"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-cb3a1abb-921b-4241-b887-0e13cbb2a357

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb3a1abb-921b-4241-b887-0e13cbb2a357
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb3a1abb-921b-4241-b887-0e13cbb2a357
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-cb3a1abb-921b-4241-b887-0e13cbb2a357"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cbb92a73-937a-419f-aa8c-b0743b811856

--- request headers ---
Accept: application/json
Idempotency-Key: qa-24ac52de0e0846979c0701e958a85b96
X-Correlation-Id: qa-cbb92a73-937a-419f-aa8c-b0743b811856
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cbb92a73-937a-419f-aa8c-b0743b811856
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-cbb92a73-937a-419f-aa8c-b0743b811856"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-d45d7bc6-8d33-452e-b648-630b8d6539e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d45d7bc6-8d33-452e-b648-630b8d6539e6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d45d7bc6-8d33-452e-b648-630b8d6539e6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-d45d7bc6-8d33-452e-b648-630b8d6539e6"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4692b89-ce89-4c5e-917d-ae3b43f4bf20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4692b89-ce89-4c5e-917d-ae3b43f4bf20
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4692b89-ce89-4c5e-917d-ae3b43f4bf20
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e4692b89-ce89-4c5e-917d-ae3b43f4bf20"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-b553a752-a32f-4420-be0c-9b0fec7302f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b553a752-a32f-4420-be0c-9b0fec7302f1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b553a752-a32f-4420-be0c-9b0fec7302f1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b553a752-a32f-4420-be0c-9b0fec7302f1"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-60e54886-7298-43ee-b92a-8420edea7999

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60e54886-7298-43ee-b92a-8420edea7999
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60e54886-7298-43ee-b92a-8420edea7999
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-60e54886-7298-43ee-b92a-8420edea7999"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc6171fb-59d3-4ca0-bec2-61a4f786d93b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc6171fb-59d3-4ca0-bec2-61a4f786d93b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc6171fb-59d3-4ca0-bec2-61a4f786d93b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dc6171fb-59d3-4ca0-bec2-61a4f786d93b"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-67aff0c6-dab5-4916-9c9f-77d973f1e4a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67aff0c6-dab5-4916-9c9f-77d973f1e4a9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 04 Dec 2026 03:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67aff0c6-dab5-4916-9c9f-77d973f1e4a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-67aff0c6-dab5-4916-9c9f-77d973f1e4a9"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-7551b657-15b5-4388-87bd-06d3320c1547

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7551b657-15b5-4388-87bd-06d3320c1547
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 04 Dec 2026 03:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7551b657-15b5-4388-87bd-06d3320c1547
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7551b657-15b5-4388-87bd-06d3320c1547"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-bff83ebb-b273-40ab-b522-225fe0d9cc1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bff83ebb-b273-40ab-b522-225fe0d9cc1f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 04 Dec 2026 03:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bff83ebb-b273-40ab-b522-225fe0d9cc1f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bff83ebb-b273-40ab-b522-225fe0d9cc1f"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8161506-8c80-40dd-bdd9-f5eb52d5ed27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8161506-8c80-40dd-bdd9-f5eb52d5ed27
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 04 Dec 2026 03:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8161506-8c80-40dd-bdd9-f5eb52d5ed27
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c8161506-8c80-40dd-bdd9-f5eb52d5ed27"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3e41e88-e1cd-4250-93c0-5bcf305460fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3e41e88-e1cd-4250-93c0-5bcf305460fc
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3e41e88-e1cd-4250-93c0-5bcf305460fc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d3e41e88-e1cd-4250-93c0-5bcf305460fc"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-99e17640-ddf3-49a6-baab-66b486ec57c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99e17640-ddf3-49a6-baab-66b486ec57c8
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 04 Dec 2026 03:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99e17640-ddf3-49a6-baab-66b486ec57c8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-99e17640-ddf3-49a6-baab-66b486ec57c8"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-528b4a50-a28e-4a86-91ec-b59c0bf4fa73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-528b4a50-a28e-4a86-91ec-b59c0bf4fa73
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:20:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-528b4a50-a28e-4a86-91ec-b59c0bf4fa73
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-528b4a50-a28e-4a86-91ec-b59c0bf4fa73"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-abc53175-a662-4af7-a490-14382ec5ff1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abc53175-a662-4af7-a490-14382ec5ff1f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 04 Dec 2026 03:20:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-abc53175-a662-4af7-a490-14382ec5ff1f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-abc53175-a662-4af7-a490-14382ec5ff1f"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-384811a1-4931-4383-874e-f9862b84d250

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-384811a1-4931-4383-874e-f9862b84d250
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 04 Dec 2026 03:20:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-384811a1-4931-4383-874e-f9862b84d250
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-384811a1-4931-4383-874e-f9862b84d250"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-2302e854-75a2-4956-a072-d1e80e9ec369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2302e854-75a2-4956-a072-d1e80e9ec369
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 04 Dec 2026 03:20:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2302e854-75a2-4956-a072-d1e80e9ec369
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2302e854-75a2-4956-a072-d1e80e9ec369"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-e03b3eae-cef5-4fa4-a640-3bbdfdc4114b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e03b3eae-cef5-4fa4-a640-3bbdfdc4114b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 04 Dec 2026 03:20:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-e03b3eae-cef5-4fa4-a640-3bbdfdc4114b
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

{"id":"acc_2cca3dfe-7226-48cd-93fc-47fb9f10e253","handle":"qa-bfa3316c2303","displayName":"QA bfa3316c2303","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.933263645Z"}
```

## 97. POST /v1/auth/token

```text
#97 POST http://localhost:7070/v1/auth/token
correlation: qa-942827d1-81e9-4ffd-af57-9fc3b81aea51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-942827d1-81e9-4ffd-af57-9fc3b81aea51
Content-Type: application/json

--- request body ---
{"handle":"qa-91db54f06950","password":"****"}

--- response: 200 in 10 ms ---
Date: Fri, 04 Dec 2026 03:20:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-942827d1-81e9-4ffd-af57-9fc3b81aea51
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fb8c33f5-3dde-4b5e-8899-9cea147fb4a8"}
```

## 98. DELETE /v1/accounts/me

```text
#98 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7002eab6-9662-40ed-8b6b-898b79b20406

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7002eab6-9662-40ed-8b6b-898b79b20406
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 04 Dec 2026 03:20:05 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7002eab6-9662-40ed-8b6b-898b79b20406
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
correlation: qa-2dd24fcd-01b7-4a10-8dde-e58546198353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dd24fcd-01b7-4a10-8dde-e58546198353
Content-Type: application/json

--- request body ---
{"handle":"qa-91db54f06950","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:20:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2dd24fcd-01b7-4a10-8dde-e58546198353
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2dd24fcd-01b7-4a10-8dde-e58546198353"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0dc19dd1-7bfd-4f69-9fea-5d0fc8fda76b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dc19dd1-7bfd-4f69-9fea-5d0fc8fda76b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 04 Dec 2026 03:20:05 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0dc19dd1-7bfd-4f69-9fea-5d0fc8fda76b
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
correlation: qa-647475b3-8b43-4364-ba5f-34433f388222

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-647475b3-8b43-4364-ba5f-34433f388222
Content-Type: application/json

--- request body ---
{"handle":"qa-bfa3316c2303","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:20:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-647475b3-8b43-4364-ba5f-34433f388222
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-647475b3-8b43-4364-ba5f-34433f388222"}
```
