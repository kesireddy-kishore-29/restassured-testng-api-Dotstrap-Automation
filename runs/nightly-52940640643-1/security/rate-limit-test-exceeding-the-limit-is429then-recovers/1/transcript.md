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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-37b5b5e5-5a62-4c6b-bcce-3aaa95369d5a` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-1e9d9f5c-20a0-4be4-a14d-846615ca04a0` |
| 3 | `GET /v1/accounts/me` | 200 | 9 | `qa-3030f989-3580-414e-8b31-075ce52bda2c` |
| 4 | `GET /v1/accounts/me` | 200 | 8 | `qa-2c289889-a2aa-424d-9f39-08f97b50e5d4` |
| 5 | `GET /v1/accounts/me` | 200 | 12 | `qa-206a5592-1fb9-473c-a9e0-db26b58248a3` |
| 6 | `GET /v1/accounts/me` | 200 | 8 | `qa-d0115fb4-7e1d-4887-b379-f0aebb333677` |
| 7 | `GET /v1/accounts/me` | 200 | 8 | `qa-0f7ad22f-e64d-4044-8e16-c3c397d59d88` |
| 8 | `GET /v1/accounts/me` | 200 | 7 | `qa-f416a23d-f09b-452c-a79e-57df3d8f577b` |
| 9 | `GET /v1/accounts/me` | 200 | 9 | `qa-dbc27d65-e20c-45d6-8ed1-7133404eac4c` |
| 10 | `GET /v1/accounts/me` | 200 | 8 | `qa-cbace1fa-32f2-49de-9061-541078379b9b` |
| 11 | `GET /v1/accounts/me` | 200 | 9 | `qa-1c11214c-38ae-4a25-b71d-0a873ea437fc` |
| 12 | `GET /v1/accounts/me` | 200 | 7 | `qa-67f00bc3-adcf-48af-89ed-ae1ad34f7590` |
| 13 | `GET /v1/accounts/me` | 200 | 7 | `qa-cfccd9ee-638b-41df-8dfc-0ba2596ff1e4` |
| 14 | `GET /v1/accounts/me` | 200 | 9 | `qa-3839de5b-55dc-453b-a84f-1529c6920d06` |
| 15 | `GET /v1/accounts/me` | 200 | 9 | `qa-bc4ba89f-8171-4743-917c-2dd42ef05281` |
| 16 | `GET /v1/accounts/me` | 200 | 12 | `qa-cf844948-4029-4640-98d3-18d645b34e19` |
| 17 | `GET /v1/accounts/me` | 200 | 13 | `qa-9f8ecd7b-d4b4-45a8-b3b6-9bf1f638eae4` |
| 18 | `GET /v1/accounts/me` | 200 | 10 | `qa-fec65221-5610-4d47-a018-6b8bb4fde387` |
| 19 | `GET /v1/accounts/me` | 200 | 10 | `qa-bc587257-ebe4-4922-9aed-ea78398f86b2` |
| 20 | `GET /v1/accounts/me` | 200 | 9 | `qa-d9ef8eea-50b0-4005-aa52-be53af6a09bc` |
| 21 | `GET /v1/accounts/me` | 200 | 13 | `qa-ca29ffe8-a92e-4e81-8f39-6e258a19b73f` |
| 22 | `GET /v1/accounts/me` | 200 | 25 | `qa-8e9ff5ac-b564-48f9-848b-f8487ec9decd` |
| 23 | `GET /v1/accounts/me` | 200 | 10 | `qa-d26b5f2e-759a-45be-94fe-677172d8a37b` |
| 24 | `GET /v1/accounts/me` | 200 | 11 | `qa-d21dc20d-c391-4b62-92e7-f9a8be5beb20` |
| 25 | `GET /v1/accounts/me` | 200 | 7 | `qa-c47110fa-f14c-49bd-8540-bf1b497a869d` |
| 26 | `GET /v1/accounts/me` | 200 | 12 | `qa-828c18bf-6550-482d-9121-51f70aae822e` |
| 27 | `GET /v1/accounts/me` | 200 | 8 | `qa-13400aab-77a0-4343-8114-683f2ab69b08` |
| 28 | `GET /v1/accounts/me` | 200 | 5 | `qa-df261f89-f83d-4c71-866c-6fad0feb91ab` |
| 29 | `GET /v1/accounts/me` | 200 | 6 | `qa-0f06210f-2382-4a93-963e-bfcbfb130a55` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-6d0acb4d-de5f-46a7-8548-11d1a32af993` |
| 31 | `GET /v1/accounts/me` | 200 | 11 | `qa-35701f97-c390-479b-adad-dbba90490885` |
| 32 | `GET /v1/accounts/me` | 200 | 7 | `qa-26d5e1e7-9995-42e3-b7be-cd82902b3359` |
| 33 | `GET /v1/accounts/me` | 200 | 13 | `qa-bf75ea9b-1d04-4b70-b6d7-093ba66be044` |
| 34 | `GET /v1/accounts/me` | 200 | 10 | `qa-44ee85b5-c25e-4393-a444-f33a7c6317d1` |
| 35 | `GET /v1/accounts/me` | 200 | 6 | `qa-afe764f3-8ec3-446f-a068-c9dc5a16d421` |
| 36 | `GET /v1/accounts/me` | 200 | 15 | `qa-50fc86e7-523a-4e95-9537-5eecebd01be6` |
| 37 | `GET /v1/accounts/me` | 200 | 6 | `qa-025a171b-2025-4f4a-a6f4-e924cf5f35e9` |
| 38 | `GET /v1/accounts/me` | 200 | 11 | `qa-201f1dd1-3094-4475-9397-adc6b917ef6f` |
| 39 | `GET /v1/accounts/me` | 200 | 7 | `qa-06e8dacc-eebe-4bd8-852a-ec88151a85e7` |
| 40 | `GET /v1/accounts/me` | 200 | 7 | `qa-85ed9275-e06a-4644-85b5-edfbb0bf9486` |
| 41 | `GET /v1/accounts/me` | 200 | 5 | `qa-54a4418f-94f0-46ab-874e-257d117bb86d` |
| 42 | `GET /v1/accounts/me` | 200 | 8 | `qa-23262ead-9e13-49ee-a402-03da137e73a7` |
| 43 | `GET /v1/accounts/me` | 200 | 6 | `qa-e84f3548-0891-492e-93d9-d46fbbdb1b60` |
| 44 | `GET /v1/accounts/me` | 200 | 5 | `qa-dec9d49c-0e4a-4ade-975e-5ac5d7da1561` |
| 45 | `GET /v1/accounts/me` | 200 | 7 | `qa-d1c7e4d6-b976-493b-a1ba-b5a20066a8fe` |
| 46 | `GET /v1/accounts/me` | 200 | 6 | `qa-f6d1e91b-6fb0-438e-935e-14a24f3fef77` |
| 47 | `GET /v1/accounts/me` | 200 | 8 | `qa-e5099813-025e-4ef7-8c99-0296a6fff091` |
| 48 | `GET /v1/accounts/me` | 200 | 5 | `qa-2c8d2c90-31ca-44db-9702-3405a58f7a3f` |
| 49 | `GET /v1/accounts/me` | 200 | 5 | `qa-c7360c51-24dc-4c14-a5b5-695e1fc0ee4c` |
| 50 | `GET /v1/accounts/me` | 200 | 6 | `qa-e6ed0192-9d59-4741-a507-b6f15eb6c20f` |
| 51 | `GET /v1/accounts/me` | 200 | 7 | `qa-e85ff0ae-3794-4b3e-8f09-cacdec9a394b` |
| 52 | `GET /v1/accounts/me` | 200 | 15 | `qa-6e1a134f-a61d-43f1-b399-a7acf15219af` |
| 53 | `GET /v1/accounts/me` | 200 | 7 | `qa-2575a5a8-4a91-4406-bb2b-7b636b530589` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-37cda7e5-9763-4d73-83a6-f1dde272c704` |
| 55 | `GET /v1/accounts/me` | 200 | 15 | `qa-1ea9cd64-8100-45ab-9d14-e107110e7ee3` |
| 56 | `GET /v1/accounts/me` | 200 | 7 | `qa-db2c6468-37a9-4338-b8d5-72f2786f394f` |
| 57 | `GET /v1/accounts/me` | 200 | 9 | `qa-a3447ed2-ecbc-4bf7-9e57-df5ce8148e6c` |
| 58 | `GET /v1/accounts/me` | 200 | 10 | `qa-097896c3-0fa6-433a-b0e4-00794f7a9736` |
| 59 | `GET /v1/accounts/me` | 200 | 21 | `qa-cc5749ea-f683-4c06-aab0-ec960474a0fb` |
| 60 | `GET /v1/accounts/me` | 200 | 7 | `qa-eef2f1c3-38e9-4e81-9766-e8e9978258e0` |
| 61 | `GET /v1/accounts/me` | 200 | 6 | `qa-6fe4b74e-7e76-435c-b091-dee0096c9847` |
| 62 | `GET /v1/accounts/me` | 200 | 9 | `qa-72c24758-8710-4606-a27f-63a0e316c1c9` |
| 63 | `GET /v1/accounts/me` | 429 | 7 | `qa-23e711ab-66c9-4ecf-a2bf-234062f999b6` |
| 64 | `GET /v1/accounts/me` | 429 | 9 | `qa-2743d168-4277-48cd-b50f-5d6f717e5452` |
| 65 | `GET /v1/accounts/me` | 429 | 8 | `qa-2306011c-f98c-4cf8-9080-4cafd841aeb6` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-dd7ac602-42fb-48f8-8c76-f00b64bfa5b9` |
| 67 | `GET /v1/accounts/me` | 429 | 6 | `qa-7f1a5e1f-8e6d-4349-9a70-0295e4342b44` |
| 68 | `GET /v1/accounts/me` | 429 | 7 | `qa-93d768cf-4107-47c8-bcce-dee1f5d9e99d` |
| 69 | `GET /v1/accounts/me` | 429 | 7 | `qa-c8e6f2ee-a838-42bf-b9c8-d6896b2d84e1` |
| 70 | `GET /v1/accounts/me` | 429 | 6 | `qa-577bf65d-2708-48c9-abad-454e4d101d2a` |
| 71 | `GET /v1/accounts/me` | 429 | 5 | `qa-940cd7f8-dd72-4982-87b3-36d21d84e7cd` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-2e8064ee-34ef-4660-b3cb-44066b369142` |
| 73 | `GET /v1/accounts/me` | 429 | 5 | `qa-883e6acc-7da9-4d8d-9194-812215007ce7` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-f177e3df-688f-4318-a33e-85d3beda005e` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-e6d71e5f-82fa-4bb6-8a5d-695f61cf416c` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-0e0f728f-9f7e-4c22-a093-fe5102f30984` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-7f268af4-d7ea-4ea9-b796-558881a94db9` |
| 78 | `GET /v1/accounts/me` | 429 | 5 | `qa-9ceacf4f-0799-4135-ae8f-5ba82a9a04c3` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-4f001f7e-a4ac-46c0-8e4e-5079f54d59bd` |
| 80 | `GET /v1/accounts/me` | 429 | 6 | `qa-083da7cd-100e-41ad-bb77-7bbc9aa06323` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-4f8aac7a-64a8-46ea-9338-bcd56e205546` |
| 82 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-12f63d8d-cb55-488b-b1ef-7648bc876d9b` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-d1bd2ee4-4126-47e7-838e-01772a04da91` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-37b5b5e5-5a62-4c6b-bcce-3aaa95369d5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37b5b5e5-5a62-4c6b-bcce-3aaa95369d5a
Content-Type: application/json

