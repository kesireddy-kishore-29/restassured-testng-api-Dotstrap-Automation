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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-04090d41-9544-466e-806b-ffb6909ac1b1` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-64baf3b8-ac29-44e7-b164-d197d580fce6` |
| 3 | `GET /v1/accounts/me` | 200 | 14 | `qa-a319f9b8-bad5-406a-a25d-1d410c467555` |
| 4 | `GET /v1/accounts/me` | 200 | 10 | `qa-568f54cc-ae54-46be-b8cf-0872bdbe8a95` |
| 5 | `GET /v1/accounts/me` | 200 | 10 | `qa-530cd56c-693b-48cd-be7c-d6db73e7c222` |
| 6 | `GET /v1/accounts/me` | 200 | 8 | `qa-1b66e86b-2465-4b67-b5f7-c2f795eb3a18` |
| 7 | `GET /v1/accounts/me` | 200 | 11 | `qa-9fd3902c-5882-4aff-aa61-af9a5bd7cdb7` |
| 8 | `GET /v1/accounts/me` | 200 | 32 | `qa-d11bdb14-838b-4f94-ae35-a0a97eb8d5a2` |
| 9 | `GET /v1/accounts/me` | 200 | 12 | `qa-2e7919d1-2f97-480f-9e90-74c8df83d8d1` |
| 10 | `GET /v1/accounts/me` | 200 | 10 | `qa-0fe26bb3-1a31-4e4c-8a6e-30a0aef98a4d` |
| 11 | `GET /v1/accounts/me` | 200 | 9 | `qa-25e888ed-d899-459c-b309-53c40ebf8a61` |
| 12 | `GET /v1/accounts/me` | 200 | 8 | `qa-12d300b6-d206-4952-91ae-c97ce2b730c3` |
| 13 | `GET /v1/accounts/me` | 200 | 7 | `qa-447f8dfa-a805-4475-ae8a-ec0b0e6691f9` |
| 14 | `GET /v1/accounts/me` | 200 | 6 | `qa-e0ca8273-244b-4728-9e6c-279b34f8ee4f` |
| 15 | `GET /v1/accounts/me` | 200 | 7 | `qa-094dcb5c-2e49-47c2-9737-f5e2a76ae1ed` |
| 16 | `GET /v1/accounts/me` | 200 | 6 | `qa-36baec8d-165f-4348-8b66-b32fe3b458ab` |
| 17 | `GET /v1/accounts/me` | 200 | 9 | `qa-6f73d76c-d1ee-4f34-a4c0-3a2b4e1adf6c` |
| 18 | `GET /v1/accounts/me` | 200 | 7 | `qa-d0bbac58-cd6b-41e3-b420-2f26349df41b` |
| 19 | `GET /v1/accounts/me` | 200 | 7 | `qa-f0e08d32-f6a1-41dc-9204-1e2b135bbabc` |
| 20 | `GET /v1/accounts/me` | 200 | 6 | `qa-adc73408-9657-4965-8bcb-764a61041f26` |
| 21 | `GET /v1/accounts/me` | 200 | 7 | `qa-c2ab190b-a748-424a-9baf-d837f673bd6c` |
| 22 | `GET /v1/accounts/me` | 200 | 5 | `qa-9189aa7a-a7d1-4171-b97d-a81459f4be3b` |
| 23 | `GET /v1/accounts/me` | 200 | 6 | `qa-103be7f1-acf3-47ea-b081-00bf4b348d0e` |
| 24 | `GET /v1/accounts/me` | 200 | 6 | `qa-3f14a591-e949-4aad-bd79-7e3bf18e2fae` |
| 25 | `GET /v1/accounts/me` | 200 | 6 | `qa-782305aa-a8c0-4a32-a861-b980a0b54d27` |
| 26 | `GET /v1/accounts/me` | 200 | 13 | `qa-87354481-f0f3-452d-a5c9-e3b6ce1d82df` |
| 27 | `GET /v1/accounts/me` | 200 | 8 | `qa-e43a001d-b1cb-4d25-9921-45b2d173047d` |
| 28 | `GET /v1/accounts/me` | 200 | 6 | `qa-0f408871-cc38-4e99-a1f3-8978261ecdc2` |
| 29 | `GET /v1/accounts/me` | 200 | 7 | `qa-8b138ede-900a-42bf-8662-e9ae1cf42308` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-a29c4958-0870-4e23-897a-79713dfb7818` |
| 31 | `GET /v1/accounts/me` | 200 | 13 | `qa-ab7271d5-fc1b-440f-a82a-51f3e108f577` |
| 32 | `GET /v1/accounts/me` | 200 | 7 | `qa-bebf8cd1-8bf0-4c5a-8567-f53df8d0f1ae` |
| 33 | `GET /v1/accounts/me` | 200 | 5 | `qa-15f7f649-407b-461c-b189-04e7396dc3bc` |
| 34 | `GET /v1/accounts/me` | 200 | 5 | `qa-748ee7b0-7a1c-4606-b425-fc3c821c0e6a` |
| 35 | `GET /v1/accounts/me` | 200 | 5 | `qa-fd576713-b6c4-4c2d-a499-749de773ad25` |
| 36 | `GET /v1/accounts/me` | 200 | 7 | `qa-a3a67248-fd68-4f9f-b2fe-16b31e9942af` |
| 37 | `GET /v1/accounts/me` | 200 | 9 | `qa-52b85ecf-cefc-4ef1-a185-c3401504ce92` |
| 38 | `GET /v1/accounts/me` | 200 | 5 | `qa-4d65add0-4c59-49c0-9e56-31a1f060c552` |
| 39 | `GET /v1/accounts/me` | 200 | 10 | `qa-068f2397-94ee-47ce-8521-5bbaa928f671` |
| 40 | `GET /v1/accounts/me` | 200 | 9 | `qa-7164feb6-c8ab-4664-bde7-e1e2f61b8350` |
| 41 | `GET /v1/accounts/me` | 200 | 9 | `qa-f6e8c3fa-d0d7-4622-bc35-6d29f41aa87a` |
| 42 | `GET /v1/accounts/me` | 200 | 9 | `qa-513834a6-e349-4520-9058-d2b7406fd443` |
| 43 | `GET /v1/accounts/me` | 200 | 15 | `qa-fe79625b-b508-41fb-a728-0f7c062ae223` |
| 44 | `GET /v1/accounts/me` | 200 | 16 | `qa-ea0d7287-ff1a-4862-b109-0f1622908df6` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-75dc741e-a8e3-475c-99a5-f0c862c2b9ea` |
| 46 | `GET /v1/accounts/me` | 200 | 5 | `qa-3a155ed7-8400-4851-a146-90f893708090` |
| 47 | `GET /v1/accounts/me` | 200 | 4 | `qa-131bdcc9-1220-4630-ac4b-f6d6e80906df` |
| 48 | `GET /v1/accounts/me` | 200 | 5 | `qa-12c09b03-dc61-49ff-b283-337c49d011aa` |
| 49 | `GET /v1/accounts/me` | 200 | 10 | `qa-dab62921-cbc5-44e5-8a54-a43506bf3a82` |
| 50 | `GET /v1/accounts/me` | 200 | 14 | `qa-74f960ae-674b-40fb-b868-598fd5a63b18` |
| 51 | `GET /v1/accounts/me` | 200 | 12 | `qa-744eaa89-874b-4905-9f0f-6649f1ab1b3f` |
| 52 | `GET /v1/accounts/me` | 200 | 12 | `qa-240369a8-2bc5-42ed-a1f4-59a924adbdb9` |
| 53 | `GET /v1/accounts/me` | 200 | 5 | `qa-faf887cf-bfc3-43a0-9567-0d764dead64f` |
| 54 | `GET /v1/accounts/me` | 200 | 4 | `qa-823d700e-dd2e-4c08-9985-47c2917020d3` |
| 55 | `GET /v1/accounts/me` | 200 | 4 | `qa-60a3880a-8655-4273-a496-6a783a599a27` |
| 56 | `GET /v1/accounts/me` | 200 | 4 | `qa-2d7da483-8b1a-464f-b321-680305413830` |
| 57 | `GET /v1/accounts/me` | 200 | 5 | `qa-aa6f456e-a433-4793-bd85-3a9f2e37f43d` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-5b0bcec8-731c-49a0-8e58-8f13b1657367` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-5a654ec1-b3b8-4bc3-80e7-f2ddb79a8d28` |
| 60 | `GET /v1/accounts/me` | 200 | 4 | `qa-213ddbce-2de1-444e-b52f-a95508743d70` |
| 61 | `GET /v1/accounts/me` | 200 | 4 | `qa-8db98b45-4e81-48ea-ac56-ea055c9fc7fb` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-c60ea5a2-2f51-47d0-88c1-bb5fccded926` |
| 63 | `GET /v1/accounts/me` | 429 | 6 | `qa-39660896-9bc4-4db7-b90b-b8c7521789f6` |
| 64 | `GET /v1/accounts/me` | 429 | 6 | `qa-058c6fed-3f38-41cb-9f37-4d50ce884710` |
| 65 | `GET /v1/accounts/me` | 429 | 7 | `qa-8f7e790b-584b-449e-98d3-678096d38413` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-5f66f380-e2f3-4cf2-b601-e199d5c72418` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-c777dd6b-1748-4828-8f04-6a9951453f0c` |
| 68 | `GET /v1/accounts/me` | 429 | 3 | `qa-0bbaf1b4-dabd-42fb-bd29-196d05de555f` |
| 69 | `GET /v1/accounts/me` | 429 | 6 | `qa-3c95cb5e-fa27-441f-8c81-88b507e6f48c` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-cad91f53-fcb3-438b-a1a9-ecf022f7c645` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-eaac5fe3-9161-4bd7-b244-15bbea56eb98` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-ea92aadb-5c8a-4f02-9424-cc75135c2852` |
| 73 | `GET /v1/accounts/me` | 429 | 5 | `qa-cabe5985-f794-4c46-9f67-5c31203c9235` |
| 74 | `GET /v1/accounts/me` | 429 | 6 | `qa-c554d9ff-ac1d-4eaf-b1e7-8ba43288f125` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-104b1fcf-8486-4c75-8a09-47982e810c2c` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-e48dcd92-abbb-4f78-9185-0da850e2562a` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-50b0b7a8-bc9a-4569-b48b-01c82fad7ae1` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-96fb8e11-a268-4176-8aa9-948af132d230` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-5be6e8cd-5f3a-4c4e-8ff0-bda59db78120` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-fb89a0fe-a94f-4dd4-b86e-446c0dd62de5` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-165cdcc4-2b88-4a2e-ab2e-7cc2592ac6b7` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-69b9c234-1035-4f91-a319-b2f223f6be0f` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-34dc7335-9509-48d4-ab6a-afa01bf7691d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-04090d41-9544-466e-806b-ffb6909ac1b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04090d41-9544-466e-806b-ffb6909ac1b1
Content-Type: application/json

