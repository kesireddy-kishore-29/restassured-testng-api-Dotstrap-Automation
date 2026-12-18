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
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-9b915f56-0318-4eb9-9857-0480536320b0` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-aabfa150-b138-4d36-8d70-9f559bf9552e` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-b14f9586-f052-4669-b02e-6afdb48025ae` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-cd3b2547-7e0c-4d12-8bb5-32dce6651e05` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-c6a51355-abde-4b73-8de2-d2411f6b46ee` |
| 6 | `GET /v1/accounts/me` | 200 | 15 | `qa-c39c8b5d-8ac5-4f18-85da-087a079a7b25` |
| 7 | `GET /v1/accounts/me` | 200 | 3 | `qa-7e3261b0-ae85-4b1c-b220-f863446a0c73` |
| 8 | `GET /v1/accounts/me` | 200 | 2 | `qa-61b9a8c3-215a-40f2-9a4d-2f288f2e0a52` |
| 9 | `GET /v1/accounts/me` | 200 | 9 | `qa-bb1c4bdd-1fb4-4ffb-ba30-e37ec21e0a2b` |
| 10 | `GET /v1/accounts/me` | 200 | 11 | `qa-3a6ab3cf-91f0-4216-9314-a64de1554bfe` |
| 11 | `GET /v1/accounts/me` | 200 | 8 | `qa-e49d2c05-90c5-4747-83e0-ba5bfaf70afd` |
| 12 | `GET /v1/accounts/me` | 200 | 19 | `qa-d9aa34a6-55da-472f-87c4-2587644dabc5` |
| 13 | `GET /v1/accounts/me` | 200 | 18 | `qa-46c7f41c-0281-464e-9864-ee746a7c1e1e` |
| 14 | `GET /v1/accounts/me` | 200 | 25 | `qa-f482b0f8-3592-4715-9985-c2993ddb9242` |
| 15 | `GET /v1/accounts/me` | 200 | 39 | `qa-f96379dc-7554-4fc6-9184-7371a9d98566` |
| 16 | `GET /v1/accounts/me` | 200 | 25 | `qa-7e796a62-0c89-4a0c-a6ce-a34ea897efe3` |
| 17 | `GET /v1/accounts/me` | 200 | 21 | `qa-a19dc1f3-b70f-4115-ba04-041d8d6b7fd9` |
| 18 | `GET /v1/accounts/me` | 200 | 14 | `qa-1cc3543a-ade6-4383-aca1-47bc44b45f34` |
| 19 | `GET /v1/accounts/me` | 200 | 11 | `qa-ebb4cbc8-9fef-436e-adf2-48618b37865a` |
| 20 | `GET /v1/accounts/me` | 200 | 6 | `qa-e3fdc708-4fa3-410f-94bc-f2dd31f3471e` |
| 21 | `GET /v1/accounts/me` | 200 | 21 | `qa-d8bbd4a8-abfe-4577-80f1-ce479e934a2b` |
| 22 | `GET /v1/accounts/me` | 200 | 5 | `qa-392ac35e-6ff7-4a4b-b255-ecedc22a5f34` |
| 23 | `GET /v1/accounts/me` | 200 | 8 | `qa-db5da0c8-05c2-4104-8028-1af7f07b20b9` |
| 24 | `GET /v1/accounts/me` | 200 | 22 | `qa-724aae99-6ccb-42a2-9a0f-7be73f9b369f` |
| 25 | `GET /v1/accounts/me` | 200 | 3 | `qa-0ff0249d-5924-41cf-8efd-26c71b4c93b9` |
| 26 | `GET /v1/accounts/me` | 200 | 15 | `qa-a52e7528-1f4c-4d3c-9d8e-44bb979b8637` |
| 27 | `GET /v1/accounts/me` | 200 | 9 | `qa-9af7ea27-04ba-459b-8a17-1e9070dab8bb` |
| 28 | `GET /v1/accounts/me` | 200 | 12 | `qa-30adad53-7cc7-4022-a5c2-faa4b7b094f6` |
| 29 | `GET /v1/accounts/me` | 200 | 8 | `qa-4842c339-54fc-416a-b411-ec835f40f1a0` |
| 30 | `GET /v1/accounts/me` | 200 | 17 | `qa-0bd8dfd9-3df0-430e-9652-54f3054a6edb` |
| 31 | `GET /v1/accounts/me` | 200 | 17 | `qa-c6dd629e-42c7-4555-ab26-f455be903c77` |
| 32 | `GET /v1/accounts/me` | 200 | 11 | `qa-07435d9a-2279-4b27-a54e-bd18edb164a4` |
| 33 | `GET /v1/accounts/me` | 200 | 16 | `qa-9406def6-3526-4827-9799-093a7b9a4ac9` |
| 34 | `GET /v1/accounts/me` | 200 | 17 | `qa-97b6c24a-e46d-4a8a-829c-b487b285fd0c` |
| 35 | `GET /v1/accounts/me` | 200 | 27 | `qa-d0e6318f-38af-462a-b901-6490ec17c119` |
| 36 | `GET /v1/accounts/me` | 200 | 9 | `qa-96637701-4d02-469c-9cdd-29087c0ad610` |
| 37 | `GET /v1/accounts/me` | 200 | 9 | `qa-2b5001b0-742c-4cd8-975a-55db6ca17e6d` |
| 38 | `GET /v1/accounts/me` | 200 | 11 | `qa-9391dd85-d4d9-4faf-85c7-d8b34303d112` |
| 39 | `GET /v1/accounts/me` | 200 | 7 | `qa-8e5da204-647a-4410-925e-4e26d4898c94` |
| 40 | `GET /v1/accounts/me` | 200 | 11 | `qa-5013f7ea-ef40-407d-bd8d-e39d238e3ed3` |
| 41 | `GET /v1/accounts/me` | 200 | 15 | `qa-318fcef6-af43-4202-a2d8-6dfe921394b1` |
| 42 | `GET /v1/accounts/me` | 200 | 6 | `qa-f3356008-c3a2-43ec-96f2-3beeceeff80b` |
| 43 | `GET /v1/accounts/me` | 200 | 13 | `qa-5012eb1b-c615-4488-93a1-64f1c7c94cf0` |
| 44 | `GET /v1/accounts/me` | 200 | 3 | `qa-51a18187-a6f3-4962-b257-303beadb29f4` |
| 45 | `GET /v1/accounts/me` | 200 | 5 | `qa-60475db2-5f08-4242-a714-54de4517a661` |
| 46 | `GET /v1/accounts/me` | 200 | 9 | `qa-57d18c02-61d4-422c-a3d8-dec12c5e3d3d` |
| 47 | `GET /v1/accounts/me` | 200 | 18 | `qa-1604a9c5-1220-4748-aae7-52819e22d594` |
| 48 | `GET /v1/accounts/me` | 200 | 14 | `qa-e82cee62-df05-4f0a-9c5e-93366d2659eb` |
| 49 | `GET /v1/accounts/me` | 200 | 4 | `qa-80670d6f-b3fa-43c4-b1fa-d80f05966ad5` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-ed838781-699d-4b8f-b34b-d94a22fb9b80` |
| 51 | `GET /v1/accounts/me` | 200 | 10 | `qa-1ced2e6c-3afe-4950-ba11-351d0945edb8` |
| 52 | `GET /v1/accounts/me` | 200 | 10 | `qa-8ad2fe15-5eb6-4638-b95a-b1aeb950669e` |
| 53 | `GET /v1/accounts/me` | 200 | 6 | `qa-640c2207-0402-4ea3-85d4-8b51317bad62` |
| 54 | `GET /v1/accounts/me` | 200 | 9 | `qa-64548416-7ba3-4ab7-bbd7-9779f587edb0` |
| 55 | `GET /v1/accounts/me` | 200 | 8 | `qa-6fe009ac-1abc-447f-b586-7b6fa1da6a8a` |
| 56 | `GET /v1/accounts/me` | 200 | 8 | `qa-efaa6edc-11f2-44c8-831e-61582d3feae6` |
| 57 | `GET /v1/accounts/me` | 200 | 11 | `qa-052bd365-7ba9-4acf-bf8b-d7a7a3625163` |
| 58 | `GET /v1/accounts/me` | 200 | 12 | `qa-11922fea-2283-4d1f-8f11-7045807437ae` |
| 59 | `GET /v1/accounts/me` | 200 | 17 | `qa-fc8929b7-4d6d-42bb-892d-9ed822df67cb` |
| 60 | `GET /v1/accounts/me` | 200 | 16 | `qa-e949605f-9899-44e1-a142-80902e5d9081` |
| 61 | `GET /v1/accounts/me` | 200 | 7 | `qa-a117fdae-4bd6-4205-bfc7-f42bfab9fc0f` |
| 62 | `GET /v1/accounts/me` | 200 | 9 | `qa-2f614173-cc24-40bc-aac4-a68e7772b470` |
| 63 | `GET /v1/accounts/me` | 200 | 9 | `qa-332da328-534e-4593-bbb8-30ecf06ef5fc` |
| 64 | `GET /v1/accounts/me` | 429 | 23 | `qa-25ada1c3-4dbe-4b8a-85a9-9870e1e22307` |
| 65 | `POST /v1/auth/token` | 429 | 4 | `qa-0980f4f0-c75c-47d8-908e-559e2d1d00e1` |
| 66 | `POST /v1/accounts` | 429 | 4 | `qa-942b5530-5f2d-43ad-8ff3-764ab503f122` |
| 67 | `GET /v1/accounts/me` | 429 | 8 | `qa-bcf4944c-ba88-4c2d-bb62-c5cdb7fabc27` |
| 68 | `PATCH /v1/accounts/me` | 429 | 5 | `qa-abd789e9-1c85-4ac1-a5a9-52ce7384187e` |
| 69 | `DELETE /v1/accounts/me` | 429 | 7 | `qa-d6a029ad-68a6-435f-a57e-67cee1e66708` |
| 70 | `GET /v1/accounts/{handle}` | 429 | 5 | `qa-fc43f0f1-ab3d-442f-a732-733057b746f9` |
| 71 | `POST /v1/conversations` | 429 | 3 | `qa-a14aba24-8a52-4efe-bfd2-76afd109a5e1` |
| 72 | `GET /v1/conversations` | 429 | 4 | `qa-8a314227-8088-4d75-aeaf-3c852c8e5869` |
| 73 | `GET /v1/conversations/{id}` | 429 | 11 | `qa-9b2a79d9-e2ba-42c4-85b8-9c64e168517d` |
| 74 | `GET /v1/conversations/{id}/messages` | 429 | 3 | `qa-c9d6f954-f825-4cb9-99fe-1a925c25bf8b` |
| 75 | `POST /v1/conversations/{id}/messages` | 429 | 4 | `qa-a90eeba0-367b-49d9-b604-ffbcaf2d8856` |
| 76 | `POST /v1/conversations/{id}/read` | 429 | 2 | `qa-78ceb0ef-7d7e-44ab-863a-ac0fdc938a1e` |
| 77 | `POST /v1/conversations/{id}/close` | 429 | 2 | `qa-2fe20ba9-d172-41e3-90f1-344fe060d51c` |
| 78 | `GET /v1/credits/balance` | 429 | 2 | `qa-7be3883b-9b38-443c-b1aa-553866887736` |
| 79 | `GET /v1/credits/ledger` | 429 | 2 | `qa-bf4d8ba3-ec37-4922-af30-cc02a726cc8b` |
| 80 | `POST /v1/credits/purchases` | 429 | 2 | `qa-16af7dfb-aa4c-435c-9f7c-4b1333b273a9` |
| 81 | `GET /v1/admin/stats` | 429 | 2 | `qa-b8a17b8f-0393-4ff8-b4de-8bbea147a5be` |
| 82 | `GET /v1/accounts/me` | 429 | 4 | `qa-32dbe554-5ee0-4d7b-8c23-c2c407ca513f` |
| 83 | `GET /v1/accounts/me` | 429 | 5 | `qa-b732e5cf-372b-4f18-a788-3e507e009fa4` |
| 84 | `GET /v1/accounts/me` | 429 | 4 | `qa-d4be23f1-24db-4e66-83ca-a6f1a4c7c30a` |
| 85 | `GET /v1/accounts/me` | 429 | 3 | `qa-d23c4fae-f5fa-49ed-a339-072255cd855d` |
| 86 | `GET /v1/accounts/me` | 429 | 3 | `qa-b145562c-93cb-48bf-ad53-45d7abf9e029` |
| 87 | `GET /v1/accounts/me` | 429 | 3 | `qa-2aabf756-5fec-4cfa-a633-eb05179b7d25` |
| 88 | `GET /v1/accounts/me` | 429 | 4 | `qa-f06ffa60-a5cd-4bc4-9a9f-e14a0abd11f0` |
| 89 | `GET /v1/accounts/me` | 429 | 3 | `qa-88137b9d-23b6-41ef-a03a-b0b9379e708b` |
| 90 | `GET /v1/accounts/me` | 429 | 4 | `qa-942d32e5-8df5-4227-b9e2-dc45d4901792` |
| 91 | `GET /v1/accounts/me` | 429 | 3 | `qa-522663bb-741a-48e2-b1c6-adbc7f83cde2` |
| 92 | `GET /v1/accounts/me` | 429 | 3 | `qa-476b5768-2e60-4042-add6-5823b2259fe4` |
| 93 | `GET /v1/accounts/me` | 429 | 4 | `qa-c5086482-00a0-4739-9604-cb84bd26774c` |
| 94 | `GET /v1/accounts/me` | 429 | 5 | `qa-9701745f-de54-4298-b645-0beac59fb954` |
| 95 | `GET /v1/accounts/me` | 429 | 4 | `qa-65de0929-80c4-4668-8ddf-1f650706aded` |
| 96 | `GET /v1/accounts/me` | 429 | 6 | `qa-25fea7ce-ba19-463a-b219-55e3daf1b6cb` |
| 97 | `GET /v1/accounts/me` | 429 | 7 | `qa-81e4f7e1-93ab-4f66-a661-a6513f10244a` |
| 98 | `GET /v1/accounts/me` | 200 | 5 | `qa-c553a47c-24ae-499b-918a-fb62fded0cb1` |
| 99 | `POST /v1/auth/token` | 200 | 7 | `qa-96eadcfc-cbbc-4e27-90ab-6aa850dba347` |
| 100 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-75c087f6-8868-47a2-9073-d58e3e000d4e` |
| 101 | `POST /v1/auth/token` | 401 | 4 | `qa-e7c59e06-d904-43e7-b818-be9e40ee548b` |
| 102 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-24570fa8-0773-4456-a4fa-bbd8bce0bf11` |
| 103 | `POST /v1/auth/token` | 401 | 2 | `qa-fcfec8af-fd93-4eb6-a796-dd464e20e5a2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9b915f56-0318-4eb9-9857-0480536320b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b915f56-0318-4eb9-9857-0480536320b0
Content-Type: application/json

--- request body ---
{"handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b915f56-0318-4eb9-9857-0480536320b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Location: /v1/accounts/qa-7d23cea5c159
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-aabfa150-b138-4d36-8d70-9f559bf9552e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aabfa150-b138-4d36-8d70-9f559bf9552e
Content-Type: application/json

--- request body ---
{"handle":"qa-cd236950997b","displayName":"QA cd236950997b","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-aabfa150-b138-4d36-8d70-9f559bf9552e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Location: /v1/accounts/qa-cd236950997b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d028ba70-ae28-405d-9d05-9d594b3da759","handle":"qa-cd236950997b","displayName":"QA cd236950997b","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.082332259Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b14f9586-f052-4669-b02e-6afdb48025ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b14f9586-f052-4669-b02e-6afdb48025ae
Content-Type: application/json

--- request body ---
{"handle":"qa-7d23cea5c159","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b14f9586-f052-4669-b02e-6afdb48025ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cd3b2547-7e0c-4d12-8bb5-32dce6651e05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd3b2547-7e0c-4d12-8bb5-32dce6651e05
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd236950997b","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd3b2547-7e0c-4d12-8bb5-32dce6651e05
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
Location: /v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8b40a8c-86ef-423b-9424-ee77896951e4","subject":"Error contract","status":"open","region":"eu","participants":["qa-7d23cea5c159","qa-cd236950997b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.201283069Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6a51355-abde-4b73-8de2-d2411f6b46ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6a51355-abde-4b73-8de2-d2411f6b46ee
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6a51355-abde-4b73-8de2-d2411f6b46ee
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-c39c8b5d-8ac5-4f18-85da-087a079a7b25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c39c8b5d-8ac5-4f18-85da-087a079a7b25
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c39c8b5d-8ac5-4f18-85da-087a079a7b25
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e3261b0-ae85-4b1c-b220-f863446a0c73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e3261b0-ae85-4b1c-b220-f863446a0c73
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e3261b0-ae85-4b1c-b220-f863446a0c73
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-61b9a8c3-215a-40f2-9a4d-2f288f2e0a52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61b9a8c3-215a-40f2-9a4d-2f288f2e0a52
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-61b9a8c3-215a-40f2-9a4d-2f288f2e0a52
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb1c4bdd-1fb4-4ffb-ba30-e37ec21e0a2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb1c4bdd-1fb4-4ffb-ba30-e37ec21e0a2b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb1c4bdd-1fb4-4ffb-ba30-e37ec21e0a2b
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a6ab3cf-91f0-4216-9314-a64de1554bfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a6ab3cf-91f0-4216-9314-a64de1554bfe
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a6ab3cf-91f0-4216-9314-a64de1554bfe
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-e49d2c05-90c5-4747-83e0-ba5bfaf70afd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e49d2c05-90c5-4747-83e0-ba5bfaf70afd
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e49d2c05-90c5-4747-83e0-ba5bfaf70afd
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9aa34a6-55da-472f-87c4-2587644dabc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9aa34a6-55da-472f-87c4-2587644dabc5
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9aa34a6-55da-472f-87c4-2587644dabc5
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-46c7f41c-0281-464e-9864-ee746a7c1e1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46c7f41c-0281-464e-9864-ee746a7c1e1e
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-46c7f41c-0281-464e-9864-ee746a7c1e1e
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-f482b0f8-3592-4715-9985-c2993ddb9242

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f482b0f8-3592-4715-9985-c2993ddb9242
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f482b0f8-3592-4715-9985-c2993ddb9242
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-f96379dc-7554-4fc6-9184-7371a9d98566

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f96379dc-7554-4fc6-9184-7371a9d98566
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f96379dc-7554-4fc6-9184-7371a9d98566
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e796a62-0c89-4a0c-a6ce-a34ea897efe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e796a62-0c89-4a0c-a6ce-a34ea897efe3
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e796a62-0c89-4a0c-a6ce-a34ea897efe3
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-a19dc1f3-b70f-4115-ba04-041d8d6b7fd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a19dc1f3-b70f-4115-ba04-041d8d6b7fd9
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a19dc1f3-b70f-4115-ba04-041d8d6b7fd9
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-1cc3543a-ade6-4383-aca1-47bc44b45f34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cc3543a-ade6-4383-aca1-47bc44b45f34
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cc3543a-ade6-4383-aca1-47bc44b45f34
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-ebb4cbc8-9fef-436e-adf2-48618b37865a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebb4cbc8-9fef-436e-adf2-48618b37865a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebb4cbc8-9fef-436e-adf2-48618b37865a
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-e3fdc708-4fa3-410f-94bc-f2dd31f3471e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3fdc708-4fa3-410f-94bc-f2dd31f3471e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3fdc708-4fa3-410f-94bc-f2dd31f3471e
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-d8bbd4a8-abfe-4577-80f1-ce479e934a2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8bbd4a8-abfe-4577-80f1-ce479e934a2b
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8bbd4a8-abfe-4577-80f1-ce479e934a2b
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-392ac35e-6ff7-4a4b-b255-ecedc22a5f34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-392ac35e-6ff7-4a4b-b255-ecedc22a5f34
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-392ac35e-6ff7-4a4b-b255-ecedc22a5f34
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-db5da0c8-05c2-4104-8028-1af7f07b20b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db5da0c8-05c2-4104-8028-1af7f07b20b9
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-db5da0c8-05c2-4104-8028-1af7f07b20b9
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-724aae99-6ccb-42a2-9a0f-7be73f9b369f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-724aae99-6ccb-42a2-9a0f-7be73f9b369f
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-724aae99-6ccb-42a2-9a0f-7be73f9b369f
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-0ff0249d-5924-41cf-8efd-26c71b4c93b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ff0249d-5924-41cf-8efd-26c71b4c93b9
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ff0249d-5924-41cf-8efd-26c71b4c93b9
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-a52e7528-1f4c-4d3c-9d8e-44bb979b8637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a52e7528-1f4c-4d3c-9d8e-44bb979b8637
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a52e7528-1f4c-4d3c-9d8e-44bb979b8637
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-9af7ea27-04ba-459b-8a17-1e9070dab8bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9af7ea27-04ba-459b-8a17-1e9070dab8bb
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9af7ea27-04ba-459b-8a17-1e9070dab8bb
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-30adad53-7cc7-4022-a5c2-faa4b7b094f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30adad53-7cc7-4022-a5c2-faa4b7b094f6
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-30adad53-7cc7-4022-a5c2-faa4b7b094f6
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-4842c339-54fc-416a-b411-ec835f40f1a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4842c339-54fc-416a-b411-ec835f40f1a0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4842c339-54fc-416a-b411-ec835f40f1a0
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-0bd8dfd9-3df0-430e-9652-54f3054a6edb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bd8dfd9-3df0-430e-9652-54f3054a6edb
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bd8dfd9-3df0-430e-9652-54f3054a6edb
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6dd629e-42c7-4555-ab26-f455be903c77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6dd629e-42c7-4555-ab26-f455be903c77
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6dd629e-42c7-4555-ab26-f455be903c77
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-07435d9a-2279-4b27-a54e-bd18edb164a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07435d9a-2279-4b27-a54e-bd18edb164a4
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-07435d9a-2279-4b27-a54e-bd18edb164a4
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-9406def6-3526-4827-9799-093a7b9a4ac9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9406def6-3526-4827-9799-093a7b9a4ac9
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9406def6-3526-4827-9799-093a7b9a4ac9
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-97b6c24a-e46d-4a8a-829c-b487b285fd0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97b6c24a-e46d-4a8a-829c-b487b285fd0c
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-97b6c24a-e46d-4a8a-829c-b487b285fd0c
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0e6318f-38af-462a-b901-6490ec17c119

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0e6318f-38af-462a-b901-6490ec17c119
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0e6318f-38af-462a-b901-6490ec17c119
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-96637701-4d02-469c-9cdd-29087c0ad610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96637701-4d02-469c-9cdd-29087c0ad610
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-96637701-4d02-469c-9cdd-29087c0ad610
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b5001b0-742c-4cd8-975a-55db6ca17e6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b5001b0-742c-4cd8-975a-55db6ca17e6d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b5001b0-742c-4cd8-975a-55db6ca17e6d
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-9391dd85-d4d9-4faf-85c7-d8b34303d112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9391dd85-d4d9-4faf-85c7-d8b34303d112
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9391dd85-d4d9-4faf-85c7-d8b34303d112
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e5da204-647a-4410-925e-4e26d4898c94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e5da204-647a-4410-925e-4e26d4898c94
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e5da204-647a-4410-925e-4e26d4898c94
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-5013f7ea-ef40-407d-bd8d-e39d238e3ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5013f7ea-ef40-407d-bd8d-e39d238e3ed3
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5013f7ea-ef40-407d-bd8d-e39d238e3ed3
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-318fcef6-af43-4202-a2d8-6dfe921394b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-318fcef6-af43-4202-a2d8-6dfe921394b1
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-318fcef6-af43-4202-a2d8-6dfe921394b1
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3356008-c3a2-43ec-96f2-3beeceeff80b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3356008-c3a2-43ec-96f2-3beeceeff80b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3356008-c3a2-43ec-96f2-3beeceeff80b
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-5012eb1b-c615-4488-93a1-64f1c7c94cf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5012eb1b-c615-4488-93a1-64f1c7c94cf0
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5012eb1b-c615-4488-93a1-64f1c7c94cf0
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-51a18187-a6f3-4962-b257-303beadb29f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51a18187-a6f3-4962-b257-303beadb29f4
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-51a18187-a6f3-4962-b257-303beadb29f4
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-60475db2-5f08-4242-a714-54de4517a661

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60475db2-5f08-4242-a714-54de4517a661
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-60475db2-5f08-4242-a714-54de4517a661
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-57d18c02-61d4-422c-a3d8-dec12c5e3d3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57d18c02-61d4-422c-a3d8-dec12c5e3d3d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-57d18c02-61d4-422c-a3d8-dec12c5e3d3d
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-1604a9c5-1220-4748-aae7-52819e22d594

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1604a9c5-1220-4748-aae7-52819e22d594
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1604a9c5-1220-4748-aae7-52819e22d594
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-e82cee62-df05-4f0a-9c5e-93366d2659eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e82cee62-df05-4f0a-9c5e-93366d2659eb
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e82cee62-df05-4f0a-9c5e-93366d2659eb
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-80670d6f-b3fa-43c4-b1fa-d80f05966ad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80670d6f-b3fa-43c4-b1fa-d80f05966ad5
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-80670d6f-b3fa-43c4-b1fa-d80f05966ad5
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed838781-699d-4b8f-b34b-d94a22fb9b80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed838781-699d-4b8f-b34b-d94a22fb9b80
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed838781-699d-4b8f-b34b-d94a22fb9b80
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ced2e6c-3afe-4950-ba11-351d0945edb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ced2e6c-3afe-4950-ba11-351d0945edb8
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ced2e6c-3afe-4950-ba11-351d0945edb8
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ad2fe15-5eb6-4638-b95a-b1aeb950669e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ad2fe15-5eb6-4638-b95a-b1aeb950669e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ad2fe15-5eb6-4638-b95a-b1aeb950669e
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-640c2207-0402-4ea3-85d4-8b51317bad62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-640c2207-0402-4ea3-85d4-8b51317bad62
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-640c2207-0402-4ea3-85d4-8b51317bad62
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-64548416-7ba3-4ab7-bbd7-9779f587edb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64548416-7ba3-4ab7-bbd7-9779f587edb0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-64548416-7ba3-4ab7-bbd7-9779f587edb0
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-6fe009ac-1abc-447f-b586-7b6fa1da6a8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe009ac-1abc-447f-b586-7b6fa1da6a8a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fe009ac-1abc-447f-b586-7b6fa1da6a8a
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-efaa6edc-11f2-44c8-831e-61582d3feae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efaa6edc-11f2-44c8-831e-61582d3feae6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-efaa6edc-11f2-44c8-831e-61582d3feae6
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-052bd365-7ba9-4acf-bf8b-d7a7a3625163

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-052bd365-7ba9-4acf-bf8b-d7a7a3625163
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-052bd365-7ba9-4acf-bf8b-d7a7a3625163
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-11922fea-2283-4d1f-8f11-7045807437ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11922fea-2283-4d1f-8f11-7045807437ae
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-11922fea-2283-4d1f-8f11-7045807437ae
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc8929b7-4d6d-42bb-892d-9ed822df67cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc8929b7-4d6d-42bb-892d-9ed822df67cb
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc8929b7-4d6d-42bb-892d-9ed822df67cb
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-e949605f-9899-44e1-a142-80902e5d9081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e949605f-9899-44e1-a142-80902e5d9081
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e949605f-9899-44e1-a142-80902e5d9081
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-a117fdae-4bd6-4205-bfc7-f42bfab9fc0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a117fdae-4bd6-4205-bfc7-f42bfab9fc0f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a117fdae-4bd6-4205-bfc7-f42bfab9fc0f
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f614173-cc24-40bc-aac4-a68e7772b470

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f614173-cc24-40bc-aac4-a68e7772b470
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f614173-cc24-40bc-aac4-a68e7772b470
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-332da328-534e-4593-bbb8-30ecf06ef5fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-332da328-534e-4593-bbb8-30ecf06ef5fc
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-332da328-534e-4593-bbb8-30ecf06ef5fc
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-25ada1c3-4dbe-4b8a-85a9-9870e1e22307

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25ada1c3-4dbe-4b8a-85a9-9870e1e22307
Content-Type: application/json

--- response: 429 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25ada1c3-4dbe-4b8a-85a9-9870e1e22307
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-25ada1c3-4dbe-4b8a-85a9-9870e1e22307"}
```

