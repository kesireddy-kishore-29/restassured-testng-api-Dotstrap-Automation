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
| 1 | `POST /v1/accounts` | 201 | 323 | `qa-0e912de8-ddac-40b6-a93b-faa444c702fc` |
| 2 | `POST /v1/auth/token` | 200 | 69 | `qa-465a41fb-2f75-4227-ac45-0b3ddbc98dd1` |
| 3 | `GET /v1/accounts/me` | 200 | 29 | `qa-9ce51b17-e947-41be-82e4-257972007f91` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-370e1377-8aa6-4b9c-b058-f11a9be4ffab` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-699bb0ea-d02a-47de-ab93-11ac257bd862` |
| 6 | `GET /v1/accounts/me` | 200 | 10 | `qa-837ca1a7-6b57-4978-927f-ed4cb8e81882` |
| 7 | `GET /v1/accounts/me` | 200 | 7 | `qa-9674aa3e-57b3-4ff2-81bd-e78dd437d520` |
| 8 | `GET /v1/accounts/me` | 200 | 11 | `qa-848062c5-83e5-4ab2-b145-c6cdae96f190` |
| 9 | `GET /v1/accounts/me` | 200 | 19 | `qa-0afaef20-71ba-44ac-9fd1-c7657fe76b3f` |
| 10 | `GET /v1/accounts/me` | 200 | 6 | `qa-d9407363-444d-4a35-b308-1428f840955c` |
| 11 | `GET /v1/accounts/me` | 200 | 7 | `qa-4a95a92d-d400-4419-9b77-7985c219c00e` |
| 12 | `GET /v1/accounts/me` | 200 | 6 | `qa-5f641b9c-d6ff-49ad-81d6-7b129ea45def` |
| 13 | `GET /v1/accounts/me` | 200 | 5 | `qa-f0a18b13-7aa4-4837-9d29-116378a63baf` |
| 14 | `GET /v1/accounts/me` | 200 | 13 | `qa-56517fa2-6f83-46c5-af25-c4dd60f2b98c` |
| 15 | `GET /v1/accounts/me` | 200 | 14 | `qa-e0520b6e-13d2-491d-bdbd-7e2a15eefecb` |
| 16 | `GET /v1/accounts/me` | 200 | 6 | `qa-1ac18023-a8d6-45c8-b26d-a0703b0c3551` |
| 17 | `GET /v1/accounts/me` | 200 | 8 | `qa-73fe3630-7fde-46e0-afbe-ced8c6ea89df` |
| 18 | `GET /v1/accounts/me` | 200 | 12 | `qa-98eccf97-7c1d-463b-8281-cea6277d68dd` |
| 19 | `GET /v1/accounts/me` | 200 | 6 | `qa-ed27f66a-c660-4f30-9eaa-e26587c73d02` |
| 20 | `GET /v1/accounts/me` | 200 | 9 | `qa-649db5c6-2f39-4647-8838-4e549c6a3f6a` |
| 21 | `GET /v1/accounts/me` | 200 | 9 | `qa-daec70cd-ec80-434d-8034-15fb3b6e8b37` |
| 22 | `GET /v1/accounts/me` | 200 | 8 | `qa-ac59e34f-54e4-4b89-b2e0-e3414bf6fe73` |
| 23 | `GET /v1/accounts/me` | 200 | 10 | `qa-f9fbb785-85ad-4fc3-9b9d-c8aa3feeb484` |
| 24 | `GET /v1/accounts/me` | 200 | 4 | `qa-689a479a-c696-4815-90c5-f850a5cb9424` |
| 25 | `GET /v1/accounts/me` | 200 | 5 | `qa-5c76d356-f4da-4f70-87ad-9cdd462dad70` |
| 26 | `GET /v1/accounts/me` | 200 | 5 | `qa-ef94dfc6-5e61-4ef7-ae78-ea82b51f3ed4` |
| 27 | `GET /v1/accounts/me` | 200 | 6 | `qa-b44aff96-e306-42d1-91d7-8a721950ea30` |
| 28 | `GET /v1/accounts/me` | 200 | 7 | `qa-cef86769-dfb9-4e7e-8e33-0477bea9797f` |
| 29 | `GET /v1/accounts/me` | 200 | 5 | `qa-8a64452b-9963-4e88-8b7f-aeff456b0939` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-139a82d2-3c31-4a58-b5fc-5873b53029b6` |
| 31 | `GET /v1/accounts/me` | 200 | 4 | `qa-c3fb2b98-2f60-45ca-ba4b-b483f2b571bc` |
| 32 | `GET /v1/accounts/me` | 200 | 14 | `qa-7a1a9555-d14c-4cd0-a171-87daf75bd2ea` |
| 33 | `GET /v1/accounts/me` | 200 | 8 | `qa-72a37804-f767-4b27-9fe6-15558ebf6cb5` |
| 34 | `GET /v1/accounts/me` | 200 | 12 | `qa-63557282-f804-4d53-a200-1d3cece00312` |
| 35 | `GET /v1/accounts/me` | 200 | 9 | `qa-b102ed25-ea0a-4b45-b7f3-0a392f4ae7cb` |
| 36 | `GET /v1/accounts/me` | 200 | 8 | `qa-8f16e489-ba78-4256-8237-5aa2797ce3f5` |
| 37 | `GET /v1/accounts/me` | 200 | 6 | `qa-1c99d3dc-2bd6-4555-a80b-3e9aae5231c5` |
| 38 | `GET /v1/accounts/me` | 200 | 9 | `qa-d3ec9b5b-b9ad-4ca5-814f-14599e96f7d0` |
| 39 | `GET /v1/accounts/me` | 200 | 4 | `qa-1753867b-7788-4e2a-88d6-df85fc50e389` |
| 40 | `GET /v1/accounts/me` | 200 | 4 | `qa-4fc14bf3-8d16-41db-8fc5-7327c7e1441b` |
| 41 | `GET /v1/accounts/me` | 200 | 7 | `qa-7c2316aa-2261-47df-b7e9-2efcc0d8f4a6` |
| 42 | `GET /v1/accounts/me` | 200 | 15 | `qa-39be7e46-e85b-48e9-ba89-eb71f2ce3ccf` |
| 43 | `GET /v1/accounts/me` | 200 | 5 | `qa-c3db11e4-cb4c-46fa-b629-e13fe420f8b5` |
| 44 | `GET /v1/accounts/me` | 200 | 5 | `qa-4f89c0f0-8d99-427e-a3e6-3c2fdf52d2bd` |
| 45 | `GET /v1/accounts/me` | 200 | 7 | `qa-3731ee26-a352-46be-b9ef-93fb8aa844b3` |
| 46 | `GET /v1/accounts/me` | 200 | 8 | `qa-800c1240-bf10-4c8c-9711-0fe2dbde44fc` |
| 47 | `GET /v1/accounts/me` | 200 | 8 | `qa-466decf7-4d6a-4dc9-856c-bdf26c30968b` |
| 48 | `GET /v1/accounts/me` | 200 | 3 | `qa-39460e53-edb4-42af-bdfb-42fd43a0787b` |
| 49 | `GET /v1/accounts/me` | 200 | 4 | `qa-5228eefa-b4b7-4e37-9873-d6c1aa298a85` |
| 50 | `GET /v1/accounts/me` | 200 | 3 | `qa-3ce95724-99d1-44e0-8ecd-78ea1b08a1b1` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-c4b48b6f-4c3d-431a-b164-3d8b6f96b0bd` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-7f210142-57a9-4a9d-866a-1f52a8167961` |
| 53 | `GET /v1/accounts/me` | 200 | 8 | `qa-0a4ef95e-cea8-4a43-b889-26174983e686` |
| 54 | `GET /v1/accounts/me` | 200 | 5 | `qa-ad2cee73-84ea-4d0e-8b33-eba5f46a49ae` |
| 55 | `GET /v1/accounts/me` | 200 | 8 | `qa-4c2cb0e6-6537-46c9-ae3c-e4abad893cb7` |
| 56 | `GET /v1/accounts/me` | 200 | 4 | `qa-3384b4ed-09ca-4bb4-aebd-6a586750c222` |
| 57 | `GET /v1/accounts/me` | 200 | 6 | `qa-e58b9835-464f-4ce5-a64d-59be0cf54a4b` |
| 58 | `GET /v1/accounts/me` | 200 | 7 | `qa-586f9519-9d53-436b-891b-0c7aba93a4c1` |
| 59 | `GET /v1/accounts/me` | 200 | 3 | `qa-406c3b82-12aa-4952-aed6-3d6426bc45c3` |
| 60 | `GET /v1/accounts/me` | 200 | 4 | `qa-3660de83-bc71-43fe-8250-aa2b92d41fff` |
| 61 | `GET /v1/accounts/me` | 200 | 5 | `qa-93d731a9-917d-40a5-b6f3-286b14242724` |
| 62 | `GET /v1/accounts/me` | 200 | 3 | `qa-c40e0c37-555f-40de-aec8-b8dd0d736c8d` |
| 63 | `GET /v1/accounts/me` | 429 | 8 | `qa-b71b3ee8-54c4-42eb-b614-5cefa2abb088` |
| 64 | `GET /v1/accounts/me` | 429 | 6 | `qa-0b0766fd-77f7-4c86-8a7e-6a057aba2888` |
| 65 | `GET /v1/accounts/me` | 429 | 6 | `qa-2414a1e0-8fc2-4899-823c-a0341eb29d65` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-587980ab-1574-40de-8e8f-fcb73b48bbb0` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-39daf8b9-c000-4ec9-a868-014d83be16a6` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-83446bb9-5c5e-4750-90cb-cea7c591b5b1` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-df183fe8-1afc-4686-a1f7-df9574b33743` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-83a9073a-1326-4291-8a8d-ddcae0208cdb` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-9cd847a0-33df-46e4-bea0-d8674463060f` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-b9b138e5-723a-4eac-9bf5-f2d0efd28d34` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-960d654d-4cd2-4b25-9723-1ebf8ace736b` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-2ee0d145-81fe-4586-a87a-8e5999413ac2` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-cdd4c616-d42f-448a-8d95-9aeb7ac9195d` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-b140a906-010c-43ab-9f23-7e11f27314c4` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-8027a75c-6789-45f2-b1d8-1e86cea1ca3d` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-d7bf5dc2-8354-4492-bd72-dd98381a3541` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-faedbc17-9056-4281-b29f-e84ae6c642e1` |
| 80 | `GET /v1/accounts/me` | 429 | 5 | `qa-753865df-69a6-4bd2-9e81-fad313c09c50` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-ce261133-3d27-48f3-8b70-60f10769c5da` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-b1d4660a-b74e-4bfb-bfb1-73b8d23ba322` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-ce13d278-bec3-4411-8588-c49cbe26bb45` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0e912de8-ddac-40b6-a93b-faa444c702fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e912de8-ddac-40b6-a93b-faa444c702fc
Content-Type: application/json