--- request body ---
{"handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-04090d41-9544-466e-806b-ffb6909ac1b1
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
Location: /v1/accounts/qa-755c5f7c1681
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-64baf3b8-ac29-44e7-b164-d197d580fce6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64baf3b8-ac29-44e7-b164-d197d580fce6
Content-Type: application/json

--- request body ---
{"handle":"qa-755c5f7c1681","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-64baf3b8-ac29-44e7-b164-d197d580fce6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-a319f9b8-bad5-406a-a25d-1d410c467555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a319f9b8-bad5-406a-a25d-1d410c467555
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a319f9b8-bad5-406a-a25d-1d410c467555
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-568f54cc-ae54-46be-b8cf-0872bdbe8a95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-568f54cc-ae54-46be-b8cf-0872bdbe8a95
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-568f54cc-ae54-46be-b8cf-0872bdbe8a95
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-530cd56c-693b-48cd-be7c-d6db73e7c222

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-530cd56c-693b-48cd-be7c-d6db73e7c222
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-530cd56c-693b-48cd-be7c-d6db73e7c222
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-1b66e86b-2465-4b67-b5f7-c2f795eb3a18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b66e86b-2465-4b67-b5f7-c2f795eb3a18
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b66e86b-2465-4b67-b5f7-c2f795eb3a18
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-9fd3902c-5882-4aff-aa61-af9a5bd7cdb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fd3902c-5882-4aff-aa61-af9a5bd7cdb7
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fd3902c-5882-4aff-aa61-af9a5bd7cdb7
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-d11bdb14-838b-4f94-ae35-a0a97eb8d5a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d11bdb14-838b-4f94-ae35-a0a97eb8d5a2
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d11bdb14-838b-4f94-ae35-a0a97eb8d5a2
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e7919d1-2f97-480f-9e90-74c8df83d8d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e7919d1-2f97-480f-9e90-74c8df83d8d1
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e7919d1-2f97-480f-9e90-74c8df83d8d1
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-0fe26bb3-1a31-4e4c-8a6e-30a0aef98a4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fe26bb3-1a31-4e4c-8a6e-30a0aef98a4d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fe26bb3-1a31-4e4c-8a6e-30a0aef98a4d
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-25e888ed-d899-459c-b309-53c40ebf8a61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25e888ed-d899-459c-b309-53c40ebf8a61
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-25e888ed-d899-459c-b309-53c40ebf8a61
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-12d300b6-d206-4952-91ae-c97ce2b730c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12d300b6-d206-4952-91ae-c97ce2b730c3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-12d300b6-d206-4952-91ae-c97ce2b730c3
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-447f8dfa-a805-4475-ae8a-ec0b0e6691f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-447f8dfa-a805-4475-ae8a-ec0b0e6691f9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-447f8dfa-a805-4475-ae8a-ec0b0e6691f9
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-e0ca8273-244b-4728-9e6c-279b34f8ee4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0ca8273-244b-4728-9e6c-279b34f8ee4f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0ca8273-244b-4728-9e6c-279b34f8ee4f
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-094dcb5c-2e49-47c2-9737-f5e2a76ae1ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-094dcb5c-2e49-47c2-9737-f5e2a76ae1ed
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-094dcb5c-2e49-47c2-9737-f5e2a76ae1ed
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-36baec8d-165f-4348-8b66-b32fe3b458ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36baec8d-165f-4348-8b66-b32fe3b458ab
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-36baec8d-165f-4348-8b66-b32fe3b458ab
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f73d76c-d1ee-4f34-a4c0-3a2b4e1adf6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f73d76c-d1ee-4f34-a4c0-3a2b4e1adf6c
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f73d76c-d1ee-4f34-a4c0-3a2b4e1adf6c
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0bbac58-cd6b-41e3-b420-2f26349df41b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0bbac58-cd6b-41e3-b420-2f26349df41b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0bbac58-cd6b-41e3-b420-2f26349df41b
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0e08d32-f6a1-41dc-9204-1e2b135bbabc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0e08d32-f6a1-41dc-9204-1e2b135bbabc
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0e08d32-f6a1-41dc-9204-1e2b135bbabc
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-adc73408-9657-4965-8bcb-764a61041f26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adc73408-9657-4965-8bcb-764a61041f26
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-adc73408-9657-4965-8bcb-764a61041f26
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-c2ab190b-a748-424a-9baf-d837f673bd6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2ab190b-a748-424a-9baf-d837f673bd6c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2ab190b-a748-424a-9baf-d837f673bd6c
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-9189aa7a-a7d1-4171-b97d-a81459f4be3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9189aa7a-a7d1-4171-b97d-a81459f4be3b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9189aa7a-a7d1-4171-b97d-a81459f4be3b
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-103be7f1-acf3-47ea-b081-00bf4b348d0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-103be7f1-acf3-47ea-b081-00bf4b348d0e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-103be7f1-acf3-47ea-b081-00bf4b348d0e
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f14a591-e949-4aad-bd79-7e3bf18e2fae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f14a591-e949-4aad-bd79-7e3bf18e2fae
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f14a591-e949-4aad-bd79-7e3bf18e2fae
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-782305aa-a8c0-4a32-a861-b980a0b54d27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-782305aa-a8c0-4a32-a861-b980a0b54d27
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-782305aa-a8c0-4a32-a861-b980a0b54d27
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-87354481-f0f3-452d-a5c9-e3b6ce1d82df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87354481-f0f3-452d-a5c9-e3b6ce1d82df
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-87354481-f0f3-452d-a5c9-e3b6ce1d82df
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-e43a001d-b1cb-4d25-9921-45b2d173047d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e43a001d-b1cb-4d25-9921-45b2d173047d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e43a001d-b1cb-4d25-9921-45b2d173047d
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f408871-cc38-4e99-a1f3-8978261ecdc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f408871-cc38-4e99-a1f3-8978261ecdc2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f408871-cc38-4e99-a1f3-8978261ecdc2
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b138ede-900a-42bf-8662-e9ae1cf42308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b138ede-900a-42bf-8662-e9ae1cf42308
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b138ede-900a-42bf-8662-e9ae1cf42308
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-a29c4958-0870-4e23-897a-79713dfb7818

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a29c4958-0870-4e23-897a-79713dfb7818
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a29c4958-0870-4e23-897a-79713dfb7818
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-ab7271d5-fc1b-440f-a82a-51f3e108f577

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab7271d5-fc1b-440f-a82a-51f3e108f577
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab7271d5-fc1b-440f-a82a-51f3e108f577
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-bebf8cd1-8bf0-4c5a-8567-f53df8d0f1ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bebf8cd1-8bf0-4c5a-8567-f53df8d0f1ae
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bebf8cd1-8bf0-4c5a-8567-f53df8d0f1ae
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-15f7f649-407b-461c-b189-04e7396dc3bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15f7f649-407b-461c-b189-04e7396dc3bc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-15f7f649-407b-461c-b189-04e7396dc3bc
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-748ee7b0-7a1c-4606-b425-fc3c821c0e6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-748ee7b0-7a1c-4606-b425-fc3c821c0e6a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-748ee7b0-7a1c-4606-b425-fc3c821c0e6a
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd576713-b6c4-4c2d-a499-749de773ad25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd576713-b6c4-4c2d-a499-749de773ad25
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd576713-b6c4-4c2d-a499-749de773ad25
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-a3a67248-fd68-4f9f-b2fe-16b31e9942af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3a67248-fd68-4f9f-b2fe-16b31e9942af
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3a67248-fd68-4f9f-b2fe-16b31e9942af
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-52b85ecf-cefc-4ef1-a185-c3401504ce92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52b85ecf-cefc-4ef1-a185-c3401504ce92
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-52b85ecf-cefc-4ef1-a185-c3401504ce92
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-4d65add0-4c59-49c0-9e56-31a1f060c552

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d65add0-4c59-49c0-9e56-31a1f060c552
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d65add0-4c59-49c0-9e56-31a1f060c552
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-068f2397-94ee-47ce-8521-5bbaa928f671

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-068f2397-94ee-47ce-8521-5bbaa928f671
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-068f2397-94ee-47ce-8521-5bbaa928f671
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-7164feb6-c8ab-4664-bde7-e1e2f61b8350

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7164feb6-c8ab-4664-bde7-e1e2f61b8350
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7164feb6-c8ab-4664-bde7-e1e2f61b8350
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-f6e8c3fa-d0d7-4622-bc35-6d29f41aa87a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6e8c3fa-d0d7-4622-bc35-6d29f41aa87a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6e8c3fa-d0d7-4622-bc35-6d29f41aa87a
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-513834a6-e349-4520-9058-d2b7406fd443

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-513834a6-e349-4520-9058-d2b7406fd443
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-513834a6-e349-4520-9058-d2b7406fd443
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe79625b-b508-41fb-a728-0f7c062ae223

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe79625b-b508-41fb-a728-0f7c062ae223
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe79625b-b508-41fb-a728-0f7c062ae223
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea0d7287-ff1a-4862-b109-0f1622908df6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea0d7287-ff1a-4862-b109-0f1622908df6
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea0d7287-ff1a-4862-b109-0f1622908df6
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-75dc741e-a8e3-475c-99a5-f0c862c2b9ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75dc741e-a8e3-475c-99a5-f0c862c2b9ea
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-75dc741e-a8e3-475c-99a5-f0c862c2b9ea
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a155ed7-8400-4851-a146-90f893708090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a155ed7-8400-4851-a146-90f893708090
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a155ed7-8400-4851-a146-90f893708090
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-131bdcc9-1220-4630-ac4b-f6d6e80906df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-131bdcc9-1220-4630-ac4b-f6d6e80906df
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-131bdcc9-1220-4630-ac4b-f6d6e80906df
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-12c09b03-dc61-49ff-b283-337c49d011aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12c09b03-dc61-49ff-b283-337c49d011aa
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-12c09b03-dc61-49ff-b283-337c49d011aa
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-dab62921-cbc5-44e5-8a54-a43506bf3a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dab62921-cbc5-44e5-8a54-a43506bf3a82
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-dab62921-cbc5-44e5-8a54-a43506bf3a82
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-74f960ae-674b-40fb-b868-598fd5a63b18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74f960ae-674b-40fb-b868-598fd5a63b18
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-74f960ae-674b-40fb-b868-598fd5a63b18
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-744eaa89-874b-4905-9f0f-6649f1ab1b3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-744eaa89-874b-4905-9f0f-6649f1ab1b3f
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-744eaa89-874b-4905-9f0f-6649f1ab1b3f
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-240369a8-2bc5-42ed-a1f4-59a924adbdb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-240369a8-2bc5-42ed-a1f4-59a924adbdb9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-240369a8-2bc5-42ed-a1f4-59a924adbdb9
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-faf887cf-bfc3-43a0-9567-0d764dead64f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faf887cf-bfc3-43a0-9567-0d764dead64f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-faf887cf-bfc3-43a0-9567-0d764dead64f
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-823d700e-dd2e-4c08-9985-47c2917020d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-823d700e-dd2e-4c08-9985-47c2917020d3
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-823d700e-dd2e-4c08-9985-47c2917020d3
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-60a3880a-8655-4273-a496-6a783a599a27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60a3880a-8655-4273-a496-6a783a599a27
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-60a3880a-8655-4273-a496-6a783a599a27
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d7da483-8b1a-464f-b321-680305413830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d7da483-8b1a-464f-b321-680305413830
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d7da483-8b1a-464f-b321-680305413830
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa6f456e-a433-4793-bd85-3a9f2e37f43d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa6f456e-a433-4793-bd85-3a9f2e37f43d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa6f456e-a433-4793-bd85-3a9f2e37f43d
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b0bcec8-731c-49a0-8e58-8f13b1657367

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b0bcec8-731c-49a0-8e58-8f13b1657367
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b0bcec8-731c-49a0-8e58-8f13b1657367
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a654ec1-b3b8-4bc3-80e7-f2ddb79a8d28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a654ec1-b3b8-4bc3-80e7-f2ddb79a8d28
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a654ec1-b3b8-4bc3-80e7-f2ddb79a8d28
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-213ddbce-2de1-444e-b52f-a95508743d70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-213ddbce-2de1-444e-b52f-a95508743d70
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-213ddbce-2de1-444e-b52f-a95508743d70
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-8db98b45-4e81-48ea-ac56-ea055c9fc7fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8db98b45-4e81-48ea-ac56-ea055c9fc7fb
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8db98b45-4e81-48ea-ac56-ea055c9fc7fb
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-c60ea5a2-2f51-47d0-88c1-bb5fccded926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c60ea5a2-2f51-47d0-88c1-bb5fccded926
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c60ea5a2-2f51-47d0-88c1-bb5fccded926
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-39660896-9bc4-4db7-b90b-b8c7521789f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39660896-9bc4-4db7-b90b-b8c7521789f6
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39660896-9bc4-4db7-b90b-b8c7521789f6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-39660896-9bc4-4db7-b90b-b8c7521789f6"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-058c6fed-3f38-41cb-9f37-4d50ce884710

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-058c6fed-3f38-41cb-9f37-4d50ce884710
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-058c6fed-3f38-41cb-9f37-4d50ce884710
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-058c6fed-3f38-41cb-9f37-4d50ce884710"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f7e790b-584b-449e-98d3-678096d38413

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f7e790b-584b-449e-98d3-678096d38413
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f7e790b-584b-449e-98d3-678096d38413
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8f7e790b-584b-449e-98d3-678096d38413"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f66f380-e2f3-4cf2-b601-e199d5c72418

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f66f380-e2f3-4cf2-b601-e199d5c72418
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f66f380-e2f3-4cf2-b601-e199d5c72418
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5f66f380-e2f3-4cf2-b601-e199d5c72418"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-c777dd6b-1748-4828-8f04-6a9951453f0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c777dd6b-1748-4828-8f04-6a9951453f0c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c777dd6b-1748-4828-8f04-6a9951453f0c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c777dd6b-1748-4828-8f04-6a9951453f0c"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-0bbaf1b4-dabd-42fb-bd29-196d05de555f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bbaf1b4-dabd-42fb-bd29-196d05de555f
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bbaf1b4-dabd-42fb-bd29-196d05de555f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0bbaf1b4-dabd-42fb-bd29-196d05de555f"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c95cb5e-fa27-441f-8c81-88b507e6f48c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c95cb5e-fa27-441f-8c81-88b507e6f48c
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c95cb5e-fa27-441f-8c81-88b507e6f48c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3c95cb5e-fa27-441f-8c81-88b507e6f48c"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-cad91f53-fcb3-438b-a1a9-ecf022f7c645

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cad91f53-fcb3-438b-a1a9-ecf022f7c645
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cad91f53-fcb3-438b-a1a9-ecf022f7c645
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cad91f53-fcb3-438b-a1a9-ecf022f7c645"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-eaac5fe3-9161-4bd7-b244-15bbea56eb98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaac5fe3-9161-4bd7-b244-15bbea56eb98
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eaac5fe3-9161-4bd7-b244-15bbea56eb98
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-eaac5fe3-9161-4bd7-b244-15bbea56eb98"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea92aadb-5c8a-4f02-9424-cc75135c2852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea92aadb-5c8a-4f02-9424-cc75135c2852
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea92aadb-5c8a-4f02-9424-cc75135c2852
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ea92aadb-5c8a-4f02-9424-cc75135c2852"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-cabe5985-f794-4c46-9f67-5c31203c9235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cabe5985-f794-4c46-9f67-5c31203c9235
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cabe5985-f794-4c46-9f67-5c31203c9235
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cabe5985-f794-4c46-9f67-5c31203c9235"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-c554d9ff-ac1d-4eaf-b1e7-8ba43288f125

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c554d9ff-ac1d-4eaf-b1e7-8ba43288f125
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c554d9ff-ac1d-4eaf-b1e7-8ba43288f125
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c554d9ff-ac1d-4eaf-b1e7-8ba43288f125"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-104b1fcf-8486-4c75-8a09-47982e810c2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-104b1fcf-8486-4c75-8a09-47982e810c2c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-104b1fcf-8486-4c75-8a09-47982e810c2c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-104b1fcf-8486-4c75-8a09-47982e810c2c"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-e48dcd92-abbb-4f78-9185-0da850e2562a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e48dcd92-abbb-4f78-9185-0da850e2562a
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e48dcd92-abbb-4f78-9185-0da850e2562a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e48dcd92-abbb-4f78-9185-0da850e2562a"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-50b0b7a8-bc9a-4569-b48b-01c82fad7ae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50b0b7a8-bc9a-4569-b48b-01c82fad7ae1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50b0b7a8-bc9a-4569-b48b-01c82fad7ae1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-50b0b7a8-bc9a-4569-b48b-01c82fad7ae1"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-96fb8e11-a268-4176-8aa9-948af132d230

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96fb8e11-a268-4176-8aa9-948af132d230
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96fb8e11-a268-4176-8aa9-948af132d230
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-96fb8e11-a268-4176-8aa9-948af132d230"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-5be6e8cd-5f3a-4c4e-8ff0-bda59db78120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5be6e8cd-5f3a-4c4e-8ff0-bda59db78120
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5be6e8cd-5f3a-4c4e-8ff0-bda59db78120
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5be6e8cd-5f3a-4c4e-8ff0-bda59db78120"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb89a0fe-a94f-4dd4-b86e-446c0dd62de5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb89a0fe-a94f-4dd4-b86e-446c0dd62de5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb89a0fe-a94f-4dd4-b86e-446c0dd62de5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fb89a0fe-a94f-4dd4-b86e-446c0dd62de5"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-165cdcc4-2b88-4a2e-ab2e-7cc2592ac6b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-165cdcc4-2b88-4a2e-ab2e-7cc2592ac6b7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-165cdcc4-2b88-4a2e-ab2e-7cc2592ac6b7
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

{"id":"acc_ca637c92-2c6c-42c2-ad90-e82708f7369f","handle":"qa-755c5f7c1681","displayName":"QA 755c5f7c1681","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.069429637Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69b9c234-1035-4f91-a319-b2f223f6be0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69b9c234-1035-4f91-a319-b2f223f6be0f
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69b9c234-1035-4f91-a319-b2f223f6be0f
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
correlation: qa-34dc7335-9509-48d4-ab6a-afa01bf7691d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34dc7335-9509-48d4-ab6a-afa01bf7691d
Content-Type: application/json

--- request body ---
{"handle":"qa-755c5f7c1681","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34dc7335-9509-48d4-ab6a-afa01bf7691d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34dc7335-9509-48d4-ab6a-afa01bf7691d"}
```