--- request body ---
{"handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-37b5b5e5-5a62-4c6b-bcce-3aaa95369d5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-375cfa76da36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1e9d9f5c-20a0-4be4-a14d-846615ca04a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e9d9f5c-20a0-4be4-a14d-846615ca04a0
Content-Type: application/json

--- request body ---
{"handle":"qa-375cfa76da36","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e9d9f5c-20a0-4be4-a14d-846615ca04a0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-3030f989-3580-414e-8b31-075ce52bda2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3030f989-3580-414e-8b31-075ce52bda2c
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3030f989-3580-414e-8b31-075ce52bda2c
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c289889-a2aa-424d-9f39-08f97b50e5d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c289889-a2aa-424d-9f39-08f97b50e5d4
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c289889-a2aa-424d-9f39-08f97b50e5d4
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-206a5592-1fb9-473c-a9e0-db26b58248a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-206a5592-1fb9-473c-a9e0-db26b58248a3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-206a5592-1fb9-473c-a9e0-db26b58248a3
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0115fb4-7e1d-4887-b379-f0aebb333677

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0115fb4-7e1d-4887-b379-f0aebb333677
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0115fb4-7e1d-4887-b379-f0aebb333677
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f7ad22f-e64d-4044-8e16-c3c397d59d88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f7ad22f-e64d-4044-8e16-c3c397d59d88
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f7ad22f-e64d-4044-8e16-c3c397d59d88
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-f416a23d-f09b-452c-a79e-57df3d8f577b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f416a23d-f09b-452c-a79e-57df3d8f577b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f416a23d-f09b-452c-a79e-57df3d8f577b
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-dbc27d65-e20c-45d6-8ed1-7133404eac4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbc27d65-e20c-45d6-8ed1-7133404eac4c
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbc27d65-e20c-45d6-8ed1-7133404eac4c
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-cbace1fa-32f2-49de-9061-541078379b9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbace1fa-32f2-49de-9061-541078379b9b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbace1fa-32f2-49de-9061-541078379b9b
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c11214c-38ae-4a25-b71d-0a873ea437fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c11214c-38ae-4a25-b71d-0a873ea437fc
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c11214c-38ae-4a25-b71d-0a873ea437fc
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-67f00bc3-adcf-48af-89ed-ae1ad34f7590

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67f00bc3-adcf-48af-89ed-ae1ad34f7590
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-67f00bc3-adcf-48af-89ed-ae1ad34f7590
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-cfccd9ee-638b-41df-8dfc-0ba2596ff1e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfccd9ee-638b-41df-8dfc-0ba2596ff1e4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfccd9ee-638b-41df-8dfc-0ba2596ff1e4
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-3839de5b-55dc-453b-a84f-1529c6920d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3839de5b-55dc-453b-a84f-1529c6920d06
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3839de5b-55dc-453b-a84f-1529c6920d06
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc4ba89f-8171-4743-917c-2dd42ef05281

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc4ba89f-8171-4743-917c-2dd42ef05281
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc4ba89f-8171-4743-917c-2dd42ef05281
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf844948-4029-4640-98d3-18d645b34e19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf844948-4029-4640-98d3-18d645b34e19
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf844948-4029-4640-98d3-18d645b34e19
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f8ecd7b-d4b4-45a8-b3b6-9bf1f638eae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f8ecd7b-d4b4-45a8-b3b6-9bf1f638eae4
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f8ecd7b-d4b4-45a8-b3b6-9bf1f638eae4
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-fec65221-5610-4d47-a018-6b8bb4fde387

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fec65221-5610-4d47-a018-6b8bb4fde387
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-fec65221-5610-4d47-a018-6b8bb4fde387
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc587257-ebe4-4922-9aed-ea78398f86b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc587257-ebe4-4922-9aed-ea78398f86b2
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc587257-ebe4-4922-9aed-ea78398f86b2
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9ef8eea-50b0-4005-aa52-be53af6a09bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9ef8eea-50b0-4005-aa52-be53af6a09bc
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9ef8eea-50b0-4005-aa52-be53af6a09bc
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca29ffe8-a92e-4e81-8f39-6e258a19b73f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca29ffe8-a92e-4e81-8f39-6e258a19b73f
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca29ffe8-a92e-4e81-8f39-6e258a19b73f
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-8e9ff5ac-b564-48f9-848b-f8487ec9decd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e9ff5ac-b564-48f9-848b-f8487ec9decd
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e9ff5ac-b564-48f9-848b-f8487ec9decd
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-d26b5f2e-759a-45be-94fe-677172d8a37b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d26b5f2e-759a-45be-94fe-677172d8a37b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d26b5f2e-759a-45be-94fe-677172d8a37b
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-d21dc20d-c391-4b62-92e7-f9a8be5beb20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d21dc20d-c391-4b62-92e7-f9a8be5beb20
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d21dc20d-c391-4b62-92e7-f9a8be5beb20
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-c47110fa-f14c-49bd-8540-bf1b497a869d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c47110fa-f14c-49bd-8540-bf1b497a869d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c47110fa-f14c-49bd-8540-bf1b497a869d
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-828c18bf-6550-482d-9121-51f70aae822e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-828c18bf-6550-482d-9121-51f70aae822e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-828c18bf-6550-482d-9121-51f70aae822e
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-13400aab-77a0-4343-8114-683f2ab69b08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13400aab-77a0-4343-8114-683f2ab69b08
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-13400aab-77a0-4343-8114-683f2ab69b08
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-df261f89-f83d-4c71-866c-6fad0feb91ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df261f89-f83d-4c71-866c-6fad0feb91ab
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-df261f89-f83d-4c71-866c-6fad0feb91ab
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f06210f-2382-4a93-963e-bfcbfb130a55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f06210f-2382-4a93-963e-bfcbfb130a55
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f06210f-2382-4a93-963e-bfcbfb130a55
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d0acb4d-de5f-46a7-8548-11d1a32af993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d0acb4d-de5f-46a7-8548-11d1a32af993
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d0acb4d-de5f-46a7-8548-11d1a32af993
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-35701f97-c390-479b-adad-dbba90490885

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35701f97-c390-479b-adad-dbba90490885
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-35701f97-c390-479b-adad-dbba90490885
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-26d5e1e7-9995-42e3-b7be-cd82902b3359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d5e1e7-9995-42e3-b7be-cd82902b3359
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-26d5e1e7-9995-42e3-b7be-cd82902b3359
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf75ea9b-1d04-4b70-b6d7-093ba66be044

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf75ea9b-1d04-4b70-b6d7-093ba66be044
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf75ea9b-1d04-4b70-b6d7-093ba66be044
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-44ee85b5-c25e-4393-a444-f33a7c6317d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44ee85b5-c25e-4393-a444-f33a7c6317d1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-44ee85b5-c25e-4393-a444-f33a7c6317d1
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-afe764f3-8ec3-446f-a068-c9dc5a16d421

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afe764f3-8ec3-446f-a068-c9dc5a16d421
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-afe764f3-8ec3-446f-a068-c9dc5a16d421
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-50fc86e7-523a-4e95-9537-5eecebd01be6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50fc86e7-523a-4e95-9537-5eecebd01be6
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-50fc86e7-523a-4e95-9537-5eecebd01be6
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-025a171b-2025-4f4a-a6f4-e924cf5f35e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-025a171b-2025-4f4a-a6f4-e924cf5f35e9
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-025a171b-2025-4f4a-a6f4-e924cf5f35e9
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-201f1dd1-3094-4475-9397-adc6b917ef6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-201f1dd1-3094-4475-9397-adc6b917ef6f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-201f1dd1-3094-4475-9397-adc6b917ef6f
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-06e8dacc-eebe-4bd8-852a-ec88151a85e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06e8dacc-eebe-4bd8-852a-ec88151a85e7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-06e8dacc-eebe-4bd8-852a-ec88151a85e7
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-85ed9275-e06a-4644-85b5-edfbb0bf9486

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85ed9275-e06a-4644-85b5-edfbb0bf9486
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-85ed9275-e06a-4644-85b5-edfbb0bf9486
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-54a4418f-94f0-46ab-874e-257d117bb86d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54a4418f-94f0-46ab-874e-257d117bb86d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-54a4418f-94f0-46ab-874e-257d117bb86d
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-23262ead-9e13-49ee-a402-03da137e73a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23262ead-9e13-49ee-a402-03da137e73a7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-23262ead-9e13-49ee-a402-03da137e73a7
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-e84f3548-0891-492e-93d9-d46fbbdb1b60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e84f3548-0891-492e-93d9-d46fbbdb1b60
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e84f3548-0891-492e-93d9-d46fbbdb1b60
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-dec9d49c-0e4a-4ade-975e-5ac5d7da1561

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dec9d49c-0e4a-4ade-975e-5ac5d7da1561
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-dec9d49c-0e4a-4ade-975e-5ac5d7da1561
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1c7e4d6-b976-493b-a1ba-b5a20066a8fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1c7e4d6-b976-493b-a1ba-b5a20066a8fe
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1c7e4d6-b976-493b-a1ba-b5a20066a8fe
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-f6d1e91b-6fb0-438e-935e-14a24f3fef77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6d1e91b-6fb0-438e-935e-14a24f3fef77
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6d1e91b-6fb0-438e-935e-14a24f3fef77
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5099813-025e-4ef7-8c99-0296a6fff091

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5099813-025e-4ef7-8c99-0296a6fff091
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5099813-025e-4ef7-8c99-0296a6fff091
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c8d2c90-31ca-44db-9702-3405a58f7a3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c8d2c90-31ca-44db-9702-3405a58f7a3f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c8d2c90-31ca-44db-9702-3405a58f7a3f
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-c7360c51-24dc-4c14-a5b5-695e1fc0ee4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7360c51-24dc-4c14-a5b5-695e1fc0ee4c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7360c51-24dc-4c14-a5b5-695e1fc0ee4c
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6ed0192-9d59-4741-a507-b6f15eb6c20f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6ed0192-9d59-4741-a507-b6f15eb6c20f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6ed0192-9d59-4741-a507-b6f15eb6c20f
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-e85ff0ae-3794-4b3e-8f09-cacdec9a394b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e85ff0ae-3794-4b3e-8f09-cacdec9a394b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e85ff0ae-3794-4b3e-8f09-cacdec9a394b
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e1a134f-a61d-43f1-b399-a7acf15219af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e1a134f-a61d-43f1-b399-a7acf15219af
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e1a134f-a61d-43f1-b399-a7acf15219af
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-2575a5a8-4a91-4406-bb2b-7b636b530589

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2575a5a8-4a91-4406-bb2b-7b636b530589
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2575a5a8-4a91-4406-bb2b-7b636b530589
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-37cda7e5-9763-4d73-83a6-f1dde272c704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37cda7e5-9763-4d73-83a6-f1dde272c704
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-37cda7e5-9763-4d73-83a6-f1dde272c704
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ea9cd64-8100-45ab-9d14-e107110e7ee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ea9cd64-8100-45ab-9d14-e107110e7ee3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ea9cd64-8100-45ab-9d14-e107110e7ee3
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-db2c6468-37a9-4338-b8d5-72f2786f394f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db2c6468-37a9-4338-b8d5-72f2786f394f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-db2c6468-37a9-4338-b8d5-72f2786f394f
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-a3447ed2-ecbc-4bf7-9e57-df5ce8148e6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3447ed2-ecbc-4bf7-9e57-df5ce8148e6c
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3447ed2-ecbc-4bf7-9e57-df5ce8148e6c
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-097896c3-0fa6-433a-b0e4-00794f7a9736

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-097896c3-0fa6-433a-b0e4-00794f7a9736
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-097896c3-0fa6-433a-b0e4-00794f7a9736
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc5749ea-f683-4c06-aab0-ec960474a0fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc5749ea-f683-4c06-aab0-ec960474a0fb
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc5749ea-f683-4c06-aab0-ec960474a0fb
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-eef2f1c3-38e9-4e81-9766-e8e9978258e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eef2f1c3-38e9-4e81-9766-e8e9978258e0
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-eef2f1c3-38e9-4e81-9766-e8e9978258e0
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-6fe4b74e-7e76-435c-b091-dee0096c9847

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe4b74e-7e76-435c-b091-dee0096c9847
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fe4b74e-7e76-435c-b091-dee0096c9847
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-72c24758-8710-4606-a27f-63a0e316c1c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72c24758-8710-4606-a27f-63a0e316c1c9
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-72c24758-8710-4606-a27f-63a0e316c1c9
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-23e711ab-66c9-4ecf-a2bf-234062f999b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23e711ab-66c9-4ecf-a2bf-234062f999b6
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23e711ab-66c9-4ecf-a2bf-234062f999b6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-23e711ab-66c9-4ecf-a2bf-234062f999b6"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-2743d168-4277-48cd-b50f-5d6f717e5452

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2743d168-4277-48cd-b50f-5d6f717e5452
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2743d168-4277-48cd-b50f-5d6f717e5452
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2743d168-4277-48cd-b50f-5d6f717e5452"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-2306011c-f98c-4cf8-9080-4cafd841aeb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2306011c-f98c-4cf8-9080-4cafd841aeb6
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2306011c-f98c-4cf8-9080-4cafd841aeb6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2306011c-f98c-4cf8-9080-4cafd841aeb6"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd7ac602-42fb-48f8-8c76-f00b64bfa5b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd7ac602-42fb-48f8-8c76-f00b64bfa5b9
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd7ac602-42fb-48f8-8c76-f00b64bfa5b9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dd7ac602-42fb-48f8-8c76-f00b64bfa5b9"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f1a5e1f-8e6d-4349-9a70-0295e4342b44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f1a5e1f-8e6d-4349-9a70-0295e4342b44
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f1a5e1f-8e6d-4349-9a70-0295e4342b44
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7f1a5e1f-8e6d-4349-9a70-0295e4342b44"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-93d768cf-4107-47c8-bcce-dee1f5d9e99d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93d768cf-4107-47c8-bcce-dee1f5d9e99d
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93d768cf-4107-47c8-bcce-dee1f5d9e99d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-93d768cf-4107-47c8-bcce-dee1f5d9e99d"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8e6f2ee-a838-42bf-b9c8-d6896b2d84e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8e6f2ee-a838-42bf-b9c8-d6896b2d84e1
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8e6f2ee-a838-42bf-b9c8-d6896b2d84e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c8e6f2ee-a838-42bf-b9c8-d6896b2d84e1"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-577bf65d-2708-48c9-abad-454e4d101d2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-577bf65d-2708-48c9-abad-454e4d101d2a
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-577bf65d-2708-48c9-abad-454e4d101d2a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-577bf65d-2708-48c9-abad-454e4d101d2a"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-940cd7f8-dd72-4982-87b3-36d21d84e7cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-940cd7f8-dd72-4982-87b3-36d21d84e7cd
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-940cd7f8-dd72-4982-87b3-36d21d84e7cd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-940cd7f8-dd72-4982-87b3-36d21d84e7cd"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e8064ee-34ef-4660-b3cb-44066b369142

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e8064ee-34ef-4660-b3cb-44066b369142
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e8064ee-34ef-4660-b3cb-44066b369142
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2e8064ee-34ef-4660-b3cb-44066b369142"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-883e6acc-7da9-4d8d-9194-812215007ce7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-883e6acc-7da9-4d8d-9194-812215007ce7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-883e6acc-7da9-4d8d-9194-812215007ce7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-883e6acc-7da9-4d8d-9194-812215007ce7"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-f177e3df-688f-4318-a33e-85d3beda005e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f177e3df-688f-4318-a33e-85d3beda005e
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f177e3df-688f-4318-a33e-85d3beda005e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f177e3df-688f-4318-a33e-85d3beda005e"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6d71e5f-82fa-4bb6-8a5d-695f61cf416c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6d71e5f-82fa-4bb6-8a5d-695f61cf416c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e6d71e5f-82fa-4bb6-8a5d-695f61cf416c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e6d71e5f-82fa-4bb6-8a5d-695f61cf416c"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e0f728f-9f7e-4c22-a093-fe5102f30984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e0f728f-9f7e-4c22-a093-fe5102f30984
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e0f728f-9f7e-4c22-a093-fe5102f30984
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0e0f728f-9f7e-4c22-a093-fe5102f30984"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f268af4-d7ea-4ea9-b796-558881a94db9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f268af4-d7ea-4ea9-b796-558881a94db9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f268af4-d7ea-4ea9-b796-558881a94db9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7f268af4-d7ea-4ea9-b796-558881a94db9"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ceacf4f-0799-4135-ae8f-5ba82a9a04c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ceacf4f-0799-4135-ae8f-5ba82a9a04c3
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ceacf4f-0799-4135-ae8f-5ba82a9a04c3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9ceacf4f-0799-4135-ae8f-5ba82a9a04c3"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f001f7e-a4ac-46c0-8e4e-5079f54d59bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f001f7e-a4ac-46c0-8e4e-5079f54d59bd
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f001f7e-a4ac-46c0-8e4e-5079f54d59bd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4f001f7e-a4ac-46c0-8e4e-5079f54d59bd"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-083da7cd-100e-41ad-bb77-7bbc9aa06323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-083da7cd-100e-41ad-bb77-7bbc9aa06323
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-083da7cd-100e-41ad-bb77-7bbc9aa06323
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-083da7cd-100e-41ad-bb77-7bbc9aa06323"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f8aac7a-64a8-46ea-9338-bcd56e205546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f8aac7a-64a8-46ea-9338-bcd56e205546
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f8aac7a-64a8-46ea-9338-bcd56e205546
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

{"id":"acc_218d9203-12fd-4ac9-83e0-fa4ebe2070bb","handle":"qa-375cfa76da36","displayName":"QA 375cfa76da36","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.827206381Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12f63d8d-cb55-488b-b1ef-7648bc876d9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12f63d8d-cb55-488b-b1ef-7648bc876d9b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12f63d8d-cb55-488b-b1ef-7648bc876d9b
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
correlation: qa-d1bd2ee4-4126-47e7-838e-01772a04da91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1bd2ee4-4126-47e7-838e-01772a04da91
Content-Type: application/json

--- request body ---
{"handle":"qa-375cfa76da36","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1bd2ee4-4126-47e7-838e-01772a04da91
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d1bd2ee4-4126-47e7-838e-01772a04da91"}
```