## 65. POST /v1/auth/token

```text
#65 POST http://localhost:7070/v1/auth/token
correlation: qa-0980f4f0-c75c-47d8-908e-559e2d1d00e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0980f4f0-c75c-47d8-908e-559e2d1d00e1
Content-Type: application/json

--- request body ---
{"handle":"qa-7d23cea5c159","password":"****"}

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0980f4f0-c75c-47d8-908e-559e2d1d00e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/auth/token","correlationId":"qa-0980f4f0-c75c-47d8-908e-559e2d1d00e1"}
```

## 66. POST /v1/accounts

```text
#66 POST http://localhost:7070/v1/accounts
correlation: qa-942b5530-5f2d-43ad-8ff3-764ab503f122

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-942b5530-5f2d-43ad-8ff3-764ab503f122
Content-Type: application/json

--- request body ---
{"handle":"qa-381eef7894a0","displayName":"QA 381eef7894a0","password":"****","region":"eu"}

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-942b5530-5f2d-43ad-8ff3-764ab503f122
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts","correlationId":"qa-942b5530-5f2d-43ad-8ff3-764ab503f122"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-bcf4944c-ba88-4c2d-bb62-c5cdb7fabc27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf4944c-ba88-4c2d-bb62-c5cdb7fabc27
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcf4944c-ba88-4c2d-bb62-c5cdb7fabc27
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bcf4944c-ba88-4c2d-bb62-c5cdb7fabc27"}
```