--- request body ---
{"handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","password":"****","region":"eu"}

--- response: 201 in 323 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e912de8-ddac-40b6-a93b-faa444c702fc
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
Location: /v1/accounts/qa-eae41add9bd0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-465a41fb-2f75-4227-ac45-0b3ddbc98dd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-465a41fb-2f75-4227-ac45-0b3ddbc98dd1
Content-Type: application/json

--- request body ---
{"handle":"qa-eae41add9bd0","password":"****"}

--- response: 200 in 69 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-465a41fb-2f75-4227-ac45-0b3ddbc98dd1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0106d88b-d778-4436-b02a-334bac0df17e"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ce51b17-e947-41be-82e4-257972007f91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ce51b17-e947-41be-82e4-257972007f91
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ce51b17-e947-41be-82e4-257972007f91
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-370e1377-8aa6-4b9c-b058-f11a9be4ffab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-370e1377-8aa6-4b9c-b058-f11a9be4ffab
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-370e1377-8aa6-4b9c-b058-f11a9be4ffab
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-699bb0ea-d02a-47de-ab93-11ac257bd862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-699bb0ea-d02a-47de-ab93-11ac257bd862
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-699bb0ea-d02a-47de-ab93-11ac257bd862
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-837ca1a7-6b57-4978-927f-ed4cb8e81882

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-837ca1a7-6b57-4978-927f-ed4cb8e81882
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-837ca1a7-6b57-4978-927f-ed4cb8e81882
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-9674aa3e-57b3-4ff2-81bd-e78dd437d520

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9674aa3e-57b3-4ff2-81bd-e78dd437d520
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9674aa3e-57b3-4ff2-81bd-e78dd437d520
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-848062c5-83e5-4ab2-b145-c6cdae96f190

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-848062c5-83e5-4ab2-b145-c6cdae96f190
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-848062c5-83e5-4ab2-b145-c6cdae96f190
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-0afaef20-71ba-44ac-9fd1-c7657fe76b3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0afaef20-71ba-44ac-9fd1-c7657fe76b3f
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0afaef20-71ba-44ac-9fd1-c7657fe76b3f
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9407363-444d-4a35-b308-1428f840955c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9407363-444d-4a35-b308-1428f840955c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9407363-444d-4a35-b308-1428f840955c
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a95a92d-d400-4419-9b77-7985c219c00e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a95a92d-d400-4419-9b77-7985c219c00e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a95a92d-d400-4419-9b77-7985c219c00e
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f641b9c-d6ff-49ad-81d6-7b129ea45def

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f641b9c-d6ff-49ad-81d6-7b129ea45def
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f641b9c-d6ff-49ad-81d6-7b129ea45def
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0a18b13-7aa4-4837-9d29-116378a63baf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0a18b13-7aa4-4837-9d29-116378a63baf
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0a18b13-7aa4-4837-9d29-116378a63baf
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-56517fa2-6f83-46c5-af25-c4dd60f2b98c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56517fa2-6f83-46c5-af25-c4dd60f2b98c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-56517fa2-6f83-46c5-af25-c4dd60f2b98c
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-e0520b6e-13d2-491d-bdbd-7e2a15eefecb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0520b6e-13d2-491d-bdbd-7e2a15eefecb
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0520b6e-13d2-491d-bdbd-7e2a15eefecb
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ac18023-a8d6-45c8-b26d-a0703b0c3551

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ac18023-a8d6-45c8-b26d-a0703b0c3551
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ac18023-a8d6-45c8-b26d-a0703b0c3551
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-73fe3630-7fde-46e0-afbe-ced8c6ea89df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73fe3630-7fde-46e0-afbe-ced8c6ea89df
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-73fe3630-7fde-46e0-afbe-ced8c6ea89df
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-98eccf97-7c1d-463b-8281-cea6277d68dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98eccf97-7c1d-463b-8281-cea6277d68dd
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-98eccf97-7c1d-463b-8281-cea6277d68dd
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed27f66a-c660-4f30-9eaa-e26587c73d02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed27f66a-c660-4f30-9eaa-e26587c73d02
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed27f66a-c660-4f30-9eaa-e26587c73d02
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-649db5c6-2f39-4647-8838-4e549c6a3f6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-649db5c6-2f39-4647-8838-4e549c6a3f6a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-649db5c6-2f39-4647-8838-4e549c6a3f6a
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-daec70cd-ec80-434d-8034-15fb3b6e8b37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-daec70cd-ec80-434d-8034-15fb3b6e8b37
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-daec70cd-ec80-434d-8034-15fb3b6e8b37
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-ac59e34f-54e4-4b89-b2e0-e3414bf6fe73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac59e34f-54e4-4b89-b2e0-e3414bf6fe73
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac59e34f-54e4-4b89-b2e0-e3414bf6fe73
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-f9fbb785-85ad-4fc3-9b9d-c8aa3feeb484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9fbb785-85ad-4fc3-9b9d-c8aa3feeb484
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9fbb785-85ad-4fc3-9b9d-c8aa3feeb484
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-689a479a-c696-4815-90c5-f850a5cb9424

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-689a479a-c696-4815-90c5-f850a5cb9424
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-689a479a-c696-4815-90c5-f850a5cb9424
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-5c76d356-f4da-4f70-87ad-9cdd462dad70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c76d356-f4da-4f70-87ad-9cdd462dad70
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c76d356-f4da-4f70-87ad-9cdd462dad70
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef94dfc6-5e61-4ef7-ae78-ea82b51f3ed4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef94dfc6-5e61-4ef7-ae78-ea82b51f3ed4
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef94dfc6-5e61-4ef7-ae78-ea82b51f3ed4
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-b44aff96-e306-42d1-91d7-8a721950ea30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b44aff96-e306-42d1-91d7-8a721950ea30
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b44aff96-e306-42d1-91d7-8a721950ea30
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-cef86769-dfb9-4e7e-8e33-0477bea9797f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cef86769-dfb9-4e7e-8e33-0477bea9797f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cef86769-dfb9-4e7e-8e33-0477bea9797f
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a64452b-9963-4e88-8b7f-aeff456b0939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a64452b-9963-4e88-8b7f-aeff456b0939
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a64452b-9963-4e88-8b7f-aeff456b0939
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-139a82d2-3c31-4a58-b5fc-5873b53029b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-139a82d2-3c31-4a58-b5fc-5873b53029b6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-139a82d2-3c31-4a58-b5fc-5873b53029b6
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3fb2b98-2f60-45ca-ba4b-b483f2b571bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3fb2b98-2f60-45ca-ba4b-b483f2b571bc
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3fb2b98-2f60-45ca-ba4b-b483f2b571bc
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a1a9555-d14c-4cd0-a171-87daf75bd2ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a1a9555-d14c-4cd0-a171-87daf75bd2ea
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a1a9555-d14c-4cd0-a171-87daf75bd2ea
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-72a37804-f767-4b27-9fe6-15558ebf6cb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72a37804-f767-4b27-9fe6-15558ebf6cb5
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-72a37804-f767-4b27-9fe6-15558ebf6cb5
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-63557282-f804-4d53-a200-1d3cece00312

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63557282-f804-4d53-a200-1d3cece00312
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-63557282-f804-4d53-a200-1d3cece00312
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-b102ed25-ea0a-4b45-b7f3-0a392f4ae7cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b102ed25-ea0a-4b45-b7f3-0a392f4ae7cb
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b102ed25-ea0a-4b45-b7f3-0a392f4ae7cb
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f16e489-ba78-4256-8237-5aa2797ce3f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f16e489-ba78-4256-8237-5aa2797ce3f5
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f16e489-ba78-4256-8237-5aa2797ce3f5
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c99d3dc-2bd6-4555-a80b-3e9aae5231c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c99d3dc-2bd6-4555-a80b-3e9aae5231c5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c99d3dc-2bd6-4555-a80b-3e9aae5231c5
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3ec9b5b-b9ad-4ca5-814f-14599e96f7d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3ec9b5b-b9ad-4ca5-814f-14599e96f7d0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3ec9b5b-b9ad-4ca5-814f-14599e96f7d0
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-1753867b-7788-4e2a-88d6-df85fc50e389

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1753867b-7788-4e2a-88d6-df85fc50e389
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1753867b-7788-4e2a-88d6-df85fc50e389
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-4fc14bf3-8d16-41db-8fc5-7327c7e1441b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fc14bf3-8d16-41db-8fc5-7327c7e1441b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fc14bf3-8d16-41db-8fc5-7327c7e1441b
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c2316aa-2261-47df-b7e9-2efcc0d8f4a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c2316aa-2261-47df-b7e9-2efcc0d8f4a6
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c2316aa-2261-47df-b7e9-2efcc0d8f4a6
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-39be7e46-e85b-48e9-ba89-eb71f2ce3ccf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39be7e46-e85b-48e9-ba89-eb71f2ce3ccf
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-39be7e46-e85b-48e9-ba89-eb71f2ce3ccf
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3db11e4-cb4c-46fa-b629-e13fe420f8b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3db11e4-cb4c-46fa-b629-e13fe420f8b5
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3db11e4-cb4c-46fa-b629-e13fe420f8b5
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f89c0f0-8d99-427e-a3e6-3c2fdf52d2bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f89c0f0-8d99-427e-a3e6-3c2fdf52d2bd
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f89c0f0-8d99-427e-a3e6-3c2fdf52d2bd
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-3731ee26-a352-46be-b9ef-93fb8aa844b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3731ee26-a352-46be-b9ef-93fb8aa844b3
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3731ee26-a352-46be-b9ef-93fb8aa844b3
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-800c1240-bf10-4c8c-9711-0fe2dbde44fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-800c1240-bf10-4c8c-9711-0fe2dbde44fc
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-800c1240-bf10-4c8c-9711-0fe2dbde44fc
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-466decf7-4d6a-4dc9-856c-bdf26c30968b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-466decf7-4d6a-4dc9-856c-bdf26c30968b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-466decf7-4d6a-4dc9-856c-bdf26c30968b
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-39460e53-edb4-42af-bdfb-42fd43a0787b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39460e53-edb4-42af-bdfb-42fd43a0787b
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-39460e53-edb4-42af-bdfb-42fd43a0787b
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-5228eefa-b4b7-4e37-9873-d6c1aa298a85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5228eefa-b4b7-4e37-9873-d6c1aa298a85
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5228eefa-b4b7-4e37-9873-d6c1aa298a85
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ce95724-99d1-44e0-8ecd-78ea1b08a1b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ce95724-99d1-44e0-8ecd-78ea1b08a1b1
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ce95724-99d1-44e0-8ecd-78ea1b08a1b1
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-c4b48b6f-4c3d-431a-b164-3d8b6f96b0bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4b48b6f-4c3d-431a-b164-3d8b6f96b0bd
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4b48b6f-4c3d-431a-b164-3d8b6f96b0bd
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-7f210142-57a9-4a9d-866a-1f52a8167961

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f210142-57a9-4a9d-866a-1f52a8167961
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f210142-57a9-4a9d-866a-1f52a8167961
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a4ef95e-cea8-4a43-b889-26174983e686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a4ef95e-cea8-4a43-b889-26174983e686
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a4ef95e-cea8-4a43-b889-26174983e686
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad2cee73-84ea-4d0e-8b33-eba5f46a49ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad2cee73-84ea-4d0e-8b33-eba5f46a49ae
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad2cee73-84ea-4d0e-8b33-eba5f46a49ae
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-4c2cb0e6-6537-46c9-ae3c-e4abad893cb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c2cb0e6-6537-46c9-ae3c-e4abad893cb7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c2cb0e6-6537-46c9-ae3c-e4abad893cb7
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-3384b4ed-09ca-4bb4-aebd-6a586750c222

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3384b4ed-09ca-4bb4-aebd-6a586750c222
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3384b4ed-09ca-4bb4-aebd-6a586750c222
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-e58b9835-464f-4ce5-a64d-59be0cf54a4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e58b9835-464f-4ce5-a64d-59be0cf54a4b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e58b9835-464f-4ce5-a64d-59be0cf54a4b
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-586f9519-9d53-436b-891b-0c7aba93a4c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-586f9519-9d53-436b-891b-0c7aba93a4c1
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-586f9519-9d53-436b-891b-0c7aba93a4c1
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-406c3b82-12aa-4952-aed6-3d6426bc45c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-406c3b82-12aa-4952-aed6-3d6426bc45c3
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-406c3b82-12aa-4952-aed6-3d6426bc45c3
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-3660de83-bc71-43fe-8250-aa2b92d41fff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3660de83-bc71-43fe-8250-aa2b92d41fff
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3660de83-bc71-43fe-8250-aa2b92d41fff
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-93d731a9-917d-40a5-b6f3-286b14242724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93d731a9-917d-40a5-b6f3-286b14242724
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-93d731a9-917d-40a5-b6f3-286b14242724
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-c40e0c37-555f-40de-aec8-b8dd0d736c8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c40e0c37-555f-40de-aec8-b8dd0d736c8d
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c40e0c37-555f-40de-aec8-b8dd0d736c8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-b71b3ee8-54c4-42eb-b614-5cefa2abb088

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b71b3ee8-54c4-42eb-b614-5cefa2abb088
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b71b3ee8-54c4-42eb-b614-5cefa2abb088
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 10
Retry-After: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b71b3ee8-54c4-42eb-b614-5cefa2abb088"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b0766fd-77f7-4c86-8a7e-6a057aba2888

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b0766fd-77f7-4c86-8a7e-6a057aba2888
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b0766fd-77f7-4c86-8a7e-6a057aba2888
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0b0766fd-77f7-4c86-8a7e-6a057aba2888"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-2414a1e0-8fc2-4899-823c-a0341eb29d65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2414a1e0-8fc2-4899-823c-a0341eb29d65
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2414a1e0-8fc2-4899-823c-a0341eb29d65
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2414a1e0-8fc2-4899-823c-a0341eb29d65"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-587980ab-1574-40de-8e8f-fcb73b48bbb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-587980ab-1574-40de-8e8f-fcb73b48bbb0
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-587980ab-1574-40de-8e8f-fcb73b48bbb0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-587980ab-1574-40de-8e8f-fcb73b48bbb0"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-39daf8b9-c000-4ec9-a868-014d83be16a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39daf8b9-c000-4ec9-a868-014d83be16a6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39daf8b9-c000-4ec9-a868-014d83be16a6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-39daf8b9-c000-4ec9-a868-014d83be16a6"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-83446bb9-5c5e-4750-90cb-cea7c591b5b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83446bb9-5c5e-4750-90cb-cea7c591b5b1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83446bb9-5c5e-4750-90cb-cea7c591b5b1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-83446bb9-5c5e-4750-90cb-cea7c591b5b1"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-df183fe8-1afc-4686-a1f7-df9574b33743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df183fe8-1afc-4686-a1f7-df9574b33743
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df183fe8-1afc-4686-a1f7-df9574b33743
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-df183fe8-1afc-4686-a1f7-df9574b33743"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-83a9073a-1326-4291-8a8d-ddcae0208cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83a9073a-1326-4291-8a8d-ddcae0208cdb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83a9073a-1326-4291-8a8d-ddcae0208cdb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-83a9073a-1326-4291-8a8d-ddcae0208cdb"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-9cd847a0-33df-46e4-bea0-d8674463060f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cd847a0-33df-46e4-bea0-d8674463060f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cd847a0-33df-46e4-bea0-d8674463060f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9cd847a0-33df-46e4-bea0-d8674463060f"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9b138e5-723a-4eac-9bf5-f2d0efd28d34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9b138e5-723a-4eac-9bf5-f2d0efd28d34
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b9b138e5-723a-4eac-9bf5-f2d0efd28d34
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b9b138e5-723a-4eac-9bf5-f2d0efd28d34"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-960d654d-4cd2-4b25-9723-1ebf8ace736b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-960d654d-4cd2-4b25-9723-1ebf8ace736b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-960d654d-4cd2-4b25-9723-1ebf8ace736b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-960d654d-4cd2-4b25-9723-1ebf8ace736b"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ee0d145-81fe-4586-a87a-8e5999413ac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ee0d145-81fe-4586-a87a-8e5999413ac2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ee0d145-81fe-4586-a87a-8e5999413ac2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2ee0d145-81fe-4586-a87a-8e5999413ac2"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-cdd4c616-d42f-448a-8d95-9aeb7ac9195d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdd4c616-d42f-448a-8d95-9aeb7ac9195d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdd4c616-d42f-448a-8d95-9aeb7ac9195d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cdd4c616-d42f-448a-8d95-9aeb7ac9195d"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-b140a906-010c-43ab-9f23-7e11f27314c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b140a906-010c-43ab-9f23-7e11f27314c4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b140a906-010c-43ab-9f23-7e11f27314c4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b140a906-010c-43ab-9f23-7e11f27314c4"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-8027a75c-6789-45f2-b1d8-1e86cea1ca3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8027a75c-6789-45f2-b1d8-1e86cea1ca3d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8027a75c-6789-45f2-b1d8-1e86cea1ca3d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8027a75c-6789-45f2-b1d8-1e86cea1ca3d"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7bf5dc2-8354-4492-bd72-dd98381a3541

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7bf5dc2-8354-4492-bd72-dd98381a3541
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7bf5dc2-8354-4492-bd72-dd98381a3541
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d7bf5dc2-8354-4492-bd72-dd98381a3541"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-faedbc17-9056-4281-b29f-e84ae6c642e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faedbc17-9056-4281-b29f-e84ae6c642e1
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-faedbc17-9056-4281-b29f-e84ae6c642e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-faedbc17-9056-4281-b29f-e84ae6c642e1"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-753865df-69a6-4bd2-9e81-fad313c09c50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-753865df-69a6-4bd2-9e81-fad313c09c50
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-753865df-69a6-4bd2-9e81-fad313c09c50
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-753865df-69a6-4bd2-9e81-fad313c09c50"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce261133-3d27-48f3-8b70-60f10769c5da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce261133-3d27-48f3-8b70-60f10769c5da
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce261133-3d27-48f3-8b70-60f10769c5da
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

{"id":"acc_0106d88b-d778-4436-b02a-334bac0df17e","handle":"qa-eae41add9bd0","displayName":"QA eae41add9bd0","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.198760807Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b1d4660a-b74e-4bfb-bfb1-73b8d23ba322

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1d4660a-b74e-4bfb-bfb1-73b8d23ba322
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b1d4660a-b74e-4bfb-bfb1-73b8d23ba322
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
correlation: qa-ce13d278-bec3-4411-8588-c49cbe26bb45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce13d278-bec3-4411-8588-c49cbe26bb45
Content-Type: application/json

--- request body ---
{"handle":"qa-eae41add9bd0","password":"****"}

--- response: 401 in 3 ms ---
Date: Tue, 29 Dec 2026 09:44:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce13d278-bec3-4411-8588-c49cbe26bb45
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce13d278-bec3-4411-8588-c49cbe26bb45"}
```
