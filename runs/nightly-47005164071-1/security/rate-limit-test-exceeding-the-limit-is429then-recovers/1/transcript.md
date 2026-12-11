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
| 1 | `POST /v1/accounts` | 201 | 378 | `qa-44bcbee9-43ae-434c-873f-8fe5115f9aef` |
| 2 | `POST /v1/auth/token` | 200 | 113 | `qa-74e8b889-1bd6-486e-8b67-31a4d13d1294` |
| 3 | `GET /v1/accounts/me` | 200 | 88 | `qa-d4688426-62f3-4597-97db-6e8eee57671b` |
| 4 | `GET /v1/accounts/me` | 200 | 19 | `qa-7008972a-6161-4caa-aa87-b7cda6005880` |
| 5 | `GET /v1/accounts/me` | 200 | 25 | `qa-5fb9247b-393b-4e22-91d6-9fa7005fb815` |
| 6 | `GET /v1/accounts/me` | 200 | 36 | `qa-c4933529-9d5f-49bb-acd1-69a90c6815b3` |
| 7 | `GET /v1/accounts/me` | 200 | 10 | `qa-01b5d623-dadb-4a4f-8d5c-d9e4c433314c` |
| 8 | `GET /v1/accounts/me` | 200 | 10 | `qa-e821be58-43fa-42af-8f21-19cb743d4799` |
| 9 | `GET /v1/accounts/me` | 200 | 12 | `qa-8964176e-d485-4e17-bb3b-157bbe4c9fc3` |
| 10 | `GET /v1/accounts/me` | 200 | 15 | `qa-f06d2426-59dd-44fd-92aa-aa94db5ca0aa` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-b4156e39-be86-4690-89a8-e78f3d096af0` |
| 12 | `GET /v1/accounts/me` | 200 | 8 | `qa-7a62c98c-0db6-485f-8108-a223745bd524` |
| 13 | `GET /v1/accounts/me` | 200 | 7 | `qa-ca051e43-bd4b-4498-88a4-a7f9c2cc4836` |
| 14 | `GET /v1/accounts/me` | 200 | 10 | `qa-730710e0-50be-4b67-8de0-3e1a95a0b442` |
| 15 | `GET /v1/accounts/me` | 200 | 12 | `qa-c4ca428e-5d19-4382-8040-a28d4f815264` |
| 16 | `GET /v1/accounts/me` | 200 | 9 | `qa-36d3d49d-99af-42b3-8746-d0713eb459b7` |
| 17 | `GET /v1/accounts/me` | 200 | 7 | `qa-ec7745da-89ae-4569-8c56-069a3a502b98` |
| 18 | `GET /v1/accounts/me` | 200 | 6 | `qa-7311c527-dcbc-41b2-8d35-d3cbd36e6388` |
| 19 | `GET /v1/accounts/me` | 200 | 9 | `qa-846e6929-37f8-4e65-b3e7-44d2e1e70290` |
| 20 | `GET /v1/accounts/me` | 200 | 9 | `qa-bd8ba63f-714b-4256-b614-fc8ca72fa178` |
| 21 | `GET /v1/accounts/me` | 200 | 8 | `qa-a836445c-f5cb-44a9-809a-8cc401074244` |
| 22 | `GET /v1/accounts/me` | 200 | 7 | `qa-c9c6aecd-5f6a-4aeb-8e6c-b4616c6df8aa` |
| 23 | `GET /v1/accounts/me` | 200 | 9 | `qa-1ce1780d-e5e9-4398-b8fe-ddbd0a488949` |
| 24 | `GET /v1/accounts/me` | 200 | 16 | `qa-d138aab7-09c7-4177-95e8-a83fce3c1dc6` |
| 25 | `GET /v1/accounts/me` | 200 | 8 | `qa-2b9b11b4-8b3c-4a54-a890-9dc566f93f6c` |
| 26 | `GET /v1/accounts/me` | 200 | 10 | `qa-90de9255-b6c1-4a4e-a42d-e623d3c5a2c6` |
| 27 | `GET /v1/accounts/me` | 200 | 9 | `qa-c9c296e2-7037-459a-9c8e-8d5e13c20ed7` |
| 28 | `GET /v1/accounts/me` | 200 | 6 | `qa-74ad5180-5339-4258-8096-4abc025417fa` |
| 29 | `GET /v1/accounts/me` | 200 | 5 | `qa-25bc4c5f-5ef7-45d5-a9fe-57a7c77be83c` |
| 30 | `GET /v1/accounts/me` | 200 | 7 | `qa-67b30609-7da4-4187-b850-b3d3c50529d7` |
| 31 | `GET /v1/accounts/me` | 200 | 6 | `qa-52c4ac6d-a141-4581-878b-38ae82e3e1a1` |
| 32 | `GET /v1/accounts/me` | 200 | 7 | `qa-41707b81-f6a7-410f-8cfa-05bc2e4f6afc` |
| 33 | `GET /v1/accounts/me` | 200 | 6 | `qa-48e177be-3d19-4b35-bb0d-4b3ba4472fc7` |
| 34 | `GET /v1/accounts/me` | 200 | 8 | `qa-022265c7-e113-4379-905c-e7d61782e4ce` |
| 35 | `GET /v1/accounts/me` | 200 | 8 | `qa-ae8c9c75-7cde-4484-b08c-2a913d0dce71` |
| 36 | `GET /v1/accounts/me` | 200 | 6 | `qa-fd1f377e-3120-4b52-9a56-05926026a9da` |
| 37 | `GET /v1/accounts/me` | 200 | 9 | `qa-951be7e0-5f18-43ee-99be-c6ee4f3869a8` |
| 38 | `GET /v1/accounts/me` | 200 | 5 | `qa-5a8b5be3-a370-44e0-a2bd-14f499ec0c70` |
| 39 | `GET /v1/accounts/me` | 200 | 6 | `qa-2c113357-2bc7-4b7c-8e71-67b778c05364` |
| 40 | `GET /v1/accounts/me` | 200 | 7 | `qa-b83120c9-452f-40fb-961b-a84dcdb0e75f` |
| 41 | `GET /v1/accounts/me` | 200 | 5 | `qa-36a72061-6a56-4792-a02c-69aeb08ad0b7` |
| 42 | `GET /v1/accounts/me` | 200 | 8 | `qa-37c5c17e-5d07-473e-ae16-b26e7337fa75` |
| 43 | `GET /v1/accounts/me` | 200 | 28 | `qa-cdd510ca-750b-4a32-99df-e8a14d00343a` |
| 44 | `GET /v1/accounts/me` | 200 | 7 | `qa-aaf17666-6d75-4389-b7af-b594bb31201f` |
| 45 | `GET /v1/accounts/me` | 200 | 9 | `qa-10d1141f-5f29-42bf-aa18-f25ed378e915` |
| 46 | `GET /v1/accounts/me` | 200 | 20 | `qa-eda7f3ef-8b0d-46f4-8cd0-d2ac9f7d1f47` |
| 47 | `GET /v1/accounts/me` | 200 | 7 | `qa-ca9ffae8-cb60-4b55-bbc4-683e70a2ea8d` |
| 48 | `GET /v1/accounts/me` | 200 | 5 | `qa-53e9f1f0-05a5-407d-97a7-70a76d848cef` |
| 49 | `GET /v1/accounts/me` | 200 | 13 | `qa-c85c1574-74c8-4df4-9076-1ef834ced2f9` |
| 50 | `GET /v1/accounts/me` | 200 | 9 | `qa-6a8208ee-4ccd-42d8-9192-f7845997c005` |
| 51 | `GET /v1/accounts/me` | 200 | 25 | `qa-de183654-a7dd-4e52-9e4c-55d32933174c` |
| 52 | `GET /v1/accounts/me` | 200 | 9 | `qa-28aa3217-caca-4f4e-a9a0-584e8e1aec58` |
| 53 | `GET /v1/accounts/me` | 200 | 6 | `qa-ef1dd3ac-8daf-461f-93ef-0cebb4d30ce2` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-adf65c74-3d74-4d1c-abb3-a7e24e35f80f` |
| 55 | `GET /v1/accounts/me` | 200 | 6 | `qa-b58bb99e-1e3a-46ea-b65c-e0cd193e45c6` |
| 56 | `GET /v1/accounts/me` | 200 | 8 | `qa-3aaab71f-12a3-4b6e-b36f-5a69d3eb1cae` |
| 57 | `GET /v1/accounts/me` | 200 | 5 | `qa-51f20754-c75f-43cf-8226-16e75ba51419` |
| 58 | `GET /v1/accounts/me` | 200 | 6 | `qa-cc012ffb-db87-49ca-8ba0-4b2058e4832f` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-97049bca-6d53-4e15-84ac-5be3894035bc` |
| 60 | `GET /v1/accounts/me` | 200 | 5 | `qa-a6226969-d441-4f2b-893f-c18b342af04f` |
| 61 | `GET /v1/accounts/me` | 200 | 7 | `qa-36fc098d-5316-4e65-ab22-8ff53c81b88d` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-fb4fec57-30b0-4983-a4c7-a84c645c9229` |
| 63 | `GET /v1/accounts/me` | 429 | 6 | `qa-9c4f8726-1707-4aa3-acb5-5c0d31c8082e` |
| 64 | `GET /v1/accounts/me` | 429 | 4 | `qa-5a20a8cf-3629-4e49-9bf9-3c0b20b96339` |
| 65 | `GET /v1/accounts/me` | 429 | 4 | `qa-c943e17d-d5ee-4921-8812-2b7e2a3f9b13` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-992b2c40-b6df-4072-84b3-c7f412d97b4c` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-bcccfab5-f2d0-4e43-9913-99680ad253ae` |
| 68 | `GET /v1/accounts/me` | 429 | 5 | `qa-ed0cf5ee-7fbd-4fcd-bf4b-4ac3153d3769` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-c48df711-7a12-47c8-8274-54773d1490d0` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-0c16fa7f-1b82-4d34-b3ea-8d7cfa7a672d` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-554b3712-a826-4958-ae52-f06f09d12e48` |
| 72 | `GET /v1/accounts/me` | 429 | 5 | `qa-3ef461db-30bd-4974-a92a-6ac003315361` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-bafb0f62-1bf5-41a2-8eaf-5735fe699516` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-85b73016-95fa-49ac-b62b-e80d620a7cd0` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-f382fa42-9d4e-4f15-b9b7-c0b403437dc1` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-e86af5a8-b329-4ba7-affc-9649b2315813` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-56b0040d-7592-4027-a52f-f815e3367332` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-724c83b1-6609-447e-9fef-9bc47a77d839` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-c992650b-3236-4009-b627-3f15c82371ef` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-617d43f2-cdd8-46c2-a8ab-4c7c5d6aa321` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-95dbf6d0-5c54-44c9-907a-4a06f9272aec` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-8ea227fe-cddc-49a0-98a4-c7453aa348bc` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-c20a8597-d360-411f-950d-88a5c9a02ff9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-44bcbee9-43ae-434c-873f-8fe5115f9aef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44bcbee9-43ae-434c-873f-8fe5115f9aef
Content-Type: application/json

--- request body ---
{"handle":"qa-d4f697158113","displayName":"QA d4f697158113","password":"****","region":"eu"}

--- response: 201 in 378 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-44bcbee9-43ae-434c-873f-8fe5115f9aef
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
Location: /v1/accounts/qa-d4f697158113
X-Served-Region: eu
Content-Length: 181

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-74e8b889-1bd6-486e-8b67-31a4d13d1294

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74e8b889-1bd6-486e-8b67-31a4d13d1294
Content-Type: application/json

--- request body ---
{"handle":"qa-d4f697158113","password":"****"}

--- response: 200 in 113 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-74e8b889-1bd6-486e-8b67-31a4d13d1294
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4688426-62f3-4597-97db-6e8eee57671b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4688426-62f3-4597-97db-6e8eee57671b
Content-Type: application/json

--- response: 200 in 88 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4688426-62f3-4597-97db-6e8eee57671b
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-7008972a-6161-4caa-aa87-b7cda6005880

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7008972a-6161-4caa-aa87-b7cda6005880
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-7008972a-6161-4caa-aa87-b7cda6005880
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-5fb9247b-393b-4e22-91d6-9fa7005fb815

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fb9247b-393b-4e22-91d6-9fa7005fb815
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fb9247b-393b-4e22-91d6-9fa7005fb815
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-c4933529-9d5f-49bb-acd1-69a90c6815b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4933529-9d5f-49bb-acd1-69a90c6815b3
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4933529-9d5f-49bb-acd1-69a90c6815b3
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-01b5d623-dadb-4a4f-8d5c-d9e4c433314c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01b5d623-dadb-4a4f-8d5c-d9e4c433314c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-01b5d623-dadb-4a4f-8d5c-d9e4c433314c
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-e821be58-43fa-42af-8f21-19cb743d4799

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e821be58-43fa-42af-8f21-19cb743d4799
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e821be58-43fa-42af-8f21-19cb743d4799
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-8964176e-d485-4e17-bb3b-157bbe4c9fc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8964176e-d485-4e17-bb3b-157bbe4c9fc3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8964176e-d485-4e17-bb3b-157bbe4c9fc3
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-f06d2426-59dd-44fd-92aa-aa94db5ca0aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f06d2426-59dd-44fd-92aa-aa94db5ca0aa
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-f06d2426-59dd-44fd-92aa-aa94db5ca0aa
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4156e39-be86-4690-89a8-e78f3d096af0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4156e39-be86-4690-89a8-e78f3d096af0
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4156e39-be86-4690-89a8-e78f3d096af0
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a62c98c-0db6-485f-8108-a223745bd524

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a62c98c-0db6-485f-8108-a223745bd524
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a62c98c-0db6-485f-8108-a223745bd524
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca051e43-bd4b-4498-88a4-a7f9c2cc4836

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca051e43-bd4b-4498-88a4-a7f9c2cc4836
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca051e43-bd4b-4498-88a4-a7f9c2cc4836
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-730710e0-50be-4b67-8de0-3e1a95a0b442

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-730710e0-50be-4b67-8de0-3e1a95a0b442
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-730710e0-50be-4b67-8de0-3e1a95a0b442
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-c4ca428e-5d19-4382-8040-a28d4f815264

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4ca428e-5d19-4382-8040-a28d4f815264
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4ca428e-5d19-4382-8040-a28d4f815264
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-36d3d49d-99af-42b3-8746-d0713eb459b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36d3d49d-99af-42b3-8746-d0713eb459b7
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-36d3d49d-99af-42b3-8746-d0713eb459b7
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec7745da-89ae-4569-8c56-069a3a502b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec7745da-89ae-4569-8c56-069a3a502b98
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec7745da-89ae-4569-8c56-069a3a502b98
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-7311c527-dcbc-41b2-8d35-d3cbd36e6388

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7311c527-dcbc-41b2-8d35-d3cbd36e6388
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-7311c527-dcbc-41b2-8d35-d3cbd36e6388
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-846e6929-37f8-4e65-b3e7-44d2e1e70290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-846e6929-37f8-4e65-b3e7-44d2e1e70290
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-846e6929-37f8-4e65-b3e7-44d2e1e70290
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd8ba63f-714b-4256-b614-fc8ca72fa178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd8ba63f-714b-4256-b614-fc8ca72fa178
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd8ba63f-714b-4256-b614-fc8ca72fa178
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-a836445c-f5cb-44a9-809a-8cc401074244

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a836445c-f5cb-44a9-809a-8cc401074244
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a836445c-f5cb-44a9-809a-8cc401074244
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9c6aecd-5f6a-4aeb-8e6c-b4616c6df8aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9c6aecd-5f6a-4aeb-8e6c-b4616c6df8aa
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9c6aecd-5f6a-4aeb-8e6c-b4616c6df8aa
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ce1780d-e5e9-4398-b8fe-ddbd0a488949

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ce1780d-e5e9-4398-b8fe-ddbd0a488949
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ce1780d-e5e9-4398-b8fe-ddbd0a488949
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-d138aab7-09c7-4177-95e8-a83fce3c1dc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d138aab7-09c7-4177-95e8-a83fce3c1dc6
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-d138aab7-09c7-4177-95e8-a83fce3c1dc6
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b9b11b4-8b3c-4a54-a890-9dc566f93f6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b9b11b4-8b3c-4a54-a890-9dc566f93f6c
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b9b11b4-8b3c-4a54-a890-9dc566f93f6c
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-90de9255-b6c1-4a4e-a42d-e623d3c5a2c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90de9255-b6c1-4a4e-a42d-e623d3c5a2c6
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-90de9255-b6c1-4a4e-a42d-e623d3c5a2c6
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9c296e2-7037-459a-9c8e-8d5e13c20ed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9c296e2-7037-459a-9c8e-8d5e13c20ed7
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9c296e2-7037-459a-9c8e-8d5e13c20ed7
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-74ad5180-5339-4258-8096-4abc025417fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74ad5180-5339-4258-8096-4abc025417fa
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-74ad5180-5339-4258-8096-4abc025417fa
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-25bc4c5f-5ef7-45d5-a9fe-57a7c77be83c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25bc4c5f-5ef7-45d5-a9fe-57a7c77be83c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-25bc4c5f-5ef7-45d5-a9fe-57a7c77be83c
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-67b30609-7da4-4187-b850-b3d3c50529d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67b30609-7da4-4187-b850-b3d3c50529d7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-67b30609-7da4-4187-b850-b3d3c50529d7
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-52c4ac6d-a141-4581-878b-38ae82e3e1a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52c4ac6d-a141-4581-878b-38ae82e3e1a1
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-52c4ac6d-a141-4581-878b-38ae82e3e1a1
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-41707b81-f6a7-410f-8cfa-05bc2e4f6afc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41707b81-f6a7-410f-8cfa-05bc2e4f6afc
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-41707b81-f6a7-410f-8cfa-05bc2e4f6afc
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-48e177be-3d19-4b35-bb0d-4b3ba4472fc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48e177be-3d19-4b35-bb0d-4b3ba4472fc7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-48e177be-3d19-4b35-bb0d-4b3ba4472fc7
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-022265c7-e113-4379-905c-e7d61782e4ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-022265c7-e113-4379-905c-e7d61782e4ce
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-022265c7-e113-4379-905c-e7d61782e4ce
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae8c9c75-7cde-4484-b08c-2a913d0dce71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae8c9c75-7cde-4484-b08c-2a913d0dce71
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae8c9c75-7cde-4484-b08c-2a913d0dce71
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd1f377e-3120-4b52-9a56-05926026a9da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd1f377e-3120-4b52-9a56-05926026a9da
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd1f377e-3120-4b52-9a56-05926026a9da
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-951be7e0-5f18-43ee-99be-c6ee4f3869a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-951be7e0-5f18-43ee-99be-c6ee4f3869a8
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-951be7e0-5f18-43ee-99be-c6ee4f3869a8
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a8b5be3-a370-44e0-a2bd-14f499ec0c70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a8b5be3-a370-44e0-a2bd-14f499ec0c70
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a8b5be3-a370-44e0-a2bd-14f499ec0c70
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c113357-2bc7-4b7c-8e71-67b778c05364

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c113357-2bc7-4b7c-8e71-67b778c05364
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c113357-2bc7-4b7c-8e71-67b778c05364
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-b83120c9-452f-40fb-961b-a84dcdb0e75f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b83120c9-452f-40fb-961b-a84dcdb0e75f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b83120c9-452f-40fb-961b-a84dcdb0e75f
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-36a72061-6a56-4792-a02c-69aeb08ad0b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36a72061-6a56-4792-a02c-69aeb08ad0b7
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-36a72061-6a56-4792-a02c-69aeb08ad0b7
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-37c5c17e-5d07-473e-ae16-b26e7337fa75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37c5c17e-5d07-473e-ae16-b26e7337fa75
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-37c5c17e-5d07-473e-ae16-b26e7337fa75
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-cdd510ca-750b-4a32-99df-e8a14d00343a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdd510ca-750b-4a32-99df-e8a14d00343a
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdd510ca-750b-4a32-99df-e8a14d00343a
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-aaf17666-6d75-4389-b7af-b594bb31201f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaf17666-6d75-4389-b7af-b594bb31201f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaf17666-6d75-4389-b7af-b594bb31201f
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-10d1141f-5f29-42bf-aa18-f25ed378e915

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d1141f-5f29-42bf-aa18-f25ed378e915
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-10d1141f-5f29-42bf-aa18-f25ed378e915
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-eda7f3ef-8b0d-46f4-8cd0-d2ac9f7d1f47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda7f3ef-8b0d-46f4-8cd0-d2ac9f7d1f47
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-eda7f3ef-8b0d-46f4-8cd0-d2ac9f7d1f47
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca9ffae8-cb60-4b55-bbc4-683e70a2ea8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca9ffae8-cb60-4b55-bbc4-683e70a2ea8d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca9ffae8-cb60-4b55-bbc4-683e70a2ea8d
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-53e9f1f0-05a5-407d-97a7-70a76d848cef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53e9f1f0-05a5-407d-97a7-70a76d848cef
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-53e9f1f0-05a5-407d-97a7-70a76d848cef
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-c85c1574-74c8-4df4-9076-1ef834ced2f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c85c1574-74c8-4df4-9076-1ef834ced2f9
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c85c1574-74c8-4df4-9076-1ef834ced2f9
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a8208ee-4ccd-42d8-9192-f7845997c005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a8208ee-4ccd-42d8-9192-f7845997c005
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a8208ee-4ccd-42d8-9192-f7845997c005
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-de183654-a7dd-4e52-9e4c-55d32933174c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de183654-a7dd-4e52-9e4c-55d32933174c
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-de183654-a7dd-4e52-9e4c-55d32933174c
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-28aa3217-caca-4f4e-a9a0-584e8e1aec58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28aa3217-caca-4f4e-a9a0-584e8e1aec58
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-28aa3217-caca-4f4e-a9a0-584e8e1aec58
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef1dd3ac-8daf-461f-93ef-0cebb4d30ce2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef1dd3ac-8daf-461f-93ef-0cebb4d30ce2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef1dd3ac-8daf-461f-93ef-0cebb4d30ce2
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-adf65c74-3d74-4d1c-abb3-a7e24e35f80f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adf65c74-3d74-4d1c-abb3-a7e24e35f80f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-adf65c74-3d74-4d1c-abb3-a7e24e35f80f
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-b58bb99e-1e3a-46ea-b65c-e0cd193e45c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b58bb99e-1e3a-46ea-b65c-e0cd193e45c6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b58bb99e-1e3a-46ea-b65c-e0cd193e45c6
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-3aaab71f-12a3-4b6e-b36f-5a69d3eb1cae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aaab71f-12a3-4b6e-b36f-5a69d3eb1cae
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-3aaab71f-12a3-4b6e-b36f-5a69d3eb1cae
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-51f20754-c75f-43cf-8226-16e75ba51419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51f20754-c75f-43cf-8226-16e75ba51419
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-51f20754-c75f-43cf-8226-16e75ba51419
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc012ffb-db87-49ca-8ba0-4b2058e4832f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc012ffb-db87-49ca-8ba0-4b2058e4832f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc012ffb-db87-49ca-8ba0-4b2058e4832f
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-97049bca-6d53-4e15-84ac-5be3894035bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97049bca-6d53-4e15-84ac-5be3894035bc
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-97049bca-6d53-4e15-84ac-5be3894035bc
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6226969-d441-4f2b-893f-c18b342af04f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6226969-d441-4f2b-893f-c18b342af04f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6226969-d441-4f2b-893f-c18b342af04f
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-36fc098d-5316-4e65-ab22-8ff53c81b88d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36fc098d-5316-4e65-ab22-8ff53c81b88d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-36fc098d-5316-4e65-ab22-8ff53c81b88d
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb4fec57-30b0-4983-a4c7-a84c645c9229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb4fec57-30b0-4983-a4c7-a84c645c9229
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb4fec57-30b0-4983-a4c7-a84c645c9229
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c4f8726-1707-4aa3-acb5-5c0d31c8082e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c4f8726-1707-4aa3-acb5-5c0d31c8082e
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c4f8726-1707-4aa3-acb5-5c0d31c8082e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9c4f8726-1707-4aa3-acb5-5c0d31c8082e"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a20a8cf-3629-4e49-9bf9-3c0b20b96339

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a20a8cf-3629-4e49-9bf9-3c0b20b96339
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a20a8cf-3629-4e49-9bf9-3c0b20b96339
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5a20a8cf-3629-4e49-9bf9-3c0b20b96339"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-c943e17d-d5ee-4921-8812-2b7e2a3f9b13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c943e17d-d5ee-4921-8812-2b7e2a3f9b13
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c943e17d-d5ee-4921-8812-2b7e2a3f9b13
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c943e17d-d5ee-4921-8812-2b7e2a3f9b13"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-992b2c40-b6df-4072-84b3-c7f412d97b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-992b2c40-b6df-4072-84b3-c7f412d97b4c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-992b2c40-b6df-4072-84b3-c7f412d97b4c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-992b2c40-b6df-4072-84b3-c7f412d97b4c"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-bcccfab5-f2d0-4e43-9913-99680ad253ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcccfab5-f2d0-4e43-9913-99680ad253ae
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcccfab5-f2d0-4e43-9913-99680ad253ae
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bcccfab5-f2d0-4e43-9913-99680ad253ae"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed0cf5ee-7fbd-4fcd-bf4b-4ac3153d3769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed0cf5ee-7fbd-4fcd-bf4b-4ac3153d3769
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed0cf5ee-7fbd-4fcd-bf4b-4ac3153d3769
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ed0cf5ee-7fbd-4fcd-bf4b-4ac3153d3769"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-c48df711-7a12-47c8-8274-54773d1490d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c48df711-7a12-47c8-8274-54773d1490d0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c48df711-7a12-47c8-8274-54773d1490d0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c48df711-7a12-47c8-8274-54773d1490d0"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c16fa7f-1b82-4d34-b3ea-8d7cfa7a672d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c16fa7f-1b82-4d34-b3ea-8d7cfa7a672d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c16fa7f-1b82-4d34-b3ea-8d7cfa7a672d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0c16fa7f-1b82-4d34-b3ea-8d7cfa7a672d"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-554b3712-a826-4958-ae52-f06f09d12e48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-554b3712-a826-4958-ae52-f06f09d12e48
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-554b3712-a826-4958-ae52-f06f09d12e48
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-554b3712-a826-4958-ae52-f06f09d12e48"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ef461db-30bd-4974-a92a-6ac003315361

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ef461db-30bd-4974-a92a-6ac003315361
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ef461db-30bd-4974-a92a-6ac003315361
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3ef461db-30bd-4974-a92a-6ac003315361"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-bafb0f62-1bf5-41a2-8eaf-5735fe699516

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bafb0f62-1bf5-41a2-8eaf-5735fe699516
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bafb0f62-1bf5-41a2-8eaf-5735fe699516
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bafb0f62-1bf5-41a2-8eaf-5735fe699516"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-85b73016-95fa-49ac-b62b-e80d620a7cd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85b73016-95fa-49ac-b62b-e80d620a7cd0
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85b73016-95fa-49ac-b62b-e80d620a7cd0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-85b73016-95fa-49ac-b62b-e80d620a7cd0"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-f382fa42-9d4e-4f15-b9b7-c0b403437dc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f382fa42-9d4e-4f15-b9b7-c0b403437dc1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f382fa42-9d4e-4f15-b9b7-c0b403437dc1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f382fa42-9d4e-4f15-b9b7-c0b403437dc1"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-e86af5a8-b329-4ba7-affc-9649b2315813

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e86af5a8-b329-4ba7-affc-9649b2315813
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e86af5a8-b329-4ba7-affc-9649b2315813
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e86af5a8-b329-4ba7-affc-9649b2315813"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-56b0040d-7592-4027-a52f-f815e3367332

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56b0040d-7592-4027-a52f-f815e3367332
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56b0040d-7592-4027-a52f-f815e3367332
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-56b0040d-7592-4027-a52f-f815e3367332"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-724c83b1-6609-447e-9fef-9bc47a77d839

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-724c83b1-6609-447e-9fef-9bc47a77d839
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-724c83b1-6609-447e-9fef-9bc47a77d839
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-724c83b1-6609-447e-9fef-9bc47a77d839"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-c992650b-3236-4009-b627-3f15c82371ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c992650b-3236-4009-b627-3f15c82371ef
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c992650b-3236-4009-b627-3f15c82371ef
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c992650b-3236-4009-b627-3f15c82371ef"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-617d43f2-cdd8-46c2-a8ab-4c7c5d6aa321

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-617d43f2-cdd8-46c2-a8ab-4c7c5d6aa321
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-617d43f2-cdd8-46c2-a8ab-4c7c5d6aa321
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-617d43f2-cdd8-46c2-a8ab-4c7c5d6aa321"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-95dbf6d0-5c54-44c9-907a-4a06f9272aec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95dbf6d0-5c54-44c9-907a-4a06f9272aec
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-95dbf6d0-5c54-44c9-907a-4a06f9272aec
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

{"id":"acc_94160ddd-8547-4c8a-bc27-54c2ccb1971b","handle":"qa-d4f697158113","displayName":"QA d4f697158113","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.987573293Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ea227fe-cddc-49a0-98a4-c7453aa348bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ea227fe-cddc-49a0-98a4-c7453aa348bc
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ea227fe-cddc-49a0-98a4-c7453aa348bc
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
correlation: qa-c20a8597-d360-411f-950d-88a5c9a02ff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c20a8597-d360-411f-950d-88a5c9a02ff9
Content-Type: application/json

--- request body ---
{"handle":"qa-d4f697158113","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c20a8597-d360-411f-950d-88a5c9a02ff9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c20a8597-d360-411f-950d-88a5c9a02ff9"}
```
