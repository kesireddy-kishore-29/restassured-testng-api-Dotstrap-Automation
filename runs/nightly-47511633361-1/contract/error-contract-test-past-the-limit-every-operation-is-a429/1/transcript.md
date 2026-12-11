# Transcript: Past its rate limit, a token gets a 429 problem from every operation

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#pastTheLimitEveryOperationIsA429` |
| Features | FEAT-RATE-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 103 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-2a2569ee-8dc1-4cb5-a36e-81aff1e20166` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-8981eb72-f80d-4444-a167-f2b1154148c7` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-2c8c95f1-c2dc-4859-bfae-4840db6311b3` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-0e7d0b7c-6f77-438e-954d-b2f873d90945` |
| 5 | `GET /v1/accounts/me` | 200 | 10 | `qa-037022c5-f4dd-4f1b-883c-456ddecd469a` |
| 6 | `GET /v1/accounts/me` | 200 | 15 | `qa-0e7fc003-65e2-41f8-9813-5d9b61ae40ff` |
| 7 | `GET /v1/accounts/me` | 200 | 32 | `qa-c7f5ff77-4174-43eb-a11a-b76fcf3db057` |
| 8 | `GET /v1/accounts/me` | 200 | 17 | `qa-ea4cb12c-24b1-4cd2-9dfd-82cb1e2169fc` |
| 9 | `GET /v1/accounts/me` | 200 | 20 | `qa-e2a3f13c-842d-4a49-9067-a10a7d1c1eb4` |
| 10 | `GET /v1/accounts/me` | 200 | 14 | `qa-7ec7704a-8f2b-4555-81e9-d7c5064ef6d7` |
| 11 | `GET /v1/accounts/me` | 200 | 19 | `qa-08315432-a0f1-4c3a-b67e-029cc9906f56` |
| 12 | `GET /v1/accounts/me` | 200 | 13 | `qa-d91cabc6-79da-4973-b8b9-a6806f158e87` |
| 13 | `GET /v1/accounts/me` | 200 | 13 | `qa-626f3f78-9625-499b-b7af-aa08e60261f0` |
| 14 | `GET /v1/accounts/me` | 200 | 24 | `qa-0fb23738-a611-4214-b773-0623d2f6b5cd` |
| 15 | `GET /v1/accounts/me` | 200 | 23 | `qa-9cfb7a70-01f6-4a20-ab30-d5e49bf1b739` |
| 16 | `GET /v1/accounts/me` | 200 | 21 | `qa-23e6ab6d-0314-4348-b12a-8bad2ac57f16` |
| 17 | `GET /v1/accounts/me` | 200 | 12 | `qa-313b07b5-ae94-4d3a-a795-a75a5a40fc66` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-f39ffeeb-3aa8-4bae-89e8-76896aff0602` |
| 19 | `GET /v1/accounts/me` | 200 | 11 | `qa-85c619b7-0d74-4977-b800-a5946c14e994` |
| 20 | `GET /v1/accounts/me` | 200 | 8 | `qa-c56ae55f-84e7-4254-a0a0-faf1c56e5aba` |
| 21 | `GET /v1/accounts/me` | 200 | 15 | `qa-3da5486e-f9be-477c-b7e0-1e2ed1506362` |
| 22 | `GET /v1/accounts/me` | 200 | 27 | `qa-ce8f3001-7421-466a-9b65-5e1d9c1a6dbb` |
| 23 | `GET /v1/accounts/me` | 200 | 23 | `qa-4dc645f7-4af3-49b2-9ae2-93adc03650c4` |
| 24 | `GET /v1/accounts/me` | 200 | 18 | `qa-019b9bf7-ae68-465c-b310-faf8a4dd1602` |
| 25 | `GET /v1/accounts/me` | 200 | 53 | `qa-c62a0a95-8a0d-4a2d-b390-dad01080a9a4` |
| 26 | `GET /v1/accounts/me` | 200 | 28 | `qa-aa57383a-6d4d-4fa8-b4ff-02971ab038cd` |
| 27 | `GET /v1/accounts/me` | 200 | 26 | `qa-e4846cfc-0a7f-49d1-a302-6b794cea9b15` |
| 28 | `GET /v1/accounts/me` | 200 | 12 | `qa-dea77ef3-aa73-495c-b581-4d8378209153` |
| 29 | `GET /v1/accounts/me` | 200 | 6 | `qa-505e40cc-f091-40c8-b138-af066164a97a` |
| 30 | `GET /v1/accounts/me` | 200 | 21 | `qa-2e24302c-62cd-4c97-8d57-495faea8f33d` |
| 31 | `GET /v1/accounts/me` | 200 | 11 | `qa-f7019c2e-2795-4219-976e-4e5d342ab89d` |
| 32 | `GET /v1/accounts/me` | 200 | 8 | `qa-42757798-cc09-40f9-9f7b-9a78e8e1e7aa` |
| 33 | `GET /v1/accounts/me` | 200 | 5 | `qa-8454013e-ba33-4985-8aa5-7267dc7654cd` |
| 34 | `GET /v1/accounts/me` | 200 | 9 | `qa-1896fc3d-441b-4dcf-a5e4-a3fbdfb7f718` |
| 35 | `GET /v1/accounts/me` | 200 | 23 | `qa-2a9cc4b7-1294-40d8-be75-7cc0712cb594` |
| 36 | `GET /v1/accounts/me` | 200 | 14 | `qa-eff528db-0d92-438e-8cf4-b41ea964fd43` |
| 37 | `GET /v1/accounts/me` | 200 | 3 | `qa-71567f7b-7b29-468b-b4fb-c458ef240288` |
| 38 | `GET /v1/accounts/me` | 200 | 16 | `qa-fbcc42f9-ec7e-4b62-b39b-e787a408c775` |
| 39 | `GET /v1/accounts/me` | 200 | 13 | `qa-3e764877-e279-4858-9b8c-22234d1159ed` |
| 40 | `GET /v1/accounts/me` | 200 | 14 | `qa-814b5cf8-21c8-42be-8f71-ed34bcc65b2f` |
| 41 | `GET /v1/accounts/me` | 200 | 8 | `qa-e23161fd-096e-4304-9136-f28c8d5abd1d` |
| 42 | `GET /v1/accounts/me` | 200 | 6 | `qa-bf1c0429-7ec4-478d-a42b-846124015774` |
| 43 | `GET /v1/accounts/me` | 200 | 19 | `qa-aafdb542-9c1a-4788-bdc3-17f2033f8122` |
| 44 | `GET /v1/accounts/me` | 200 | 18 | `qa-24a668bf-e6dc-48fc-813d-99d2aa8dcea3` |
| 45 | `GET /v1/accounts/me` | 200 | 17 | `qa-8da8ea41-5b8a-4cbe-9279-befcfd9e885d` |
| 46 | `GET /v1/accounts/me` | 200 | 9 | `qa-d2be574b-4b66-40f6-81bb-351c609d3640` |
| 47 | `GET /v1/accounts/me` | 200 | 35 | `qa-0b547c7f-7e97-4c4e-8247-34995b0fe5d7` |
| 48 | `GET /v1/accounts/me` | 200 | 12 | `qa-8715b8dd-0e9c-41fc-bc95-9276f8acb51b` |
| 49 | `GET /v1/accounts/me` | 200 | 19 | `qa-141deef6-4d7c-42b7-a7b2-4a09bae3fb49` |
| 50 | `GET /v1/accounts/me` | 200 | 6 | `qa-02b26a4b-6a2d-4bbc-9993-40ac1a0d9f84` |
| 51 | `GET /v1/accounts/me` | 200 | 17 | `qa-e57504b6-1b46-4c92-9557-55852a6d76ce` |
| 52 | `GET /v1/accounts/me` | 200 | 12 | `qa-92f8238b-3fcf-4010-a7a0-807e6d237be3` |
| 53 | `GET /v1/accounts/me` | 200 | 15 | `qa-37ff45ed-9834-448e-af81-38230124b89d` |
| 54 | `GET /v1/accounts/me` | 200 | 24 | `qa-df49879f-7132-4124-ab54-9690c88e4ef7` |
| 55 | `GET /v1/accounts/me` | 200 | 18 | `qa-51edc6ac-ec67-4279-8951-df06e61c0721` |
| 56 | `GET /v1/accounts/me` | 200 | 11 | `qa-030b2397-ff33-4942-b868-5654e82cadbf` |
| 57 | `GET /v1/accounts/me` | 200 | 15 | `qa-c39b2459-ee27-4117-8cee-7bc264c4c472` |
| 58 | `GET /v1/accounts/me` | 200 | 8 | `qa-22b276b6-a56c-42c8-b13b-ca1e6c61a91e` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-4fd09685-f575-4822-b7a6-40d871ae0980` |
| 60 | `GET /v1/accounts/me` | 200 | 6 | `qa-06d04172-e232-4fe4-9d4b-8a09732ae28d` |
| 61 | `GET /v1/accounts/me` | 200 | 3 | `qa-e97b643c-33a0-4f98-975c-0f6e2f354025` |
| 62 | `GET /v1/accounts/me` | 200 | 8 | `qa-221973ef-13d2-4de1-90ed-b3fae728aa89` |
| 63 | `GET /v1/accounts/me` | 200 | 5 | `qa-62680d5d-dcba-453c-89f9-a48673d53be1` |
| 64 | `GET /v1/accounts/me` | 429 | 4 | `qa-a18ed631-08e3-4420-ad0e-e09bfcce3820` |
| 65 | `POST /v1/auth/token` | 429 | 5 | `qa-906386c2-7a96-4198-92e4-b1ffc472a04e` |
| 66 | `POST /v1/accounts` | 429 | 3 | `qa-abaca240-97ab-4add-9f03-b6765f516eb3` |
| 67 | `GET /v1/accounts/me` | 429 | 3 | `qa-6bb168ac-875f-4b5d-8122-4687c59551d6` |
| 68 | `PATCH /v1/accounts/me` | 429 | 3 | `qa-5697491a-75ed-4bff-85df-432fe08a63e8` |
| 69 | `DELETE /v1/accounts/me` | 429 | 6 | `qa-bd8b5e98-8ead-429f-a1cb-a9c2438fed12` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 4 | `qa-90884807-e644-41ad-95ce-85dfe75ed810` |
| 71 | `POST /v1/conversations` | 429 | 7 | `qa-0fa1f1ed-a34e-4280-80dc-a99aa4e9b28e` |
| 72 | `GET /v1/conversations` | 429 | 6 | `qa-6c767862-ba5c-40f2-98c7-fb9d2d6a93c0` |
| 73 | `GET /v1/conversations/{id}` | 429 | 4 | `qa-5a4d258b-e5eb-44d8-bc6f-762cbd5a34d6` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 4 | `qa-76175ffe-433c-416f-9bf1-439cecfa7344` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-642f5813-b97b-46a0-b352-ae4f23c1d5c0` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 3 | `qa-b6d2f612-175b-4f73-aeab-d9b5201562d1` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 4 | `qa-8368e50a-06f5-42e2-b9c4-ab3122dd8ffc` |
| 78 | `GET /v1/credits/balance` | 429 | 3 | `qa-a87473a8-a573-4fbe-a98a-6c98dfd15635` |
| 79 | `GET /v1/credits/ledger` | 429 | 3 | `qa-4be5e6bb-0b5a-4adb-8486-2b7b413524ed` |
| 80 | `POST /v1/credits/purchases` | 429 | 7 | `qa-e5501624-e961-4936-a683-7f394e54cd22` |
| 81 | `GET /v1/admin/stats` | 429 | 5 | `qa-f9d75642-d6a9-437b-825f-b4919fff2a1c` |
| 82 | `GET /v1/accounts/me` | 429 | 3 | `qa-477d2108-9bb3-49ee-a2fb-dcd3f56ce2cb` |
| 83 | `GET /v1/accounts/me` | 429 | 3 | `qa-ade3a98c-cf98-4e4c-837a-f2a13ed82a70` |
| 84 | `GET /v1/accounts/me` | 429 | 3 | `qa-a9c4abff-9f33-42d1-8c78-7395046c3df0` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-0c467a9b-b919-49ec-8dad-bde5ff1698fb` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-85fdfc7e-f0fe-4f85-b140-1e1d5f0ade85` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-beebbe30-4726-4716-ab76-776801f65796` |
| 88 | `GET /v1/accounts/me` | 429 | 3 | `qa-09633ad6-e143-47b5-9ec8-109559dc5081` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-e060f4e1-cb48-4db6-b594-53afc26cda98` |
| 90 | `GET /v1/accounts/me` | 429 | 3 | `qa-619b9625-9607-47e3-ad11-1689265f77c2` |
| 91 | `GET /v1/accounts/me` | 429 | 4 | `qa-34b04190-ee06-4ff7-a90d-8781a52381cd` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-d916fdf7-7bad-4565-a8a4-ab06a3ad759e` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-ef56ee6f-c597-4f95-b0fc-6dc0aab89577` |
| 94 | `GET /v1/accounts/me` | 429 | 3 | `qa-c775a1df-0794-47c0-88a5-cc649e94dcb7` |
| 95 | `GET /v1/accounts/me` | 429 | 3 | `qa-8c781d76-208b-4c0b-8089-d7ef8a9ac3ad` |
| 96 | `GET /v1/accounts/me` | 429 | 5 | `qa-f59a961d-59a1-4514-9ae3-2b11e561ef1d` |
| 97 | `GET /v1/accounts/me` | 429 | 5 | `qa-89fb67f0-de45-4598-83d7-55afe8f91489` |
| 98 | `GET /v1/accounts/me` | 200 | 5 | `qa-a9cfe99c-705e-4ab1-b528-13e408f19b0d` |
| 99 | `POST /v1/auth/token` | 200 | 10 | `qa-d2ff6a09-30f8-45f2-a24b-d62f95afada1` |
| 100 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-99606443-32d6-4ae0-a55b-3f7d3027efd9` |
| 101 | `POST /v1/auth/token` | 401 | 9 | `qa-b3ab898e-f5bf-44f0-b7ad-c8e58d6f6985` |
| 102 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-b82049ad-4d89-41e7-bce3-19c852bc988d` |
| 103 | `POST /v1/auth/token` | 401 | 4 | `qa-d388b87c-b4c6-4595-8856-52090b0b574c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2a2569ee-8dc1-4cb5-a36e-81aff1e20166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a2569ee-8dc1-4cb5-a36e-81aff1e20166
Content-Type: application/json

