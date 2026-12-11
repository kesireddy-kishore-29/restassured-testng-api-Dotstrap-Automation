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
| 1 | `POST /v1/accounts` | 201 | 360 | `qa-04d3ee54-b14d-4a95-8fc3-c5b3677aaf13` |
| 2 | `POST /v1/auth/token` | 200 | 112 | `qa-6356d6e7-9fb4-43fc-9255-e8ba3e739097` |
| 3 | `GET /v1/accounts/me` | 200 | 69 | `qa-0dbfd74e-d927-4446-8116-b42e993d7731` |
| 4 | `GET /v1/accounts/me` | 200 | 24 | `qa-3052b266-0afa-4aeb-86e0-5de18f26c907` |
| 5 | `GET /v1/accounts/me` | 200 | 15 | `qa-c1b9f071-ed0a-431d-b085-e012879261f8` |
| 6 | `GET /v1/accounts/me` | 200 | 13 | `qa-1eee71a7-0063-4c9d-a99f-316fe13dfb7e` |
| 7 | `GET /v1/accounts/me` | 200 | 8 | `qa-7bc83e77-b694-4018-b0e8-3a512e9332a6` |
| 8 | `GET /v1/accounts/me` | 200 | 13 | `qa-e28237d7-83e3-40fe-a9b2-e0eb5f5f3270` |
| 9 | `GET /v1/accounts/me` | 200 | 8 | `qa-3219a247-b375-4b73-85ed-f90372da1313` |
| 10 | `GET /v1/accounts/me` | 200 | 12 | `qa-2507e39c-7b9f-4376-8995-faf4588635e3` |
| 11 | `GET /v1/accounts/me` | 200 | 9 | `qa-51c73094-6b46-4e82-afba-7bf7a513b1cb` |
| 12 | `GET /v1/accounts/me` | 200 | 7 | `qa-8d2b6e32-d21e-4098-9fc0-2ddf03821fbd` |
| 13 | `GET /v1/accounts/me` | 200 | 14 | `qa-cf7a0b7f-7bc9-46ab-962b-6dbdfac9d844` |
| 14 | `GET /v1/accounts/me` | 200 | 11 | `qa-92a166f8-cc57-4ed1-84db-85b14e952aef` |
| 15 | `GET /v1/accounts/me` | 200 | 14 | `qa-37a37405-3ff6-4ef7-aa9d-a3fd427d5513` |
| 16 | `GET /v1/accounts/me` | 200 | 7 | `qa-bb42c8f7-f93e-4646-b2d9-5a44cd56af5d` |
| 17 | `GET /v1/accounts/me` | 200 | 5 | `qa-aa72899e-4706-4b85-bc33-803f800f842a` |
| 18 | `GET /v1/accounts/me` | 200 | 6 | `qa-4a839789-d34b-449a-8ce1-bb989023292c` |
| 19 | `GET /v1/accounts/me` | 200 | 29 | `qa-ada8abbe-c8cc-4b19-833f-38e4765a7b63` |
| 20 | `GET /v1/accounts/me` | 200 | 12 | `qa-4f176230-3230-4bbe-a705-1ed3619b1e3f` |
| 21 | `GET /v1/accounts/me` | 200 | 12 | `qa-3b7b3854-7117-40c6-80d4-b6b5748f76b3` |
| 22 | `GET /v1/accounts/me` | 200 | 22 | `qa-f1d4bd9a-12e2-4bc7-9486-4c860f6eab06` |
| 23 | `GET /v1/accounts/me` | 200 | 13 | `qa-8453a78d-67ed-433a-9a0a-1aca1e434f24` |
| 24 | `GET /v1/accounts/me` | 200 | 6 | `qa-ba61f4bb-70db-4abc-be02-41e687067218` |
| 25 | `GET /v1/accounts/me` | 200 | 11 | `qa-86d4d692-ba0b-4eb0-89eb-f7216ce701ef` |
| 26 | `GET /v1/accounts/me` | 200 | 8 | `qa-19ced7da-6d72-4ce3-9cb4-bdaa1de3fecf` |
| 27 | `GET /v1/accounts/me` | 200 | 28 | `qa-50d49b92-993c-4ea2-840d-abea766d520d` |
| 28 | `GET /v1/accounts/me` | 200 | 14 | `qa-f6587a9f-6453-40db-b9f9-a9f7ecb9c767` |
| 29 | `GET /v1/accounts/me` | 200 | 9 | `qa-e2fe5641-d47c-46e1-ad11-e9e805bae0b6` |
| 30 | `GET /v1/accounts/me` | 200 | 6 | `qa-9d4623e6-15a8-4662-9ae5-0d845bfca867` |
| 31 | `GET /v1/accounts/me` | 200 | 8 | `qa-8a328b2d-6bb1-45f6-9f0b-c56b4cf62950` |
| 32 | `GET /v1/accounts/me` | 200 | 10 | `qa-60e6d890-6b81-42d7-8b70-9ffe35a1887c` |
| 33 | `GET /v1/accounts/me` | 200 | 5 | `qa-366bbae8-77fe-4ec9-9ca7-f62f1a421ca5` |
| 34 | `GET /v1/accounts/me` | 200 | 6 | `qa-96e16942-98cd-4215-8bca-4d2b75395425` |
| 35 | `GET /v1/accounts/me` | 200 | 6 | `qa-55e96c60-21ee-4cad-98ec-8511271c343d` |
| 36 | `GET /v1/accounts/me` | 200 | 10 | `qa-de8ebb40-4a38-4429-9e36-ebe29e7e29d2` |
| 37 | `GET /v1/accounts/me` | 200 | 8 | `qa-b9cfd71d-b7f3-4c55-9753-f6e1920c3e3b` |
| 38 | `GET /v1/accounts/me` | 200 | 8 | `qa-88d5aed3-ae96-4922-98a5-7c321cad96fe` |
| 39 | `GET /v1/accounts/me` | 200 | 9 | `qa-13b7d5d2-9334-40a1-9ce9-df4eef454063` |
| 40 | `GET /v1/accounts/me` | 200 | 13 | `qa-2f29cece-8260-4cf7-a04a-2a8141f77ad8` |
| 41 | `GET /v1/accounts/me` | 200 | 5 | `qa-6ebb8eb9-5988-4ea5-b5ae-4ea7854fb277` |
| 42 | `GET /v1/accounts/me` | 200 | 5 | `qa-6e7f82a5-aa8a-410f-8a71-f48c24b226fa` |
| 43 | `GET /v1/accounts/me` | 200 | 4 | `qa-6a950521-cc41-4579-aa1a-3c12ed7b98ff` |
| 44 | `GET /v1/accounts/me` | 200 | 6 | `qa-1fddc1d4-705a-41dc-a5c9-bd5daa50f296` |
| 45 | `GET /v1/accounts/me` | 200 | 3 | `qa-e6c0cbbd-e4d3-48d9-90b4-b216226ebca2` |
| 46 | `GET /v1/accounts/me` | 200 | 6 | `qa-02b2cb43-6123-42f4-b134-56032b887160` |
| 47 | `GET /v1/accounts/me` | 200 | 5 | `qa-732d4df4-57f4-4757-b93f-fb669fa4d331` |
| 48 | `GET /v1/accounts/me` | 200 | 6 | `qa-93c1f40e-e916-432a-8617-60f09e42702c` |
| 49 | `GET /v1/accounts/me` | 200 | 6 | `qa-06e759ae-e7b8-465e-bbbb-b836049356ff` |
| 50 | `GET /v1/accounts/me` | 200 | 6 | `qa-1af9ebfd-c898-4bb0-8db4-222dbd2ba28a` |
| 51 | `GET /v1/accounts/me` | 200 | 4 | `qa-23dec0ac-6b3f-4b35-bfbc-5267e1abf26b` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-b786aa12-c940-4f1f-8d3b-ce5eafadc11a` |
| 53 | `GET /v1/accounts/me` | 200 | 4 | `qa-dc2707c1-edbf-435f-9705-b6e080c5bea7` |
| 54 | `GET /v1/accounts/me` | 200 | 4 | `qa-e2eeb325-c255-4d04-b296-be5220dbef84` |
| 55 | `GET /v1/accounts/me` | 200 | 4 | `qa-ebbfdb1a-53cb-4dfe-8ad6-5e72576a51d0` |
| 56 | `GET /v1/accounts/me` | 200 | 4 | `qa-497379dd-4245-43a7-8c3e-d9b303bdec72` |
| 57 | `GET /v1/accounts/me` | 200 | 4 | `qa-487c529c-3d6e-4f31-8d43-a42e350c7856` |
| 58 | `GET /v1/accounts/me` | 200 | 5 | `qa-25abae5b-0a70-4b3b-bbf9-84247702b412` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-7c110e96-da2a-4e66-a191-93279f2f5499` |
| 60 | `GET /v1/accounts/me` | 200 | 4 | `qa-d71ab193-219f-43b2-988f-710e7c92ad2a` |
| 61 | `GET /v1/accounts/me` | 200 | 10 | `qa-2ca4c31d-cfa0-4293-86ff-64be2b70c80f` |
| 62 | `GET /v1/accounts/me` | 200 | 4 | `qa-939c9b2a-6645-4605-b32b-b1f4ba7dfc94` |
| 63 | `GET /v1/accounts/me` | 429 | 4 | `qa-3927c4fe-7505-4f1d-b621-f2ac63c99364` |
| 64 | `GET /v1/accounts/me` | 429 | 6 | `qa-a97b0fdc-4b7d-4408-81fa-c13d61101620` |
| 65 | `GET /v1/accounts/me` | 429 | 6 | `qa-1db471dc-d83f-4e8c-a99a-5c869ac79120` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-2d8224f7-7fa5-49a9-9bf6-5bae0f651fc5` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-c1b38c14-741e-4cd6-890d-5a3a114a65cc` |
| 68 | `GET /v1/accounts/me` | 429 | 5 | `qa-a639afe4-4995-401c-92a2-e7e0c7e2943c` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-e7b99b45-446b-40ea-91a9-37fde03bcbac` |
| 70 | `GET /v1/accounts/me` | 429 | 9 | `qa-896ef352-5253-4618-b7d9-8b3160c2cd70` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-8d82b464-60e7-4517-a07a-7f7333ad119b` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-e1c9ae85-8313-43c7-97b8-c54e522d4c43` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-743937aa-fd51-4563-b040-c9889ed48bdd` |
| 74 | `GET /v1/accounts/me` | 429 | 6 | `qa-de2eea28-0221-402c-9d60-db8671d294e4` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-cda99e6c-29d8-4f22-941d-6e09c11df151` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-7b170f8e-2105-4db8-8cfe-4e19eb8c72ad` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-77531c2b-9bc1-4710-b2c2-98cf604c4c41` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-b7f247d0-72f2-440f-9b73-f69d02d60b13` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-1908bf0c-dd9b-4425-80c2-a621a90229a5` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-deb4a815-eb9b-4d16-ad9e-47b4f85543dd` |
| 81 | `GET /v1/accounts/me` | 200 | 5 | `qa-1349f684-d288-4872-8683-1cb26a3ff4d9` |
| 82 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-3331bd01-d542-4d44-af1e-c2cda5d7adcf` |
| 83 | `POST /v1/auth/token` | 401 | 4 | `qa-7d947830-cdb2-4aca-a196-7012e13a67a7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-04d3ee54-b14d-4a95-8fc3-c5b3677aaf13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04d3ee54-b14d-4a95-8fc3-c5b3677aaf13
Content-Type: application/json

