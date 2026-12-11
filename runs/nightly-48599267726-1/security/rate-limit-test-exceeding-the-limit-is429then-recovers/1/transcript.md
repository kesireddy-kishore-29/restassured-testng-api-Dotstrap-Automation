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
| 1 | `POST /v1/accounts` | 201 | 58 | `qa-ab76ba40-fcef-4494-b3db-9913f34b9bc7` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-e85640bd-5ff8-40b6-a3dc-856aef852758` |
| 3 | `GET /v1/accounts/me` | 200 | 21 | `qa-9686e310-2359-444c-9adc-0c31672fcabe` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-4bf74326-091a-44a4-8d28-435c28dfca71` |
| 5 | `GET /v1/accounts/me` | 200 | 14 | `qa-8f156db2-affd-49db-b843-e0a352c591ab` |
| 6 | `GET /v1/accounts/me` | 200 | 13 | `qa-5f30aef0-f3ef-4e88-afda-f625bffdc28e` |
| 7 | `GET /v1/accounts/me` | 200 | 10 | `qa-2f2e7688-ebeb-40f8-b4a0-026f78c58463` |
| 8 | `GET /v1/accounts/me` | 200 | 23 | `qa-90b2f3ed-99b8-4d0b-8e65-4961d4bc9bf5` |
| 9 | `GET /v1/accounts/me` | 200 | 8 | `qa-83be9d88-69a6-4a54-89d1-11af197e056b` |
| 10 | `GET /v1/accounts/me` | 200 | 13 | `qa-384e52ad-a972-4c15-a49d-ec5c20bb2adb` |
| 11 | `GET /v1/accounts/me` | 200 | 7 | `qa-d104a5bc-4c8a-4e17-81e2-cf6c0a0d4d0f` |
| 12 | `GET /v1/accounts/me` | 200 | 7 | `qa-26be14c6-89d6-470f-9b90-a72242a1ca37` |
| 13 | `GET /v1/accounts/me` | 200 | 12 | `qa-de0fca13-6408-4024-8e1a-e689fafdb8d2` |
| 14 | `GET /v1/accounts/me` | 200 | 13 | `qa-4ea2811f-09e0-488e-a0a4-33473f20173e` |
| 15 | `GET /v1/accounts/me` | 200 | 12 | `qa-a2bea33a-5f4b-4004-8dcf-47249a87f035` |
| 16 | `GET /v1/accounts/me` | 200 | 14 | `qa-a911bdea-e9f0-42af-ac0e-4ebe1959e585` |
| 17 | `GET /v1/accounts/me` | 200 | 7 | `qa-a493c130-16d4-4915-8772-0f5e0d409d88` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-2a9edc68-be12-4b75-8f4d-26c377b0a94f` |
| 19 | `GET /v1/accounts/me` | 200 | 7 | `qa-8274a559-094a-4629-b133-9ae9d67a27dc` |
| 20 | `GET /v1/accounts/me` | 200 | 6 | `qa-3741ba69-4dad-412e-958f-4d61dbc6c144` |
| 21 | `GET /v1/accounts/me` | 200 | 6 | `qa-02015ac5-ffae-44f2-a0af-31062b75752b` |
| 22 | `GET /v1/accounts/me` | 200 | 12 | `qa-99c9bd99-4b34-4397-a71f-c02887a89315` |
| 23 | `GET /v1/accounts/me` | 200 | 13 | `qa-dc1c1363-297a-4d7f-bcc3-8777681d1f88` |
| 24 | `GET /v1/accounts/me` | 200 | 8 | `qa-b5b67a87-27b7-4e7b-a7aa-4668b643e045` |
| 25 | `GET /v1/accounts/me` | 200 | 12 | `qa-432d5b1a-c67c-4f2f-a417-4fe8f343e180` |
| 26 | `GET /v1/accounts/me` | 200 | 13 | `qa-12999dec-e693-4f56-9633-09c9f21c97ab` |
| 27 | `GET /v1/accounts/me` | 200 | 26 | `qa-0c554a32-465e-4add-ab14-d9b2fdb33c88` |
| 28 | `GET /v1/accounts/me` | 200 | 13 | `qa-e326b686-9b2d-49fb-9d15-43fafef25dbb` |
| 29 | `GET /v1/accounts/me` | 200 | 12 | `qa-c8a74a39-d7aa-4477-b837-52b30583e1a8` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-f8c4ea29-7ba7-4d43-af80-bb1aa63a16b0` |
| 31 | `GET /v1/accounts/me` | 200 | 17 | `qa-5aa66508-701f-49de-a143-d363d7385926` |
| 32 | `GET /v1/accounts/me` | 200 | 18 | `qa-99f31fb5-72ad-4350-8ce5-9b11e46367bf` |
| 33 | `GET /v1/accounts/me` | 200 | 13 | `qa-22664936-cd25-4f31-a9e9-7c3a22ebc7b1` |
| 34 | `GET /v1/accounts/me` | 200 | 8 | `qa-11dedda1-f336-4557-8614-308a7944e52a` |
| 35 | `GET /v1/accounts/me` | 200 | 6 | `qa-34af80b2-bcd9-4243-9f19-44cd5a5803f4` |
| 36 | `GET /v1/accounts/me` | 200 | 19 | `qa-c52b7a47-050c-491c-a579-4c360af82b09` |
| 37 | `GET /v1/accounts/me` | 200 | 13 | `qa-b9ca2fe1-5667-4121-a69d-944c3236d419` |
| 38 | `GET /v1/accounts/me` | 200 | 14 | `qa-1c29472a-1e19-47de-992e-d4ee3231ae00` |
| 39 | `GET /v1/accounts/me` | 200 | 16 | `qa-672adc60-549a-4146-b68a-99d0eb9217d6` |
| 40 | `GET /v1/accounts/me` | 200 | 19 | `qa-a5b1ee78-785b-4ee5-993b-1e4db4bd6947` |
| 41 | `GET /v1/accounts/me` | 200 | 10 | `qa-d03022ac-b134-42e7-b9b3-2e2129336db4` |
| 42 | `GET /v1/accounts/me` | 200 | 8 | `qa-de9a1239-bef5-452f-bb02-2768a83fd950` |
| 43 | `GET /v1/accounts/me` | 200 | 5 | `qa-109e217e-0126-461b-a270-a867067043dc` |
| 44 | `GET /v1/accounts/me` | 200 | 5 | `qa-f53c2858-f7f9-4c54-bb56-62c66fb2208b` |
| 45 | `GET /v1/accounts/me` | 200 | 9 | `qa-8a5f8ce0-0791-48e3-b3f5-16f421b5f374` |
| 46 | `GET /v1/accounts/me` | 200 | 6 | `qa-1d96a053-6742-459a-bb12-0c849d42dfa3` |
| 47 | `GET /v1/accounts/me` | 200 | 7 | `qa-0215c965-83bc-4d76-b7d8-5d2b5f85c63a` |
| 48 | `GET /v1/accounts/me` | 200 | 9 | `qa-f82b20ef-95c0-4b25-90ab-8340ec7a324b` |
| 49 | `GET /v1/accounts/me` | 200 | 11 | `qa-0201a871-5993-4e25-ac6a-6896b3595ec0` |
| 50 | `GET /v1/accounts/me` | 200 | 11 | `qa-1a958a2c-606e-4cb4-8b67-5f98c5e0b48f` |
| 51 | `GET /v1/accounts/me` | 200 | 7 | `qa-626dccd5-d769-48c1-ba54-767517f54f14` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-ea9d2145-d96a-49a8-9a27-9d9979c6c43b` |
| 53 | `GET /v1/accounts/me` | 200 | 9 | `qa-0137f6bc-9016-43cc-9f71-1532ddddf9a1` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-66ad4104-3d82-4657-a8c2-bd69482fdadf` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-e3c820e7-2c31-4c09-9e35-061f1413f28b` |
| 56 | `GET /v1/accounts/me` | 200 | 6 | `qa-4a75eb81-3319-4be7-8c5b-ab4606173ce8` |
| 57 | `GET /v1/accounts/me` | 200 | 8 | `qa-790e51ba-10bb-4f7d-84ae-adfc1df74e28` |
| 58 | `GET /v1/accounts/me` | 200 | 5 | `qa-5ca8b0bb-7fde-40c8-988a-b80dfb1e032d` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-f64fec27-cbe2-4d16-b00a-6b73263ea702` |
| 60 | `GET /v1/accounts/me` | 200 | 5 | `qa-08c6b1ee-9e65-44f7-a9cb-d7e9e4f0507d` |
| 61 | `GET /v1/accounts/me` | 200 | 6 | `qa-a7a97f09-350b-43b1-bf54-c4fe6986c5d3` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-2caa9c73-3290-4b5e-bfe3-eb8205a810ef` |
| 63 | `GET /v1/accounts/me` | 429 | 8 | `qa-cac1f31c-c6c6-445f-809e-38618d903e85` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-33d2975a-0e6c-4d18-9cca-4fef0a5307d1` |
| 65 | `GET /v1/accounts/me` | 429 | 4 | `qa-3a688fe2-ff36-4b76-bd63-21c45aff754c` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-4251c920-88d5-49ce-81ba-133b146710d5` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-a057b671-614c-494d-a49e-e61ca58780b5` |
| 68 | `GET /v1/accounts/me` | 429 | 5 | `qa-2471df61-dd3f-4ed5-809d-c6198aa29665` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-5d5a7186-3606-4450-9b25-64d50ac77e55` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-cc42e2b7-a42c-437c-8e34-17bb3cfb30de` |
| 71 | `GET /v1/accounts/me` | 429 | 5 | `qa-ff3241ab-69da-4bc9-8a14-f89164c5f8ed` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-cb69ec27-6605-4a14-bbb4-8fe594eabf56` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-d1375769-81ae-49cb-83ce-77c31c2e8741` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-946cc7e3-8c16-46a4-9e07-968c85ba51a1` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-cc43960d-c719-42b9-a83e-54350f7a3878` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-def667f8-c134-444d-b796-f11d47fe37e3` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-18559fc8-e3bd-4e4d-a98c-0c43e843cf73` |
| 78 | `GET /v1/accounts/me` | 429 | 5 | `qa-be1e3552-b884-47ff-ab3f-89d541d0b3c8` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-77fd71e7-70f9-4605-aaf4-0a416c84d7c8` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-2b360ad8-baa8-4a25-ae8e-2e8d21213e0e` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-88bfa139-5128-40e8-870e-6e498ac003f8` |
| 82 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-fbb52e01-a49b-4027-bfea-a389a33aa598` |
| 83 | `POST /v1/auth/token` | 401 | 4 | `qa-96f672bc-dae6-4580-a15a-0d099280cd02` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ab76ba40-fcef-4494-b3db-9913f34b9bc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab76ba40-fcef-4494-b3db-9913f34b9bc7
Content-Type: application/json

