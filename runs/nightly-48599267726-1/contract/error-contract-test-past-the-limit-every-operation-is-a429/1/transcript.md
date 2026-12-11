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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-71568043-9e93-4a1b-b117-af2383d4898a` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-994c42dd-1fab-4f44-8c9a-8f4f87cdd666` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-8e61155c-3022-4c07-ada5-4fcb85f161e4` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-bed9db2c-7d21-40e8-9742-9767d239e899` |
| 5 | `GET /v1/accounts/me` | 200 | 18 | `qa-a93fa0b3-4754-420e-95ed-f8e60fd6d082` |
| 6 | `GET /v1/accounts/me` | 200 | 20 | `qa-91a08fab-1e86-40f0-8998-aeb98f3b4d21` |
| 7 | `GET /v1/accounts/me` | 200 | 17 | `qa-cd97405e-82e7-438a-956f-101b5da60959` |
| 8 | `GET /v1/accounts/me` | 200 | 33 | `qa-3f3d690f-6c66-4940-be80-e01f50681182` |
| 9 | `GET /v1/accounts/me` | 200 | 18 | `qa-1ba6a7bd-1087-40be-b792-546f15951b11` |
| 10 | `GET /v1/accounts/me` | 200 | 17 | `qa-8542d2fe-125e-405d-ab0b-f502e87f1396` |
| 11 | `GET /v1/accounts/me` | 200 | 24 | `qa-ca501e63-56f0-4c94-ab61-45b24661b570` |
| 12 | `GET /v1/accounts/me` | 200 | 11 | `qa-761d3b43-76d1-4875-9855-f2d428339396` |
| 13 | `GET /v1/accounts/me` | 200 | 46 | `qa-08326f9b-e3a9-443e-9101-e277bde710c7` |
| 14 | `GET /v1/accounts/me` | 200 | 23 | `qa-7beae330-2e5f-48bd-87dc-3e6babd1ee10` |
| 15 | `GET /v1/accounts/me` | 200 | 17 | `qa-60fe27c7-ff4b-43c2-8b25-28cc129c961d` |
| 16 | `GET /v1/accounts/me` | 200 | 17 | `qa-3484718b-122f-4710-a9a8-8f63511d3041` |
| 17 | `GET /v1/accounts/me` | 200 | 16 | `qa-8feade74-5af6-45ef-86d6-d1da114ee361` |
| 18 | `GET /v1/accounts/me` | 200 | 14 | `qa-e5df295b-315e-40af-b68a-10ca79439640` |
| 19 | `GET /v1/accounts/me` | 200 | 24 | `qa-1981faf7-393f-44e2-9a39-d78672b375c1` |
| 20 | `GET /v1/accounts/me` | 200 | 28 | `qa-688d8f34-7c20-4d42-8549-5e76c5e60d17` |
| 21 | `GET /v1/accounts/me` | 200 | 12 | `qa-87f7a6cc-7e45-426c-9358-d161b29d39e0` |
| 22 | `GET /v1/accounts/me` | 200 | 19 | `qa-286714d8-f753-4471-a6f6-7b53131f6424` |
| 23 | `GET /v1/accounts/me` | 200 | 22 | `qa-135e4ceb-b352-4d9a-a99f-51081a9c6e09` |
| 24 | `GET /v1/accounts/me` | 200 | 22 | `qa-c2b33961-9892-424a-90aa-71c95a09c705` |
| 25 | `GET /v1/accounts/me` | 200 | 38 | `qa-429657a1-8a58-46d7-953e-6186538f1d2e` |
| 26 | `GET /v1/accounts/me` | 200 | 27 | `qa-8f1d8238-2ff2-4a51-8e17-07cf0eec358b` |
| 27 | `GET /v1/accounts/me` | 200 | 12 | `qa-97918012-3a4a-40a5-a6fe-3c16b44fa415` |
| 28 | `GET /v1/accounts/me` | 200 | 18 | `qa-d15ae429-d08b-4cb6-bcc4-efcee2b6b852` |
| 29 | `GET /v1/accounts/me` | 200 | 16 | `qa-a208e5f3-876f-4f1a-a7b9-882adb086ea8` |
| 30 | `GET /v1/accounts/me` | 200 | 39 | `qa-c9382501-eea4-4b6e-86e8-af6ce0089e7f` |
| 31 | `GET /v1/accounts/me` | 200 | 12 | `qa-716bcfcb-1a7f-4d24-9234-494f36ae8c3a` |
| 32 | `GET /v1/accounts/me` | 200 | 11 | `qa-ebc5ec5a-a18d-4b0c-88cd-b5704921cdfa` |
| 33 | `GET /v1/accounts/me` | 200 | 18 | `qa-d51191ea-018c-446c-ae2f-ccfa457c60d2` |
| 34 | `GET /v1/accounts/me` | 200 | 11 | `qa-1799b10b-00a0-4b4e-a1b5-782f7a7f8959` |
| 35 | `GET /v1/accounts/me` | 200 | 12 | `qa-3a8d6d68-eea9-4f0a-ab4f-d4c511ec55de` |
| 36 | `GET /v1/accounts/me` | 200 | 14 | `qa-287ad94b-1a74-4aef-b81c-049729fd6a2f` |
| 37 | `GET /v1/accounts/me` | 200 | 17 | `qa-33615b1f-bcbd-4d77-9832-aacfcf803fe2` |
| 38 | `GET /v1/accounts/me` | 200 | 18 | `qa-a08304ea-d5fc-4147-88e4-135637472237` |
| 39 | `GET /v1/accounts/me` | 200 | 16 | `qa-8701c782-c36a-461d-bf66-6f57ef7c548b` |
| 40 | `GET /v1/accounts/me` | 200 | 9 | `qa-b081c8ff-612c-43d0-be94-6adb677513bf` |
| 41 | `GET /v1/accounts/me` | 200 | 5 | `qa-a202cf03-6c04-4df6-8454-894b69619e28` |
| 42 | `GET /v1/accounts/me` | 200 | 3 | `qa-09468ace-df0c-4175-b563-c818dec6dcc4` |
| 43 | `GET /v1/accounts/me` | 200 | 10 | `qa-fb9aa7f7-3aea-4c3c-b894-cbc72997ad38` |
| 44 | `GET /v1/accounts/me` | 200 | 13 | `qa-8674f07d-d6ea-48d3-906a-a22ce352c03e` |
| 45 | `GET /v1/accounts/me` | 200 | 12 | `qa-fb2c93ca-19bd-4dc0-8ea3-d572249b4393` |
| 46 | `GET /v1/accounts/me` | 200 | 11 | `qa-9b717f0e-ad23-45a0-91a3-41f628c6823e` |
| 47 | `GET /v1/accounts/me` | 200 | 8 | `qa-cce25f6d-3fa8-4b7a-b264-5322f5e569cf` |
| 48 | `GET /v1/accounts/me` | 200 | 15 | `qa-6f33d2f5-78f0-4ba5-9067-93a193978444` |
| 49 | `GET /v1/accounts/me` | 200 | 15 | `qa-bed63aa7-ddb0-4106-b29c-93e7620912f3` |
| 50 | `GET /v1/accounts/me` | 200 | 12 | `qa-e4201489-f80e-41e4-a77b-5bbb83ac929d` |
| 51 | `GET /v1/accounts/me` | 200 | 10 | `qa-dc736ca3-f2d2-4b65-8b53-c24cda0ae0e5` |
| 52 | `GET /v1/accounts/me` | 200 | 9 | `qa-b8104f5f-d7bd-4bf8-8a64-f7966b9e24ba` |
| 53 | `GET /v1/accounts/me` | 200 | 10 | `qa-d0c07979-95ce-4466-8fa0-061f00a9ed53` |
| 54 | `GET /v1/accounts/me` | 200 | 23 | `qa-51b42673-0fc8-4e15-bdcc-e4f0ef9b43f7` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-accfce2d-1478-4d7a-a663-320b345b528a` |
| 56 | `GET /v1/accounts/me` | 200 | 13 | `qa-23108c54-f1e0-4310-a2cd-3fcc69f3e1b6` |
| 57 | `GET /v1/accounts/me` | 200 | 11 | `qa-b2b3ac0f-f5c4-4983-b3f1-46feaf77dedb` |
| 58 | `GET /v1/accounts/me` | 200 | 19 | `qa-ec5f84a9-557f-4d73-8a9b-b9f3620ff2c0` |
| 59 | `GET /v1/accounts/me` | 200 | 9 | `qa-ded181ac-9a6d-4628-98fc-bf2e775cc358` |
| 60 | `GET /v1/accounts/me` | 200 | 10 | `qa-ecaf65bf-fb0b-4961-a7c8-a7bac16c7d0e` |
| 61 | `GET /v1/accounts/me` | 200 | 12 | `qa-2ac5a44f-e974-4888-a3a0-26f9b3a5dc3f` |
| 62 | `GET /v1/accounts/me` | 200 | 10 | `qa-c3278eeb-93bd-472c-a11b-fcc45f801d66` |
| 63 | `GET /v1/accounts/me` | 200 | 17 | `qa-0eb6b711-d49b-4aa9-962c-63b110ec0e5b` |
| 64 | `GET /v1/accounts/me` | 429 | 10 | `qa-1d369940-fc46-48bb-abb6-75f27799c1e7` |
| 65 | `POST /v1/auth/token` | 429 | 4 | `qa-238b6200-8b4d-48fe-925c-3e17e5c11c9b` |
| 66 | `POST /v1/accounts` | 429 | 5 | `qa-82a80b13-87e8-4baf-a112-74e9b1a91041` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-c9f2d2ab-3c97-45df-900c-7a728e9e4636` |
| 68 | `PATCH /v1/accounts/me` | 429 | 4 | `qa-9d120bad-7260-4d48-a651-0d77cc0af27b` |
| 69 | `DELETE /v1/accounts/me` | 429 | 8 | `qa-67d73aa4-0d1d-4ffd-8bb5-dce809c54720` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 7 | `qa-5b457320-83c2-4793-a5a1-f53ac1a819ca` |
| 71 | `POST /v1/conversations` | 429 | 4 | `qa-6d4d63be-9c95-45d7-965a-625c780b0567` |
| 72 | `GET /v1/conversations` | 429 | 3 | `qa-04a07adb-544c-4244-84f2-9f6c6caf6962` |
| 73 | `GET /v1/conversations/{id}` | 429 | 3 | `qa-a628c515-e934-4f6c-8c54-706ba356765b` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-d3861648-2ffd-4abe-9286-da93096a9351` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-d73f9db7-41d4-464a-af8d-348045e776b1` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 5 | `qa-c1cf43d7-edf1-4170-8c71-0474cd153e03` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 3 | `qa-cf3fd75c-b8e5-4a90-9dca-49a9afd10714` |
| 78 | `GET /v1/credits/balance` | 429 | 4 | `qa-5ad38699-bce9-4d46-80b6-a7ceef406549` |
| 79 | `GET /v1/credits/ledger` | 429 | 4 | `qa-3dd95de1-31ff-48bf-90f3-87471020b550` |
| 80 | `POST /v1/credits/purchases` | 429 | 3 | `qa-927fcb0c-0446-4df2-918c-f45d2031c1e8` |
| 81 | `GET /v1/admin/stats` | 429 | 2 | `qa-f030eb96-c39c-452c-adc2-48c90078b4c4` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-f1cee8cc-98ae-4d8e-a918-8ec37b4a6845` |
| 83 | `GET /v1/accounts/me` | 429 | 4 | `qa-ef8c2b2b-1891-4805-81e9-a8f8c31525e9` |
| 84 | `GET /v1/accounts/me` | 429 | 5 | `qa-0b8d03a6-9a4a-44c2-9520-5cf836a88759` |
| 85 | `GET /v1/accounts/me` | 429 | 4 | `qa-b2f24c20-3c82-4ef8-aa09-f6f8385532fb` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-ef26a07b-0a61-4673-b7d3-7795ad76cd94` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-d95fd787-a3a2-4dbb-997f-b47ebbc134cc` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-8a70425d-936d-456a-8a9a-218f4cbbaa77` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-dc749de6-08e9-436e-8cb9-31e51a27da5b` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-2321f9b3-707b-48f3-bdc5-0e92dfcb4e28` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-ffc4def0-95e0-49d2-b143-5ec086036546` |
| 92 | `GET /v1/accounts/me` | 429 | 5 | `qa-b776e207-14c4-4ecd-a2eb-41fd053186ee` |
| 93 | `GET /v1/accounts/me` | 429 | 5 | `qa-4b088d4f-bdd5-4ec0-a5d1-80a985abbd7e` |
| 94 | `GET /v1/accounts/me` | 429 | 3 | `qa-838bfd18-53b5-44ab-9c17-25a48bfd12d5` |
| 95 | `GET /v1/accounts/me` | 429 | 3 | `qa-b2a2c2e3-ff5e-4737-be9c-5d9bb7ad863b` |
| 96 | `GET /v1/accounts/me` | 429 | 7 | `qa-bc93d7bd-db51-4b0c-bcb9-fe917902d754` |
| 97 | `GET /v1/accounts/me` | 200 | 4 | `qa-4a8eef68-8ec5-441e-9221-ed4838281c6d` |
| 98 | `POST /v1/auth/token` | 200 | 10 | `qa-bcdae2ce-57fe-4d50-8751-e2691ae07fdc` |
| 99 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-caa2879e-fdfa-47d6-bdb2-e32a62cf001a` |
| 100 | `POST /v1/auth/token` | 401 | 3 | `qa-7b77209c-c674-4adf-b726-e6da12a44073` |
| 101 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-9b7366d1-3cc5-4789-be38-26f90aafe75c` |
| 102 | `POST /v1/auth/token` | 401 | 6 | `qa-8d97b418-6369-4d76-99e7-6989b94aa39b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-71568043-9e93-4a1b-b117-af2383d4898a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71568043-9e93-4a1b-b117-af2383d4898a
Content-Type: application/json