## 68. PATCH /v1/accounts/me

```text
#68 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-abd789e9-1c85-4ac1-a5a9-52ce7384187e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abd789e9-1c85-4ac1-a5a9-52ce7384187e
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-abd789e9-1c85-4ac1-a5a9-52ce7384187e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-abd789e9-1c85-4ac1-a5a9-52ce7384187e"}
```

## 69. DELETE /v1/accounts/me

```text
#69 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6a029ad-68a6-435f-a57e-67cee1e66708

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6a029ad-68a6-435f-a57e-67cee1e66708
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6a029ad-68a6-435f-a57e-67cee1e66708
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d6a029ad-68a6-435f-a57e-67cee1e66708"}
```

## 70. GET /v1/accounts/{handle}

```text
#70 GET http://localhost:7070/v1/accounts/qa-7d23cea5c159
correlation: qa-fc43f0f1-ab3d-442f-a732-733057b746f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc43f0f1-ab3d-442f-a732-733057b746f9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc43f0f1-ab3d-442f-a732-733057b746f9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/qa-7d23cea5c159","correlationId":"qa-fc43f0f1-ab3d-442f-a732-733057b746f9"}
```

## 71. POST /v1/conversations

```text
#71 POST http://localhost:7070/v1/conversations
correlation: qa-a14aba24-8a52-4efe-bfd2-76afd109a5e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a14aba24-8a52-4efe-bfd2-76afd109a5e1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7d23cea5c159","subject":"Probe","message":"Hi"}

--- response: 429 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a14aba24-8a52-4efe-bfd2-76afd109a5e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-a14aba24-8a52-4efe-bfd2-76afd109a5e1"}
```