--- request body ---
{"handle":"qa-08993c65f491","displayName":"QA 08993c65f491","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a2569ee-8dc1-4cb5-a36e-81aff1e20166
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Location: /v1/accounts/qa-08993c65f491
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8981eb72-f80d-4444-a167-f2b1154148c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8981eb72-f80d-4444-a167-f2b1154148c7
Content-Type: application/json

--- request body ---
{"handle":"qa-f122d87a7f07","displayName":"QA f122d87a7f07","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8981eb72-f80d-4444-a167-f2b1154148c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Location: /v1/accounts/qa-f122d87a7f07
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a9ca76f7-10c7-449e-9999-d22970bfa7b0","handle":"qa-f122d87a7f07","displayName":"QA f122d87a7f07","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.904482300Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2c8c95f1-c2dc-4859-bfae-4840db6311b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c8c95f1-c2dc-4859-bfae-4840db6311b3
Content-Type: application/json

--- request body ---
{"handle":"qa-08993c65f491","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c8c95f1-c2dc-4859-bfae-4840db6311b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0e7d0b7c-6f77-438e-954d-b2f873d90945

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e7d0b7c-6f77-438e-954d-b2f873d90945
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f122d87a7f07","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e7d0b7c-6f77-438e-954d-b2f873d90945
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
Location: /v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6","subject":"Error contract","status":"open","region":"eu","participants":["qa-08993c65f491","qa-f122d87a7f07"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.984883937Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-037022c5-f4dd-4f1b-883c-456ddecd469a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-037022c5-f4dd-4f1b-883c-456ddecd469a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-037022c5-f4dd-4f1b-883c-456ddecd469a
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e7fc003-65e2-41f8-9813-5d9b61ae40ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e7fc003-65e2-41f8-9813-5d9b61ae40ff
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e7fc003-65e2-41f8-9813-5d9b61ae40ff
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-c7f5ff77-4174-43eb-a11a-b76fcf3db057

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7f5ff77-4174-43eb-a11a-b76fcf3db057
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7f5ff77-4174-43eb-a11a-b76fcf3db057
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea4cb12c-24b1-4cd2-9dfd-82cb1e2169fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea4cb12c-24b1-4cd2-9dfd-82cb1e2169fc
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea4cb12c-24b1-4cd2-9dfd-82cb1e2169fc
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2a3f13c-842d-4a49-9067-a10a7d1c1eb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2a3f13c-842d-4a49-9067-a10a7d1c1eb4
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2a3f13c-842d-4a49-9067-a10a7d1c1eb4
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-7ec7704a-8f2b-4555-81e9-d7c5064ef6d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ec7704a-8f2b-4555-81e9-d7c5064ef6d7
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ec7704a-8f2b-4555-81e9-d7c5064ef6d7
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-08315432-a0f1-4c3a-b67e-029cc9906f56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08315432-a0f1-4c3a-b67e-029cc9906f56
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-08315432-a0f1-4c3a-b67e-029cc9906f56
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-d91cabc6-79da-4973-b8b9-a6806f158e87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d91cabc6-79da-4973-b8b9-a6806f158e87
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d91cabc6-79da-4973-b8b9-a6806f158e87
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-626f3f78-9625-499b-b7af-aa08e60261f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-626f3f78-9625-499b-b7af-aa08e60261f0
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-626f3f78-9625-499b-b7af-aa08e60261f0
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-0fb23738-a611-4214-b773-0623d2f6b5cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fb23738-a611-4214-b773-0623d2f6b5cd
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fb23738-a611-4214-b773-0623d2f6b5cd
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-9cfb7a70-01f6-4a20-ab30-d5e49bf1b739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cfb7a70-01f6-4a20-ab30-d5e49bf1b739
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cfb7a70-01f6-4a20-ab30-d5e49bf1b739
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-23e6ab6d-0314-4348-b12a-8bad2ac57f16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23e6ab6d-0314-4348-b12a-8bad2ac57f16
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-23e6ab6d-0314-4348-b12a-8bad2ac57f16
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-313b07b5-ae94-4d3a-a795-a75a5a40fc66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-313b07b5-ae94-4d3a-a795-a75a5a40fc66
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-313b07b5-ae94-4d3a-a795-a75a5a40fc66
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-f39ffeeb-3aa8-4bae-89e8-76896aff0602

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f39ffeeb-3aa8-4bae-89e8-76896aff0602
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f39ffeeb-3aa8-4bae-89e8-76896aff0602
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-85c619b7-0d74-4977-b800-a5946c14e994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85c619b7-0d74-4977-b800-a5946c14e994
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-85c619b7-0d74-4977-b800-a5946c14e994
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-c56ae55f-84e7-4254-a0a0-faf1c56e5aba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c56ae55f-84e7-4254-a0a0-faf1c56e5aba
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c56ae55f-84e7-4254-a0a0-faf1c56e5aba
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-3da5486e-f9be-477c-b7e0-1e2ed1506362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3da5486e-f9be-477c-b7e0-1e2ed1506362
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-3da5486e-f9be-477c-b7e0-1e2ed1506362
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce8f3001-7421-466a-9b65-5e1d9c1a6dbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce8f3001-7421-466a-9b65-5e1d9c1a6dbb
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce8f3001-7421-466a-9b65-5e1d9c1a6dbb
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-4dc645f7-4af3-49b2-9ae2-93adc03650c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dc645f7-4af3-49b2-9ae2-93adc03650c4
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dc645f7-4af3-49b2-9ae2-93adc03650c4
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-019b9bf7-ae68-465c-b310-faf8a4dd1602

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-019b9bf7-ae68-465c-b310-faf8a4dd1602
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-019b9bf7-ae68-465c-b310-faf8a4dd1602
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-c62a0a95-8a0d-4a2d-b390-dad01080a9a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c62a0a95-8a0d-4a2d-b390-dad01080a9a4
Content-Type: application/json

--- response: 200 in 53 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c62a0a95-8a0d-4a2d-b390-dad01080a9a4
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa57383a-6d4d-4fa8-b4ff-02971ab038cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa57383a-6d4d-4fa8-b4ff-02971ab038cd
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa57383a-6d4d-4fa8-b4ff-02971ab038cd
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4846cfc-0a7f-49d1-a302-6b794cea9b15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4846cfc-0a7f-49d1-a302-6b794cea9b15
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4846cfc-0a7f-49d1-a302-6b794cea9b15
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-dea77ef3-aa73-495c-b581-4d8378209153

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dea77ef3-aa73-495c-b581-4d8378209153
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-dea77ef3-aa73-495c-b581-4d8378209153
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-505e40cc-f091-40c8-b138-af066164a97a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-505e40cc-f091-40c8-b138-af066164a97a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-505e40cc-f091-40c8-b138-af066164a97a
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e24302c-62cd-4c97-8d57-495faea8f33d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e24302c-62cd-4c97-8d57-495faea8f33d
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e24302c-62cd-4c97-8d57-495faea8f33d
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-f7019c2e-2795-4219-976e-4e5d342ab89d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7019c2e-2795-4219-976e-4e5d342ab89d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7019c2e-2795-4219-976e-4e5d342ab89d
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-42757798-cc09-40f9-9f7b-9a78e8e1e7aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42757798-cc09-40f9-9f7b-9a78e8e1e7aa
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-42757798-cc09-40f9-9f7b-9a78e8e1e7aa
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-8454013e-ba33-4985-8aa5-7267dc7654cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8454013e-ba33-4985-8aa5-7267dc7654cd
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8454013e-ba33-4985-8aa5-7267dc7654cd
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-1896fc3d-441b-4dcf-a5e4-a3fbdfb7f718

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1896fc3d-441b-4dcf-a5e4-a3fbdfb7f718
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-1896fc3d-441b-4dcf-a5e4-a3fbdfb7f718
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a9cc4b7-1294-40d8-be75-7cc0712cb594

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a9cc4b7-1294-40d8-be75-7cc0712cb594
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a9cc4b7-1294-40d8-be75-7cc0712cb594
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-eff528db-0d92-438e-8cf4-b41ea964fd43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eff528db-0d92-438e-8cf4-b41ea964fd43
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-eff528db-0d92-438e-8cf4-b41ea964fd43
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-71567f7b-7b29-468b-b4fb-c458ef240288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71567f7b-7b29-468b-b4fb-c458ef240288
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-71567f7b-7b29-468b-b4fb-c458ef240288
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-fbcc42f9-ec7e-4b62-b39b-e787a408c775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbcc42f9-ec7e-4b62-b39b-e787a408c775
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbcc42f9-ec7e-4b62-b39b-e787a408c775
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-3e764877-e279-4858-9b8c-22234d1159ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e764877-e279-4858-9b8c-22234d1159ed
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e764877-e279-4858-9b8c-22234d1159ed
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-814b5cf8-21c8-42be-8f71-ed34bcc65b2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-814b5cf8-21c8-42be-8f71-ed34bcc65b2f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-814b5cf8-21c8-42be-8f71-ed34bcc65b2f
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-e23161fd-096e-4304-9136-f28c8d5abd1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e23161fd-096e-4304-9136-f28c8d5abd1d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e23161fd-096e-4304-9136-f28c8d5abd1d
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf1c0429-7ec4-478d-a42b-846124015774

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf1c0429-7ec4-478d-a42b-846124015774
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf1c0429-7ec4-478d-a42b-846124015774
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-aafdb542-9c1a-4788-bdc3-17f2033f8122

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aafdb542-9c1a-4788-bdc3-17f2033f8122
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-aafdb542-9c1a-4788-bdc3-17f2033f8122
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-24a668bf-e6dc-48fc-813d-99d2aa8dcea3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24a668bf-e6dc-48fc-813d-99d2aa8dcea3
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-24a668bf-e6dc-48fc-813d-99d2aa8dcea3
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-8da8ea41-5b8a-4cbe-9279-befcfd9e885d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8da8ea41-5b8a-4cbe-9279-befcfd9e885d
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8da8ea41-5b8a-4cbe-9279-befcfd9e885d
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-d2be574b-4b66-40f6-81bb-351c609d3640

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2be574b-4b66-40f6-81bb-351c609d3640
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2be574b-4b66-40f6-81bb-351c609d3640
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b547c7f-7e97-4c4e-8247-34995b0fe5d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b547c7f-7e97-4c4e-8247-34995b0fe5d7
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b547c7f-7e97-4c4e-8247-34995b0fe5d7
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-8715b8dd-0e9c-41fc-bc95-9276f8acb51b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8715b8dd-0e9c-41fc-bc95-9276f8acb51b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8715b8dd-0e9c-41fc-bc95-9276f8acb51b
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-141deef6-4d7c-42b7-a7b2-4a09bae3fb49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-141deef6-4d7c-42b7-a7b2-4a09bae3fb49
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-141deef6-4d7c-42b7-a7b2-4a09bae3fb49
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-02b26a4b-6a2d-4bbc-9993-40ac1a0d9f84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b26a4b-6a2d-4bbc-9993-40ac1a0d9f84
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-02b26a4b-6a2d-4bbc-9993-40ac1a0d9f84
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-e57504b6-1b46-4c92-9557-55852a6d76ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e57504b6-1b46-4c92-9557-55852a6d76ce
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e57504b6-1b46-4c92-9557-55852a6d76ce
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-92f8238b-3fcf-4010-a7a0-807e6d237be3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92f8238b-3fcf-4010-a7a0-807e6d237be3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-92f8238b-3fcf-4010-a7a0-807e6d237be3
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-37ff45ed-9834-448e-af81-38230124b89d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37ff45ed-9834-448e-af81-38230124b89d
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-37ff45ed-9834-448e-af81-38230124b89d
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-df49879f-7132-4124-ab54-9690c88e4ef7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df49879f-7132-4124-ab54-9690c88e4ef7
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-df49879f-7132-4124-ab54-9690c88e4ef7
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-51edc6ac-ec67-4279-8951-df06e61c0721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51edc6ac-ec67-4279-8951-df06e61c0721
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-51edc6ac-ec67-4279-8951-df06e61c0721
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-030b2397-ff33-4942-b868-5654e82cadbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-030b2397-ff33-4942-b868-5654e82cadbf
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-030b2397-ff33-4942-b868-5654e82cadbf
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-c39b2459-ee27-4117-8cee-7bc264c4c472

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c39b2459-ee27-4117-8cee-7bc264c4c472
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c39b2459-ee27-4117-8cee-7bc264c4c472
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-22b276b6-a56c-42c8-b13b-ca1e6c61a91e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22b276b6-a56c-42c8-b13b-ca1e6c61a91e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-22b276b6-a56c-42c8-b13b-ca1e6c61a91e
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-4fd09685-f575-4822-b7a6-40d871ae0980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fd09685-f575-4822-b7a6-40d871ae0980
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fd09685-f575-4822-b7a6-40d871ae0980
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-06d04172-e232-4fe4-9d4b-8a09732ae28d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06d04172-e232-4fe4-9d4b-8a09732ae28d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-06d04172-e232-4fe4-9d4b-8a09732ae28d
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-e97b643c-33a0-4f98-975c-0f6e2f354025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e97b643c-33a0-4f98-975c-0f6e2f354025
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e97b643c-33a0-4f98-975c-0f6e2f354025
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-221973ef-13d2-4de1-90ed-b3fae728aa89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-221973ef-13d2-4de1-90ed-b3fae728aa89
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-221973ef-13d2-4de1-90ed-b3fae728aa89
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-62680d5d-dcba-453c-89f9-a48673d53be1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62680d5d-dcba-453c-89f9-a48673d53be1
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-62680d5d-dcba-453c-89f9-a48673d53be1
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-a18ed631-08e3-4420-ad0e-e09bfcce3820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a18ed631-08e3-4420-ad0e-e09bfcce3820
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a18ed631-08e3-4420-ad0e-e09bfcce3820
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a18ed631-08e3-4420-ad0e-e09bfcce3820"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-906386c2-7a96-4198-92e4-b1ffc472a04e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-906386c2-7a96-4198-92e4-b1ffc472a04e
Content-Type: application/json

--- request body ---
{"handle":"qa-08993c65f491","password":"****"}

--- response: 429 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-906386c2-7a96-4198-92e4-b1ffc472a04e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-906386c2-7a96-4198-92e4-b1ffc472a04e"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-abaca240-97ab-4add-9f03-b6765f516eb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abaca240-97ab-4add-9f03-b6765f516eb3
Content-Type: application/json

--- request body ---
{"handle":"qa-a4eaa6f13180","displayName":"QA a4eaa6f13180","password":"****","region":"eu"}

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-abaca240-97ab-4add-9f03-b6765f516eb3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-abaca240-97ab-4add-9f03-b6765f516eb3"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-6bb168ac-875f-4b5d-8122-4687c59551d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bb168ac-875f-4b5d-8122-4687c59551d6
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6bb168ac-875f-4b5d-8122-4687c59551d6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6bb168ac-875f-4b5d-8122-4687c59551d6"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-5697491a-75ed-4bff-85df-432fe08a63e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5697491a-75ed-4bff-85df-432fe08a63e8
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5697491a-75ed-4bff-85df-432fe08a63e8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5697491a-75ed-4bff-85df-432fe08a63e8"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bd8b5e98-8ead-429f-a1cb-a9c2438fed12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd8b5e98-8ead-429f-a1cb-a9c2438fed12
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd8b5e98-8ead-429f-a1cb-a9c2438fed12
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bd8b5e98-8ead-429f-a1cb-a9c2438fed12"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-08993c65f491
correlation: qa-90884807-e644-41ad-95ce-85dfe75ed810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90884807-e644-41ad-95ce-85dfe75ed810
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90884807-e644-41ad-95ce-85dfe75ed810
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-08993c65f491","correlationId":"qa-90884807-e644-41ad-95ce-85dfe75ed810"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-0fa1f1ed-a34e-4280-80dc-a99aa4e9b28e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fa1f1ed-a34e-4280-80dc-a99aa4e9b28e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-08993c65f491","subject":"Probe","message":"Hi"}

--- response: 429 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fa1f1ed-a34e-4280-80dc-a99aa4e9b28e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-0fa1f1ed-a34e-4280-80dc-a99aa4e9b28e"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-6c767862-ba5c-40f2-98c7-fb9d2d6a93c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c767862-ba5c-40f2-98c7-fb9d2d6a93c0
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c767862-ba5c-40f2-98c7-fb9d2d6a93c0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-6c767862-ba5c-40f2-98c7-fb9d2d6a93c0"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6
correlation: qa-5a4d258b-e5eb-44d8-bc6f-762cbd5a34d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a4d258b-e5eb-44d8-bc6f-762cbd5a34d6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a4d258b-e5eb-44d8-bc6f-762cbd5a34d6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6","correlationId":"qa-5a4d258b-e5eb-44d8-bc6f-762cbd5a34d6"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6/messages
correlation: qa-76175ffe-433c-416f-9bf1-439cecfa7344

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76175ffe-433c-416f-9bf1-439cecfa7344
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76175ffe-433c-416f-9bf1-439cecfa7344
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6/messages","correlationId":"qa-76175ffe-433c-416f-9bf1-439cecfa7344"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6/messages
correlation: qa-642f5813-b97b-46a0-b352-ae4f23c1d5c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-642f5813-b97b-46a0-b352-ae4f23c1d5c0
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-642f5813-b97b-46a0-b352-ae4f23c1d5c0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6/messages","correlationId":"qa-642f5813-b97b-46a0-b352-ae4f23c1d5c0"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6/read
correlation: qa-b6d2f612-175b-4f73-aeab-d9b5201562d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6d2f612-175b-4f73-aeab-d9b5201562d1
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6d2f612-175b-4f73-aeab-d9b5201562d1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6/read","correlationId":"qa-b6d2f612-175b-4f73-aeab-d9b5201562d1"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6/close
correlation: qa-8368e50a-06f5-42e2-b9c4-ab3122dd8ffc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8368e50a-06f5-42e2-b9c4-ab3122dd8ffc
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8368e50a-06f5-42e2-b9c4-ab3122dd8ffc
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
Content-Length: 290

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_d7363811-1feb-49fc-aaaf-8faddc2612b6/close","correlationId":"qa-8368e50a-06f5-42e2-b9c4-ab3122dd8ffc"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-a87473a8-a573-4fbe-a98a-6c98dfd15635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a87473a8-a573-4fbe-a98a-6c98dfd15635
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a87473a8-a573-4fbe-a98a-6c98dfd15635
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
Content-Length: 245

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-a87473a8-a573-4fbe-a98a-6c98dfd15635"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4be5e6bb-0b5a-4adb-8486-2b7b413524ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4be5e6bb-0b5a-4adb-8486-2b7b413524ed
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4be5e6bb-0b5a-4adb-8486-2b7b413524ed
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
Content-Length: 244

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-4be5e6bb-0b5a-4adb-8486-2b7b413524ed"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e5501624-e961-4936-a683-7f394e54cd22

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4ef3b7e1d3ae4987b5506c8aeebf29d2
X-Correlation-Id: qa-e5501624-e961-4936-a683-7f394e54cd22
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5501624-e961-4936-a683-7f394e54cd22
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
Content-Length: 247

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-e5501624-e961-4936-a683-7f394e54cd22"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-f9d75642-d6a9-437b-825f-b4919fff2a1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9d75642-d6a9-437b-825f-b4919fff2a1c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9d75642-d6a9-437b-825f-b4919fff2a1c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-f9d75642-d6a9-437b-825f-b4919fff2a1c"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-477d2108-9bb3-49ee-a2fb-dcd3f56ce2cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-477d2108-9bb3-49ee-a2fb-dcd3f56ce2cb
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-477d2108-9bb3-49ee-a2fb-dcd3f56ce2cb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-477d2108-9bb3-49ee-a2fb-dcd3f56ce2cb"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-ade3a98c-cf98-4e4c-837a-f2a13ed82a70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ade3a98c-cf98-4e4c-837a-f2a13ed82a70
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ade3a98c-cf98-4e4c-837a-f2a13ed82a70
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ade3a98c-cf98-4e4c-837a-f2a13ed82a70"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-a9c4abff-9f33-42d1-8c78-7395046c3df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9c4abff-9f33-42d1-8c78-7395046c3df0
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9c4abff-9f33-42d1-8c78-7395046c3df0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a9c4abff-9f33-42d1-8c78-7395046c3df0"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c467a9b-b919-49ec-8dad-bde5ff1698fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c467a9b-b919-49ec-8dad-bde5ff1698fb
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c467a9b-b919-49ec-8dad-bde5ff1698fb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0c467a9b-b919-49ec-8dad-bde5ff1698fb"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-85fdfc7e-f0fe-4f85-b140-1e1d5f0ade85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85fdfc7e-f0fe-4f85-b140-1e1d5f0ade85
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85fdfc7e-f0fe-4f85-b140-1e1d5f0ade85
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-85fdfc7e-f0fe-4f85-b140-1e1d5f0ade85"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-beebbe30-4726-4716-ab76-776801f65796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beebbe30-4726-4716-ab76-776801f65796
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-beebbe30-4726-4716-ab76-776801f65796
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-beebbe30-4726-4716-ab76-776801f65796"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-09633ad6-e143-47b5-9ec8-109559dc5081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09633ad6-e143-47b5-9ec8-109559dc5081
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09633ad6-e143-47b5-9ec8-109559dc5081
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-09633ad6-e143-47b5-9ec8-109559dc5081"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-e060f4e1-cb48-4db6-b594-53afc26cda98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e060f4e1-cb48-4db6-b594-53afc26cda98
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e060f4e1-cb48-4db6-b594-53afc26cda98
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e060f4e1-cb48-4db6-b594-53afc26cda98"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-619b9625-9607-47e3-ad11-1689265f77c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-619b9625-9607-47e3-ad11-1689265f77c2
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-619b9625-9607-47e3-ad11-1689265f77c2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-619b9625-9607-47e3-ad11-1689265f77c2"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-34b04190-ee06-4ff7-a90d-8781a52381cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34b04190-ee06-4ff7-a90d-8781a52381cd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34b04190-ee06-4ff7-a90d-8781a52381cd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-34b04190-ee06-4ff7-a90d-8781a52381cd"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-d916fdf7-7bad-4565-a8a4-ab06a3ad759e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d916fdf7-7bad-4565-a8a4-ab06a3ad759e
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d916fdf7-7bad-4565-a8a4-ab06a3ad759e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d916fdf7-7bad-4565-a8a4-ab06a3ad759e"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef56ee6f-c597-4f95-b0fc-6dc0aab89577

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef56ee6f-c597-4f95-b0fc-6dc0aab89577
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef56ee6f-c597-4f95-b0fc-6dc0aab89577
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ef56ee6f-c597-4f95-b0fc-6dc0aab89577"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-c775a1df-0794-47c0-88a5-cc649e94dcb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c775a1df-0794-47c0-88a5-cc649e94dcb7
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c775a1df-0794-47c0-88a5-cc649e94dcb7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c775a1df-0794-47c0-88a5-cc649e94dcb7"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-8c781d76-208b-4c0b-8089-d7ef8a9ac3ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c781d76-208b-4c0b-8089-d7ef8a9ac3ad
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c781d76-208b-4c0b-8089-d7ef8a9ac3ad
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8c781d76-208b-4c0b-8089-d7ef8a9ac3ad"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-f59a961d-59a1-4514-9ae3-2b11e561ef1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f59a961d-59a1-4514-9ae3-2b11e561ef1d
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f59a961d-59a1-4514-9ae3-2b11e561ef1d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f59a961d-59a1-4514-9ae3-2b11e561ef1d"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-89fb67f0-de45-4598-83d7-55afe8f91489

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89fb67f0-de45-4598-83d7-55afe8f91489
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89fb67f0-de45-4598-83d7-55afe8f91489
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-89fb67f0-de45-4598-83d7-55afe8f91489"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-a9cfe99c-705e-4ab1-b528-13e408f19b0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9cfe99c-705e-4ab1-b528-13e408f19b0d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9cfe99c-705e-4ab1-b528-13e408f19b0d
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

{"id":"acc_e1dea7be-e33f-4867-9c18-2f81e694786a","handle":"qa-08993c65f491","displayName":"QA 08993c65f491","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.863734001Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-d2ff6a09-30f8-45f2-a24b-d62f95afada1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2ff6a09-30f8-45f2-a24b-d62f95afada1
Content-Type: application/json

--- request body ---
{"handle":"qa-f122d87a7f07","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2ff6a09-30f8-45f2-a24b-d62f95afada1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9ca76f7-10c7-449e-9999-d22970bfa7b0"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-99606443-32d6-4ae0-a55b-3f7d3027efd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99606443-32d6-4ae0-a55b-3f7d3027efd9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-99606443-32d6-4ae0-a55b-3f7d3027efd9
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

## 101. POST /v1/auth/token

```text
#101 POST http://localhost:7070/v1/auth/token
correlation: qa-b3ab898e-f5bf-44f0-b7ad-c8e58d6f6985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3ab898e-f5bf-44f0-b7ad-c8e58d6f6985
Content-Type: application/json

--- request body ---
{"handle":"qa-f122d87a7f07","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3ab898e-f5bf-44f0-b7ad-c8e58d6f6985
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3ab898e-f5bf-44f0-b7ad-c8e58d6f6985"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b82049ad-4d89-41e7-bce3-19c852bc988d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b82049ad-4d89-41e7-bce3-19c852bc988d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b82049ad-4d89-41e7-bce3-19c852bc988d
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

## 103. POST /v1/auth/token

```text
#103 POST http://localhost:7070/v1/auth/token
correlation: qa-d388b87c-b4c6-4595-8856-52090b0b574c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d388b87c-b4c6-4595-8856-52090b0b574c
Content-Type: application/json

--- request body ---
{"handle":"qa-08993c65f491","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d388b87c-b4c6-4595-8856-52090b0b574c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d388b87c-b4c6-4595-8856-52090b0b574c"}
```