--- request body ---
{"handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-71568043-9e93-4a1b-b117-af2383d4898a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 7
Location: /v1/accounts/qa-bcbaa3fe75a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-994c42dd-1fab-4f44-8c9a-8f4f87cdd666

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-994c42dd-1fab-4f44-8c9a-8f4f87cdd666
Content-Type: application/json

--- request body ---
{"handle":"qa-13b5d8ef3edd","displayName":"QA 13b5d8ef3edd","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-994c42dd-1fab-4f44-8c9a-8f4f87cdd666
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 7
Location: /v1/accounts/qa-13b5d8ef3edd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5deac9d2-4fb9-4c73-a619-47d277bcaa69","handle":"qa-13b5d8ef3edd","displayName":"QA 13b5d8ef3edd","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.836740322Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8e61155c-3022-4c07-ada5-4fcb85f161e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e61155c-3022-4c07-ada5-4fcb85f161e4
Content-Type: application/json

--- request body ---
{"handle":"qa-bcbaa3fe75a8","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e61155c-3022-4c07-ada5-4fcb85f161e4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd8e630f-413a-42af-9652-070f90b378f8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bed9db2c-7d21-40e8-9742-9767d239e899

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bed9db2c-7d21-40e8-9742-9767d239e899
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-13b5d8ef3edd","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-bed9db2c-7d21-40e8-9742-9767d239e899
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
Location: /v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5933f18e-34a1-4d7d-a916-665018448a14","subject":"Error contract","status":"open","region":"eu","participants":["qa-bcbaa3fe75a8","qa-13b5d8ef3edd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.943662994Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-a93fa0b3-4754-420e-95ed-f8e60fd6d082

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a93fa0b3-4754-420e-95ed-f8e60fd6d082
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a93fa0b3-4754-420e-95ed-f8e60fd6d082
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-91a08fab-1e86-40f0-8998-aeb98f3b4d21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91a08fab-1e86-40f0-8998-aeb98f3b4d21
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-91a08fab-1e86-40f0-8998-aeb98f3b4d21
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd97405e-82e7-438a-956f-101b5da60959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd97405e-82e7-438a-956f-101b5da60959
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd97405e-82e7-438a-956f-101b5da60959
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f3d690f-6c66-4940-be80-e01f50681182

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f3d690f-6c66-4940-be80-e01f50681182
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f3d690f-6c66-4940-be80-e01f50681182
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ba6a7bd-1087-40be-b792-546f15951b11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ba6a7bd-1087-40be-b792-546f15951b11
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ba6a7bd-1087-40be-b792-546f15951b11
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-8542d2fe-125e-405d-ab0b-f502e87f1396

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8542d2fe-125e-405d-ab0b-f502e87f1396
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8542d2fe-125e-405d-ab0b-f502e87f1396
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca501e63-56f0-4c94-ab61-45b24661b570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca501e63-56f0-4c94-ab61-45b24661b570
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca501e63-56f0-4c94-ab61-45b24661b570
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-761d3b43-76d1-4875-9855-f2d428339396

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-761d3b43-76d1-4875-9855-f2d428339396
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-761d3b43-76d1-4875-9855-f2d428339396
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-08326f9b-e3a9-443e-9101-e277bde710c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08326f9b-e3a9-443e-9101-e277bde710c7
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-08326f9b-e3a9-443e-9101-e277bde710c7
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-7beae330-2e5f-48bd-87dc-3e6babd1ee10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7beae330-2e5f-48bd-87dc-3e6babd1ee10
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7beae330-2e5f-48bd-87dc-3e6babd1ee10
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-60fe27c7-ff4b-43c2-8b25-28cc129c961d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60fe27c7-ff4b-43c2-8b25-28cc129c961d
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-60fe27c7-ff4b-43c2-8b25-28cc129c961d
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-3484718b-122f-4710-a9a8-8f63511d3041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3484718b-122f-4710-a9a8-8f63511d3041
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3484718b-122f-4710-a9a8-8f63511d3041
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-8feade74-5af6-45ef-86d6-d1da114ee361

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8feade74-5af6-45ef-86d6-d1da114ee361
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8feade74-5af6-45ef-86d6-d1da114ee361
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5df295b-315e-40af-b68a-10ca79439640

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5df295b-315e-40af-b68a-10ca79439640
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5df295b-315e-40af-b68a-10ca79439640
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-1981faf7-393f-44e2-9a39-d78672b375c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1981faf7-393f-44e2-9a39-d78672b375c1
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1981faf7-393f-44e2-9a39-d78672b375c1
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-688d8f34-7c20-4d42-8549-5e76c5e60d17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-688d8f34-7c20-4d42-8549-5e76c5e60d17
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-688d8f34-7c20-4d42-8549-5e76c5e60d17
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-87f7a6cc-7e45-426c-9358-d161b29d39e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87f7a6cc-7e45-426c-9358-d161b29d39e0
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-87f7a6cc-7e45-426c-9358-d161b29d39e0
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-286714d8-f753-4471-a6f6-7b53131f6424

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-286714d8-f753-4471-a6f6-7b53131f6424
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-286714d8-f753-4471-a6f6-7b53131f6424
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-135e4ceb-b352-4d9a-a99f-51081a9c6e09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-135e4ceb-b352-4d9a-a99f-51081a9c6e09
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-135e4ceb-b352-4d9a-a99f-51081a9c6e09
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-c2b33961-9892-424a-90aa-71c95a09c705

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2b33961-9892-424a-90aa-71c95a09c705
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2b33961-9892-424a-90aa-71c95a09c705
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-429657a1-8a58-46d7-953e-6186538f1d2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-429657a1-8a58-46d7-953e-6186538f1d2e
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-429657a1-8a58-46d7-953e-6186538f1d2e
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f1d8238-2ff2-4a51-8e17-07cf0eec358b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f1d8238-2ff2-4a51-8e17-07cf0eec358b
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f1d8238-2ff2-4a51-8e17-07cf0eec358b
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-97918012-3a4a-40a5-a6fe-3c16b44fa415

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97918012-3a4a-40a5-a6fe-3c16b44fa415
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-97918012-3a4a-40a5-a6fe-3c16b44fa415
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-d15ae429-d08b-4cb6-bcc4-efcee2b6b852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d15ae429-d08b-4cb6-bcc4-efcee2b6b852
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d15ae429-d08b-4cb6-bcc4-efcee2b6b852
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-a208e5f3-876f-4f1a-a7b9-882adb086ea8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a208e5f3-876f-4f1a-a7b9-882adb086ea8
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a208e5f3-876f-4f1a-a7b9-882adb086ea8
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9382501-eea4-4b6e-86e8-af6ce0089e7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9382501-eea4-4b6e-86e8-af6ce0089e7f
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9382501-eea4-4b6e-86e8-af6ce0089e7f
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-716bcfcb-1a7f-4d24-9234-494f36ae8c3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-716bcfcb-1a7f-4d24-9234-494f36ae8c3a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-716bcfcb-1a7f-4d24-9234-494f36ae8c3a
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-ebc5ec5a-a18d-4b0c-88cd-b5704921cdfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebc5ec5a-a18d-4b0c-88cd-b5704921cdfa
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebc5ec5a-a18d-4b0c-88cd-b5704921cdfa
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-d51191ea-018c-446c-ae2f-ccfa457c60d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d51191ea-018c-446c-ae2f-ccfa457c60d2
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d51191ea-018c-446c-ae2f-ccfa457c60d2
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-1799b10b-00a0-4b4e-a1b5-782f7a7f8959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1799b10b-00a0-4b4e-a1b5-782f7a7f8959
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1799b10b-00a0-4b4e-a1b5-782f7a7f8959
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a8d6d68-eea9-4f0a-ab4f-d4c511ec55de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a8d6d68-eea9-4f0a-ab4f-d4c511ec55de
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a8d6d68-eea9-4f0a-ab4f-d4c511ec55de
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-287ad94b-1a74-4aef-b81c-049729fd6a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-287ad94b-1a74-4aef-b81c-049729fd6a2f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-287ad94b-1a74-4aef-b81c-049729fd6a2f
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-33615b1f-bcbd-4d77-9832-aacfcf803fe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33615b1f-bcbd-4d77-9832-aacfcf803fe2
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-33615b1f-bcbd-4d77-9832-aacfcf803fe2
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-a08304ea-d5fc-4147-88e4-135637472237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a08304ea-d5fc-4147-88e4-135637472237
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a08304ea-d5fc-4147-88e4-135637472237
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-8701c782-c36a-461d-bf66-6f57ef7c548b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8701c782-c36a-461d-bf66-6f57ef7c548b
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8701c782-c36a-461d-bf66-6f57ef7c548b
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-b081c8ff-612c-43d0-be94-6adb677513bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b081c8ff-612c-43d0-be94-6adb677513bf
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b081c8ff-612c-43d0-be94-6adb677513bf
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-a202cf03-6c04-4df6-8454-894b69619e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a202cf03-6c04-4df6-8454-894b69619e28
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a202cf03-6c04-4df6-8454-894b69619e28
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-09468ace-df0c-4175-b563-c818dec6dcc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09468ace-df0c-4175-b563-c818dec6dcc4
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-09468ace-df0c-4175-b563-c818dec6dcc4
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb9aa7f7-3aea-4c3c-b894-cbc72997ad38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb9aa7f7-3aea-4c3c-b894-cbc72997ad38
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb9aa7f7-3aea-4c3c-b894-cbc72997ad38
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-8674f07d-d6ea-48d3-906a-a22ce352c03e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8674f07d-d6ea-48d3-906a-a22ce352c03e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8674f07d-d6ea-48d3-906a-a22ce352c03e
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb2c93ca-19bd-4dc0-8ea3-d572249b4393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb2c93ca-19bd-4dc0-8ea3-d572249b4393
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb2c93ca-19bd-4dc0-8ea3-d572249b4393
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b717f0e-ad23-45a0-91a3-41f628c6823e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b717f0e-ad23-45a0-91a3-41f628c6823e
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b717f0e-ad23-45a0-91a3-41f628c6823e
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-cce25f6d-3fa8-4b7a-b264-5322f5e569cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cce25f6d-3fa8-4b7a-b264-5322f5e569cf
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-cce25f6d-3fa8-4b7a-b264-5322f5e569cf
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f33d2f5-78f0-4ba5-9067-93a193978444

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f33d2f5-78f0-4ba5-9067-93a193978444
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f33d2f5-78f0-4ba5-9067-93a193978444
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-bed63aa7-ddb0-4106-b29c-93e7620912f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bed63aa7-ddb0-4106-b29c-93e7620912f3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bed63aa7-ddb0-4106-b29c-93e7620912f3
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4201489-f80e-41e4-a77b-5bbb83ac929d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4201489-f80e-41e4-a77b-5bbb83ac929d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4201489-f80e-41e4-a77b-5bbb83ac929d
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc736ca3-f2d2-4b65-8b53-c24cda0ae0e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc736ca3-f2d2-4b65-8b53-c24cda0ae0e5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc736ca3-f2d2-4b65-8b53-c24cda0ae0e5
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-b8104f5f-d7bd-4bf8-8a64-f7966b9e24ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8104f5f-d7bd-4bf8-8a64-f7966b9e24ba
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8104f5f-d7bd-4bf8-8a64-f7966b9e24ba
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0c07979-95ce-4466-8fa0-061f00a9ed53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0c07979-95ce-4466-8fa0-061f00a9ed53
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0c07979-95ce-4466-8fa0-061f00a9ed53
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-51b42673-0fc8-4e15-bdcc-e4f0ef9b43f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51b42673-0fc8-4e15-bdcc-e4f0ef9b43f7
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-51b42673-0fc8-4e15-bdcc-e4f0ef9b43f7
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-accfce2d-1478-4d7a-a663-320b345b528a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-accfce2d-1478-4d7a-a663-320b345b528a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-accfce2d-1478-4d7a-a663-320b345b528a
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-23108c54-f1e0-4310-a2cd-3fcc69f3e1b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23108c54-f1e0-4310-a2cd-3fcc69f3e1b6
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-23108c54-f1e0-4310-a2cd-3fcc69f3e1b6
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2b3ac0f-f5c4-4983-b3f1-46feaf77dedb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2b3ac0f-f5c4-4983-b3f1-46feaf77dedb
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2b3ac0f-f5c4-4983-b3f1-46feaf77dedb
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec5f84a9-557f-4d73-8a9b-b9f3620ff2c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec5f84a9-557f-4d73-8a9b-b9f3620ff2c0
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec5f84a9-557f-4d73-8a9b-b9f3620ff2c0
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-ded181ac-9a6d-4628-98fc-bf2e775cc358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ded181ac-9a6d-4628-98fc-bf2e775cc358
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ded181ac-9a6d-4628-98fc-bf2e775cc358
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-ecaf65bf-fb0b-4961-a7c8-a7bac16c7d0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecaf65bf-fb0b-4961-a7c8-a7bac16c7d0e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecaf65bf-fb0b-4961-a7c8-a7bac16c7d0e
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ac5a44f-e974-4888-a3a0-26f9b3a5dc3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ac5a44f-e974-4888-a3a0-26f9b3a5dc3f
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ac5a44f-e974-4888-a3a0-26f9b3a5dc3f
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3278eeb-93bd-472c-a11b-fcc45f801d66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3278eeb-93bd-472c-a11b-fcc45f801d66
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3278eeb-93bd-472c-a11b-fcc45f801d66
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-0eb6b711-d49b-4aa9-962c-63b110ec0e5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eb6b711-d49b-4aa9-962c-63b110ec0e5b
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0eb6b711-d49b-4aa9-962c-63b110ec0e5b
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d369940-fc46-48bb-abb6-75f27799c1e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d369940-fc46-48bb-abb6-75f27799c1e7
Content-Type: application/json

--- response: 429 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d369940-fc46-48bb-abb6-75f27799c1e7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1d369940-fc46-48bb-abb6-75f27799c1e7"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-238b6200-8b4d-48fe-925c-3e17e5c11c9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-238b6200-8b4d-48fe-925c-3e17e5c11c9b
Content-Type: application/json

--- request body ---
{"handle":"qa-bcbaa3fe75a8","password":"****"}

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-238b6200-8b4d-48fe-925c-3e17e5c11c9b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-238b6200-8b4d-48fe-925c-3e17e5c11c9b"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-82a80b13-87e8-4baf-a112-74e9b1a91041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82a80b13-87e8-4baf-a112-74e9b1a91041
Content-Type: application/json

--- request body ---
{"handle":"qa-836cd9b7ef1f","displayName":"QA 836cd9b7ef1f","password":"****","region":"eu"}

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82a80b13-87e8-4baf-a112-74e9b1a91041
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-82a80b13-87e8-4baf-a112-74e9b1a91041"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9f2d2ab-3c97-45df-900c-7a728e9e4636

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9f2d2ab-3c97-45df-900c-7a728e9e4636
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9f2d2ab-3c97-45df-900c-7a728e9e4636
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c9f2d2ab-3c97-45df-900c-7a728e9e4636"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-9d120bad-7260-4d48-a651-0d77cc0af27b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d120bad-7260-4d48-a651-0d77cc0af27b
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d120bad-7260-4d48-a651-0d77cc0af27b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9d120bad-7260-4d48-a651-0d77cc0af27b"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67d73aa4-0d1d-4ffd-8bb5-dce809c54720

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67d73aa4-0d1d-4ffd-8bb5-dce809c54720
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67d73aa4-0d1d-4ffd-8bb5-dce809c54720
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-67d73aa4-0d1d-4ffd-8bb5-dce809c54720"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-bcbaa3fe75a8
correlation: qa-5b457320-83c2-4793-a5a1-f53ac1a819ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b457320-83c2-4793-a5a1-f53ac1a819ca
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b457320-83c2-4793-a5a1-f53ac1a819ca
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-bcbaa3fe75a8","correlationId":"qa-5b457320-83c2-4793-a5a1-f53ac1a819ca"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-6d4d63be-9c95-45d7-965a-625c780b0567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d4d63be-9c95-45d7-965a-625c780b0567
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bcbaa3fe75a8","subject":"Probe","message":"Hi"}

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d4d63be-9c95-45d7-965a-625c780b0567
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-6d4d63be-9c95-45d7-965a-625c780b0567"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-04a07adb-544c-4244-84f2-9f6c6caf6962

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04a07adb-544c-4244-84f2-9f6c6caf6962
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04a07adb-544c-4244-84f2-9f6c6caf6962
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-04a07adb-544c-4244-84f2-9f6c6caf6962"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14
correlation: qa-a628c515-e934-4f6c-8c54-706ba356765b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a628c515-e934-4f6c-8c54-706ba356765b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a628c515-e934-4f6c-8c54-706ba356765b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14","correlationId":"qa-a628c515-e934-4f6c-8c54-706ba356765b"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14/messages
correlation: qa-d3861648-2ffd-4abe-9286-da93096a9351

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3861648-2ffd-4abe-9286-da93096a9351
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3861648-2ffd-4abe-9286-da93096a9351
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14/messages","correlationId":"qa-d3861648-2ffd-4abe-9286-da93096a9351"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14/messages
correlation: qa-d73f9db7-41d4-464a-af8d-348045e776b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d73f9db7-41d4-464a-af8d-348045e776b1
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d73f9db7-41d4-464a-af8d-348045e776b1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14/messages","correlationId":"qa-d73f9db7-41d4-464a-af8d-348045e776b1"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14/read
correlation: qa-c1cf43d7-edf1-4170-8c71-0474cd153e03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1cf43d7-edf1-4170-8c71-0474cd153e03
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1cf43d7-edf1-4170-8c71-0474cd153e03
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
Content-Length: 289

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14/read","correlationId":"qa-c1cf43d7-edf1-4170-8c71-0474cd153e03"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14/close
correlation: qa-cf3fd75c-b8e5-4a90-9dca-49a9afd10714

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf3fd75c-b8e5-4a90-9dca-49a9afd10714
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf3fd75c-b8e5-4a90-9dca-49a9afd10714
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/conversations/cnv_5933f18e-34a1-4d7d-a916-665018448a14/close","correlationId":"qa-cf3fd75c-b8e5-4a90-9dca-49a9afd10714"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-5ad38699-bce9-4d46-80b6-a7ceef406549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad38699-bce9-4d46-80b6-a7ceef406549
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ad38699-bce9-4d46-80b6-a7ceef406549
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/balance","correlationId":"qa-5ad38699-bce9-4d46-80b6-a7ceef406549"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3dd95de1-31ff-48bf-90f3-87471020b550

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dd95de1-31ff-48bf-90f3-87471020b550
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3dd95de1-31ff-48bf-90f3-87471020b550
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-3dd95de1-31ff-48bf-90f3-87471020b550"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-927fcb0c-0446-4df2-918c-f45d2031c1e8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-de933d9283d749d89975dc3d3b2bd364
X-Correlation-Id: qa-927fcb0c-0446-4df2-918c-f45d2031c1e8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-927fcb0c-0446-4df2-918c-f45d2031c1e8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-927fcb0c-0446-4df2-918c-f45d2031c1e8"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-f030eb96-c39c-452c-adc2-48c90078b4c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f030eb96-c39c-452c-adc2-48c90078b4c4
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f030eb96-c39c-452c-adc2-48c90078b4c4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/admin/stats","correlationId":"qa-f030eb96-c39c-452c-adc2-48c90078b4c4"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1cee8cc-98ae-4d8e-a918-8ec37b4a6845

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1cee8cc-98ae-4d8e-a918-8ec37b4a6845
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1cee8cc-98ae-4d8e-a918-8ec37b4a6845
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f1cee8cc-98ae-4d8e-a918-8ec37b4a6845"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef8c2b2b-1891-4805-81e9-a8f8c31525e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef8c2b2b-1891-4805-81e9-a8f8c31525e9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef8c2b2b-1891-4805-81e9-a8f8c31525e9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ef8c2b2b-1891-4805-81e9-a8f8c31525e9"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b8d03a6-9a4a-44c2-9520-5cf836a88759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b8d03a6-9a4a-44c2-9520-5cf836a88759
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b8d03a6-9a4a-44c2-9520-5cf836a88759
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0b8d03a6-9a4a-44c2-9520-5cf836a88759"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2f24c20-3c82-4ef8-aa09-f6f8385532fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2f24c20-3c82-4ef8-aa09-f6f8385532fb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2f24c20-3c82-4ef8-aa09-f6f8385532fb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b2f24c20-3c82-4ef8-aa09-f6f8385532fb"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef26a07b-0a61-4673-b7d3-7795ad76cd94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef26a07b-0a61-4673-b7d3-7795ad76cd94
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef26a07b-0a61-4673-b7d3-7795ad76cd94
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ef26a07b-0a61-4673-b7d3-7795ad76cd94"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-d95fd787-a3a2-4dbb-997f-b47ebbc134cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d95fd787-a3a2-4dbb-997f-b47ebbc134cc
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d95fd787-a3a2-4dbb-997f-b47ebbc134cc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d95fd787-a3a2-4dbb-997f-b47ebbc134cc"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a70425d-936d-456a-8a9a-218f4cbbaa77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a70425d-936d-456a-8a9a-218f4cbbaa77
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a70425d-936d-456a-8a9a-218f4cbbaa77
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8a70425d-936d-456a-8a9a-218f4cbbaa77"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc749de6-08e9-436e-8cb9-31e51a27da5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc749de6-08e9-436e-8cb9-31e51a27da5b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc749de6-08e9-436e-8cb9-31e51a27da5b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dc749de6-08e9-436e-8cb9-31e51a27da5b"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-2321f9b3-707b-48f3-bdc5-0e92dfcb4e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2321f9b3-707b-48f3-bdc5-0e92dfcb4e28
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2321f9b3-707b-48f3-bdc5-0e92dfcb4e28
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2321f9b3-707b-48f3-bdc5-0e92dfcb4e28"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-ffc4def0-95e0-49d2-b143-5ec086036546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffc4def0-95e0-49d2-b143-5ec086036546
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ffc4def0-95e0-49d2-b143-5ec086036546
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ffc4def0-95e0-49d2-b143-5ec086036546"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-b776e207-14c4-4ecd-a2eb-41fd053186ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b776e207-14c4-4ecd-a2eb-41fd053186ee
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b776e207-14c4-4ecd-a2eb-41fd053186ee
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b776e207-14c4-4ecd-a2eb-41fd053186ee"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b088d4f-bdd5-4ec0-a5d1-80a985abbd7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b088d4f-bdd5-4ec0-a5d1-80a985abbd7e
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b088d4f-bdd5-4ec0-a5d1-80a985abbd7e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4b088d4f-bdd5-4ec0-a5d1-80a985abbd7e"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-838bfd18-53b5-44ab-9c17-25a48bfd12d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-838bfd18-53b5-44ab-9c17-25a48bfd12d5
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-838bfd18-53b5-44ab-9c17-25a48bfd12d5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-838bfd18-53b5-44ab-9c17-25a48bfd12d5"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2a2c2e3-ff5e-4737-be9c-5d9bb7ad863b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2a2c2e3-ff5e-4737-be9c-5d9bb7ad863b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2a2c2e3-ff5e-4737-be9c-5d9bb7ad863b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b2a2c2e3-ff5e-4737-be9c-5d9bb7ad863b"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc93d7bd-db51-4b0c-bcb9-fe917902d754

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc93d7bd-db51-4b0c-bcb9-fe917902d754
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc93d7bd-db51-4b0c-bcb9-fe917902d754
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bc93d7bd-db51-4b0c-bcb9-fe917902d754"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a8eef68-8ec5-441e-9221-ed4838281c6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a8eef68-8ec5-441e-9221-ed4838281c6d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a8eef68-8ec5-441e-9221-ed4838281c6d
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

{"id":"acc_dd8e630f-413a-42af-9652-070f90b378f8","handle":"qa-bcbaa3fe75a8","displayName":"QA bcbaa3fe75a8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.794867705Z"}
```

## 98. POST /v1/auth/token

```text
#98 POST http://localhost:7070/v1/auth/token
correlation: qa-bcdae2ce-57fe-4d50-8751-e2691ae07fdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcdae2ce-57fe-4d50-8751-e2691ae07fdc
Content-Type: application/json

--- request body ---
{"handle":"qa-13b5d8ef3edd","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcdae2ce-57fe-4d50-8751-e2691ae07fdc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5deac9d2-4fb9-4c73-a619-47d277bcaa69"}
```

## 99. DELETE /v1/accounts/me

```text
#99 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-caa2879e-fdfa-47d6-bdb2-e32a62cf001a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caa2879e-fdfa-47d6-bdb2-e32a62cf001a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-caa2879e-fdfa-47d6-bdb2-e32a62cf001a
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
correlation: qa-7b77209c-c674-4adf-b726-e6da12a44073

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b77209c-c674-4adf-b726-e6da12a44073
Content-Type: application/json

--- request body ---
{"handle":"qa-13b5d8ef3edd","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b77209c-c674-4adf-b726-e6da12a44073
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7b77209c-c674-4adf-b726-e6da12a44073"}
```

## 101. DELETE /v1/accounts/me

```text
#101 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b7366d1-3cc5-4789-be38-26f90aafe75c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b7366d1-3cc5-4789-be38-26f90aafe75c
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Thu, 10 Dec 2026 16:58:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b7366d1-3cc5-4789-be38-26f90aafe75c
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
correlation: qa-8d97b418-6369-4d76-99e7-6989b94aa39b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d97b418-6369-4d76-99e7-6989b94aa39b
Content-Type: application/json

--- request body ---
{"handle":"qa-bcbaa3fe75a8","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d97b418-6369-4d76-99e7-6989b94aa39b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d97b418-6369-4d76-99e7-6989b94aa39b"}
```