## 72. GET /v1/conversations

```text
#72 GET http://localhost:7070/v1/conversations
correlation: qa-8a314227-8088-4d75-aeaf-3c852c8e5869

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a314227-8088-4d75-aeaf-3c852c8e5869
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a314227-8088-4d75-aeaf-3c852c8e5869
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations","correlationId":"qa-8a314227-8088-4d75-aeaf-3c852c8e5869"}
```

## 73. GET /v1/conversations/{id}

```text
#73 GET http://localhost:7070/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4
correlation: qa-9b2a79d9-e2ba-42c4-85b8-9c64e168517d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b2a79d9-e2ba-42c4-85b8-9c64e168517d
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b2a79d9-e2ba-42c4-85b8-9c64e168517d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4","correlationId":"qa-9b2a79d9-e2ba-42c4-85b8-9c64e168517d"}
```

## 74. GET /v1/conversations/{id}/messages

```text
#74 GET http://localhost:7070/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4/messages
correlation: qa-c9d6f954-f825-4cb9-99fe-1a925c25bf8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9d6f954-f825-4cb9-99fe-1a925c25bf8b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9d6f954-f825-4cb9-99fe-1a925c25bf8b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4/messages","correlationId":"qa-c9d6f954-f825-4cb9-99fe-1a925c25bf8b"}
```

