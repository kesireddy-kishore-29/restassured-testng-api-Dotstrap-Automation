# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 82 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 439 | `qa-99e8eaac-f42c-4156-9a51-a8a905f6b0fc` |
| 2 | `POST /v1/auth/token` | 200 | 63 | `qa-33a6dbed-66b6-4b46-beea-b403a92d2d5c` |
| 3 | `GET /v1/accounts/me` | 200 | 45 | `qa-25ac3b27-a68a-463e-89b5-64fd9b23cd4d` |
| 4 | `GET /v1/accounts/me` | 200 | 29 | `qa-f9a20c6e-d66c-4424-ac11-7d0e6ffcac2b` |
| 5 | `GET /v1/accounts/me` | 200 | 12 | `qa-a295f613-643d-4595-97c8-dcb88a1d97bc` |
| 6 | `GET /v1/accounts/me` | 200 | 25 | `qa-e8b61570-0797-4347-8f07-fd32efe73bb5` |
| 7 | `GET /v1/accounts/me` | 200 | 19 | `qa-f241ef26-761d-4a42-ac72-86e84a8e2781` |
| 8 | `GET /v1/accounts/me` | 200 | 16 | `qa-a8d77d79-ea94-4ecc-931b-40cd7602d705` |
| 9 | `GET /v1/accounts/me` | 200 | 18 | `qa-ffb646ba-1cde-4258-b00f-365f8f5e8f32` |
| 10 | `GET /v1/accounts/me` | 200 | 24 | `qa-ee7f1519-f240-4f65-8340-fca5e1c767b9` |
| 11 | `GET /v1/accounts/me` | 200 | 9 | `qa-b2e521b9-d785-401a-8ba0-9be52c51c98d` |
| 12 | `GET /v1/accounts/me` | 200 | 14 | `qa-2d5b066d-2a12-4fc7-9ec9-536f922ed76e` |
| 13 | `GET /v1/accounts/me` | 200 | 10 | `qa-7950b08e-fd74-4a9c-9a42-547888863ddb` |
| 14 | `GET /v1/accounts/me` | 200 | 13 | `qa-e933a3c6-b3a7-4812-8fa1-e197cbb7e1fc` |
| 15 | `GET /v1/accounts/me` | 200 | 20 | `qa-63934673-0df0-4037-9738-bf82d0406a79` |
| 16 | `GET /v1/accounts/me` | 200 | 19 | `qa-69e14c5c-e35b-455a-897d-a17fbe807d9a` |
| 17 | `GET /v1/accounts/me` | 200 | 16 | `qa-5511b463-ee60-4554-b251-974e249975c0` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-6db2a6bf-6a46-4854-845d-46bb4ab2f14d` |
| 19 | `GET /v1/accounts/me` | 200 | 11 | `qa-1935e3be-98d6-40f7-aa3b-a5258bdba572` |
| 20 | `GET /v1/accounts/me` | 200 | 8 | `qa-e16e0592-4395-4b12-be98-efd027831369` |
| 21 | `GET /v1/accounts/me` | 200 | 14 | `qa-4adcc6e3-67c5-4608-b3da-7fd0880ef4ac` |
| 22 | `GET /v1/accounts/me` | 200 | 9 | `qa-b9891af2-c074-4dbf-b977-bcb786c1ab97` |
| 23 | `GET /v1/accounts/me` | 200 | 12 | `qa-1b5143fe-47fe-4b04-86b1-e4546daf8e9c` |
| 24 | `GET /v1/accounts/me` | 200 | 10 | `qa-4a4c55a1-b0a6-4b59-8098-bfda0d899531` |
| 25 | `GET /v1/accounts/me` | 200 | 20 | `qa-b80416f5-4137-47ec-b71c-44f2f8d81007` |
| 26 | `GET /v1/accounts/me` | 200 | 7 | `qa-6d874fba-76c6-4570-9994-69e3224f33fd` |
| 27 | `GET /v1/accounts/me` | 200 | 7 | `qa-bc465a9b-1a01-41a6-8a22-8c9402342bdc` |
| 28 | `GET /v1/accounts/me` | 200 | 8 | `qa-49d18835-7112-4060-94d6-b8b92b09b7dd` |
| 29 | `GET /v1/accounts/me` | 200 | 7 | `qa-e2ac7b75-1ffd-4a3b-ba9d-2950bb3e9686` |
| 30 | `GET /v1/accounts/me` | 200 | 11 | `qa-c9097253-682d-43ab-8150-ff41fa134c10` |
| 31 | `GET /v1/accounts/me` | 200 | 11 | `qa-8cfde14a-f2ad-4057-b7ba-f7d0beaf5775` |
| 32 | `GET /v1/accounts/me` | 200 | 11 | `qa-84c2b98f-7e29-44fc-b11b-4fe8a86e62de` |
| 33 | `GET /v1/accounts/me` | 200 | 8 | `qa-bc4478b9-9f08-42b9-b8a6-cedb06e37ca4` |
| 34 | `GET /v1/accounts/me` | 200 | 7 | `qa-57251649-c8f8-4670-a6ff-00404ada0f2f` |
| 35 | `GET /v1/accounts/me` | 200 | 15 | `qa-bb43039b-1b21-416e-90f3-1208c4739697` |
| 36 | `GET /v1/accounts/me` | 200 | 15 | `qa-c62517f5-4ba7-4d95-bd4d-d9eb7caa30e0` |
| 37 | `GET /v1/accounts/me` | 200 | 12 | `qa-3a6fd74c-6ea2-408d-a249-00655097a621` |
| 38 | `GET /v1/accounts/me` | 200 | 12 | `qa-f3746d1c-00bf-40b4-ad70-1a54165ca64a` |
| 39 | `GET /v1/accounts/me` | 200 | 7 | `qa-8ac70b4c-41be-494f-a893-fc6b0351254f` |
| 40 | `GET /v1/accounts/me` | 200 | 8 | `qa-b6693699-7bcb-4405-84a2-cc380a6e142a` |
| 41 | `GET /v1/accounts/me` | 200 | 23 | `qa-f800be34-866d-4216-9133-be72cb44c30f` |
| 42 | `GET /v1/accounts/me` | 200 | 10 | `qa-0fde13eb-eeb6-4436-be72-cce1417d0199` |
| 43 | `GET /v1/accounts/me` | 200 | 7 | `qa-633ec152-235f-45d6-8f4e-3bf836bb9a62` |
| 44 | `GET /v1/accounts/me` | 200 | 7 | `qa-36d7f715-bd52-4581-8a31-d24135f2761d` |
| 45 | `GET /v1/accounts/me` | 200 | 8 | `qa-926def51-c2c9-497c-a57d-0eb6ae070b8b` |
| 46 | `GET /v1/accounts/me` | 200 | 7 | `qa-6bd5875a-33db-4720-93d8-04f0cd626614` |
| 47 | `GET /v1/accounts/me` | 200 | 8 | `qa-3c5bd6f5-0163-4539-92c3-3a6d36359a25` |
| 48 | `GET /v1/accounts/me` | 200 | 7 | `qa-ce82816e-9cd3-46b8-93cd-070095eee776` |
| 49 | `GET /v1/accounts/me` | 200 | 11 | `qa-35852155-35a3-40b9-a121-98fa84f82193` |
| 50 | `GET /v1/accounts/me` | 200 | 10 | `qa-5ad69123-4310-4517-922b-78064116eb3e` |
| 51 | `GET /v1/accounts/me` | 200 | 7 | `qa-4f163ffd-9e83-47e7-8e53-637fd9301189` |
| 52 | `GET /v1/accounts/me` | 200 | 7 | `qa-56eb497d-b0db-479d-beea-5a710693ddc5` |
| 53 | `GET /v1/accounts/me` | 200 | 8 | `qa-dc0f3a91-5dee-464f-be83-05ec3551c9ef` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-7a7d037c-95b8-43ae-8f96-cffdf2366c36` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-7af9160c-1cf0-4c44-bad6-9f0c8a72113d` |
| 56 | `GET /v1/accounts/me` | 200 | 6 | `qa-3ae6fd38-3e38-4d8a-8b54-669c82e7ca05` |
| 57 | `GET /v1/accounts/me` | 200 | 6 | `qa-eeba47a5-5eed-42ee-a3e8-ef5d16d9cb4d` |
| 58 | `GET /v1/accounts/me` | 200 | 7 | `qa-1d83c73d-20a4-4ede-b2e8-36828fa89b8d` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-90fcce92-faec-43b7-806b-0e723d756c99` |
| 60 | `GET /v1/accounts/me` | 200 | 8 | `qa-5784882f-7092-41a7-a974-d9745a35b6cf` |
| 61 | `GET /v1/accounts/me` | 200 | 8 | `qa-19eb5d5b-4cb7-47ca-8f09-155b84752287` |
| 62 | `GET /v1/accounts/me` | 200 | 10 | `qa-c59acbf1-e65b-47b6-9283-1f96fa2a5a96` |
| 63 | `GET /v1/accounts/me` | 429 | 11 | `qa-dcdf6329-e508-408b-9d78-43628522348d` |
| 64 | `GET /v1/accounts/me` | 429 | 4 | `qa-146821c4-1bc6-49d8-b408-cef594ce11a5` |
| 65 | `GET /v1/accounts/me` | 429 | 5 | `qa-a1b85513-044c-478a-a3d8-8cf903d7d7d8` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-402be993-2df1-4489-ae13-fd8bc5d5e3fc` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-eaf3768f-907f-434c-beca-399385cacf2b` |
| 68 | `GET /v1/accounts/me` | 429 | 5 | `qa-233f471a-1308-4236-98e4-db6f56eb7bb2` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-d2fdf689-2d4d-438b-a81d-81be805f9dbf` |
| 70 | `GET /v1/accounts/me` | 429 | 5 | `qa-ac528c3c-7454-4eb9-9f55-5dcdee23190c` |
| 71 | `GET /v1/accounts/me` | 429 | 5 | `qa-90e0425f-9c9f-4df4-bd08-89c4d67029e7` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-c1dce336-5fa8-4c19-a132-dc2be2a52e1f` |
| 73 | `GET /v1/accounts/me` | 429 | 5 | `qa-8fd51c17-884d-471e-a1d7-bbba772d8870` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-e8622255-fd01-4378-97ef-6769fed6c993` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-5ddad124-7b77-4eb1-8d32-019840ce2b59` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-baa55f9c-ab94-4f16-ae93-f56266b0ff75` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-6d622ac3-5e0d-4277-b703-15e7438876bd` |
| 78 | `GET /v1/accounts/me` | 429 | 5 | `qa-b7188129-e584-429f-9424-0b8fdcee0a64` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-a3549c73-a699-4aa7-8a44-d9598049155c` |
| 80 | `GET /v1/accounts/me` | 200 | 5 | `qa-00dd0171-3dfc-4620-a25a-04a760a4588a` |
| 81 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-0ee6fb03-a848-4643-a32f-4a50845a3f13` |
| 82 | `POST /v1/auth/token` | 401 | 4 | `qa-d3730ef0-9883-41ad-8f65-930ef414361d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-99e8eaac-f42c-4156-9a51-a8a905f6b0fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99e8eaac-f42c-4156-9a51-a8a905f6b0fc
Content-Type: application/json

--- request body ---
{"handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","password":"****","region":"eu"}

--- response: 201 in 439 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-99e8eaac-f42c-4156-9a51-a8a905f6b0fc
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
Location: /v1/accounts/qa-90ab41fa8f90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-33a6dbed-66b6-4b46-beea-b403a92d2d5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33a6dbed-66b6-4b46-beea-b403a92d2d5c
Content-Type: application/json

--- request body ---
{"handle":"qa-90ab41fa8f90","password":"****"}

--- response: 200 in 63 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-33a6dbed-66b6-4b46-beea-b403a92d2d5c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2aaf0161-6d5f-4f24-9d83-618111728769"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-25ac3b27-a68a-463e-89b5-64fd9b23cd4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25ac3b27-a68a-463e-89b5-64fd9b23cd4d
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-25ac3b27-a68a-463e-89b5-64fd9b23cd4d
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-f9a20c6e-d66c-4424-ac11-7d0e6ffcac2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9a20c6e-d66c-4424-ac11-7d0e6ffcac2b
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9a20c6e-d66c-4424-ac11-7d0e6ffcac2b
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-a295f613-643d-4595-97c8-dcb88a1d97bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a295f613-643d-4595-97c8-dcb88a1d97bc
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a295f613-643d-4595-97c8-dcb88a1d97bc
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-e8b61570-0797-4347-8f07-fd32efe73bb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8b61570-0797-4347-8f07-fd32efe73bb5
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8b61570-0797-4347-8f07-fd32efe73bb5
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-f241ef26-761d-4a42-ac72-86e84a8e2781

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f241ef26-761d-4a42-ac72-86e84a8e2781
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f241ef26-761d-4a42-ac72-86e84a8e2781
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8d77d79-ea94-4ecc-931b-40cd7602d705

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8d77d79-ea94-4ecc-931b-40cd7602d705
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8d77d79-ea94-4ecc-931b-40cd7602d705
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-ffb646ba-1cde-4258-b00f-365f8f5e8f32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffb646ba-1cde-4258-b00f-365f8f5e8f32
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffb646ba-1cde-4258-b00f-365f8f5e8f32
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-ee7f1519-f240-4f65-8340-fca5e1c767b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee7f1519-f240-4f65-8340-fca5e1c767b9
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee7f1519-f240-4f65-8340-fca5e1c767b9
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2e521b9-d785-401a-8ba0-9be52c51c98d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2e521b9-d785-401a-8ba0-9be52c51c98d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2e521b9-d785-401a-8ba0-9be52c51c98d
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d5b066d-2a12-4fc7-9ec9-536f922ed76e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d5b066d-2a12-4fc7-9ec9-536f922ed76e
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d5b066d-2a12-4fc7-9ec9-536f922ed76e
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-7950b08e-fd74-4a9c-9a42-547888863ddb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7950b08e-fd74-4a9c-9a42-547888863ddb
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7950b08e-fd74-4a9c-9a42-547888863ddb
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-e933a3c6-b3a7-4812-8fa1-e197cbb7e1fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e933a3c6-b3a7-4812-8fa1-e197cbb7e1fc
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e933a3c6-b3a7-4812-8fa1-e197cbb7e1fc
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-63934673-0df0-4037-9738-bf82d0406a79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63934673-0df0-4037-9738-bf82d0406a79
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-63934673-0df0-4037-9738-bf82d0406a79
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-69e14c5c-e35b-455a-897d-a17fbe807d9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69e14c5c-e35b-455a-897d-a17fbe807d9a
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-69e14c5c-e35b-455a-897d-a17fbe807d9a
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-5511b463-ee60-4554-b251-974e249975c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5511b463-ee60-4554-b251-974e249975c0
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5511b463-ee60-4554-b251-974e249975c0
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-6db2a6bf-6a46-4854-845d-46bb4ab2f14d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6db2a6bf-6a46-4854-845d-46bb4ab2f14d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6db2a6bf-6a46-4854-845d-46bb4ab2f14d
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-1935e3be-98d6-40f7-aa3b-a5258bdba572

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1935e3be-98d6-40f7-aa3b-a5258bdba572
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-1935e3be-98d6-40f7-aa3b-a5258bdba572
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-e16e0592-4395-4b12-be98-efd027831369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e16e0592-4395-4b12-be98-efd027831369
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e16e0592-4395-4b12-be98-efd027831369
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-4adcc6e3-67c5-4608-b3da-7fd0880ef4ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4adcc6e3-67c5-4608-b3da-7fd0880ef4ac
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4adcc6e3-67c5-4608-b3da-7fd0880ef4ac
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9891af2-c074-4dbf-b977-bcb786c1ab97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9891af2-c074-4dbf-b977-bcb786c1ab97
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9891af2-c074-4dbf-b977-bcb786c1ab97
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-1b5143fe-47fe-4b04-86b1-e4546daf8e9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b5143fe-47fe-4b04-86b1-e4546daf8e9c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b5143fe-47fe-4b04-86b1-e4546daf8e9c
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a4c55a1-b0a6-4b59-8098-bfda0d899531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a4c55a1-b0a6-4b59-8098-bfda0d899531
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a4c55a1-b0a6-4b59-8098-bfda0d899531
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-b80416f5-4137-47ec-b71c-44f2f8d81007

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b80416f5-4137-47ec-b71c-44f2f8d81007
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b80416f5-4137-47ec-b71c-44f2f8d81007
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d874fba-76c6-4570-9994-69e3224f33fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d874fba-76c6-4570-9994-69e3224f33fd
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d874fba-76c6-4570-9994-69e3224f33fd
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc465a9b-1a01-41a6-8a22-8c9402342bdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc465a9b-1a01-41a6-8a22-8c9402342bdc
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc465a9b-1a01-41a6-8a22-8c9402342bdc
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-49d18835-7112-4060-94d6-b8b92b09b7dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49d18835-7112-4060-94d6-b8b92b09b7dd
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-49d18835-7112-4060-94d6-b8b92b09b7dd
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2ac7b75-1ffd-4a3b-ba9d-2950bb3e9686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2ac7b75-1ffd-4a3b-ba9d-2950bb3e9686
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2ac7b75-1ffd-4a3b-ba9d-2950bb3e9686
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9097253-682d-43ab-8150-ff41fa134c10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9097253-682d-43ab-8150-ff41fa134c10
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9097253-682d-43ab-8150-ff41fa134c10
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-8cfde14a-f2ad-4057-b7ba-f7d0beaf5775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cfde14a-f2ad-4057-b7ba-f7d0beaf5775
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cfde14a-f2ad-4057-b7ba-f7d0beaf5775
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-84c2b98f-7e29-44fc-b11b-4fe8a86e62de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84c2b98f-7e29-44fc-b11b-4fe8a86e62de
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-84c2b98f-7e29-44fc-b11b-4fe8a86e62de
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc4478b9-9f08-42b9-b8a6-cedb06e37ca4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc4478b9-9f08-42b9-b8a6-cedb06e37ca4
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc4478b9-9f08-42b9-b8a6-cedb06e37ca4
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-57251649-c8f8-4670-a6ff-00404ada0f2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57251649-c8f8-4670-a6ff-00404ada0f2f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-57251649-c8f8-4670-a6ff-00404ada0f2f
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb43039b-1b21-416e-90f3-1208c4739697

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb43039b-1b21-416e-90f3-1208c4739697
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb43039b-1b21-416e-90f3-1208c4739697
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-c62517f5-4ba7-4d95-bd4d-d9eb7caa30e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c62517f5-4ba7-4d95-bd4d-d9eb7caa30e0
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c62517f5-4ba7-4d95-bd4d-d9eb7caa30e0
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a6fd74c-6ea2-408d-a249-00655097a621

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a6fd74c-6ea2-408d-a249-00655097a621
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a6fd74c-6ea2-408d-a249-00655097a621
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3746d1c-00bf-40b4-ad70-1a54165ca64a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3746d1c-00bf-40b4-ad70-1a54165ca64a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3746d1c-00bf-40b4-ad70-1a54165ca64a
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ac70b4c-41be-494f-a893-fc6b0351254f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ac70b4c-41be-494f-a893-fc6b0351254f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ac70b4c-41be-494f-a893-fc6b0351254f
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6693699-7bcb-4405-84a2-cc380a6e142a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6693699-7bcb-4405-84a2-cc380a6e142a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6693699-7bcb-4405-84a2-cc380a6e142a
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-f800be34-866d-4216-9133-be72cb44c30f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f800be34-866d-4216-9133-be72cb44c30f
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f800be34-866d-4216-9133-be72cb44c30f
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-0fde13eb-eeb6-4436-be72-cce1417d0199

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fde13eb-eeb6-4436-be72-cce1417d0199
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fde13eb-eeb6-4436-be72-cce1417d0199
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-633ec152-235f-45d6-8f4e-3bf836bb9a62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-633ec152-235f-45d6-8f4e-3bf836bb9a62
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-633ec152-235f-45d6-8f4e-3bf836bb9a62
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-36d7f715-bd52-4581-8a31-d24135f2761d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36d7f715-bd52-4581-8a31-d24135f2761d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-36d7f715-bd52-4581-8a31-d24135f2761d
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-926def51-c2c9-497c-a57d-0eb6ae070b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-926def51-c2c9-497c-a57d-0eb6ae070b8b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-926def51-c2c9-497c-a57d-0eb6ae070b8b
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-6bd5875a-33db-4720-93d8-04f0cd626614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bd5875a-33db-4720-93d8-04f0cd626614
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bd5875a-33db-4720-93d8-04f0cd626614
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c5bd6f5-0163-4539-92c3-3a6d36359a25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c5bd6f5-0163-4539-92c3-3a6d36359a25
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c5bd6f5-0163-4539-92c3-3a6d36359a25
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce82816e-9cd3-46b8-93cd-070095eee776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce82816e-9cd3-46b8-93cd-070095eee776
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce82816e-9cd3-46b8-93cd-070095eee776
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-35852155-35a3-40b9-a121-98fa84f82193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35852155-35a3-40b9-a121-98fa84f82193
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-35852155-35a3-40b9-a121-98fa84f82193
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ad69123-4310-4517-922b-78064116eb3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad69123-4310-4517-922b-78064116eb3e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ad69123-4310-4517-922b-78064116eb3e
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f163ffd-9e83-47e7-8e53-637fd9301189

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f163ffd-9e83-47e7-8e53-637fd9301189
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f163ffd-9e83-47e7-8e53-637fd9301189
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-56eb497d-b0db-479d-beea-5a710693ddc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56eb497d-b0db-479d-beea-5a710693ddc5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-56eb497d-b0db-479d-beea-5a710693ddc5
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc0f3a91-5dee-464f-be83-05ec3551c9ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc0f3a91-5dee-464f-be83-05ec3551c9ef
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc0f3a91-5dee-464f-be83-05ec3551c9ef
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a7d037c-95b8-43ae-8f96-cffdf2366c36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a7d037c-95b8-43ae-8f96-cffdf2366c36
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a7d037c-95b8-43ae-8f96-cffdf2366c36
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-7af9160c-1cf0-4c44-bad6-9f0c8a72113d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7af9160c-1cf0-4c44-bad6-9f0c8a72113d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7af9160c-1cf0-4c44-bad6-9f0c8a72113d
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ae6fd38-3e38-4d8a-8b54-669c82e7ca05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ae6fd38-3e38-4d8a-8b54-669c82e7ca05
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ae6fd38-3e38-4d8a-8b54-669c82e7ca05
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-eeba47a5-5eed-42ee-a3e8-ef5d16d9cb4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeba47a5-5eed-42ee-a3e8-ef5d16d9cb4d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-eeba47a5-5eed-42ee-a3e8-ef5d16d9cb4d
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d83c73d-20a4-4ede-b2e8-36828fa89b8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d83c73d-20a4-4ede-b2e8-36828fa89b8d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d83c73d-20a4-4ede-b2e8-36828fa89b8d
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-90fcce92-faec-43b7-806b-0e723d756c99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90fcce92-faec-43b7-806b-0e723d756c99
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-90fcce92-faec-43b7-806b-0e723d756c99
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-5784882f-7092-41a7-a974-d9745a35b6cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5784882f-7092-41a7-a974-d9745a35b6cf
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5784882f-7092-41a7-a974-d9745a35b6cf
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-19eb5d5b-4cb7-47ca-8f09-155b84752287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19eb5d5b-4cb7-47ca-8f09-155b84752287
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-19eb5d5b-4cb7-47ca-8f09-155b84752287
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-c59acbf1-e65b-47b6-9283-1f96fa2a5a96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c59acbf1-e65b-47b6-9283-1f96fa2a5a96
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c59acbf1-e65b-47b6-9283-1f96fa2a5a96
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-dcdf6329-e508-408b-9d78-43628522348d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcdf6329-e508-408b-9d78-43628522348d
Content-Type: application/json

--- response: 429 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dcdf6329-e508-408b-9d78-43628522348d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dcdf6329-e508-408b-9d78-43628522348d"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-146821c4-1bc6-49d8-b408-cef594ce11a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-146821c4-1bc6-49d8-b408-cef594ce11a5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-146821c4-1bc6-49d8-b408-cef594ce11a5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-146821c4-1bc6-49d8-b408-cef594ce11a5"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1b85513-044c-478a-a3d8-8cf903d7d7d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1b85513-044c-478a-a3d8-8cf903d7d7d8
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1b85513-044c-478a-a3d8-8cf903d7d7d8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a1b85513-044c-478a-a3d8-8cf903d7d7d8"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-402be993-2df1-4489-ae13-fd8bc5d5e3fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-402be993-2df1-4489-ae13-fd8bc5d5e3fc
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-402be993-2df1-4489-ae13-fd8bc5d5e3fc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-402be993-2df1-4489-ae13-fd8bc5d5e3fc"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-eaf3768f-907f-434c-beca-399385cacf2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaf3768f-907f-434c-beca-399385cacf2b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eaf3768f-907f-434c-beca-399385cacf2b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-eaf3768f-907f-434c-beca-399385cacf2b"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-233f471a-1308-4236-98e4-db6f56eb7bb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-233f471a-1308-4236-98e4-db6f56eb7bb2
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-233f471a-1308-4236-98e4-db6f56eb7bb2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-233f471a-1308-4236-98e4-db6f56eb7bb2"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-d2fdf689-2d4d-438b-a81d-81be805f9dbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2fdf689-2d4d-438b-a81d-81be805f9dbf
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2fdf689-2d4d-438b-a81d-81be805f9dbf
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d2fdf689-2d4d-438b-a81d-81be805f9dbf"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac528c3c-7454-4eb9-9f55-5dcdee23190c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac528c3c-7454-4eb9-9f55-5dcdee23190c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac528c3c-7454-4eb9-9f55-5dcdee23190c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ac528c3c-7454-4eb9-9f55-5dcdee23190c"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-90e0425f-9c9f-4df4-bd08-89c4d67029e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90e0425f-9c9f-4df4-bd08-89c4d67029e7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90e0425f-9c9f-4df4-bd08-89c4d67029e7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-90e0425f-9c9f-4df4-bd08-89c4d67029e7"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1dce336-5fa8-4c19-a132-dc2be2a52e1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1dce336-5fa8-4c19-a132-dc2be2a52e1f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1dce336-5fa8-4c19-a132-dc2be2a52e1f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c1dce336-5fa8-4c19-a132-dc2be2a52e1f"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-8fd51c17-884d-471e-a1d7-bbba772d8870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fd51c17-884d-471e-a1d7-bbba772d8870
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fd51c17-884d-471e-a1d7-bbba772d8870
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8fd51c17-884d-471e-a1d7-bbba772d8870"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-e8622255-fd01-4378-97ef-6769fed6c993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8622255-fd01-4378-97ef-6769fed6c993
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8622255-fd01-4378-97ef-6769fed6c993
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e8622255-fd01-4378-97ef-6769fed6c993"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ddad124-7b77-4eb1-8d32-019840ce2b59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ddad124-7b77-4eb1-8d32-019840ce2b59
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ddad124-7b77-4eb1-8d32-019840ce2b59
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5ddad124-7b77-4eb1-8d32-019840ce2b59"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-baa55f9c-ab94-4f16-ae93-f56266b0ff75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baa55f9c-ab94-4f16-ae93-f56266b0ff75
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-baa55f9c-ab94-4f16-ae93-f56266b0ff75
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-baa55f9c-ab94-4f16-ae93-f56266b0ff75"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d622ac3-5e0d-4277-b703-15e7438876bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d622ac3-5e0d-4277-b703-15e7438876bd
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d622ac3-5e0d-4277-b703-15e7438876bd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6d622ac3-5e0d-4277-b703-15e7438876bd"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7188129-e584-429f-9424-0b8fdcee0a64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7188129-e584-429f-9424-0b8fdcee0a64
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7188129-e584-429f-9424-0b8fdcee0a64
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b7188129-e584-429f-9424-0b8fdcee0a64"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-a3549c73-a699-4aa7-8a44-d9598049155c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3549c73-a699-4aa7-8a44-d9598049155c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3549c73-a699-4aa7-8a44-d9598049155c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a3549c73-a699-4aa7-8a44-d9598049155c"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-00dd0171-3dfc-4620-a25a-04a760a4588a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00dd0171-3dfc-4620-a25a-04a760a4588a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-00dd0171-3dfc-4620-a25a-04a760a4588a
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

{"id":"acc_2aaf0161-6d5f-4f24-9d83-618111728769","handle":"qa-90ab41fa8f90","displayName":"QA 90ab41fa8f90","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.128850540Z"}
```

## 81. DELETE /v1/accounts/me

```text
#81 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ee6fb03-a848-4643-a32f-4a50845a3f13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ee6fb03-a848-4643-a32f-4a50845a3f13
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ee6fb03-a848-4643-a32f-4a50845a3f13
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

## 82. POST /v1/auth/token

```text
#82 POST http://localhost:7070/v1/auth/token
correlation: qa-d3730ef0-9883-41ad-8f65-930ef414361d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3730ef0-9883-41ad-8f65-930ef414361d
Content-Type: application/json

--- request body ---
{"handle":"qa-90ab41fa8f90","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3730ef0-9883-41ad-8f65-930ef414361d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3730ef0-9883-41ad-8f65-930ef414361d"}
```
