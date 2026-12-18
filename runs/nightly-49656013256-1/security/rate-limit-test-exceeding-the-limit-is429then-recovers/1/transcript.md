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
| 1 | `POST /v1/accounts` | 201 | 352 | `qa-f5cdbe56-7ea3-48fd-899e-d1cf6f922b6c` |
| 2 | `POST /v1/auth/token` | 200 | 51 | `qa-803ca823-2a87-4298-95c9-e30a64345ab0` |
| 3 | `GET /v1/accounts/me` | 200 | 65 | `qa-5834a9cc-c5f2-4eb1-9351-18d24806ec18` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-f6426062-ec34-4107-907e-3a17239ea97a` |
| 5 | `GET /v1/accounts/me` | 200 | 29 | `qa-a7027c0f-5bdd-49e1-b844-1ac6421707f1` |
| 6 | `GET /v1/accounts/me` | 200 | 13 | `qa-21abb174-7cf6-4ab7-aee8-59380c19ab1c` |
| 7 | `GET /v1/accounts/me` | 200 | 11 | `qa-df60fbc8-7431-40e7-b7c7-2a09503d492b` |
| 8 | `GET /v1/accounts/me` | 200 | 11 | `qa-0c2f79e0-02e1-4947-bd92-d98f7c66f727` |
| 9 | `GET /v1/accounts/me` | 200 | 9 | `qa-67a71c5c-09f4-40ff-b4f3-6fdcdd31455f` |
| 10 | `GET /v1/accounts/me` | 200 | 12 | `qa-a76b544d-d069-4a26-b650-d4b15b035538` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-067190c2-7094-420f-81f4-697a8559c36a` |
| 12 | `GET /v1/accounts/me` | 200 | 7 | `qa-e13ddc77-39be-42c2-b09e-a453bfcfb99f` |
| 13 | `GET /v1/accounts/me` | 200 | 6 | `qa-266a0334-201b-42db-842d-c07ee905e6f6` |
| 14 | `GET /v1/accounts/me` | 200 | 5 | `qa-e3aab1e3-0dd8-47b7-996f-f1f51b6efca3` |
| 15 | `GET /v1/accounts/me` | 200 | 7 | `qa-ad4ddeef-a4f0-40c7-953a-34b8980c757f` |
| 16 | `GET /v1/accounts/me` | 200 | 6 | `qa-28042707-d3c3-4677-b2cd-e4d3527167d7` |
| 17 | `GET /v1/accounts/me` | 200 | 10 | `qa-5d7ea502-0dfb-47ed-99bb-2e251544f090` |
| 18 | `GET /v1/accounts/me` | 200 | 7 | `qa-eb6cf0c7-7f58-45bb-8a7a-8f5892bf9f3e` |
| 19 | `GET /v1/accounts/me` | 200 | 9 | `qa-3f8dc3b1-2b75-4a50-9ab0-4eff6f6b38fc` |
| 20 | `GET /v1/accounts/me` | 200 | 7 | `qa-5828f2cd-60f0-4e34-ac48-c1dce9b1559c` |
| 21 | `GET /v1/accounts/me` | 200 | 38 | `qa-03f8ba4d-39f4-44de-81a3-669ac5099183` |
| 22 | `GET /v1/accounts/me` | 200 | 13 | `qa-8a3ce49c-d15a-4810-bb50-739f8539e3e9` |
| 23 | `GET /v1/accounts/me` | 200 | 7 | `qa-03cbcf2f-5023-4b17-b0e9-6c46369d72a5` |
| 24 | `GET /v1/accounts/me` | 200 | 12 | `qa-2582432c-1e5e-444a-9be0-edc9c878bf6a` |
| 25 | `GET /v1/accounts/me` | 200 | 10 | `qa-55e755fa-d7e1-45c8-9a65-7f293291aaf2` |
| 26 | `GET /v1/accounts/me` | 200 | 8 | `qa-b9331f59-bf27-4849-ad2c-f025976c0f11` |
| 27 | `GET /v1/accounts/me` | 200 | 12 | `qa-8b29d95e-c728-4a21-a5c9-4b47624f1e93` |
| 28 | `GET /v1/accounts/me` | 200 | 29 | `qa-c38475c1-a847-481d-bea6-fbb7962006ff` |
| 29 | `GET /v1/accounts/me` | 200 | 20 | `qa-4e527323-8e3a-48f9-b152-5923d309428f` |
| 30 | `GET /v1/accounts/me` | 200 | 17 | `qa-3c15a60e-06e6-40e9-9753-a4ad83f07e07` |
| 31 | `GET /v1/accounts/me` | 200 | 10 | `qa-c6fc3bfd-0bce-420b-b085-01b2de5d19de` |
| 32 | `GET /v1/accounts/me` | 200 | 14 | `qa-be9f0c10-ff69-4b49-a26b-7e53a8b428bd` |
| 33 | `GET /v1/accounts/me` | 200 | 5 | `qa-f54b9c76-6055-48e9-98ee-63e2782fcac1` |
| 34 | `GET /v1/accounts/me` | 200 | 12 | `qa-23a8d546-9359-4733-9d23-f923daca7457` |
| 35 | `GET /v1/accounts/me` | 200 | 8 | `qa-ddcd5957-4a30-460f-bca7-15a6a65506b1` |
| 36 | `GET /v1/accounts/me` | 200 | 7 | `qa-dd091295-e229-43db-a128-226a1ac3b935` |
| 37 | `GET /v1/accounts/me` | 200 | 6 | `qa-1e92b5ca-93d9-474f-b524-9b4588d75b44` |
| 38 | `GET /v1/accounts/me` | 200 | 4 | `qa-047da526-0a9e-4989-b31c-c83ff03a6c88` |
| 39 | `GET /v1/accounts/me` | 200 | 3 | `qa-d1eac140-690f-4030-a551-102e7f876101` |
| 40 | `GET /v1/accounts/me` | 200 | 6 | `qa-63978c13-d6a2-4d68-b53f-df28e6c07d57` |
| 41 | `GET /v1/accounts/me` | 200 | 5 | `qa-8dbc5898-10d9-4f13-9362-f367de951ae1` |
| 42 | `GET /v1/accounts/me` | 200 | 4 | `qa-7c6c0324-c2b2-4c3d-be73-f2e809cc93f7` |
| 43 | `GET /v1/accounts/me` | 200 | 4 | `qa-14ee101f-9c8a-40c6-ad6a-e022873c671c` |
| 44 | `GET /v1/accounts/me` | 200 | 4 | `qa-2ab2a324-e42f-4716-ac39-f1cbb78ff287` |
| 45 | `GET /v1/accounts/me` | 200 | 4 | `qa-c670f9db-26a0-4401-b69a-4c0ae7601c08` |
| 46 | `GET /v1/accounts/me` | 200 | 4 | `qa-11eed2ff-5e24-49f4-8be1-02082e7631ec` |
| 47 | `GET /v1/accounts/me` | 200 | 4 | `qa-84d0dcdc-a9b9-4b7a-ae2d-33c9b9d8c2b2` |
| 48 | `GET /v1/accounts/me` | 200 | 4 | `qa-98bba656-30f2-47c8-864c-988071a4a424` |
| 49 | `GET /v1/accounts/me` | 200 | 9 | `qa-ebffe060-6d26-410c-b094-838155a8ee80` |
| 50 | `GET /v1/accounts/me` | 200 | 13 | `qa-7372fbdb-331f-4453-9b29-3c148ea93b70` |
| 51 | `GET /v1/accounts/me` | 200 | 4 | `qa-6d50447d-216c-4cb3-a872-19822d9658d6` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-a82057ac-9a47-4e70-bcad-452ac647a16a` |
| 53 | `GET /v1/accounts/me` | 200 | 5 | `qa-1a1594ce-11a9-46fb-b27d-8f650c900ed0` |
| 54 | `GET /v1/accounts/me` | 200 | 4 | `qa-31bec7c4-0045-42aa-840f-b4335911c3f9` |
| 55 | `GET /v1/accounts/me` | 200 | 4 | `qa-25cad025-19be-4bc2-a91a-f5daf2171eb8` |
| 56 | `GET /v1/accounts/me` | 200 | 4 | `qa-092bec56-2471-4f3d-97ab-f34481cda7b0` |
| 57 | `GET /v1/accounts/me` | 200 | 6 | `qa-32eaedd5-2a06-4c68-98dd-d5053311596b` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-6ec48265-f491-45bc-964c-3d197a1baba7` |
| 59 | `GET /v1/accounts/me` | 200 | 5 | `qa-6f7bcdee-e3bb-47fa-992f-fa6dd6172898` |
| 60 | `GET /v1/accounts/me` | 200 | 4 | `qa-f7de07cb-c16a-4e6c-854d-51b8336d5261` |
| 61 | `GET /v1/accounts/me` | 200 | 5 | `qa-f1334f76-d6f1-441f-88a2-7e2070d327db` |
| 62 | `GET /v1/accounts/me` | 200 | 4 | `qa-6c5349b7-1ff2-45ae-960b-1cf88ce2233d` |
| 63 | `GET /v1/accounts/me` | 429 | 4 | `qa-fb44f1bf-b4a3-4859-b22f-a38564612d98` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-64fe5127-813b-499c-a45a-712a85bdfa3b` |
| 65 | `GET /v1/accounts/me` | 429 | 7 | `qa-3b2c0b6c-77f6-477d-9efb-59d47449e9cb` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-6b0454c4-112b-4d06-bd4b-958f0320f40e` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-60d4787a-1eba-4625-b765-03eb56c09826` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-fd051c39-817e-4989-8f8e-d1ee8aed784d` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-7d9ab223-e967-4608-a25b-8087e23d7a39` |
| 70 | `GET /v1/accounts/me` | 429 | 5 | `qa-26f29bd9-71a2-48fb-8508-0f95b9bfcc8b` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-e1d2cf4e-ae88-4e1c-8791-6e1afbce5432` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-c89c12e3-6670-4d81-8120-a7e6ea1d7624` |
| 73 | `GET /v1/accounts/me` | 429 | 5 | `qa-270b320c-8e3d-4058-9e24-bf70025e64c8` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-95a85c78-b50c-4054-9e83-2f05ed672787` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-49d45f89-57a4-41d7-a530-ab5edfd0fccd` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-604df7c7-4ca2-4267-8c19-9b37f0c68daf` |
| 77 | `GET /v1/accounts/me` | 429 | 6 | `qa-6f4b1aaa-1821-4d64-9d0e-dc379d31c164` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-f07b20c9-f5d1-4a0c-8d33-ee5e782fd159` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-047e5e79-47eb-4992-a667-728dcbdc9e39` |
| 80 | `GET /v1/accounts/me` | 429 | 5 | `qa-5e6bc5d1-02f6-406c-bc49-e69324b70e9d` |
| 81 | `GET /v1/accounts/me` | 200 | 5 | `qa-196cb4b7-aae2-4468-8eef-4256f68c033a` |
| 82 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-e468e08e-6bf7-433b-b9fd-873b9b646e20` |
| 83 | `POST /v1/auth/token` | 401 | 4 | `qa-11979db9-3bcd-4380-8534-6943b1c449ed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f5cdbe56-7ea3-48fd-899e-d1cf6f922b6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5cdbe56-7ea3-48fd-899e-d1cf6f922b6c
Content-Type: application/json