## 75. POST /v1/conversations/{id}/messages

```text
#75 POST http://localhost:7070/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4/messages
correlation: qa-a90eeba0-367b-49d9-b604-ffbcaf2d8856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90eeba0-367b-49d9-b604-ffbcaf2d8856
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a90eeba0-367b-49d9-b604-ffbcaf2d8856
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4/messages","correlationId":"qa-a90eeba0-367b-49d9-b604-ffbcaf2d8856"}
```

## 76. POST /v1/conversations/{id}/read

```text
#76 POST http://localhost:7070/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4/read
correlation: qa-78ceb0ef-7d7e-44ab-863a-ac0fdc938a1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78ceb0ef-7d7e-44ab-863a-ac0fdc938a1e
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78ceb0ef-7d7e-44ab-863a-ac0fdc938a1e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4/read","correlationId":"qa-78ceb0ef-7d7e-44ab-863a-ac0fdc938a1e"}
```

## 77. POST /v1/conversations/{id}/close

```text
#77 POST http://localhost:7070/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4/close
correlation: qa-2fe20ba9-d172-41e3-90f1-344fe060d51c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe20ba9-d172-41e3-90f1-344fe060d51c
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2fe20ba9-d172-41e3-90f1-344fe060d51c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/conversations/cnv_c8b40a8c-86ef-423b-9424-ee77896951e4/close","correlationId":"qa-2fe20ba9-d172-41e3-90f1-344fe060d51c"}
```

