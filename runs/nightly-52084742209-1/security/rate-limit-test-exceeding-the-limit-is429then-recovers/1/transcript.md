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
| 1 | `POST /v1/accounts` | 201 | 410 | `qa-2e960723-4470-408f-87a7-e9814e77f1e0` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-f2dc63de-3956-4052-8280-84d112223cfa` |
| 3 | `GET /v1/accounts/me` | 200 | 41 | `qa-f414a35e-fdb4-4ed2-9f5c-215861353540` |
| 4 | `GET /v1/accounts/me` | 200 | 11 | `qa-170c02ce-67b6-4b0b-97f9-6b2906c1d681` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-e07515e3-bc7d-4715-bc44-1001a01c809e` |
| 6 | `GET /v1/accounts/me` | 200 | 14 | `qa-c7a42e75-3096-40f8-bce8-af2dda6e56e9` |
| 7 | `GET /v1/accounts/me` | 200 | 14 | `qa-9da3953b-ab6a-4041-96c8-1e737320313b` |
| 8 | `GET /v1/accounts/me` | 200 | 12 | `qa-33de2334-c979-4025-b886-aad0b6067817` |
| 9 | `GET /v1/accounts/me` | 200 | 11 | `qa-832dea00-e799-4233-babd-4d6e8317825d` |
| 10 | `GET /v1/accounts/me` | 200 | 6 | `qa-262c2692-e272-4756-9733-d1a4f63f7e3d` |
| 11 | `GET /v1/accounts/me` | 200 | 7 | `qa-a46b32b1-313b-4472-b812-93a1bc3aad1c` |
| 12 | `GET /v1/accounts/me` | 200 | 14 | `qa-8771433d-4d21-4409-afe3-a80733d3d984` |
| 13 | `GET /v1/accounts/me` | 200 | 7 | `qa-5cfde906-059b-4c74-ade4-83215a66835d` |
| 14 | `GET /v1/accounts/me` | 200 | 7 | `qa-80cd8f45-4c53-49ef-ac94-595974389529` |
| 15 | `GET /v1/accounts/me` | 200 | 8 | `qa-bec9a288-aa72-4da9-a046-f7e8f9265b51` |
| 16 | `GET /v1/accounts/me` | 200 | 13 | `qa-bc7b71d0-7911-4cc6-950e-5b4a4d304efc` |
| 17 | `GET /v1/accounts/me` | 200 | 6 | `qa-4963e3be-d3b1-44d0-bd47-b23824c892d5` |
| 18 | `GET /v1/accounts/me` | 200 | 8 | `qa-01e0802d-41af-45d1-b2d1-12dfd6fc8e24` |
| 19 | `GET /v1/accounts/me` | 200 | 26 | `qa-f0994ee9-79b1-4f00-956e-d6b1cf9c1d2c` |
| 20 | `GET /v1/accounts/me` | 200 | 11 | `qa-bbcd1a9d-f30f-4f35-b944-675b0c7ce547` |
| 21 | `GET /v1/accounts/me` | 200 | 11 | `qa-f68abfbe-e34c-43df-adf9-ad3d4842ffa5` |
| 22 | `GET /v1/accounts/me` | 200 | 9 | `qa-aa5eca2c-f430-4f4b-b391-12ee3e3d6aa5` |
| 23 | `GET /v1/accounts/me` | 200 | 9 | `qa-6d2160eb-c3e5-4d1c-bdfe-0093acb23938` |
| 24 | `GET /v1/accounts/me` | 200 | 8 | `qa-aa0f486b-a928-40a8-9a4b-c8efb6ac0cd3` |
| 25 | `GET /v1/accounts/me` | 200 | 7 | `qa-5226b9c3-4de3-457c-a7db-81840db0ff53` |
| 26 | `GET /v1/accounts/me` | 200 | 7 | `qa-3926d93c-5fbc-48e0-b95f-4ee4cf644756` |
| 27 | `GET /v1/accounts/me` | 200 | 10 | `qa-a5823527-0098-470c-9115-bf646195fed6` |
| 28 | `GET /v1/accounts/me` | 200 | 7 | `qa-2255e32e-1938-46ff-80fd-81ef6c09bbb4` |
| 29 | `GET /v1/accounts/me` | 200 | 14 | `qa-43c50dcb-ce94-46b6-ab46-4e3ef3a03313` |
| 30 | `GET /v1/accounts/me` | 200 | 8 | `qa-1e282fd7-2dbc-43cd-aefe-c2b68076a411` |
| 31 | `GET /v1/accounts/me` | 200 | 10 | `qa-0b2359b6-fabd-4539-b9bf-35f24f07857c` |
| 32 | `GET /v1/accounts/me` | 200 | 16 | `qa-0688d025-2db2-4480-94bc-276791dd03c5` |
| 33 | `GET /v1/accounts/me` | 200 | 9 | `qa-55e81901-90f2-4162-acb6-639d2022518e` |
| 34 | `GET /v1/accounts/me` | 200 | 10 | `qa-2ae3b6b1-fb38-48fa-ac96-77faa0455696` |
| 35 | `GET /v1/accounts/me` | 200 | 7 | `qa-6b99d350-a0ec-4774-b1c5-8036d79f5a28` |
| 36 | `GET /v1/accounts/me` | 200 | 13 | `qa-edf9997c-9c0f-4f27-97a9-a657796b8ab5` |
| 37 | `GET /v1/accounts/me` | 200 | 7 | `qa-cabbb1d4-05ef-4525-af56-ae06b99e0a3e` |
| 38 | `GET /v1/accounts/me` | 200 | 6 | `qa-3f648821-a0a1-47ab-ab6d-a65ed42b5fba` |
| 39 | `GET /v1/accounts/me` | 200 | 7 | `qa-3d8886f9-ba70-469f-a40c-f58b19e5aff2` |
| 40 | `GET /v1/accounts/me` | 200 | 14 | `qa-bd2d3501-2538-465e-ba81-03999ba75c8d` |
| 41 | `GET /v1/accounts/me` | 200 | 26 | `qa-deb5318e-e977-4bf5-a139-d1af37d692c5` |
| 42 | `GET /v1/accounts/me` | 200 | 9 | `qa-93c9b896-c6ab-4233-a8f2-0c6b8ea14e1b` |
| 43 | `GET /v1/accounts/me` | 200 | 10 | `qa-327d82e3-ff50-43cd-a1f1-d3293f2189d3` |
| 44 | `GET /v1/accounts/me` | 200 | 14 | `qa-9ee29de2-e41e-4760-a6f7-20fb2e712bfe` |
| 45 | `GET /v1/accounts/me` | 200 | 13 | `qa-12790e52-a3fc-4822-98bc-db6d4800fa8c` |
| 46 | `GET /v1/accounts/me` | 200 | 12 | `qa-c041b1ca-cf20-4402-8c72-553bba860011` |
| 47 | `GET /v1/accounts/me` | 200 | 24 | `qa-be2bffcb-56e2-4bb5-a9ca-2166ab84e29e` |
| 48 | `GET /v1/accounts/me` | 200 | 15 | `qa-3e08711d-4c1c-4735-b12a-d829bddb7799` |
| 49 | `GET /v1/accounts/me` | 200 | 15 | `qa-cd337368-b944-46ec-b667-8de7c41f687b` |
| 50 | `GET /v1/accounts/me` | 200 | 8 | `qa-872a9e5d-35d8-48d2-a51e-63f1cb4a49ef` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-44221f4e-0b4b-4f9f-a648-30243dd0524c` |
| 52 | `GET /v1/accounts/me` | 200 | 8 | `qa-b571add8-72ba-42ca-8471-f1d3866cb4a7` |
| 53 | `GET /v1/accounts/me` | 200 | 6 | `qa-bd7bb5f6-b859-4dc0-9016-120c4f0486f0` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-6ddd8a6f-e55e-47da-b43b-40d01daf2202` |
| 55 | `GET /v1/accounts/me` | 200 | 11 | `qa-c70e966e-e968-4623-af90-adf0c67f9a10` |
| 56 | `GET /v1/accounts/me` | 200 | 13 | `qa-fddef5a3-2845-499d-9e50-2432d8f54f27` |
| 57 | `GET /v1/accounts/me` | 200 | 6 | `qa-1acc695c-06de-465a-9361-e001e3f5513a` |
| 58 | `GET /v1/accounts/me` | 200 | 6 | `qa-c8590410-3ed2-4d41-a3b6-f2a86d0847ac` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-33d762b0-8b8a-4011-bcc2-576d2c981ba4` |
| 60 | `GET /v1/accounts/me` | 200 | 6 | `qa-8f57bfe2-ff59-43ee-925a-6d294c0f64b4` |
| 61 | `GET /v1/accounts/me` | 200 | 7 | `qa-183d75c1-ba84-4607-b738-c98527353225` |
| 62 | `GET /v1/accounts/me` | 200 | 4 | `qa-0379d528-bb3d-4f8f-ac5b-63145f9d63a5` |
| 63 | `GET /v1/accounts/me` | 429 | 5 | `qa-ccec2162-47d7-4a89-bea2-4d53b4b926bc` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-26f6bd3e-0f81-4035-942b-57fee86f4d51` |
| 65 | `GET /v1/accounts/me` | 429 | 6 | `qa-50aa902d-fd6d-4e29-84a4-b4dfa9e2a9d0` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-406741c4-a699-4855-afce-0da5236570fd` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-45f51064-01dc-46a9-b86f-2ff6cc476675` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-2f8e642e-8880-4b8d-bb79-7f31b4697886` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-2c807012-b915-4b32-a36f-3ed21a5917f1` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-df43e52d-b4c1-4b26-8e5a-af0e6a111082` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-bcaea1eb-90a1-450f-8446-af01f7d463ec` |
| 72 | `GET /v1/accounts/me` | 429 | 5 | `qa-371e180a-7428-4120-b7e0-de2ace8a7df4` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-8e398fae-ae3f-4803-ad7a-226a34b8a7da` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-cf205336-c432-4248-809b-ce3118e169a5` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-d6a4a11e-bd4a-43e4-b71f-0e354855e3fe` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-53bff557-db47-4ccb-95ec-400a33f1d1c0` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-f114493b-4227-428c-95ff-a389449e628b` |
| 78 | `GET /v1/accounts/me` | 429 | 5 | `qa-fee77027-0c2f-40bc-ab22-3972b64ec6cc` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-9426d7cb-e227-4274-b962-d3c44429b47e` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-b2ec0b3f-423f-47e2-8b93-53374644ae5b` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-86c2e7fa-1f2c-49cb-8dc6-1148e30f7178` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-4769350a-c846-4c6b-89c7-4230d141b29a` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-b09e2043-1c45-4f36-ad1c-7689ceb968d5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2e960723-4470-408f-87a7-e9814e77f1e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e960723-4470-408f-87a7-e9814e77f1e0
Content-Type: application/json

--- request body ---
{"handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","password":"****","region":"eu"}

--- response: 201 in 410 ms ---
Date: Sun, 27 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e960723-4470-408f-87a7-e9814e77f1e0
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
Location: /v1/accounts/qa-3ee029cb6046
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f2dc63de-3956-4052-8280-84d112223cfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2dc63de-3956-4052-8280-84d112223cfa
Content-Type: application/json

--- request body ---
{"handle":"qa-3ee029cb6046","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2dc63de-3956-4052-8280-84d112223cfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f414a35e-fdb4-4ed2-9f5c-215861353540

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f414a35e-fdb4-4ed2-9f5c-215861353540
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f414a35e-fdb4-4ed2-9f5c-215861353540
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-170c02ce-67b6-4b0b-97f9-6b2906c1d681

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-170c02ce-67b6-4b0b-97f9-6b2906c1d681
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-170c02ce-67b6-4b0b-97f9-6b2906c1d681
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-e07515e3-bc7d-4715-bc44-1001a01c809e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e07515e3-bc7d-4715-bc44-1001a01c809e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e07515e3-bc7d-4715-bc44-1001a01c809e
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-c7a42e75-3096-40f8-bce8-af2dda6e56e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7a42e75-3096-40f8-bce8-af2dda6e56e9
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7a42e75-3096-40f8-bce8-af2dda6e56e9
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-9da3953b-ab6a-4041-96c8-1e737320313b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9da3953b-ab6a-4041-96c8-1e737320313b
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9da3953b-ab6a-4041-96c8-1e737320313b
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-33de2334-c979-4025-b886-aad0b6067817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33de2334-c979-4025-b886-aad0b6067817
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-33de2334-c979-4025-b886-aad0b6067817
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-832dea00-e799-4233-babd-4d6e8317825d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-832dea00-e799-4233-babd-4d6e8317825d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-832dea00-e799-4233-babd-4d6e8317825d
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-262c2692-e272-4756-9733-d1a4f63f7e3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-262c2692-e272-4756-9733-d1a4f63f7e3d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-262c2692-e272-4756-9733-d1a4f63f7e3d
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-a46b32b1-313b-4472-b812-93a1bc3aad1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a46b32b1-313b-4472-b812-93a1bc3aad1c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a46b32b1-313b-4472-b812-93a1bc3aad1c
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-8771433d-4d21-4409-afe3-a80733d3d984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8771433d-4d21-4409-afe3-a80733d3d984
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-8771433d-4d21-4409-afe3-a80733d3d984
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-5cfde906-059b-4c74-ade4-83215a66835d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cfde906-059b-4c74-ade4-83215a66835d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cfde906-059b-4c74-ade4-83215a66835d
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-80cd8f45-4c53-49ef-ac94-595974389529

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80cd8f45-4c53-49ef-ac94-595974389529
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-80cd8f45-4c53-49ef-ac94-595974389529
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-bec9a288-aa72-4da9-a046-f7e8f9265b51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bec9a288-aa72-4da9-a046-f7e8f9265b51
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bec9a288-aa72-4da9-a046-f7e8f9265b51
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc7b71d0-7911-4cc6-950e-5b4a4d304efc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc7b71d0-7911-4cc6-950e-5b4a4d304efc
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc7b71d0-7911-4cc6-950e-5b4a4d304efc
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-4963e3be-d3b1-44d0-bd47-b23824c892d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4963e3be-d3b1-44d0-bd47-b23824c892d5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4963e3be-d3b1-44d0-bd47-b23824c892d5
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-01e0802d-41af-45d1-b2d1-12dfd6fc8e24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01e0802d-41af-45d1-b2d1-12dfd6fc8e24
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-01e0802d-41af-45d1-b2d1-12dfd6fc8e24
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0994ee9-79b1-4f00-956e-d6b1cf9c1d2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0994ee9-79b1-4f00-956e-d6b1cf9c1d2c
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0994ee9-79b1-4f00-956e-d6b1cf9c1d2c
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbcd1a9d-f30f-4f35-b944-675b0c7ce547

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbcd1a9d-f30f-4f35-b944-675b0c7ce547
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbcd1a9d-f30f-4f35-b944-675b0c7ce547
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-f68abfbe-e34c-43df-adf9-ad3d4842ffa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f68abfbe-e34c-43df-adf9-ad3d4842ffa5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f68abfbe-e34c-43df-adf9-ad3d4842ffa5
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa5eca2c-f430-4f4b-b391-12ee3e3d6aa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa5eca2c-f430-4f4b-b391-12ee3e3d6aa5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa5eca2c-f430-4f4b-b391-12ee3e3d6aa5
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d2160eb-c3e5-4d1c-bdfe-0093acb23938

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d2160eb-c3e5-4d1c-bdfe-0093acb23938
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d2160eb-c3e5-4d1c-bdfe-0093acb23938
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa0f486b-a928-40a8-9a4b-c8efb6ac0cd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa0f486b-a928-40a8-9a4b-c8efb6ac0cd3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa0f486b-a928-40a8-9a4b-c8efb6ac0cd3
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-5226b9c3-4de3-457c-a7db-81840db0ff53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5226b9c3-4de3-457c-a7db-81840db0ff53
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5226b9c3-4de3-457c-a7db-81840db0ff53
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-3926d93c-5fbc-48e0-b95f-4ee4cf644756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3926d93c-5fbc-48e0-b95f-4ee4cf644756
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3926d93c-5fbc-48e0-b95f-4ee4cf644756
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5823527-0098-470c-9115-bf646195fed6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5823527-0098-470c-9115-bf646195fed6
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5823527-0098-470c-9115-bf646195fed6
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-2255e32e-1938-46ff-80fd-81ef6c09bbb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2255e32e-1938-46ff-80fd-81ef6c09bbb4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2255e32e-1938-46ff-80fd-81ef6c09bbb4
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-43c50dcb-ce94-46b6-ab46-4e3ef3a03313

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43c50dcb-ce94-46b6-ab46-4e3ef3a03313
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-43c50dcb-ce94-46b6-ab46-4e3ef3a03313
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e282fd7-2dbc-43cd-aefe-c2b68076a411

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e282fd7-2dbc-43cd-aefe-c2b68076a411
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e282fd7-2dbc-43cd-aefe-c2b68076a411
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b2359b6-fabd-4539-b9bf-35f24f07857c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b2359b6-fabd-4539-b9bf-35f24f07857c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b2359b6-fabd-4539-b9bf-35f24f07857c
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-0688d025-2db2-4480-94bc-276791dd03c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0688d025-2db2-4480-94bc-276791dd03c5
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0688d025-2db2-4480-94bc-276791dd03c5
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-55e81901-90f2-4162-acb6-639d2022518e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55e81901-90f2-4162-acb6-639d2022518e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-55e81901-90f2-4162-acb6-639d2022518e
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ae3b6b1-fb38-48fa-ac96-77faa0455696

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ae3b6b1-fb38-48fa-ac96-77faa0455696
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ae3b6b1-fb38-48fa-ac96-77faa0455696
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-6b99d350-a0ec-4774-b1c5-8036d79f5a28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b99d350-a0ec-4774-b1c5-8036d79f5a28
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b99d350-a0ec-4774-b1c5-8036d79f5a28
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-edf9997c-9c0f-4f27-97a9-a657796b8ab5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edf9997c-9c0f-4f27-97a9-a657796b8ab5
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-edf9997c-9c0f-4f27-97a9-a657796b8ab5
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-cabbb1d4-05ef-4525-af56-ae06b99e0a3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cabbb1d4-05ef-4525-af56-ae06b99e0a3e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-cabbb1d4-05ef-4525-af56-ae06b99e0a3e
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f648821-a0a1-47ab-ab6d-a65ed42b5fba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f648821-a0a1-47ab-ab6d-a65ed42b5fba
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f648821-a0a1-47ab-ab6d-a65ed42b5fba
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-3d8886f9-ba70-469f-a40c-f58b19e5aff2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d8886f9-ba70-469f-a40c-f58b19e5aff2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d8886f9-ba70-469f-a40c-f58b19e5aff2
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd2d3501-2538-465e-ba81-03999ba75c8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd2d3501-2538-465e-ba81-03999ba75c8d
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd2d3501-2538-465e-ba81-03999ba75c8d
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-deb5318e-e977-4bf5-a139-d1af37d692c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-deb5318e-e977-4bf5-a139-d1af37d692c5
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-deb5318e-e977-4bf5-a139-d1af37d692c5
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-93c9b896-c6ab-4233-a8f2-0c6b8ea14e1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93c9b896-c6ab-4233-a8f2-0c6b8ea14e1b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-93c9b896-c6ab-4233-a8f2-0c6b8ea14e1b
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-327d82e3-ff50-43cd-a1f1-d3293f2189d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-327d82e3-ff50-43cd-a1f1-d3293f2189d3
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-327d82e3-ff50-43cd-a1f1-d3293f2189d3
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ee29de2-e41e-4760-a6f7-20fb2e712bfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ee29de2-e41e-4760-a6f7-20fb2e712bfe
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ee29de2-e41e-4760-a6f7-20fb2e712bfe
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-12790e52-a3fc-4822-98bc-db6d4800fa8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12790e52-a3fc-4822-98bc-db6d4800fa8c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-12790e52-a3fc-4822-98bc-db6d4800fa8c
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-c041b1ca-cf20-4402-8c72-553bba860011

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c041b1ca-cf20-4402-8c72-553bba860011
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c041b1ca-cf20-4402-8c72-553bba860011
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-be2bffcb-56e2-4bb5-a9ca-2166ab84e29e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be2bffcb-56e2-4bb5-a9ca-2166ab84e29e
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-be2bffcb-56e2-4bb5-a9ca-2166ab84e29e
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-3e08711d-4c1c-4735-b12a-d829bddb7799

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e08711d-4c1c-4735-b12a-d829bddb7799
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e08711d-4c1c-4735-b12a-d829bddb7799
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd337368-b944-46ec-b667-8de7c41f687b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd337368-b944-46ec-b667-8de7c41f687b
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd337368-b944-46ec-b667-8de7c41f687b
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-872a9e5d-35d8-48d2-a51e-63f1cb4a49ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-872a9e5d-35d8-48d2-a51e-63f1cb4a49ef
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-872a9e5d-35d8-48d2-a51e-63f1cb4a49ef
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-44221f4e-0b4b-4f9f-a648-30243dd0524c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44221f4e-0b4b-4f9f-a648-30243dd0524c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-44221f4e-0b4b-4f9f-a648-30243dd0524c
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-b571add8-72ba-42ca-8471-f1d3866cb4a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b571add8-72ba-42ca-8471-f1d3866cb4a7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b571add8-72ba-42ca-8471-f1d3866cb4a7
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd7bb5f6-b859-4dc0-9016-120c4f0486f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd7bb5f6-b859-4dc0-9016-120c4f0486f0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd7bb5f6-b859-4dc0-9016-120c4f0486f0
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ddd8a6f-e55e-47da-b43b-40d01daf2202

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ddd8a6f-e55e-47da-b43b-40d01daf2202
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ddd8a6f-e55e-47da-b43b-40d01daf2202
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-c70e966e-e968-4623-af90-adf0c67f9a10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c70e966e-e968-4623-af90-adf0c67f9a10
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c70e966e-e968-4623-af90-adf0c67f9a10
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-fddef5a3-2845-499d-9e50-2432d8f54f27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fddef5a3-2845-499d-9e50-2432d8f54f27
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-fddef5a3-2845-499d-9e50-2432d8f54f27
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-1acc695c-06de-465a-9361-e001e3f5513a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1acc695c-06de-465a-9361-e001e3f5513a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1acc695c-06de-465a-9361-e001e3f5513a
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8590410-3ed2-4d41-a3b6-f2a86d0847ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8590410-3ed2-4d41-a3b6-f2a86d0847ac
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8590410-3ed2-4d41-a3b6-f2a86d0847ac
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-33d762b0-8b8a-4011-bcc2-576d2c981ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33d762b0-8b8a-4011-bcc2-576d2c981ba4
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-33d762b0-8b8a-4011-bcc2-576d2c981ba4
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f57bfe2-ff59-43ee-925a-6d294c0f64b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f57bfe2-ff59-43ee-925a-6d294c0f64b4
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f57bfe2-ff59-43ee-925a-6d294c0f64b4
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-183d75c1-ba84-4607-b738-c98527353225

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-183d75c1-ba84-4607-b738-c98527353225
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-183d75c1-ba84-4607-b738-c98527353225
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-0379d528-bb3d-4f8f-ac5b-63145f9d63a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0379d528-bb3d-4f8f-ac5b-63145f9d63a5
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0379d528-bb3d-4f8f-ac5b-63145f9d63a5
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-ccec2162-47d7-4a89-bea2-4d53b4b926bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccec2162-47d7-4a89-bea2-4d53b4b926bc
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccec2162-47d7-4a89-bea2-4d53b4b926bc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ccec2162-47d7-4a89-bea2-4d53b4b926bc"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-26f6bd3e-0f81-4035-942b-57fee86f4d51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26f6bd3e-0f81-4035-942b-57fee86f4d51
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26f6bd3e-0f81-4035-942b-57fee86f4d51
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-26f6bd3e-0f81-4035-942b-57fee86f4d51"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-50aa902d-fd6d-4e29-84a4-b4dfa9e2a9d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50aa902d-fd6d-4e29-84a4-b4dfa9e2a9d0
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50aa902d-fd6d-4e29-84a4-b4dfa9e2a9d0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-50aa902d-fd6d-4e29-84a4-b4dfa9e2a9d0"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-406741c4-a699-4855-afce-0da5236570fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-406741c4-a699-4855-afce-0da5236570fd
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-406741c4-a699-4855-afce-0da5236570fd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-406741c4-a699-4855-afce-0da5236570fd"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-45f51064-01dc-46a9-b86f-2ff6cc476675

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45f51064-01dc-46a9-b86f-2ff6cc476675
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45f51064-01dc-46a9-b86f-2ff6cc476675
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-45f51064-01dc-46a9-b86f-2ff6cc476675"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f8e642e-8880-4b8d-bb79-7f31b4697886

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f8e642e-8880-4b8d-bb79-7f31b4697886
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f8e642e-8880-4b8d-bb79-7f31b4697886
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2f8e642e-8880-4b8d-bb79-7f31b4697886"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c807012-b915-4b32-a36f-3ed21a5917f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c807012-b915-4b32-a36f-3ed21a5917f1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c807012-b915-4b32-a36f-3ed21a5917f1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2c807012-b915-4b32-a36f-3ed21a5917f1"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-df43e52d-b4c1-4b26-8e5a-af0e6a111082

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df43e52d-b4c1-4b26-8e5a-af0e6a111082
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df43e52d-b4c1-4b26-8e5a-af0e6a111082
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-df43e52d-b4c1-4b26-8e5a-af0e6a111082"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-bcaea1eb-90a1-450f-8446-af01f7d463ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcaea1eb-90a1-450f-8446-af01f7d463ec
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcaea1eb-90a1-450f-8446-af01f7d463ec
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bcaea1eb-90a1-450f-8446-af01f7d463ec"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-371e180a-7428-4120-b7e0-de2ace8a7df4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-371e180a-7428-4120-b7e0-de2ace8a7df4
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-371e180a-7428-4120-b7e0-de2ace8a7df4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-371e180a-7428-4120-b7e0-de2ace8a7df4"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e398fae-ae3f-4803-ad7a-226a34b8a7da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e398fae-ae3f-4803-ad7a-226a34b8a7da
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e398fae-ae3f-4803-ad7a-226a34b8a7da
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8e398fae-ae3f-4803-ad7a-226a34b8a7da"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf205336-c432-4248-809b-ce3118e169a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf205336-c432-4248-809b-ce3118e169a5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf205336-c432-4248-809b-ce3118e169a5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cf205336-c432-4248-809b-ce3118e169a5"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6a4a11e-bd4a-43e4-b71f-0e354855e3fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6a4a11e-bd4a-43e4-b71f-0e354855e3fe
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6a4a11e-bd4a-43e4-b71f-0e354855e3fe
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d6a4a11e-bd4a-43e4-b71f-0e354855e3fe"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-53bff557-db47-4ccb-95ec-400a33f1d1c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53bff557-db47-4ccb-95ec-400a33f1d1c0
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53bff557-db47-4ccb-95ec-400a33f1d1c0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-53bff557-db47-4ccb-95ec-400a33f1d1c0"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-f114493b-4227-428c-95ff-a389449e628b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f114493b-4227-428c-95ff-a389449e628b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f114493b-4227-428c-95ff-a389449e628b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f114493b-4227-428c-95ff-a389449e628b"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-fee77027-0c2f-40bc-ab22-3972b64ec6cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fee77027-0c2f-40bc-ab22-3972b64ec6cc
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fee77027-0c2f-40bc-ab22-3972b64ec6cc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fee77027-0c2f-40bc-ab22-3972b64ec6cc"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-9426d7cb-e227-4274-b962-d3c44429b47e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9426d7cb-e227-4274-b962-d3c44429b47e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9426d7cb-e227-4274-b962-d3c44429b47e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9426d7cb-e227-4274-b962-d3c44429b47e"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2ec0b3f-423f-47e2-8b93-53374644ae5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2ec0b3f-423f-47e2-8b93-53374644ae5b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2ec0b3f-423f-47e2-8b93-53374644ae5b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b2ec0b3f-423f-47e2-8b93-53374644ae5b"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-86c2e7fa-1f2c-49cb-8dc6-1148e30f7178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86c2e7fa-1f2c-49cb-8dc6-1148e30f7178
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-86c2e7fa-1f2c-49cb-8dc6-1148e30f7178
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

{"id":"acc_b63ed773-4341-4da5-89ec-f5d93e19a56d","handle":"qa-3ee029cb6046","displayName":"QA 3ee029cb6046","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.677099528Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4769350a-c846-4c6b-89c7-4230d141b29a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4769350a-c846-4c6b-89c7-4230d141b29a
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4769350a-c846-4c6b-89c7-4230d141b29a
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
correlation: qa-b09e2043-1c45-4f36-ad1c-7689ceb968d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b09e2043-1c45-4f36-ad1c-7689ceb968d5
Content-Type: application/json

--- request body ---
{"handle":"qa-3ee029cb6046","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b09e2043-1c45-4f36-ad1c-7689ceb968d5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b09e2043-1c45-4f36-ad1c-7689ceb968d5"}
```
