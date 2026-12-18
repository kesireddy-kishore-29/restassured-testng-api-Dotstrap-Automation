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
| 1 | `POST /v1/accounts` | 201 | 431 | `qa-7aa042e2-ac4d-4a62-aa2d-3fddefcbc8c5` |
| 2 | `POST /v1/auth/token` | 200 | 54 | `qa-9a8b0146-ba74-4698-929e-bbdf70a1268c` |
| 3 | `GET /v1/accounts/me` | 200 | 69 | `qa-6560559b-9d54-44b9-a64f-1c89f08bdd43` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-5d021cae-0964-41df-accf-2d1b34c2f50f` |
| 5 | `GET /v1/accounts/me` | 200 | 8 | `qa-8d3b9503-2a96-42cf-996f-574f47b1b122` |
| 6 | `GET /v1/accounts/me` | 200 | 8 | `qa-a1ec4ee3-8f20-4b4b-a1c2-dc1aafa4b1c4` |
| 7 | `GET /v1/accounts/me` | 200 | 9 | `qa-8d0da792-c202-4480-a476-6c51094fc24f` |
| 8 | `GET /v1/accounts/me` | 200 | 18 | `qa-75312f11-a725-4144-80ea-1c9973f32c70` |
| 9 | `GET /v1/accounts/me` | 200 | 9 | `qa-f9b6a5cd-913f-41a9-a815-cf452138b54f` |
| 10 | `GET /v1/accounts/me` | 200 | 9 | `qa-ee5513dc-b94d-4601-a4ac-e5b5ab4acd1d` |
| 11 | `GET /v1/accounts/me` | 200 | 8 | `qa-a59f2fac-3a37-4b7f-850a-c07642c42d18` |
| 12 | `GET /v1/accounts/me` | 200 | 29 | `qa-d1dc61c7-85c4-4e61-b5c3-3d596f95cfdf` |
| 13 | `GET /v1/accounts/me` | 200 | 16 | `qa-f8a48189-d456-49e3-8fc4-c371b35b97d2` |
| 14 | `GET /v1/accounts/me` | 200 | 12 | `qa-4af80479-6051-4a21-84c6-15fcf8b608be` |
| 15 | `GET /v1/accounts/me` | 200 | 11 | `qa-9ead4346-f4cf-494c-8103-e37c81968810` |
| 16 | `GET /v1/accounts/me` | 200 | 13 | `qa-e045ff3d-49da-46bc-9272-598c62415443` |
| 17 | `GET /v1/accounts/me` | 200 | 12 | `qa-c3fd9280-b2e8-470f-976c-5999943f31f3` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-0d73f5ef-1f95-4675-bff7-49a5b302976f` |
| 19 | `GET /v1/accounts/me` | 200 | 8 | `qa-e0fe17a7-a95d-45ff-8b26-b309d6495997` |
| 20 | `GET /v1/accounts/me` | 200 | 8 | `qa-9f50c978-d05b-47c6-bb53-02d1bca167d4` |
| 21 | `GET /v1/accounts/me` | 200 | 15 | `qa-1d13fd09-5107-4f8c-b730-7ccd8ca71fe2` |
| 22 | `GET /v1/accounts/me` | 200 | 11 | `qa-f512c442-4b27-4e0d-aa11-8f7cf7e7a28d` |
| 23 | `GET /v1/accounts/me` | 200 | 8 | `qa-15b3c1d2-8306-4db2-896f-c8db665bf353` |
| 24 | `GET /v1/accounts/me` | 200 | 10 | `qa-0d63c85c-48ec-4bb7-964f-1c292c14ad2a` |
| 25 | `GET /v1/accounts/me` | 200 | 12 | `qa-309131ad-e0b8-4d58-ab42-545b949bc644` |
| 26 | `GET /v1/accounts/me` | 200 | 12 | `qa-96af179e-3f22-4dfd-af15-c6a20fd46f65` |
| 27 | `GET /v1/accounts/me` | 200 | 6 | `qa-b9f1140d-b442-4ca6-ae82-e2ea78d94e76` |
| 28 | `GET /v1/accounts/me` | 200 | 11 | `qa-5cd22ed2-0598-4e00-b4e0-4de83ef10b9a` |
| 29 | `GET /v1/accounts/me` | 200 | 13 | `qa-b5f53ae4-c64b-406f-b4d9-699cebbe292f` |
| 30 | `GET /v1/accounts/me` | 200 | 7 | `qa-2928bbb3-00d8-42a3-8f8d-88f0357cbba1` |
| 31 | `GET /v1/accounts/me` | 200 | 9 | `qa-90cd2458-86c9-4561-9759-4881cf245a89` |
| 32 | `GET /v1/accounts/me` | 200 | 13 | `qa-e3fca79e-7e89-4909-bee6-ac538295bef4` |
| 33 | `GET /v1/accounts/me` | 200 | 7 | `qa-8bfa3995-f7d4-42e5-8d86-8c221d25e492` |
| 34 | `GET /v1/accounts/me` | 200 | 30 | `qa-fd416803-ef8d-4abc-ae58-7e4500571c54` |
| 35 | `GET /v1/accounts/me` | 200 | 13 | `qa-6674c90a-8c60-4b00-981b-8a9d80dc6a20` |
| 36 | `GET /v1/accounts/me` | 200 | 12 | `qa-453f2da2-9b4f-4288-86d2-c12509f8e113` |
| 37 | `GET /v1/accounts/me` | 200 | 14 | `qa-f7c276e9-3592-4c3e-8ec5-615e69ffcf7e` |
| 38 | `GET /v1/accounts/me` | 200 | 9 | `qa-022c78a8-80b9-433a-a287-112f28886422` |
| 39 | `GET /v1/accounts/me` | 200 | 12 | `qa-533dd142-9f66-4bce-bb07-c45d8b97d828` |
| 40 | `GET /v1/accounts/me` | 200 | 14 | `qa-690593ce-29df-4bc7-8dac-2a594cabd22c` |
| 41 | `GET /v1/accounts/me` | 200 | 13 | `qa-2b18d511-7e6a-4b6b-8c59-f6581f6e4f44` |
| 42 | `GET /v1/accounts/me` | 200 | 11 | `qa-8acee083-7be1-4b8c-9a47-77dcb4bb9053` |
| 43 | `GET /v1/accounts/me` | 200 | 8 | `qa-84818ee8-2303-48af-9721-d05200b56660` |
| 44 | `GET /v1/accounts/me` | 200 | 8 | `qa-744bebd4-0327-4301-981c-dcc0923743ed` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-6ffb6c2e-7579-4791-baa1-f29e3b16943e` |
| 46 | `GET /v1/accounts/me` | 200 | 9 | `qa-d226749d-b5be-489f-b34a-efdefd703525` |
| 47 | `GET /v1/accounts/me` | 200 | 5 | `qa-2c0e4e2c-e255-4782-be17-e181fee4c2b9` |
| 48 | `GET /v1/accounts/me` | 200 | 7 | `qa-767958ff-6a97-445c-bf2c-cec59665329f` |
| 49 | `GET /v1/accounts/me` | 200 | 11 | `qa-43d434b7-3078-4489-b1a8-9cb105a3d2ef` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-51972fcd-cd55-4869-bae2-8150be9fbff9` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-6c554f3b-7369-4127-8034-75c9cffd1793` |
| 52 | `GET /v1/accounts/me` | 200 | 7 | `qa-755b9997-3fcb-47a4-89d2-6cd625523b15` |
| 53 | `GET /v1/accounts/me` | 200 | 6 | `qa-4144dba9-e304-42e2-8fcf-89e30af4652d` |
| 54 | `GET /v1/accounts/me` | 200 | 7 | `qa-c105298a-cf42-4bae-88bd-15e26480d133` |
| 55 | `GET /v1/accounts/me` | 200 | 11 | `qa-22daf8c2-0ff6-4cbe-83fc-bd1bb9c5ccba` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-70be490d-b158-46f3-b5d1-8b73739673de` |
| 57 | `GET /v1/accounts/me` | 200 | 7 | `qa-566a726c-7079-4049-a559-5ed9afafbff7` |
| 58 | `GET /v1/accounts/me` | 200 | 10 | `qa-d7f07e2d-e3f6-4042-a7bf-dbebc613f6d0` |
| 59 | `GET /v1/accounts/me` | 200 | 5 | `qa-106e5008-5588-4e62-baa6-105b9f6f9a0c` |
| 60 | `GET /v1/accounts/me` | 200 | 5 | `qa-f2a06a14-bd08-4207-a7e8-42d4d8e269c1` |
| 61 | `GET /v1/accounts/me` | 200 | 6 | `qa-f67a57ff-8928-4793-bb4e-4d7274557fa5` |
| 62 | `GET /v1/accounts/me` | 200 | 6 | `qa-96bf70e7-a9dd-460c-b0e8-5c15bbd90abf` |
| 63 | `GET /v1/accounts/me` | 429 | 5 | `qa-14da3f93-2eba-4c26-9715-62105bebc6b3` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-324cefe3-2bbb-4c67-850e-738a0784a2db` |
| 65 | `GET /v1/accounts/me` | 429 | 5 | `qa-d282e854-8204-4897-bf8b-93da05d30de7` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-76cbac49-13b5-42c1-bf4d-131ea9856c02` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-b6d2a1ce-e0e6-4027-8df4-19ac2ee3adf0` |
| 68 | `GET /v1/accounts/me` | 429 | 6 | `qa-e7cd6687-9705-44f9-a2cf-8d6ed1d37957` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-a6da37e7-0a65-435f-8078-db0d4f407aba` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-ea6d6ffd-7e33-43a5-869d-5ab561526a05` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-a7aa66bd-22fd-4b53-bada-9503f7585b8c` |
| 72 | `GET /v1/accounts/me` | 429 | 5 | `qa-63d68219-0b82-41e9-9e5d-0a3193fc1b64` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-e500d59a-8c6e-4aee-ad7f-741ed1fceb04` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-0793e54a-40a8-4a10-93f8-2cd3787726ac` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-83b8185c-6fd7-491e-8830-1790f654aae5` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-7b685491-7a7a-4ba1-83d1-23256e2c5a46` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-619a6d87-e76d-4850-915d-46ce00aad5e1` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-345d8abf-e9c6-44a9-931d-49a92aeb1f3e` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-57911a49-ac4c-4526-b883-0d8b4adc2bd4` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-a80a381f-82fa-4e71-bb5b-e6566a225266` |
| 81 | `GET /v1/accounts/me` | 200 | 5 | `qa-a705738a-6760-49ea-93a2-067ca05fa04c` |
| 82 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-d80ffdd5-db35-4b71-b929-7abd90ac3d57` |
| 83 | `POST /v1/auth/token` | 401 | 4 | `qa-0b166ff8-abd7-4bb2-99f4-9123711816da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7aa042e2-ac4d-4a62-aa2d-3fddefcbc8c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aa042e2-ac4d-4a62-aa2d-3fddefcbc8c5
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","password":"****","region":"eu"}