## 78. GET /v1/credits/balance

```text
#78 GET http://localhost:7070/v1/credits/balance
correlation: qa-7be3883b-9b38-443c-b1aa-553866887736

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7be3883b-9b38-443c-b1aa-553866887736
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7be3883b-9b38-443c-b1aa-553866887736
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/balance","correlationId":"qa-7be3883b-9b38-443c-b1aa-553866887736"}
```

## 79. GET /v1/credits/ledger

```text
#79 GET http://localhost:7070/v1/credits/ledger
correlation: qa-bf4d8ba3-ec37-4922-af30-cc02a726cc8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf4d8ba3-ec37-4922-af30-cc02a726cc8b
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf4d8ba3-ec37-4922-af30-cc02a726cc8b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/ledger","correlationId":"qa-bf4d8ba3-ec37-4922-af30-cc02a726cc8b"}
```

## 80. POST /v1/credits/purchases

```text
#80 POST http://localhost:7070/v1/credits/purchases
correlation: qa-16af7dfb-aa4c-435c-9f7c-4b1333b273a9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-46dfd35cc6e94d72a9f5ed9d25991adb
X-Correlation-Id: qa-16af7dfb-aa4c-435c-9f7c-4b1333b273a9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 429 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16af7dfb-aa4c-435c-9f7c-4b1333b273a9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/credits/purchases","correlationId":"qa-16af7dfb-aa4c-435c-9f7c-4b1333b273a9"}
```