--- request body ---
{"handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","password":"****","region":"eu"}

--- response: 201 in 360 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-04d3ee54-b14d-4a95-8fc3-c5b3677aaf13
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
Location: /v1/accounts/qa-3ee69ac2c780
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6356d6e7-9fb4-43fc-9255-e8ba3e739097

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6356d6e7-9fb4-43fc-9255-e8ba3e739097
Content-Type: application/json

--- request body ---
{"handle":"qa-3ee69ac2c780","password":"****"}

--- response: 200 in 112 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6356d6e7-9fb4-43fc-9255-e8ba3e739097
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-0dbfd74e-d927-4446-8116-b42e993d7731

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dbfd74e-d927-4446-8116-b42e993d7731
Content-Type: application/json

--- response: 200 in 69 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dbfd74e-d927-4446-8116-b42e993d7731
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-3052b266-0afa-4aeb-86e0-5de18f26c907

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3052b266-0afa-4aeb-86e0-5de18f26c907
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3052b266-0afa-4aeb-86e0-5de18f26c907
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1b9f071-ed0a-431d-b085-e012879261f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1b9f071-ed0a-431d-b085-e012879261f8
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1b9f071-ed0a-431d-b085-e012879261f8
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-1eee71a7-0063-4c9d-a99f-316fe13dfb7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1eee71a7-0063-4c9d-a99f-316fe13dfb7e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1eee71a7-0063-4c9d-a99f-316fe13dfb7e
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-7bc83e77-b694-4018-b0e8-3a512e9332a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bc83e77-b694-4018-b0e8-3a512e9332a6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bc83e77-b694-4018-b0e8-3a512e9332a6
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-e28237d7-83e3-40fe-a9b2-e0eb5f5f3270

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e28237d7-83e3-40fe-a9b2-e0eb5f5f3270
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e28237d7-83e3-40fe-a9b2-e0eb5f5f3270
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-3219a247-b375-4b73-85ed-f90372da1313

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3219a247-b375-4b73-85ed-f90372da1313
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3219a247-b375-4b73-85ed-f90372da1313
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-2507e39c-7b9f-4376-8995-faf4588635e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2507e39c-7b9f-4376-8995-faf4588635e3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2507e39c-7b9f-4376-8995-faf4588635e3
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-51c73094-6b46-4e82-afba-7bf7a513b1cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51c73094-6b46-4e82-afba-7bf7a513b1cb
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-51c73094-6b46-4e82-afba-7bf7a513b1cb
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d2b6e32-d21e-4098-9fc0-2ddf03821fbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d2b6e32-d21e-4098-9fc0-2ddf03821fbd
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d2b6e32-d21e-4098-9fc0-2ddf03821fbd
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-cf7a0b7f-7bc9-46ab-962b-6dbdfac9d844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf7a0b7f-7bc9-46ab-962b-6dbdfac9d844
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf7a0b7f-7bc9-46ab-962b-6dbdfac9d844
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-92a166f8-cc57-4ed1-84db-85b14e952aef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92a166f8-cc57-4ed1-84db-85b14e952aef
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-92a166f8-cc57-4ed1-84db-85b14e952aef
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-37a37405-3ff6-4ef7-aa9d-a3fd427d5513

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37a37405-3ff6-4ef7-aa9d-a3fd427d5513
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-37a37405-3ff6-4ef7-aa9d-a3fd427d5513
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb42c8f7-f93e-4646-b2d9-5a44cd56af5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb42c8f7-f93e-4646-b2d9-5a44cd56af5d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb42c8f7-f93e-4646-b2d9-5a44cd56af5d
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa72899e-4706-4b85-bc33-803f800f842a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa72899e-4706-4b85-bc33-803f800f842a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa72899e-4706-4b85-bc33-803f800f842a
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a839789-d34b-449a-8ce1-bb989023292c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a839789-d34b-449a-8ce1-bb989023292c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a839789-d34b-449a-8ce1-bb989023292c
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-ada8abbe-c8cc-4b19-833f-38e4765a7b63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ada8abbe-c8cc-4b19-833f-38e4765a7b63
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ada8abbe-c8cc-4b19-833f-38e4765a7b63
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f176230-3230-4bbe-a705-1ed3619b1e3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f176230-3230-4bbe-a705-1ed3619b1e3f
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f176230-3230-4bbe-a705-1ed3619b1e3f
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-3b7b3854-7117-40c6-80d4-b6b5748f76b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b7b3854-7117-40c6-80d4-b6b5748f76b3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b7b3854-7117-40c6-80d4-b6b5748f76b3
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1d4bd9a-12e2-4bc7-9486-4c860f6eab06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1d4bd9a-12e2-4bc7-9486-4c860f6eab06
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1d4bd9a-12e2-4bc7-9486-4c860f6eab06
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-8453a78d-67ed-433a-9a0a-1aca1e434f24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8453a78d-67ed-433a-9a0a-1aca1e434f24
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8453a78d-67ed-433a-9a0a-1aca1e434f24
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba61f4bb-70db-4abc-be02-41e687067218

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba61f4bb-70db-4abc-be02-41e687067218
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba61f4bb-70db-4abc-be02-41e687067218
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-86d4d692-ba0b-4eb0-89eb-f7216ce701ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86d4d692-ba0b-4eb0-89eb-f7216ce701ef
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-86d4d692-ba0b-4eb0-89eb-f7216ce701ef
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-19ced7da-6d72-4ce3-9cb4-bdaa1de3fecf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19ced7da-6d72-4ce3-9cb4-bdaa1de3fecf
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-19ced7da-6d72-4ce3-9cb4-bdaa1de3fecf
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-50d49b92-993c-4ea2-840d-abea766d520d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50d49b92-993c-4ea2-840d-abea766d520d
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-50d49b92-993c-4ea2-840d-abea766d520d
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-f6587a9f-6453-40db-b9f9-a9f7ecb9c767

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6587a9f-6453-40db-b9f9-a9f7ecb9c767
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6587a9f-6453-40db-b9f9-a9f7ecb9c767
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2fe5641-d47c-46e1-ad11-e9e805bae0b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2fe5641-d47c-46e1-ad11-e9e805bae0b6
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2fe5641-d47c-46e1-ad11-e9e805bae0b6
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-9d4623e6-15a8-4662-9ae5-0d845bfca867

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d4623e6-15a8-4662-9ae5-0d845bfca867
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d4623e6-15a8-4662-9ae5-0d845bfca867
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a328b2d-6bb1-45f6-9f0b-c56b4cf62950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a328b2d-6bb1-45f6-9f0b-c56b4cf62950
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a328b2d-6bb1-45f6-9f0b-c56b4cf62950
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-60e6d890-6b81-42d7-8b70-9ffe35a1887c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60e6d890-6b81-42d7-8b70-9ffe35a1887c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-60e6d890-6b81-42d7-8b70-9ffe35a1887c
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-366bbae8-77fe-4ec9-9ca7-f62f1a421ca5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-366bbae8-77fe-4ec9-9ca7-f62f1a421ca5
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-366bbae8-77fe-4ec9-9ca7-f62f1a421ca5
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-96e16942-98cd-4215-8bca-4d2b75395425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96e16942-98cd-4215-8bca-4d2b75395425
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-96e16942-98cd-4215-8bca-4d2b75395425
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-55e96c60-21ee-4cad-98ec-8511271c343d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55e96c60-21ee-4cad-98ec-8511271c343d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-55e96c60-21ee-4cad-98ec-8511271c343d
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-de8ebb40-4a38-4429-9e36-ebe29e7e29d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de8ebb40-4a38-4429-9e36-ebe29e7e29d2
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-de8ebb40-4a38-4429-9e36-ebe29e7e29d2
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9cfd71d-b7f3-4c55-9753-f6e1920c3e3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9cfd71d-b7f3-4c55-9753-f6e1920c3e3b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9cfd71d-b7f3-4c55-9753-f6e1920c3e3b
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-88d5aed3-ae96-4922-98a5-7c321cad96fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88d5aed3-ae96-4922-98a5-7c321cad96fe
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-88d5aed3-ae96-4922-98a5-7c321cad96fe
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-13b7d5d2-9334-40a1-9ce9-df4eef454063

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13b7d5d2-9334-40a1-9ce9-df4eef454063
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-13b7d5d2-9334-40a1-9ce9-df4eef454063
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f29cece-8260-4cf7-a04a-2a8141f77ad8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f29cece-8260-4cf7-a04a-2a8141f77ad8
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f29cece-8260-4cf7-a04a-2a8141f77ad8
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ebb8eb9-5988-4ea5-b5ae-4ea7854fb277

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ebb8eb9-5988-4ea5-b5ae-4ea7854fb277
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ebb8eb9-5988-4ea5-b5ae-4ea7854fb277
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e7f82a5-aa8a-410f-8a71-f48c24b226fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e7f82a5-aa8a-410f-8a71-f48c24b226fa
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e7f82a5-aa8a-410f-8a71-f48c24b226fa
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a950521-cc41-4579-aa1a-3c12ed7b98ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a950521-cc41-4579-aa1a-3c12ed7b98ff
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a950521-cc41-4579-aa1a-3c12ed7b98ff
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-1fddc1d4-705a-41dc-a5c9-bd5daa50f296

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fddc1d4-705a-41dc-a5c9-bd5daa50f296
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fddc1d4-705a-41dc-a5c9-bd5daa50f296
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6c0cbbd-e4d3-48d9-90b4-b216226ebca2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6c0cbbd-e4d3-48d9-90b4-b216226ebca2
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6c0cbbd-e4d3-48d9-90b4-b216226ebca2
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-02b2cb43-6123-42f4-b134-56032b887160

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b2cb43-6123-42f4-b134-56032b887160
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-02b2cb43-6123-42f4-b134-56032b887160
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-732d4df4-57f4-4757-b93f-fb669fa4d331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-732d4df4-57f4-4757-b93f-fb669fa4d331
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-732d4df4-57f4-4757-b93f-fb669fa4d331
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-93c1f40e-e916-432a-8617-60f09e42702c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93c1f40e-e916-432a-8617-60f09e42702c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-93c1f40e-e916-432a-8617-60f09e42702c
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-06e759ae-e7b8-465e-bbbb-b836049356ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06e759ae-e7b8-465e-bbbb-b836049356ff
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-06e759ae-e7b8-465e-bbbb-b836049356ff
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-1af9ebfd-c898-4bb0-8db4-222dbd2ba28a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1af9ebfd-c898-4bb0-8db4-222dbd2ba28a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1af9ebfd-c898-4bb0-8db4-222dbd2ba28a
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-23dec0ac-6b3f-4b35-bfbc-5267e1abf26b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23dec0ac-6b3f-4b35-bfbc-5267e1abf26b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-23dec0ac-6b3f-4b35-bfbc-5267e1abf26b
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-b786aa12-c940-4f1f-8d3b-ce5eafadc11a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b786aa12-c940-4f1f-8d3b-ce5eafadc11a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b786aa12-c940-4f1f-8d3b-ce5eafadc11a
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc2707c1-edbf-435f-9705-b6e080c5bea7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc2707c1-edbf-435f-9705-b6e080c5bea7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc2707c1-edbf-435f-9705-b6e080c5bea7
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2eeb325-c255-4d04-b296-be5220dbef84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2eeb325-c255-4d04-b296-be5220dbef84
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2eeb325-c255-4d04-b296-be5220dbef84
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-ebbfdb1a-53cb-4dfe-8ad6-5e72576a51d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebbfdb1a-53cb-4dfe-8ad6-5e72576a51d0
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebbfdb1a-53cb-4dfe-8ad6-5e72576a51d0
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-497379dd-4245-43a7-8c3e-d9b303bdec72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-497379dd-4245-43a7-8c3e-d9b303bdec72
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-497379dd-4245-43a7-8c3e-d9b303bdec72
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-487c529c-3d6e-4f31-8d43-a42e350c7856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-487c529c-3d6e-4f31-8d43-a42e350c7856
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-487c529c-3d6e-4f31-8d43-a42e350c7856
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-25abae5b-0a70-4b3b-bbf9-84247702b412

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25abae5b-0a70-4b3b-bbf9-84247702b412
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-25abae5b-0a70-4b3b-bbf9-84247702b412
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c110e96-da2a-4e66-a191-93279f2f5499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c110e96-da2a-4e66-a191-93279f2f5499
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c110e96-da2a-4e66-a191-93279f2f5499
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-d71ab193-219f-43b2-988f-710e7c92ad2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d71ab193-219f-43b2-988f-710e7c92ad2a
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-d71ab193-219f-43b2-988f-710e7c92ad2a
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ca4c31d-cfa0-4293-86ff-64be2b70c80f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ca4c31d-cfa0-4293-86ff-64be2b70c80f
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ca4c31d-cfa0-4293-86ff-64be2b70c80f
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-939c9b2a-6645-4605-b32b-b1f4ba7dfc94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-939c9b2a-6645-4605-b32b-b1f4ba7dfc94
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-939c9b2a-6645-4605-b32b-b1f4ba7dfc94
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-3927c4fe-7505-4f1d-b621-f2ac63c99364

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3927c4fe-7505-4f1d-b621-f2ac63c99364
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3927c4fe-7505-4f1d-b621-f2ac63c99364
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3927c4fe-7505-4f1d-b621-f2ac63c99364"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-a97b0fdc-4b7d-4408-81fa-c13d61101620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a97b0fdc-4b7d-4408-81fa-c13d61101620
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a97b0fdc-4b7d-4408-81fa-c13d61101620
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a97b0fdc-4b7d-4408-81fa-c13d61101620"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-1db471dc-d83f-4e8c-a99a-5c869ac79120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1db471dc-d83f-4e8c-a99a-5c869ac79120
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1db471dc-d83f-4e8c-a99a-5c869ac79120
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1db471dc-d83f-4e8c-a99a-5c869ac79120"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d8224f7-7fa5-49a9-9bf6-5bae0f651fc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d8224f7-7fa5-49a9-9bf6-5bae0f651fc5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d8224f7-7fa5-49a9-9bf6-5bae0f651fc5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2d8224f7-7fa5-49a9-9bf6-5bae0f651fc5"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1b38c14-741e-4cd6-890d-5a3a114a65cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1b38c14-741e-4cd6-890d-5a3a114a65cc
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1b38c14-741e-4cd6-890d-5a3a114a65cc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c1b38c14-741e-4cd6-890d-5a3a114a65cc"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-a639afe4-4995-401c-92a2-e7e0c7e2943c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a639afe4-4995-401c-92a2-e7e0c7e2943c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a639afe4-4995-401c-92a2-e7e0c7e2943c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a639afe4-4995-401c-92a2-e7e0c7e2943c"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7b99b45-446b-40ea-91a9-37fde03bcbac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7b99b45-446b-40ea-91a9-37fde03bcbac
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7b99b45-446b-40ea-91a9-37fde03bcbac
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e7b99b45-446b-40ea-91a9-37fde03bcbac"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-896ef352-5253-4618-b7d9-8b3160c2cd70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-896ef352-5253-4618-b7d9-8b3160c2cd70
Content-Type: application/json