--- response: 201 in 431 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-7aa042e2-ac4d-4a62-aa2d-3fddefcbc8c5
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
Location: /v1/accounts/qa-9fd85c0a458c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9a8b0146-ba74-4698-929e-bbdf70a1268c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a8b0146-ba74-4698-929e-bbdf70a1268c
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd85c0a458c","password":"****"}

--- response: 200 in 54 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a8b0146-ba74-4698-929e-bbdf70a1268c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6560559b-9d54-44b9-a64f-1c89f08bdd43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6560559b-9d54-44b9-a64f-1c89f08bdd43
Content-Type: application/json

--- response: 200 in 69 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-6560559b-9d54-44b9-a64f-1c89f08bdd43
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d021cae-0964-41df-accf-2d1b34c2f50f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d021cae-0964-41df-accf-2d1b34c2f50f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d021cae-0964-41df-accf-2d1b34c2f50f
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d3b9503-2a96-42cf-996f-574f47b1b122

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d3b9503-2a96-42cf-996f-574f47b1b122
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d3b9503-2a96-42cf-996f-574f47b1b122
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1ec4ee3-8f20-4b4b-a1c2-dc1aafa4b1c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1ec4ee3-8f20-4b4b-a1c2-dc1aafa4b1c4
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1ec4ee3-8f20-4b4b-a1c2-dc1aafa4b1c4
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d0da792-c202-4480-a476-6c51094fc24f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d0da792-c202-4480-a476-6c51094fc24f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d0da792-c202-4480-a476-6c51094fc24f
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-75312f11-a725-4144-80ea-1c9973f32c70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75312f11-a725-4144-80ea-1c9973f32c70
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-75312f11-a725-4144-80ea-1c9973f32c70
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-f9b6a5cd-913f-41a9-a815-cf452138b54f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9b6a5cd-913f-41a9-a815-cf452138b54f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9b6a5cd-913f-41a9-a815-cf452138b54f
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-ee5513dc-b94d-4601-a4ac-e5b5ab4acd1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee5513dc-b94d-4601-a4ac-e5b5ab4acd1d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee5513dc-b94d-4601-a4ac-e5b5ab4acd1d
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-a59f2fac-3a37-4b7f-850a-c07642c42d18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a59f2fac-3a37-4b7f-850a-c07642c42d18
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-a59f2fac-3a37-4b7f-850a-c07642c42d18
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1dc61c7-85c4-4e61-b5c3-3d596f95cfdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1dc61c7-85c4-4e61-b5c3-3d596f95cfdf
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1dc61c7-85c4-4e61-b5c3-3d596f95cfdf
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-f8a48189-d456-49e3-8fc4-c371b35b97d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8a48189-d456-49e3-8fc4-c371b35b97d2
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8a48189-d456-49e3-8fc4-c371b35b97d2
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-4af80479-6051-4a21-84c6-15fcf8b608be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4af80479-6051-4a21-84c6-15fcf8b608be
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-4af80479-6051-4a21-84c6-15fcf8b608be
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ead4346-f4cf-494c-8103-e37c81968810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ead4346-f4cf-494c-8103-e37c81968810
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ead4346-f4cf-494c-8103-e37c81968810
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-e045ff3d-49da-46bc-9272-598c62415443

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e045ff3d-49da-46bc-9272-598c62415443
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e045ff3d-49da-46bc-9272-598c62415443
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-c3fd9280-b2e8-470f-976c-5999943f31f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3fd9280-b2e8-470f-976c-5999943f31f3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3fd9280-b2e8-470f-976c-5999943f31f3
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d73f5ef-1f95-4675-bff7-49a5b302976f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d73f5ef-1f95-4675-bff7-49a5b302976f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d73f5ef-1f95-4675-bff7-49a5b302976f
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-e0fe17a7-a95d-45ff-8b26-b309d6495997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0fe17a7-a95d-45ff-8b26-b309d6495997
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0fe17a7-a95d-45ff-8b26-b309d6495997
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f50c978-d05b-47c6-bb53-02d1bca167d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f50c978-d05b-47c6-bb53-02d1bca167d4
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f50c978-d05b-47c6-bb53-02d1bca167d4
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d13fd09-5107-4f8c-b730-7ccd8ca71fe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d13fd09-5107-4f8c-b730-7ccd8ca71fe2
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d13fd09-5107-4f8c-b730-7ccd8ca71fe2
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-f512c442-4b27-4e0d-aa11-8f7cf7e7a28d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f512c442-4b27-4e0d-aa11-8f7cf7e7a28d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-f512c442-4b27-4e0d-aa11-8f7cf7e7a28d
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-15b3c1d2-8306-4db2-896f-c8db665bf353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15b3c1d2-8306-4db2-896f-c8db665bf353
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-15b3c1d2-8306-4db2-896f-c8db665bf353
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d63c85c-48ec-4bb7-964f-1c292c14ad2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d63c85c-48ec-4bb7-964f-1c292c14ad2a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d63c85c-48ec-4bb7-964f-1c292c14ad2a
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-309131ad-e0b8-4d58-ab42-545b949bc644

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-309131ad-e0b8-4d58-ab42-545b949bc644
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-309131ad-e0b8-4d58-ab42-545b949bc644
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-96af179e-3f22-4dfd-af15-c6a20fd46f65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96af179e-3f22-4dfd-af15-c6a20fd46f65
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-96af179e-3f22-4dfd-af15-c6a20fd46f65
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9f1140d-b442-4ca6-ae82-e2ea78d94e76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9f1140d-b442-4ca6-ae82-e2ea78d94e76
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9f1140d-b442-4ca6-ae82-e2ea78d94e76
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-5cd22ed2-0598-4e00-b4e0-4de83ef10b9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cd22ed2-0598-4e00-b4e0-4de83ef10b9a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cd22ed2-0598-4e00-b4e0-4de83ef10b9a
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-b5f53ae4-c64b-406f-b4d9-699cebbe292f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5f53ae4-c64b-406f-b4d9-699cebbe292f
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5f53ae4-c64b-406f-b4d9-699cebbe292f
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-2928bbb3-00d8-42a3-8f8d-88f0357cbba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2928bbb3-00d8-42a3-8f8d-88f0357cbba1
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-2928bbb3-00d8-42a3-8f8d-88f0357cbba1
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-90cd2458-86c9-4561-9759-4881cf245a89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90cd2458-86c9-4561-9759-4881cf245a89
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-90cd2458-86c9-4561-9759-4881cf245a89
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-e3fca79e-7e89-4909-bee6-ac538295bef4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3fca79e-7e89-4909-bee6-ac538295bef4
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3fca79e-7e89-4909-bee6-ac538295bef4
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-8bfa3995-f7d4-42e5-8d86-8c221d25e492

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bfa3995-f7d4-42e5-8d86-8c221d25e492
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bfa3995-f7d4-42e5-8d86-8c221d25e492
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd416803-ef8d-4abc-ae58-7e4500571c54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd416803-ef8d-4abc-ae58-7e4500571c54
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd416803-ef8d-4abc-ae58-7e4500571c54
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-6674c90a-8c60-4b00-981b-8a9d80dc6a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6674c90a-8c60-4b00-981b-8a9d80dc6a20
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-6674c90a-8c60-4b00-981b-8a9d80dc6a20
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-453f2da2-9b4f-4288-86d2-c12509f8e113

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-453f2da2-9b4f-4288-86d2-c12509f8e113
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-453f2da2-9b4f-4288-86d2-c12509f8e113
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-f7c276e9-3592-4c3e-8ec5-615e69ffcf7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7c276e9-3592-4c3e-8ec5-615e69ffcf7e
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7c276e9-3592-4c3e-8ec5-615e69ffcf7e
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-022c78a8-80b9-433a-a287-112f28886422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-022c78a8-80b9-433a-a287-112f28886422
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-022c78a8-80b9-433a-a287-112f28886422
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-533dd142-9f66-4bce-bb07-c45d8b97d828

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-533dd142-9f66-4bce-bb07-c45d8b97d828
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-533dd142-9f66-4bce-bb07-c45d8b97d828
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-690593ce-29df-4bc7-8dac-2a594cabd22c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-690593ce-29df-4bc7-8dac-2a594cabd22c
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-690593ce-29df-4bc7-8dac-2a594cabd22c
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-2b18d511-7e6a-4b6b-8c59-f6581f6e4f44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b18d511-7e6a-4b6b-8c59-f6581f6e4f44
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b18d511-7e6a-4b6b-8c59-f6581f6e4f44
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-8acee083-7be1-4b8c-9a47-77dcb4bb9053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8acee083-7be1-4b8c-9a47-77dcb4bb9053
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8acee083-7be1-4b8c-9a47-77dcb4bb9053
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-84818ee8-2303-48af-9721-d05200b56660

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84818ee8-2303-48af-9721-d05200b56660
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-84818ee8-2303-48af-9721-d05200b56660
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-744bebd4-0327-4301-981c-dcc0923743ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-744bebd4-0327-4301-981c-dcc0923743ed
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-744bebd4-0327-4301-981c-dcc0923743ed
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-6ffb6c2e-7579-4791-baa1-f29e3b16943e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ffb6c2e-7579-4791-baa1-f29e3b16943e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ffb6c2e-7579-4791-baa1-f29e3b16943e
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-d226749d-b5be-489f-b34a-efdefd703525

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d226749d-b5be-489f-b34a-efdefd703525
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d226749d-b5be-489f-b34a-efdefd703525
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c0e4e2c-e255-4782-be17-e181fee4c2b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c0e4e2c-e255-4782-be17-e181fee4c2b9
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c0e4e2c-e255-4782-be17-e181fee4c2b9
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-767958ff-6a97-445c-bf2c-cec59665329f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-767958ff-6a97-445c-bf2c-cec59665329f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-767958ff-6a97-445c-bf2c-cec59665329f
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-43d434b7-3078-4489-b1a8-9cb105a3d2ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43d434b7-3078-4489-b1a8-9cb105a3d2ef
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-43d434b7-3078-4489-b1a8-9cb105a3d2ef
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-51972fcd-cd55-4869-bae2-8150be9fbff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51972fcd-cd55-4869-bae2-8150be9fbff9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-51972fcd-cd55-4869-bae2-8150be9fbff9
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c554f3b-7369-4127-8034-75c9cffd1793

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c554f3b-7369-4127-8034-75c9cffd1793
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c554f3b-7369-4127-8034-75c9cffd1793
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-755b9997-3fcb-47a4-89d2-6cd625523b15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-755b9997-3fcb-47a4-89d2-6cd625523b15
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-755b9997-3fcb-47a4-89d2-6cd625523b15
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-4144dba9-e304-42e2-8fcf-89e30af4652d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4144dba9-e304-42e2-8fcf-89e30af4652d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-4144dba9-e304-42e2-8fcf-89e30af4652d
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-c105298a-cf42-4bae-88bd-15e26480d133

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c105298a-cf42-4bae-88bd-15e26480d133
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-c105298a-cf42-4bae-88bd-15e26480d133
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-22daf8c2-0ff6-4cbe-83fc-bd1bb9c5ccba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22daf8c2-0ff6-4cbe-83fc-bd1bb9c5ccba
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-22daf8c2-0ff6-4cbe-83fc-bd1bb9c5ccba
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-70be490d-b158-46f3-b5d1-8b73739673de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70be490d-b158-46f3-b5d1-8b73739673de
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-70be490d-b158-46f3-b5d1-8b73739673de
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-566a726c-7079-4049-a559-5ed9afafbff7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-566a726c-7079-4049-a559-5ed9afafbff7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-566a726c-7079-4049-a559-5ed9afafbff7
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7f07e2d-e3f6-4042-a7bf-dbebc613f6d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7f07e2d-e3f6-4042-a7bf-dbebc613f6d0
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7f07e2d-e3f6-4042-a7bf-dbebc613f6d0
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-106e5008-5588-4e62-baa6-105b9f6f9a0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-106e5008-5588-4e62-baa6-105b9f6f9a0c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-106e5008-5588-4e62-baa6-105b9f6f9a0c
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-f2a06a14-bd08-4207-a7e8-42d4d8e269c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2a06a14-bd08-4207-a7e8-42d4d8e269c1
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2a06a14-bd08-4207-a7e8-42d4d8e269c1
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-f67a57ff-8928-4793-bb4e-4d7274557fa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f67a57ff-8928-4793-bb4e-4d7274557fa5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-f67a57ff-8928-4793-bb4e-4d7274557fa5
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-96bf70e7-a9dd-460c-b0e8-5c15bbd90abf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96bf70e7-a9dd-460c-b0e8-5c15bbd90abf
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-96bf70e7-a9dd-460c-b0e8-5c15bbd90abf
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-14da3f93-2eba-4c26-9715-62105bebc6b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14da3f93-2eba-4c26-9715-62105bebc6b3
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14da3f93-2eba-4c26-9715-62105bebc6b3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-14da3f93-2eba-4c26-9715-62105bebc6b3"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-324cefe3-2bbb-4c67-850e-738a0784a2db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-324cefe3-2bbb-4c67-850e-738a0784a2db
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-324cefe3-2bbb-4c67-850e-738a0784a2db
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-324cefe3-2bbb-4c67-850e-738a0784a2db"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-d282e854-8204-4897-bf8b-93da05d30de7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d282e854-8204-4897-bf8b-93da05d30de7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d282e854-8204-4897-bf8b-93da05d30de7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d282e854-8204-4897-bf8b-93da05d30de7"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-76cbac49-13b5-42c1-bf4d-131ea9856c02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76cbac49-13b5-42c1-bf4d-131ea9856c02
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76cbac49-13b5-42c1-bf4d-131ea9856c02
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-76cbac49-13b5-42c1-bf4d-131ea9856c02"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6d2a1ce-e0e6-4027-8df4-19ac2ee3adf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6d2a1ce-e0e6-4027-8df4-19ac2ee3adf0
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6d2a1ce-e0e6-4027-8df4-19ac2ee3adf0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b6d2a1ce-e0e6-4027-8df4-19ac2ee3adf0"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7cd6687-9705-44f9-a2cf-8d6ed1d37957

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7cd6687-9705-44f9-a2cf-8d6ed1d37957
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7cd6687-9705-44f9-a2cf-8d6ed1d37957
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e7cd6687-9705-44f9-a2cf-8d6ed1d37957"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-a6da37e7-0a65-435f-8078-db0d4f407aba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6da37e7-0a65-435f-8078-db0d4f407aba
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6da37e7-0a65-435f-8078-db0d4f407aba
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a6da37e7-0a65-435f-8078-db0d4f407aba"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea6d6ffd-7e33-43a5-869d-5ab561526a05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea6d6ffd-7e33-43a5-869d-5ab561526a05
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea6d6ffd-7e33-43a5-869d-5ab561526a05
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ea6d6ffd-7e33-43a5-869d-5ab561526a05"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7aa66bd-22fd-4b53-bada-9503f7585b8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7aa66bd-22fd-4b53-bada-9503f7585b8c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7aa66bd-22fd-4b53-bada-9503f7585b8c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a7aa66bd-22fd-4b53-bada-9503f7585b8c"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-63d68219-0b82-41e9-9e5d-0a3193fc1b64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63d68219-0b82-41e9-9e5d-0a3193fc1b64
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63d68219-0b82-41e9-9e5d-0a3193fc1b64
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-63d68219-0b82-41e9-9e5d-0a3193fc1b64"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-e500d59a-8c6e-4aee-ad7f-741ed1fceb04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e500d59a-8c6e-4aee-ad7f-741ed1fceb04
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e500d59a-8c6e-4aee-ad7f-741ed1fceb04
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e500d59a-8c6e-4aee-ad7f-741ed1fceb04"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-0793e54a-40a8-4a10-93f8-2cd3787726ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0793e54a-40a8-4a10-93f8-2cd3787726ac
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0793e54a-40a8-4a10-93f8-2cd3787726ac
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0793e54a-40a8-4a10-93f8-2cd3787726ac"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-83b8185c-6fd7-491e-8830-1790f654aae5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83b8185c-6fd7-491e-8830-1790f654aae5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83b8185c-6fd7-491e-8830-1790f654aae5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-83b8185c-6fd7-491e-8830-1790f654aae5"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-7b685491-7a7a-4ba1-83d1-23256e2c5a46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b685491-7a7a-4ba1-83d1-23256e2c5a46
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b685491-7a7a-4ba1-83d1-23256e2c5a46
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7b685491-7a7a-4ba1-83d1-23256e2c5a46"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-619a6d87-e76d-4850-915d-46ce00aad5e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-619a6d87-e76d-4850-915d-46ce00aad5e1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-619a6d87-e76d-4850-915d-46ce00aad5e1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-619a6d87-e76d-4850-915d-46ce00aad5e1"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-345d8abf-e9c6-44a9-931d-49a92aeb1f3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-345d8abf-e9c6-44a9-931d-49a92aeb1f3e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-345d8abf-e9c6-44a9-931d-49a92aeb1f3e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-345d8abf-e9c6-44a9-931d-49a92aeb1f3e"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-57911a49-ac4c-4526-b883-0d8b4adc2bd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57911a49-ac4c-4526-b883-0d8b4adc2bd4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-57911a49-ac4c-4526-b883-0d8b4adc2bd4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-57911a49-ac4c-4526-b883-0d8b4adc2bd4"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-a80a381f-82fa-4e71-bb5b-e6566a225266

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a80a381f-82fa-4e71-bb5b-e6566a225266
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a80a381f-82fa-4e71-bb5b-e6566a225266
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a80a381f-82fa-4e71-bb5b-e6566a225266"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-a705738a-6760-49ea-93a2-067ca05fa04c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a705738a-6760-49ea-93a2-067ca05fa04c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-a705738a-6760-49ea-93a2-067ca05fa04c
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

{"id":"acc_9abd2ad1-877c-4c79-af2c-9a8a32257e56","handle":"qa-9fd85c0a458c","displayName":"QA 9fd85c0a458c","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.820156676Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d80ffdd5-db35-4b71-b929-7abd90ac3d57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d80ffdd5-db35-4b71-b929-7abd90ac3d57
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d80ffdd5-db35-4b71-b929-7abd90ac3d57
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
correlation: qa-0b166ff8-abd7-4bb2-99f4-9123711816da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b166ff8-abd7-4bb2-99f4-9123711816da
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd85c0a458c","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b166ff8-abd7-4bb2-99f4-9123711816da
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b166ff8-abd7-4bb2-99f4-9123711816da"}
```