## 81. GET /v1/admin/stats

```text
#81 GET http://localhost:7070/v1/admin/stats
correlation: qa-b8a17b8f-0393-4ff8-b4de-8bbea147a5be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8a17b8f-0393-4ff8-b4de-8bbea147a5be
Content-Type: application/json

--- response: 429 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8a17b8f-0393-4ff8-b4de-8bbea147a5be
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/admin/stats","correlationId":"qa-b8a17b8f-0393-4ff8-b4de-8bbea147a5be"}
```

## 82. GET /v1/accounts/me

```text
#82 GET http://localhost:7070/v1/accounts/me
correlation: qa-32dbe554-5ee0-4d7b-8c23-c2c407ca513f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32dbe554-5ee0-4d7b-8c23-c2c407ca513f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-32dbe554-5ee0-4d7b-8c23-c2c407ca513f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-32dbe554-5ee0-4d7b-8c23-c2c407ca513f"}
```

## 83. GET /v1/accounts/me

```text
#83 GET http://localhost:7070/v1/accounts/me
correlation: qa-b732e5cf-372b-4f18-a788-3e507e009fa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b732e5cf-372b-4f18-a788-3e507e009fa4
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b732e5cf-372b-4f18-a788-3e507e009fa4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b732e5cf-372b-4f18-a788-3e507e009fa4"}
```

## 84. GET /v1/accounts/me

```text
#84 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4be23f1-24db-4e66-83ca-a6f1a4c7c30a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4be23f1-24db-4e66-83ca-a6f1a4c7c30a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4be23f1-24db-4e66-83ca-a6f1a4c7c30a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d4be23f1-24db-4e66-83ca-a6f1a4c7c30a"}
```

## 85. GET /v1/accounts/me

```text
#85 GET http://localhost:7070/v1/accounts/me
correlation: qa-d23c4fae-f5fa-49ed-a339-072255cd855d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d23c4fae-f5fa-49ed-a339-072255cd855d
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d23c4fae-f5fa-49ed-a339-072255cd855d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d23c4fae-f5fa-49ed-a339-072255cd855d"}
```

## 86. GET /v1/accounts/me

```text
#86 GET http://localhost:7070/v1/accounts/me
correlation: qa-b145562c-93cb-48bf-ad53-45d7abf9e029

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b145562c-93cb-48bf-ad53-45d7abf9e029
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b145562c-93cb-48bf-ad53-45d7abf9e029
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b145562c-93cb-48bf-ad53-45d7abf9e029"}
```

## 87. GET /v1/accounts/me

```text
#87 GET http://localhost:7070/v1/accounts/me
correlation: qa-2aabf756-5fec-4cfa-a633-eb05179b7d25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2aabf756-5fec-4cfa-a633-eb05179b7d25
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2aabf756-5fec-4cfa-a633-eb05179b7d25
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2aabf756-5fec-4cfa-a633-eb05179b7d25"}
```

## 88. GET /v1/accounts/me

```text
#88 GET http://localhost:7070/v1/accounts/me
correlation: qa-f06ffa60-a5cd-4bc4-9a9f-e14a0abd11f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f06ffa60-a5cd-4bc4-9a9f-e14a0abd11f0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f06ffa60-a5cd-4bc4-9a9f-e14a0abd11f0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f06ffa60-a5cd-4bc4-9a9f-e14a0abd11f0"}
```

## 89. GET /v1/accounts/me