--- request body ---
{"handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","password":"****","region":"eu"}

--- response: 201 in 352 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5cdbe56-7ea3-48fd-899e-d1cf6f922b6c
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
Location: /v1/accounts/qa-56d8e6edfd47
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-803ca823-2a87-4298-95c9-e30a64345ab0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-803ca823-2a87-4298-95c9-e30a64345ab0
Content-Type: application/json

--- request body ---
{"handle":"qa-56d8e6edfd47","password":"****"}

--- response: 200 in 51 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-803ca823-2a87-4298-95c9-e30a64345ab0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-5834a9cc-c5f2-4eb1-9351-18d24806ec18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5834a9cc-c5f2-4eb1-9351-18d24806ec18
Content-Type: application/json

--- response: 200 in 65 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5834a9cc-c5f2-4eb1-9351-18d24806ec18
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-f6426062-ec34-4107-907e-3a17239ea97a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6426062-ec34-4107-907e-3a17239ea97a
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6426062-ec34-4107-907e-3a17239ea97a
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7027c0f-5bdd-49e1-b844-1ac6421707f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7027c0f-5bdd-49e1-b844-1ac6421707f1
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7027c0f-5bdd-49e1-b844-1ac6421707f1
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-21abb174-7cf6-4ab7-aee8-59380c19ab1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21abb174-7cf6-4ab7-aee8-59380c19ab1c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-21abb174-7cf6-4ab7-aee8-59380c19ab1c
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-df60fbc8-7431-40e7-b7c7-2a09503d492b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df60fbc8-7431-40e7-b7c7-2a09503d492b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-df60fbc8-7431-40e7-b7c7-2a09503d492b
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c2f79e0-02e1-4947-bd92-d98f7c66f727

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c2f79e0-02e1-4947-bd92-d98f7c66f727
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c2f79e0-02e1-4947-bd92-d98f7c66f727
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-67a71c5c-09f4-40ff-b4f3-6fdcdd31455f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67a71c5c-09f4-40ff-b4f3-6fdcdd31455f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-67a71c5c-09f4-40ff-b4f3-6fdcdd31455f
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-a76b544d-d069-4a26-b650-d4b15b035538

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a76b544d-d069-4a26-b650-d4b15b035538
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a76b544d-d069-4a26-b650-d4b15b035538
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-067190c2-7094-420f-81f4-697a8559c36a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-067190c2-7094-420f-81f4-697a8559c36a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-067190c2-7094-420f-81f4-697a8559c36a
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-e13ddc77-39be-42c2-b09e-a453bfcfb99f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e13ddc77-39be-42c2-b09e-a453bfcfb99f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e13ddc77-39be-42c2-b09e-a453bfcfb99f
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-266a0334-201b-42db-842d-c07ee905e6f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-266a0334-201b-42db-842d-c07ee905e6f6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-266a0334-201b-42db-842d-c07ee905e6f6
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-e3aab1e3-0dd8-47b7-996f-f1f51b6efca3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3aab1e3-0dd8-47b7-996f-f1f51b6efca3
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3aab1e3-0dd8-47b7-996f-f1f51b6efca3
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad4ddeef-a4f0-40c7-953a-34b8980c757f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad4ddeef-a4f0-40c7-953a-34b8980c757f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad4ddeef-a4f0-40c7-953a-34b8980c757f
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-28042707-d3c3-4677-b2cd-e4d3527167d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28042707-d3c3-4677-b2cd-e4d3527167d7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-28042707-d3c3-4677-b2cd-e4d3527167d7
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d7ea502-0dfb-47ed-99bb-2e251544f090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d7ea502-0dfb-47ed-99bb-2e251544f090
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d7ea502-0dfb-47ed-99bb-2e251544f090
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-eb6cf0c7-7f58-45bb-8a7a-8f5892bf9f3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb6cf0c7-7f58-45bb-8a7a-8f5892bf9f3e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb6cf0c7-7f58-45bb-8a7a-8f5892bf9f3e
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f8dc3b1-2b75-4a50-9ab0-4eff6f6b38fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f8dc3b1-2b75-4a50-9ab0-4eff6f6b38fc
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f8dc3b1-2b75-4a50-9ab0-4eff6f6b38fc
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-5828f2cd-60f0-4e34-ac48-c1dce9b1559c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5828f2cd-60f0-4e34-ac48-c1dce9b1559c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5828f2cd-60f0-4e34-ac48-c1dce9b1559c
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-03f8ba4d-39f4-44de-81a3-669ac5099183

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03f8ba4d-39f4-44de-81a3-669ac5099183
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-03f8ba4d-39f4-44de-81a3-669ac5099183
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a3ce49c-d15a-4810-bb50-739f8539e3e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a3ce49c-d15a-4810-bb50-739f8539e3e9
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a3ce49c-d15a-4810-bb50-739f8539e3e9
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-03cbcf2f-5023-4b17-b0e9-6c46369d72a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03cbcf2f-5023-4b17-b0e9-6c46369d72a5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-03cbcf2f-5023-4b17-b0e9-6c46369d72a5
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-2582432c-1e5e-444a-9be0-edc9c878bf6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2582432c-1e5e-444a-9be0-edc9c878bf6a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2582432c-1e5e-444a-9be0-edc9c878bf6a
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-55e755fa-d7e1-45c8-9a65-7f293291aaf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55e755fa-d7e1-45c8-9a65-7f293291aaf2
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-55e755fa-d7e1-45c8-9a65-7f293291aaf2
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9331f59-bf27-4849-ad2c-f025976c0f11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9331f59-bf27-4849-ad2c-f025976c0f11
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9331f59-bf27-4849-ad2c-f025976c0f11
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b29d95e-c728-4a21-a5c9-4b47624f1e93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b29d95e-c728-4a21-a5c9-4b47624f1e93
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b29d95e-c728-4a21-a5c9-4b47624f1e93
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-c38475c1-a847-481d-bea6-fbb7962006ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c38475c1-a847-481d-bea6-fbb7962006ff
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c38475c1-a847-481d-bea6-fbb7962006ff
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e527323-8e3a-48f9-b152-5923d309428f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e527323-8e3a-48f9-b152-5923d309428f
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e527323-8e3a-48f9-b152-5923d309428f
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c15a60e-06e6-40e9-9753-a4ad83f07e07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c15a60e-06e6-40e9-9753-a4ad83f07e07
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c15a60e-06e6-40e9-9753-a4ad83f07e07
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6fc3bfd-0bce-420b-b085-01b2de5d19de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6fc3bfd-0bce-420b-b085-01b2de5d19de
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6fc3bfd-0bce-420b-b085-01b2de5d19de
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-be9f0c10-ff69-4b49-a26b-7e53a8b428bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be9f0c10-ff69-4b49-a26b-7e53a8b428bd
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-be9f0c10-ff69-4b49-a26b-7e53a8b428bd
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-f54b9c76-6055-48e9-98ee-63e2782fcac1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f54b9c76-6055-48e9-98ee-63e2782fcac1
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f54b9c76-6055-48e9-98ee-63e2782fcac1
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-23a8d546-9359-4733-9d23-f923daca7457

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23a8d546-9359-4733-9d23-f923daca7457
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-23a8d546-9359-4733-9d23-f923daca7457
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-ddcd5957-4a30-460f-bca7-15a6a65506b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddcd5957-4a30-460f-bca7-15a6a65506b1
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddcd5957-4a30-460f-bca7-15a6a65506b1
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd091295-e229-43db-a128-226a1ac3b935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd091295-e229-43db-a128-226a1ac3b935
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd091295-e229-43db-a128-226a1ac3b935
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-1e92b5ca-93d9-474f-b524-9b4588d75b44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e92b5ca-93d9-474f-b524-9b4588d75b44
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e92b5ca-93d9-474f-b524-9b4588d75b44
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-047da526-0a9e-4989-b31c-c83ff03a6c88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-047da526-0a9e-4989-b31c-c83ff03a6c88
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-047da526-0a9e-4989-b31c-c83ff03a6c88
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1eac140-690f-4030-a551-102e7f876101

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1eac140-690f-4030-a551-102e7f876101
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1eac140-690f-4030-a551-102e7f876101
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-63978c13-d6a2-4d68-b53f-df28e6c07d57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63978c13-d6a2-4d68-b53f-df28e6c07d57
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-63978c13-d6a2-4d68-b53f-df28e6c07d57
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-8dbc5898-10d9-4f13-9362-f367de951ae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dbc5898-10d9-4f13-9362-f367de951ae1
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8dbc5898-10d9-4f13-9362-f367de951ae1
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c6c0324-c2b2-4c3d-be73-f2e809cc93f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c6c0324-c2b2-4c3d-be73-f2e809cc93f7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c6c0324-c2b2-4c3d-be73-f2e809cc93f7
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-14ee101f-9c8a-40c6-ad6a-e022873c671c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14ee101f-9c8a-40c6-ad6a-e022873c671c
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-14ee101f-9c8a-40c6-ad6a-e022873c671c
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ab2a324-e42f-4716-ac39-f1cbb78ff287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ab2a324-e42f-4716-ac39-f1cbb78ff287
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ab2a324-e42f-4716-ac39-f1cbb78ff287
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-c670f9db-26a0-4401-b69a-4c0ae7601c08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c670f9db-26a0-4401-b69a-4c0ae7601c08
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c670f9db-26a0-4401-b69a-4c0ae7601c08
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-11eed2ff-5e24-49f4-8be1-02082e7631ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11eed2ff-5e24-49f4-8be1-02082e7631ec
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-11eed2ff-5e24-49f4-8be1-02082e7631ec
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-84d0dcdc-a9b9-4b7a-ae2d-33c9b9d8c2b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84d0dcdc-a9b9-4b7a-ae2d-33c9b9d8c2b2
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-84d0dcdc-a9b9-4b7a-ae2d-33c9b9d8c2b2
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-98bba656-30f2-47c8-864c-988071a4a424

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98bba656-30f2-47c8-864c-988071a4a424
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-98bba656-30f2-47c8-864c-988071a4a424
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-ebffe060-6d26-410c-b094-838155a8ee80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebffe060-6d26-410c-b094-838155a8ee80
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebffe060-6d26-410c-b094-838155a8ee80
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-7372fbdb-331f-4453-9b29-3c148ea93b70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7372fbdb-331f-4453-9b29-3c148ea93b70
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7372fbdb-331f-4453-9b29-3c148ea93b70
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d50447d-216c-4cb3-a872-19822d9658d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d50447d-216c-4cb3-a872-19822d9658d6
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d50447d-216c-4cb3-a872-19822d9658d6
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-a82057ac-9a47-4e70-bcad-452ac647a16a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a82057ac-9a47-4e70-bcad-452ac647a16a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a82057ac-9a47-4e70-bcad-452ac647a16a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-1a1594ce-11a9-46fb-b27d-8f650c900ed0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a1594ce-11a9-46fb-b27d-8f650c900ed0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a1594ce-11a9-46fb-b27d-8f650c900ed0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-31bec7c4-0045-42aa-840f-b4335911c3f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31bec7c4-0045-42aa-840f-b4335911c3f9
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-31bec7c4-0045-42aa-840f-b4335911c3f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-25cad025-19be-4bc2-a91a-f5daf2171eb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25cad025-19be-4bc2-a91a-f5daf2171eb8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-25cad025-19be-4bc2-a91a-f5daf2171eb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-092bec56-2471-4f3d-97ab-f34481cda7b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-092bec56-2471-4f3d-97ab-f34481cda7b0
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-092bec56-2471-4f3d-97ab-f34481cda7b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-32eaedd5-2a06-4c68-98dd-d5053311596b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32eaedd5-2a06-4c68-98dd-d5053311596b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-32eaedd5-2a06-4c68-98dd-d5053311596b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ec48265-f491-45bc-964c-3d197a1baba7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ec48265-f491-45bc-964c-3d197a1baba7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ec48265-f491-45bc-964c-3d197a1baba7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f7bcdee-e3bb-47fa-992f-fa6dd6172898

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f7bcdee-e3bb-47fa-992f-fa6dd6172898
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f7bcdee-e3bb-47fa-992f-fa6dd6172898
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-f7de07cb-c16a-4e6c-854d-51b8336d5261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7de07cb-c16a-4e6c-854d-51b8336d5261
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7de07cb-c16a-4e6c-854d-51b8336d5261
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1334f76-d6f1-441f-88a2-7e2070d327db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1334f76-d6f1-441f-88a2-7e2070d327db
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1334f76-d6f1-441f-88a2-7e2070d327db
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c5349b7-1ff2-45ae-960b-1cf88ce2233d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c5349b7-1ff2-45ae-960b-1cf88ce2233d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c5349b7-1ff2-45ae-960b-1cf88ce2233d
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb44f1bf-b4a3-4859-b22f-a38564612d98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb44f1bf-b4a3-4859-b22f-a38564612d98
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb44f1bf-b4a3-4859-b22f-a38564612d98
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fb44f1bf-b4a3-4859-b22f-a38564612d98"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-64fe5127-813b-499c-a45a-712a85bdfa3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64fe5127-813b-499c-a45a-712a85bdfa3b
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64fe5127-813b-499c-a45a-712a85bdfa3b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-64fe5127-813b-499c-a45a-712a85bdfa3b"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b2c0b6c-77f6-477d-9efb-59d47449e9cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b2c0b6c-77f6-477d-9efb-59d47449e9cb
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b2c0b6c-77f6-477d-9efb-59d47449e9cb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3b2c0b6c-77f6-477d-9efb-59d47449e9cb"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-6b0454c4-112b-4d06-bd4b-958f0320f40e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b0454c4-112b-4d06-bd4b-958f0320f40e
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b0454c4-112b-4d06-bd4b-958f0320f40e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6b0454c4-112b-4d06-bd4b-958f0320f40e"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-60d4787a-1eba-4625-b765-03eb56c09826

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60d4787a-1eba-4625-b765-03eb56c09826
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60d4787a-1eba-4625-b765-03eb56c09826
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-60d4787a-1eba-4625-b765-03eb56c09826"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd051c39-817e-4989-8f8e-d1ee8aed784d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd051c39-817e-4989-8f8e-d1ee8aed784d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd051c39-817e-4989-8f8e-d1ee8aed784d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fd051c39-817e-4989-8f8e-d1ee8aed784d"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d9ab223-e967-4608-a25b-8087e23d7a39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d9ab223-e967-4608-a25b-8087e23d7a39
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d9ab223-e967-4608-a25b-8087e23d7a39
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7d9ab223-e967-4608-a25b-8087e23d7a39"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-26f29bd9-71a2-48fb-8508-0f95b9bfcc8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26f29bd9-71a2-48fb-8508-0f95b9bfcc8b
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26f29bd9-71a2-48fb-8508-0f95b9bfcc8b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-26f29bd9-71a2-48fb-8508-0f95b9bfcc8b"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-e1d2cf4e-ae88-4e1c-8791-6e1afbce5432

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1d2cf4e-ae88-4e1c-8791-6e1afbce5432
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1d2cf4e-ae88-4e1c-8791-6e1afbce5432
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e1d2cf4e-ae88-4e1c-8791-6e1afbce5432"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-c89c12e3-6670-4d81-8120-a7e6ea1d7624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c89c12e3-6670-4d81-8120-a7e6ea1d7624
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c89c12e3-6670-4d81-8120-a7e6ea1d7624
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c89c12e3-6670-4d81-8120-a7e6ea1d7624"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-270b320c-8e3d-4058-9e24-bf70025e64c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-270b320c-8e3d-4058-9e24-bf70025e64c8
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-270b320c-8e3d-4058-9e24-bf70025e64c8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-270b320c-8e3d-4058-9e24-bf70025e64c8"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-95a85c78-b50c-4054-9e83-2f05ed672787

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95a85c78-b50c-4054-9e83-2f05ed672787
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95a85c78-b50c-4054-9e83-2f05ed672787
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-95a85c78-b50c-4054-9e83-2f05ed672787"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-49d45f89-57a4-41d7-a530-ab5edfd0fccd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49d45f89-57a4-41d7-a530-ab5edfd0fccd
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49d45f89-57a4-41d7-a530-ab5edfd0fccd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-49d45f89-57a4-41d7-a530-ab5edfd0fccd"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-604df7c7-4ca2-4267-8c19-9b37f0c68daf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-604df7c7-4ca2-4267-8c19-9b37f0c68daf
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-604df7c7-4ca2-4267-8c19-9b37f0c68daf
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-604df7c7-4ca2-4267-8c19-9b37f0c68daf"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f4b1aaa-1821-4d64-9d0e-dc379d31c164

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f4b1aaa-1821-4d64-9d0e-dc379d31c164
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f4b1aaa-1821-4d64-9d0e-dc379d31c164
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6f4b1aaa-1821-4d64-9d0e-dc379d31c164"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-f07b20c9-f5d1-4a0c-8d33-ee5e782fd159

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f07b20c9-f5d1-4a0c-8d33-ee5e782fd159
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f07b20c9-f5d1-4a0c-8d33-ee5e782fd159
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f07b20c9-f5d1-4a0c-8d33-ee5e782fd159"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-047e5e79-47eb-4992-a667-728dcbdc9e39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-047e5e79-47eb-4992-a667-728dcbdc9e39
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-047e5e79-47eb-4992-a667-728dcbdc9e39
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-047e5e79-47eb-4992-a667-728dcbdc9e39"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-5e6bc5d1-02f6-406c-bc49-e69324b70e9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e6bc5d1-02f6-406c-bc49-e69324b70e9d
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e6bc5d1-02f6-406c-bc49-e69324b70e9d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5e6bc5d1-02f6-406c-bc49-e69324b70e9d"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-196cb4b7-aae2-4468-8eef-4256f68c033a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-196cb4b7-aae2-4468-8eef-4256f68c033a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-196cb4b7-aae2-4468-8eef-4256f68c033a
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

{"id":"acc_eb0d40e7-76c1-428e-ba33-2e6d28b00083","handle":"qa-56d8e6edfd47","displayName":"QA 56d8e6edfd47","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.344207070Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e468e08e-6bf7-433b-b9fd-873b9b646e20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e468e08e-6bf7-433b-b9fd-873b9b646e20
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e468e08e-6bf7-433b-b9fd-873b9b646e20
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
correlation: qa-11979db9-3bcd-4380-8534-6943b1c449ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11979db9-3bcd-4380-8534-6943b1c449ed
Content-Type: application/json

--- request body ---
{"handle":"qa-56d8e6edfd47","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11979db9-3bcd-4380-8534-6943b1c449ed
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-11979db9-3bcd-4380-8534-6943b1c449ed"}
```