--- request body ---
{"handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab76ba40-fcef-4494-b3db-9913f34b9bc7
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
Location: /v1/accounts/qa-c6cc311f6f58
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e85640bd-5ff8-40b6-a3dc-856aef852758

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e85640bd-5ff8-40b6-a3dc-856aef852758
Content-Type: application/json

--- request body ---
{"handle":"qa-c6cc311f6f58","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e85640bd-5ff8-40b6-a3dc-856aef852758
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9686e310-2359-444c-9adc-0c31672fcabe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9686e310-2359-444c-9adc-0c31672fcabe
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9686e310-2359-444c-9adc-0c31672fcabe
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-4bf74326-091a-44a4-8d28-435c28dfca71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf74326-091a-44a4-8d28-435c28dfca71
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bf74326-091a-44a4-8d28-435c28dfca71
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f156db2-affd-49db-b843-e0a352c591ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f156db2-affd-49db-b843-e0a352c591ab
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f156db2-affd-49db-b843-e0a352c591ab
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f30aef0-f3ef-4e88-afda-f625bffdc28e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f30aef0-f3ef-4e88-afda-f625bffdc28e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f30aef0-f3ef-4e88-afda-f625bffdc28e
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f2e7688-ebeb-40f8-b4a0-026f78c58463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f2e7688-ebeb-40f8-b4a0-026f78c58463
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f2e7688-ebeb-40f8-b4a0-026f78c58463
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-90b2f3ed-99b8-4d0b-8e65-4961d4bc9bf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90b2f3ed-99b8-4d0b-8e65-4961d4bc9bf5
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-90b2f3ed-99b8-4d0b-8e65-4961d4bc9bf5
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-83be9d88-69a6-4a54-89d1-11af197e056b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83be9d88-69a6-4a54-89d1-11af197e056b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-83be9d88-69a6-4a54-89d1-11af197e056b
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-384e52ad-a972-4c15-a49d-ec5c20bb2adb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-384e52ad-a972-4c15-a49d-ec5c20bb2adb
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-384e52ad-a972-4c15-a49d-ec5c20bb2adb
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-d104a5bc-4c8a-4e17-81e2-cf6c0a0d4d0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d104a5bc-4c8a-4e17-81e2-cf6c0a0d4d0f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d104a5bc-4c8a-4e17-81e2-cf6c0a0d4d0f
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-26be14c6-89d6-470f-9b90-a72242a1ca37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26be14c6-89d6-470f-9b90-a72242a1ca37
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-26be14c6-89d6-470f-9b90-a72242a1ca37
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-de0fca13-6408-4024-8e1a-e689fafdb8d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de0fca13-6408-4024-8e1a-e689fafdb8d2
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-de0fca13-6408-4024-8e1a-e689fafdb8d2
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-4ea2811f-09e0-488e-a0a4-33473f20173e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ea2811f-09e0-488e-a0a4-33473f20173e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ea2811f-09e0-488e-a0a4-33473f20173e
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-a2bea33a-5f4b-4004-8dcf-47249a87f035

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2bea33a-5f4b-4004-8dcf-47249a87f035
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2bea33a-5f4b-4004-8dcf-47249a87f035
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-a911bdea-e9f0-42af-ac0e-4ebe1959e585

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a911bdea-e9f0-42af-ac0e-4ebe1959e585
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a911bdea-e9f0-42af-ac0e-4ebe1959e585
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-a493c130-16d4-4915-8772-0f5e0d409d88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a493c130-16d4-4915-8772-0f5e0d409d88
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a493c130-16d4-4915-8772-0f5e0d409d88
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a9edc68-be12-4b75-8f4d-26c377b0a94f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a9edc68-be12-4b75-8f4d-26c377b0a94f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a9edc68-be12-4b75-8f4d-26c377b0a94f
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-8274a559-094a-4629-b133-9ae9d67a27dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8274a559-094a-4629-b133-9ae9d67a27dc
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8274a559-094a-4629-b133-9ae9d67a27dc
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-3741ba69-4dad-412e-958f-4d61dbc6c144

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3741ba69-4dad-412e-958f-4d61dbc6c144
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3741ba69-4dad-412e-958f-4d61dbc6c144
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-02015ac5-ffae-44f2-a0af-31062b75752b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02015ac5-ffae-44f2-a0af-31062b75752b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-02015ac5-ffae-44f2-a0af-31062b75752b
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-99c9bd99-4b34-4397-a71f-c02887a89315

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99c9bd99-4b34-4397-a71f-c02887a89315
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-99c9bd99-4b34-4397-a71f-c02887a89315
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc1c1363-297a-4d7f-bcc3-8777681d1f88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc1c1363-297a-4d7f-bcc3-8777681d1f88
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc1c1363-297a-4d7f-bcc3-8777681d1f88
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-b5b67a87-27b7-4e7b-a7aa-4668b643e045

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5b67a87-27b7-4e7b-a7aa-4668b643e045
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5b67a87-27b7-4e7b-a7aa-4668b643e045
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-432d5b1a-c67c-4f2f-a417-4fe8f343e180

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-432d5b1a-c67c-4f2f-a417-4fe8f343e180
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-432d5b1a-c67c-4f2f-a417-4fe8f343e180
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-12999dec-e693-4f56-9633-09c9f21c97ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12999dec-e693-4f56-9633-09c9f21c97ab
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-12999dec-e693-4f56-9633-09c9f21c97ab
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c554a32-465e-4add-ab14-d9b2fdb33c88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c554a32-465e-4add-ab14-d9b2fdb33c88
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c554a32-465e-4add-ab14-d9b2fdb33c88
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-e326b686-9b2d-49fb-9d15-43fafef25dbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e326b686-9b2d-49fb-9d15-43fafef25dbb
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e326b686-9b2d-49fb-9d15-43fafef25dbb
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8a74a39-d7aa-4477-b837-52b30583e1a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8a74a39-d7aa-4477-b837-52b30583e1a8
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8a74a39-d7aa-4477-b837-52b30583e1a8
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-f8c4ea29-7ba7-4d43-af80-bb1aa63a16b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8c4ea29-7ba7-4d43-af80-bb1aa63a16b0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8c4ea29-7ba7-4d43-af80-bb1aa63a16b0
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-5aa66508-701f-49de-a143-d363d7385926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5aa66508-701f-49de-a143-d363d7385926
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5aa66508-701f-49de-a143-d363d7385926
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-99f31fb5-72ad-4350-8ce5-9b11e46367bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99f31fb5-72ad-4350-8ce5-9b11e46367bf
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-99f31fb5-72ad-4350-8ce5-9b11e46367bf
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-22664936-cd25-4f31-a9e9-7c3a22ebc7b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22664936-cd25-4f31-a9e9-7c3a22ebc7b1
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-22664936-cd25-4f31-a9e9-7c3a22ebc7b1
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-11dedda1-f336-4557-8614-308a7944e52a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11dedda1-f336-4557-8614-308a7944e52a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-11dedda1-f336-4557-8614-308a7944e52a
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-34af80b2-bcd9-4243-9f19-44cd5a5803f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34af80b2-bcd9-4243-9f19-44cd5a5803f4
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-34af80b2-bcd9-4243-9f19-44cd5a5803f4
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-c52b7a47-050c-491c-a579-4c360af82b09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c52b7a47-050c-491c-a579-4c360af82b09
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c52b7a47-050c-491c-a579-4c360af82b09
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9ca2fe1-5667-4121-a69d-944c3236d419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9ca2fe1-5667-4121-a69d-944c3236d419
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9ca2fe1-5667-4121-a69d-944c3236d419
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c29472a-1e19-47de-992e-d4ee3231ae00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c29472a-1e19-47de-992e-d4ee3231ae00
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c29472a-1e19-47de-992e-d4ee3231ae00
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-672adc60-549a-4146-b68a-99d0eb9217d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-672adc60-549a-4146-b68a-99d0eb9217d6
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-672adc60-549a-4146-b68a-99d0eb9217d6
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5b1ee78-785b-4ee5-993b-1e4db4bd6947

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5b1ee78-785b-4ee5-993b-1e4db4bd6947
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5b1ee78-785b-4ee5-993b-1e4db4bd6947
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-d03022ac-b134-42e7-b9b3-2e2129336db4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d03022ac-b134-42e7-b9b3-2e2129336db4
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d03022ac-b134-42e7-b9b3-2e2129336db4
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-de9a1239-bef5-452f-bb02-2768a83fd950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de9a1239-bef5-452f-bb02-2768a83fd950
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-de9a1239-bef5-452f-bb02-2768a83fd950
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-109e217e-0126-461b-a270-a867067043dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-109e217e-0126-461b-a270-a867067043dc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-109e217e-0126-461b-a270-a867067043dc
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-f53c2858-f7f9-4c54-bb56-62c66fb2208b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f53c2858-f7f9-4c54-bb56-62c66fb2208b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f53c2858-f7f9-4c54-bb56-62c66fb2208b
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a5f8ce0-0791-48e3-b3f5-16f421b5f374

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a5f8ce0-0791-48e3-b3f5-16f421b5f374
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a5f8ce0-0791-48e3-b3f5-16f421b5f374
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d96a053-6742-459a-bb12-0c849d42dfa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d96a053-6742-459a-bb12-0c849d42dfa3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d96a053-6742-459a-bb12-0c849d42dfa3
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-0215c965-83bc-4d76-b7d8-5d2b5f85c63a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0215c965-83bc-4d76-b7d8-5d2b5f85c63a
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0215c965-83bc-4d76-b7d8-5d2b5f85c63a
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-f82b20ef-95c0-4b25-90ab-8340ec7a324b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f82b20ef-95c0-4b25-90ab-8340ec7a324b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f82b20ef-95c0-4b25-90ab-8340ec7a324b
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-0201a871-5993-4e25-ac6a-6896b3595ec0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0201a871-5993-4e25-ac6a-6896b3595ec0
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0201a871-5993-4e25-ac6a-6896b3595ec0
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-1a958a2c-606e-4cb4-8b67-5f98c5e0b48f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a958a2c-606e-4cb4-8b67-5f98c5e0b48f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a958a2c-606e-4cb4-8b67-5f98c5e0b48f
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-626dccd5-d769-48c1-ba54-767517f54f14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-626dccd5-d769-48c1-ba54-767517f54f14
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-626dccd5-d769-48c1-ba54-767517f54f14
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea9d2145-d96a-49a8-9a27-9d9979c6c43b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea9d2145-d96a-49a8-9a27-9d9979c6c43b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea9d2145-d96a-49a8-9a27-9d9979c6c43b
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-0137f6bc-9016-43cc-9f71-1532ddddf9a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0137f6bc-9016-43cc-9f71-1532ddddf9a1
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0137f6bc-9016-43cc-9f71-1532ddddf9a1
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-66ad4104-3d82-4657-a8c2-bd69482fdadf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66ad4104-3d82-4657-a8c2-bd69482fdadf
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-66ad4104-3d82-4657-a8c2-bd69482fdadf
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-e3c820e7-2c31-4c09-9e35-061f1413f28b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3c820e7-2c31-4c09-9e35-061f1413f28b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3c820e7-2c31-4c09-9e35-061f1413f28b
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a75eb81-3319-4be7-8c5b-ab4606173ce8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a75eb81-3319-4be7-8c5b-ab4606173ce8
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a75eb81-3319-4be7-8c5b-ab4606173ce8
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-790e51ba-10bb-4f7d-84ae-adfc1df74e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-790e51ba-10bb-4f7d-84ae-adfc1df74e28
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-790e51ba-10bb-4f7d-84ae-adfc1df74e28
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-5ca8b0bb-7fde-40c8-988a-b80dfb1e032d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca8b0bb-7fde-40c8-988a-b80dfb1e032d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ca8b0bb-7fde-40c8-988a-b80dfb1e032d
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-f64fec27-cbe2-4d16-b00a-6b73263ea702

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f64fec27-cbe2-4d16-b00a-6b73263ea702
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f64fec27-cbe2-4d16-b00a-6b73263ea702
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-08c6b1ee-9e65-44f7-a9cb-d7e9e4f0507d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08c6b1ee-9e65-44f7-a9cb-d7e9e4f0507d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-08c6b1ee-9e65-44f7-a9cb-d7e9e4f0507d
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7a97f09-350b-43b1-bf54-c4fe6986c5d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7a97f09-350b-43b1-bf54-c4fe6986c5d3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7a97f09-350b-43b1-bf54-c4fe6986c5d3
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-2caa9c73-3290-4b5e-bfe3-eb8205a810ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2caa9c73-3290-4b5e-bfe3-eb8205a810ef
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2caa9c73-3290-4b5e-bfe3-eb8205a810ef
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-cac1f31c-c6c6-445f-809e-38618d903e85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cac1f31c-c6c6-445f-809e-38618d903e85
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cac1f31c-c6c6-445f-809e-38618d903e85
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cac1f31c-c6c6-445f-809e-38618d903e85"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-33d2975a-0e6c-4d18-9cca-4fef0a5307d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33d2975a-0e6c-4d18-9cca-4fef0a5307d1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33d2975a-0e6c-4d18-9cca-4fef0a5307d1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-33d2975a-0e6c-4d18-9cca-4fef0a5307d1"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a688fe2-ff36-4b76-bd63-21c45aff754c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a688fe2-ff36-4b76-bd63-21c45aff754c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a688fe2-ff36-4b76-bd63-21c45aff754c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3a688fe2-ff36-4b76-bd63-21c45aff754c"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-4251c920-88d5-49ce-81ba-133b146710d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4251c920-88d5-49ce-81ba-133b146710d5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4251c920-88d5-49ce-81ba-133b146710d5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4251c920-88d5-49ce-81ba-133b146710d5"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-a057b671-614c-494d-a49e-e61ca58780b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a057b671-614c-494d-a49e-e61ca58780b5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a057b671-614c-494d-a49e-e61ca58780b5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a057b671-614c-494d-a49e-e61ca58780b5"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-2471df61-dd3f-4ed5-809d-c6198aa29665

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2471df61-dd3f-4ed5-809d-c6198aa29665
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2471df61-dd3f-4ed5-809d-c6198aa29665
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2471df61-dd3f-4ed5-809d-c6198aa29665"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d5a7186-3606-4450-9b25-64d50ac77e55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d5a7186-3606-4450-9b25-64d50ac77e55
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d5a7186-3606-4450-9b25-64d50ac77e55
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5d5a7186-3606-4450-9b25-64d50ac77e55"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc42e2b7-a42c-437c-8e34-17bb3cfb30de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc42e2b7-a42c-437c-8e34-17bb3cfb30de
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc42e2b7-a42c-437c-8e34-17bb3cfb30de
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cc42e2b7-a42c-437c-8e34-17bb3cfb30de"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-ff3241ab-69da-4bc9-8a14-f89164c5f8ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff3241ab-69da-4bc9-8a14-f89164c5f8ed
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff3241ab-69da-4bc9-8a14-f89164c5f8ed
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ff3241ab-69da-4bc9-8a14-f89164c5f8ed"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-cb69ec27-6605-4a14-bbb4-8fe594eabf56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb69ec27-6605-4a14-bbb4-8fe594eabf56
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb69ec27-6605-4a14-bbb4-8fe594eabf56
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cb69ec27-6605-4a14-bbb4-8fe594eabf56"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1375769-81ae-49cb-83ce-77c31c2e8741

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1375769-81ae-49cb-83ce-77c31c2e8741
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1375769-81ae-49cb-83ce-77c31c2e8741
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d1375769-81ae-49cb-83ce-77c31c2e8741"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-946cc7e3-8c16-46a4-9e07-968c85ba51a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-946cc7e3-8c16-46a4-9e07-968c85ba51a1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-946cc7e3-8c16-46a4-9e07-968c85ba51a1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-946cc7e3-8c16-46a4-9e07-968c85ba51a1"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc43960d-c719-42b9-a83e-54350f7a3878

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc43960d-c719-42b9-a83e-54350f7a3878
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc43960d-c719-42b9-a83e-54350f7a3878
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cc43960d-c719-42b9-a83e-54350f7a3878"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-def667f8-c134-444d-b796-f11d47fe37e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-def667f8-c134-444d-b796-f11d47fe37e3
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-def667f8-c134-444d-b796-f11d47fe37e3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-def667f8-c134-444d-b796-f11d47fe37e3"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-18559fc8-e3bd-4e4d-a98c-0c43e843cf73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18559fc8-e3bd-4e4d-a98c-0c43e843cf73
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18559fc8-e3bd-4e4d-a98c-0c43e843cf73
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-18559fc8-e3bd-4e4d-a98c-0c43e843cf73"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-be1e3552-b884-47ff-ab3f-89d541d0b3c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be1e3552-b884-47ff-ab3f-89d541d0b3c8
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be1e3552-b884-47ff-ab3f-89d541d0b3c8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-be1e3552-b884-47ff-ab3f-89d541d0b3c8"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-77fd71e7-70f9-4605-aaf4-0a416c84d7c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77fd71e7-70f9-4605-aaf4-0a416c84d7c8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77fd71e7-70f9-4605-aaf4-0a416c84d7c8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-77fd71e7-70f9-4605-aaf4-0a416c84d7c8"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b360ad8-baa8-4a25-ae8e-2e8d21213e0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b360ad8-baa8-4a25-ae8e-2e8d21213e0e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b360ad8-baa8-4a25-ae8e-2e8d21213e0e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2b360ad8-baa8-4a25-ae8e-2e8d21213e0e"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-88bfa139-5128-40e8-870e-6e498ac003f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88bfa139-5128-40e8-870e-6e498ac003f8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-88bfa139-5128-40e8-870e-6e498ac003f8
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

{"id":"acc_9413067e-f920-438b-a8a2-c79c5da2e3ab","handle":"qa-c6cc311f6f58","displayName":"QA c6cc311f6f58","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.092202844Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fbb52e01-a49b-4027-bfea-a389a33aa598

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbb52e01-a49b-4027-bfea-a389a33aa598
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fbb52e01-a49b-4027-bfea-a389a33aa598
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
correlation: qa-96f672bc-dae6-4580-a15a-0d099280cd02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96f672bc-dae6-4580-a15a-0d099280cd02
Content-Type: application/json

--- request body ---
{"handle":"qa-c6cc311f6f58","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96f672bc-dae6-4580-a15a-0d099280cd02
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96f672bc-dae6-4580-a15a-0d099280cd02"}
```