```text
#89 GET http://localhost:7070/v1/accounts/me
correlation: qa-88137b9d-23b6-41ef-a03a-b0b9379e708b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88137b9d-23b6-41ef-a03a-b0b9379e708b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88137b9d-23b6-41ef-a03a-b0b9379e708b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-88137b9d-23b6-41ef-a03a-b0b9379e708b"}
```

## 90. GET /v1/accounts/me

```text
#90 GET http://localhost:7070/v1/accounts/me
correlation: qa-942d32e5-8df5-4227-b9e2-dc45d4901792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-942d32e5-8df5-4227-b9e2-dc45d4901792
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-942d32e5-8df5-4227-b9e2-dc45d4901792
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-942d32e5-8df5-4227-b9e2-dc45d4901792"}
```

## 91. GET /v1/accounts/me

```text
#91 GET http://localhost:7070/v1/accounts/me
correlation: qa-522663bb-741a-48e2-b1c6-adbc7f83cde2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-522663bb-741a-48e2-b1c6-adbc7f83cde2
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-522663bb-741a-48e2-b1c6-adbc7f83cde2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-522663bb-741a-48e2-b1c6-adbc7f83cde2"}
```

## 92. GET /v1/accounts/me

```text
#92 GET http://localhost:7070/v1/accounts/me
correlation: qa-476b5768-2e60-4042-add6-5823b2259fe4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-476b5768-2e60-4042-add6-5823b2259fe4
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-476b5768-2e60-4042-add6-5823b2259fe4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-476b5768-2e60-4042-add6-5823b2259fe4"}
```

## 93. GET /v1/accounts/me

```text
#93 GET http://localhost:7070/v1/accounts/me
correlation: qa-c5086482-00a0-4739-9604-cb84bd26774c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5086482-00a0-4739-9604-cb84bd26774c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5086482-00a0-4739-9604-cb84bd26774c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c5086482-00a0-4739-9604-cb84bd26774c"}
```

## 94. GET /v1/accounts/me

```text
#94 GET http://localhost:7070/v1/accounts/me
correlation: qa-9701745f-de54-4298-b645-0beac59fb954

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9701745f-de54-4298-b645-0beac59fb954
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9701745f-de54-4298-b645-0beac59fb954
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9701745f-de54-4298-b645-0beac59fb954"}
```

## 95. GET /v1/accounts/me

```text
#95 GET http://localhost:7070/v1/accounts/me
correlation: qa-65de0929-80c4-4668-8ddf-1f650706aded

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65de0929-80c4-4668-8ddf-1f650706aded
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65de0929-80c4-4668-8ddf-1f650706aded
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-65de0929-80c4-4668-8ddf-1f650706aded"}
```

## 96. GET /v1/accounts/me

```text
#96 GET http://localhost:7070/v1/accounts/me
correlation: qa-25fea7ce-ba19-463a-b219-55e3daf1b6cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25fea7ce-ba19-463a-b219-55e3daf1b6cb
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25fea7ce-ba19-463a-b219-55e3daf1b6cb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-25fea7ce-ba19-463a-b219-55e3daf1b6cb"}
```

## 97. GET /v1/accounts/me

```text
#97 GET http://localhost:7070/v1/accounts/me
correlation: qa-81e4f7e1-93ab-4f66-a661-a6513f10244a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81e4f7e1-93ab-4f66-a661-a6513f10244a
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81e4f7e1-93ab-4f66-a661-a6513f10244a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-81e4f7e1-93ab-4f66-a661-a6513f10244a"}
```

## 98. GET /v1/accounts/me

```text
#98 GET http://localhost:7070/v1/accounts/me
correlation: qa-c553a47c-24ae-499b-918a-fb62fded0cb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c553a47c-24ae-499b-918a-fb62fded0cb1
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-c553a47c-24ae-499b-918a-fb62fded0cb1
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

{"id":"acc_3183dae8-12ab-4504-926c-2b9ed8659f62","handle":"qa-7d23cea5c159","displayName":"QA 7d23cea5c159","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.041126941Z"}
```

## 99. POST /v1/auth/token

```text
#99 POST http://localhost:7070/v1/auth/token
correlation: qa-96eadcfc-cbbc-4e27-90ab-6aa850dba347

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96eadcfc-cbbc-4e27-90ab-6aa850dba347
Content-Type: application/json

--- request body ---
{"handle":"qa-cd236950997b","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-96eadcfc-cbbc-4e27-90ab-6aa850dba347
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d028ba70-ae28-405d-9d05-9d594b3da759"}
```

## 100. DELETE /v1/accounts/me

```text
#100 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75c087f6-8868-47a2-9073-d58e3e000d4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75c087f6-8868-47a2-9073-d58e3e000d4e
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75c087f6-8868-47a2-9073-d58e3e000d4e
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
correlation: qa-e7c59e06-d904-43e7-b818-be9e40ee548b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7c59e06-d904-43e7-b818-be9e40ee548b
Content-Type: application/json

--- request body ---
{"handle":"qa-cd236950997b","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7c59e06-d904-43e7-b818-be9e40ee548b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e7c59e06-d904-43e7-b818-be9e40ee548b"}
```

## 102. DELETE /v1/accounts/me

```text
#102 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24570fa8-0773-4456-a4fa-bbd8bce0bf11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24570fa8-0773-4456-a4fa-bbd8bce0bf11
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24570fa8-0773-4456-a4fa-bbd8bce0bf11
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
correlation: qa-fcfec8af-fd93-4eb6-a796-dd464e20e5a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcfec8af-fd93-4eb6-a796-dd464e20e5a2
Content-Type: application/json

--- request body ---
{"handle":"qa-7d23cea5c159","password":"****"}

--- response: 401 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fcfec8af-fd93-4eb6-a796-dd464e20e5a2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fcfec8af-fd93-4eb6-a796-dd464e20e5a2"}
```