--- response: 429 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-896ef352-5253-4618-b7d9-8b3160c2cd70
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-896ef352-5253-4618-b7d9-8b3160c2cd70"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d82b464-60e7-4517-a07a-7f7333ad119b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d82b464-60e7-4517-a07a-7f7333ad119b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d82b464-60e7-4517-a07a-7f7333ad119b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8d82b464-60e7-4517-a07a-7f7333ad119b"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-e1c9ae85-8313-43c7-97b8-c54e522d4c43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1c9ae85-8313-43c7-97b8-c54e522d4c43
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1c9ae85-8313-43c7-97b8-c54e522d4c43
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e1c9ae85-8313-43c7-97b8-c54e522d4c43"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-743937aa-fd51-4563-b040-c9889ed48bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-743937aa-fd51-4563-b040-c9889ed48bdd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-743937aa-fd51-4563-b040-c9889ed48bdd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-743937aa-fd51-4563-b040-c9889ed48bdd"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-de2eea28-0221-402c-9d60-db8671d294e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de2eea28-0221-402c-9d60-db8671d294e4
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de2eea28-0221-402c-9d60-db8671d294e4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-de2eea28-0221-402c-9d60-db8671d294e4"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-cda99e6c-29d8-4f22-941d-6e09c11df151

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cda99e6c-29d8-4f22-941d-6e09c11df151
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cda99e6c-29d8-4f22-941d-6e09c11df151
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cda99e6c-29d8-4f22-941d-6e09c11df151"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b170f8e-2105-4db8-8cfe-4e19eb8c72ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b170f8e-2105-4db8-8cfe-4e19eb8c72ad
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b170f8e-2105-4db8-8cfe-4e19eb8c72ad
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7b170f8e-2105-4db8-8cfe-4e19eb8c72ad"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-77531c2b-9bc1-4710-b2c2-98cf604c4c41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77531c2b-9bc1-4710-b2c2-98cf604c4c41
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77531c2b-9bc1-4710-b2c2-98cf604c4c41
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-77531c2b-9bc1-4710-b2c2-98cf604c4c41"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7f247d0-72f2-440f-9b73-f69d02d60b13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7f247d0-72f2-440f-9b73-f69d02d60b13
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7f247d0-72f2-440f-9b73-f69d02d60b13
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b7f247d0-72f2-440f-9b73-f69d02d60b13"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-1908bf0c-dd9b-4425-80c2-a621a90229a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1908bf0c-dd9b-4425-80c2-a621a90229a5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1908bf0c-dd9b-4425-80c2-a621a90229a5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1908bf0c-dd9b-4425-80c2-a621a90229a5"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-deb4a815-eb9b-4d16-ad9e-47b4f85543dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-deb4a815-eb9b-4d16-ad9e-47b4f85543dd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-deb4a815-eb9b-4d16-ad9e-47b4f85543dd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-deb4a815-eb9b-4d16-ad9e-47b4f85543dd"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-1349f684-d288-4872-8683-1cb26a3ff4d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1349f684-d288-4872-8683-1cb26a3ff4d9
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1349f684-d288-4872-8683-1cb26a3ff4d9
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

{"id":"acc_9e937e8c-957e-440c-8fa5-e6fd6a4a1ae2","handle":"qa-3ee69ac2c780","displayName":"QA 3ee69ac2c780","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.271446751Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3331bd01-d542-4d44-af1e-c2cda5d7adcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3331bd01-d542-4d44-af1e-c2cda5d7adcf
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3331bd01-d542-4d44-af1e-c2cda5d7adcf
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
correlation: qa-7d947830-cdb2-4aca-a196-7012e13a67a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d947830-cdb2-4aca-a196-7012e13a67a7
Content-Type: application/json

--- request body ---
{"handle":"qa-3ee69ac2c780","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d947830-cdb2-4aca-a196-7012e13a67a7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d947830-cdb2-4aca-a196-7012e13a67a7"}
```
