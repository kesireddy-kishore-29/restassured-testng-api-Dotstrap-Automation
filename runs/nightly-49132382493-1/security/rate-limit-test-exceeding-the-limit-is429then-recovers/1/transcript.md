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
| 1 | `POST /v1/accounts` | 201 | 347 | `qa-e10f5382-dcb9-46c3-80d8-978bd4fc0235` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-dc3b729c-45b9-48c2-be64-ba35ef55b5cd` |
| 3 | `GET /v1/accounts/me` | 200 | 70 | `qa-0a1c5059-bec0-4b4d-a769-1a73fd0337d8` |
| 4 | `GET /v1/accounts/me` | 200 | 17 | `qa-7c2a6d21-d8b2-4c39-bc03-edb907a3e676` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-1b3d8450-d827-4e1c-91ea-1f49af35b4e9` |
| 6 | `GET /v1/accounts/me` | 200 | 19 | `qa-30cec357-69b9-42b4-8382-757139a194bd` |
| 7 | `GET /v1/accounts/me` | 200 | 21 | `qa-2c125048-55f8-4cdd-8a9e-53bd1de1f2e3` |
| 8 | `GET /v1/accounts/me` | 200 | 9 | `qa-896aefb0-f0b0-46a6-be13-373d803aa046` |
| 9 | `GET /v1/accounts/me` | 200 | 10 | `qa-303ae2d3-1e4e-492b-a26b-78dc7402481c` |
| 10 | `GET /v1/accounts/me` | 200 | 5 | `qa-cc062534-c035-4d8f-8005-34a5477b2010` |
| 11 | `GET /v1/accounts/me` | 200 | 7 | `qa-ccfdce75-d169-4670-9b10-79dbf614c8d2` |
| 12 | `GET /v1/accounts/me` | 200 | 5 | `qa-474b3469-b467-4133-b678-c5ef58c28184` |
| 13 | `GET /v1/accounts/me` | 200 | 5 | `qa-1694edc6-a262-4317-9bd1-5c71962fad87` |
| 14 | `GET /v1/accounts/me` | 200 | 5 | `qa-8522661b-d27e-47d0-a7de-b51e128217c6` |
| 15 | `GET /v1/accounts/me` | 200 | 7 | `qa-2cd39ae7-5f4c-4631-ab99-0b5dbd827995` |
| 16 | `GET /v1/accounts/me` | 200 | 7 | `qa-0897c226-84d0-4cbb-9cb0-dc5d95e48d6e` |
| 17 | `GET /v1/accounts/me` | 200 | 7 | `qa-24d7c710-818c-4c4e-92a4-1659b8b9c5d2` |
| 18 | `GET /v1/accounts/me` | 200 | 4 | `qa-894214a0-37b0-473b-b40e-c23beb8509ca` |
| 19 | `GET /v1/accounts/me` | 200 | 6 | `qa-3e5dc259-4b60-4186-94d9-dbc5b33051ca` |
| 20 | `GET /v1/accounts/me` | 200 | 6 | `qa-750ede71-a69d-4dd7-8d51-0e07f74f8167` |
| 21 | `GET /v1/accounts/me` | 200 | 5 | `qa-f0227fa7-82e9-434b-acd1-7877bc46113e` |
| 22 | `GET /v1/accounts/me` | 200 | 6 | `qa-dd4b6ad9-7d24-487b-83f9-a7755e5ee075` |
| 23 | `GET /v1/accounts/me` | 200 | 5 | `qa-60432b21-a4e2-40d2-896f-7de37f21aef5` |
| 24 | `GET /v1/accounts/me` | 200 | 5 | `qa-b958825b-2713-49f2-b1a0-c6578bb698eb` |
| 25 | `GET /v1/accounts/me` | 200 | 18 | `qa-491b97dc-bf1f-4053-9978-a580645c8bf7` |
| 26 | `GET /v1/accounts/me` | 200 | 9 | `qa-8972e7e4-2840-45c3-8dd4-2858f740a81a` |
| 27 | `GET /v1/accounts/me` | 200 | 8 | `qa-63bf24da-8d55-4e25-8649-6419e53ee940` |
| 28 | `GET /v1/accounts/me` | 200 | 4 | `qa-2cce6cca-5f2e-48ba-a8b0-abdcf7abcc26` |
| 29 | `GET /v1/accounts/me` | 200 | 5 | `qa-29f1ab22-3d54-4969-9161-e0b8990a04df` |
| 30 | `GET /v1/accounts/me` | 200 | 7 | `qa-99e90d5b-ca84-44fc-9379-10595e34ea06` |
| 31 | `GET /v1/accounts/me` | 200 | 5 | `qa-d0c28bf7-8e30-42cf-ad29-be563121dc7c` |
| 32 | `GET /v1/accounts/me` | 200 | 5 | `qa-73fe83a0-2176-4c3f-ac2a-d1e03b4b7bc0` |
| 33 | `GET /v1/accounts/me` | 200 | 6 | `qa-3a8430e5-0e88-43ef-b45d-e80934abc9a8` |
| 34 | `GET /v1/accounts/me` | 200 | 14 | `qa-44c073b4-eaf8-47c7-af8e-8634fc1a805e` |
| 35 | `GET /v1/accounts/me` | 200 | 11 | `qa-ec0f6c8f-8258-4377-8774-b0875f0bb9c4` |
| 36 | `GET /v1/accounts/me` | 200 | 7 | `qa-11f82eed-be84-4252-a2c6-7e44eb0040a9` |
| 37 | `GET /v1/accounts/me` | 200 | 10 | `qa-7ed82103-79ae-4d7e-b014-c6f7bc83de3e` |
| 38 | `GET /v1/accounts/me` | 200 | 8 | `qa-68b0138b-5e73-4279-809b-196f3497ec0e` |
| 39 | `GET /v1/accounts/me` | 200 | 8 | `qa-354c1113-e455-497c-af6d-2bf64b9c0027` |
| 40 | `GET /v1/accounts/me` | 200 | 6 | `qa-5daf6cd1-c67b-4b29-bf00-73fc5d584d20` |
| 41 | `GET /v1/accounts/me` | 200 | 8 | `qa-b109e9ca-eab2-4d55-b022-8484cb18d817` |
| 42 | `GET /v1/accounts/me` | 200 | 8 | `qa-c7f77aad-1498-46fc-9fcc-b343c5d3a73a` |
| 43 | `GET /v1/accounts/me` | 200 | 5 | `qa-09e5827e-5662-443a-99dd-964f000e0a16` |
| 44 | `GET /v1/accounts/me` | 200 | 3 | `qa-e4c037da-9db4-4f92-8c4a-f2551364b3ca` |
| 45 | `GET /v1/accounts/me` | 200 | 4 | `qa-d386ca28-2650-4e45-a1b7-615f0795de5c` |
| 46 | `GET /v1/accounts/me` | 200 | 4 | `qa-066815d0-dc66-487c-a833-2863a4ff0c9f` |
| 47 | `GET /v1/accounts/me` | 200 | 4 | `qa-790eff55-2da4-413c-b68a-a688576cfdd3` |
| 48 | `GET /v1/accounts/me` | 200 | 4 | `qa-e976b313-8ec9-4201-8629-fd67dca001de` |
| 49 | `GET /v1/accounts/me` | 200 | 5 | `qa-dd1653d4-c8e4-4851-983a-053303d22595` |
| 50 | `GET /v1/accounts/me` | 200 | 6 | `qa-7ab069e0-631f-46cd-aff6-ce7cfa0c05fa` |
| 51 | `GET /v1/accounts/me` | 200 | 5 | `qa-2e61e93c-fc11-46b9-9962-0c910cf1c2f4` |
| 52 | `GET /v1/accounts/me` | 200 | 4 | `qa-3c34be1c-2f7a-4a06-b669-3611a12ae304` |
| 53 | `GET /v1/accounts/me` | 200 | 4 | `qa-ceeb2fc8-dcba-42a3-bc98-a854946cc567` |
| 54 | `GET /v1/accounts/me` | 200 | 4 | `qa-87aed43c-8b86-4559-beb3-90f24a0cb7d9` |
| 55 | `GET /v1/accounts/me` | 200 | 3 | `qa-8a5cb726-21ac-486e-acfe-aba72140e685` |
| 56 | `GET /v1/accounts/me` | 200 | 3 | `qa-7e421ccb-3c76-43b6-9cff-8b47f1e25558` |
| 57 | `GET /v1/accounts/me` | 200 | 4 | `qa-43e5d9f2-28ef-432a-a0a6-e144ecc3f814` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-d6aa1259-7f60-455a-a3a0-b9a12c1adea0` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-3238ce8a-aa07-4e98-81fb-105e2898df6f` |
| 60 | `GET /v1/accounts/me` | 200 | 3 | `qa-4ea463ee-9cc0-4fee-8fca-1bbc11f82a20` |
| 61 | `GET /v1/accounts/me` | 200 | 3 | `qa-6e7f3240-e77b-4d25-9fdd-95a93986ad40` |
| 62 | `GET /v1/accounts/me` | 200 | 4 | `qa-83c6a715-b995-4b99-97e4-59fdc8bef5ac` |
| 63 | `GET /v1/accounts/me` | 429 | 4 | `qa-275fda79-9853-4a77-9e93-c13fdc088e45` |
| 64 | `GET /v1/accounts/me` | 429 | 7 | `qa-ec374505-c069-4b0c-a61f-8e0a1e3d5826` |
| 65 | `GET /v1/accounts/me` | 429 | 4 | `qa-a3a5335f-4752-4ce1-9f54-53dccae4fa7b` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-c05a8a05-bd22-431d-b191-9a3d8d7bb6ce` |
| 67 | `GET /v1/accounts/me` | 429 | 3 | `qa-4db886ca-669e-4d42-829f-3104df4a906d` |
| 68 | `GET /v1/accounts/me` | 429 | 3 | `qa-682dd7a0-24cf-4394-897c-2a3e3ed19f24` |
| 69 | `GET /v1/accounts/me` | 429 | 3 | `qa-0545b076-0f88-4457-9389-804097f3bbd4` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-3824774e-c1f7-4f39-8840-b1a2baf9122a` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-ba6c98cb-a952-4693-b9ee-67019b0b36a5` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-441af91b-c2b1-4364-874c-e936b7484bac` |
| 73 | `GET /v1/accounts/me` | 429 | 3 | `qa-03607227-9616-4335-bc6c-a339a3344fc9` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-acb0461d-e825-4118-b559-0599db29ba7f` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-865d1e8a-1ee6-4b17-b35b-1326ff0f78f9` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-909bd3c8-b5c3-4b2a-935a-8a706ae230de` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-797b0d75-066b-4648-80e2-3d7734f1ec78` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-b4637cfd-c94e-4482-ba2d-7830128e831f` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-56599ec9-95ec-439b-9be5-4628b45d9798` |
| 80 | `GET /v1/accounts/me` | 429 | 3 | `qa-c1b76654-2838-4bfa-a9e3-e99cf1e66f8b` |
| 81 | `GET /v1/accounts/me` | 200 | 3 | `qa-7526ada6-7f7a-464f-92fc-529037fe80cb` |
| 82 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-22f8e53b-83d7-49be-95cd-1857e1fea89c` |
| 83 | `POST /v1/auth/token` | 401 | 2 | `qa-ea256219-a589-4d5d-8b34-ea4935d268a4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e10f5382-dcb9-46c3-80d8-978bd4fc0235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e10f5382-dcb9-46c3-80d8-978bd4fc0235
Content-Type: application/json

--- request body ---
{"handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","password":"****","region":"eu"}

--- response: 201 in 347 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e10f5382-dcb9-46c3-80d8-978bd4fc0235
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
Location: /v1/accounts/qa-94d5ae06d98e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dc3b729c-45b9-48c2-be64-ba35ef55b5cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc3b729c-45b9-48c2-be64-ba35ef55b5cd
Content-Type: application/json

--- request body ---
{"handle":"qa-94d5ae06d98e","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc3b729c-45b9-48c2-be64-ba35ef55b5cd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a1c5059-bec0-4b4d-a769-1a73fd0337d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a1c5059-bec0-4b4d-a769-1a73fd0337d8
Content-Type: application/json

--- response: 200 in 70 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a1c5059-bec0-4b4d-a769-1a73fd0337d8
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c2a6d21-d8b2-4c39-bc03-edb907a3e676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c2a6d21-d8b2-4c39-bc03-edb907a3e676
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c2a6d21-d8b2-4c39-bc03-edb907a3e676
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-1b3d8450-d827-4e1c-91ea-1f49af35b4e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b3d8450-d827-4e1c-91ea-1f49af35b4e9
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b3d8450-d827-4e1c-91ea-1f49af35b4e9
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-30cec357-69b9-42b4-8382-757139a194bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30cec357-69b9-42b4-8382-757139a194bd
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-30cec357-69b9-42b4-8382-757139a194bd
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c125048-55f8-4cdd-8a9e-53bd1de1f2e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c125048-55f8-4cdd-8a9e-53bd1de1f2e3
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c125048-55f8-4cdd-8a9e-53bd1de1f2e3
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-896aefb0-f0b0-46a6-be13-373d803aa046

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-896aefb0-f0b0-46a6-be13-373d803aa046
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-896aefb0-f0b0-46a6-be13-373d803aa046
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-303ae2d3-1e4e-492b-a26b-78dc7402481c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-303ae2d3-1e4e-492b-a26b-78dc7402481c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-303ae2d3-1e4e-492b-a26b-78dc7402481c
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc062534-c035-4d8f-8005-34a5477b2010

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc062534-c035-4d8f-8005-34a5477b2010
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc062534-c035-4d8f-8005-34a5477b2010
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-ccfdce75-d169-4670-9b10-79dbf614c8d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccfdce75-d169-4670-9b10-79dbf614c8d2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccfdce75-d169-4670-9b10-79dbf614c8d2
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-474b3469-b467-4133-b678-c5ef58c28184

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-474b3469-b467-4133-b678-c5ef58c28184
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-474b3469-b467-4133-b678-c5ef58c28184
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-1694edc6-a262-4317-9bd1-5c71962fad87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1694edc6-a262-4317-9bd1-5c71962fad87
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1694edc6-a262-4317-9bd1-5c71962fad87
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-8522661b-d27e-47d0-a7de-b51e128217c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8522661b-d27e-47d0-a7de-b51e128217c6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-8522661b-d27e-47d0-a7de-b51e128217c6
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-2cd39ae7-5f4c-4631-ab99-0b5dbd827995

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cd39ae7-5f4c-4631-ab99-0b5dbd827995
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cd39ae7-5f4c-4631-ab99-0b5dbd827995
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-0897c226-84d0-4cbb-9cb0-dc5d95e48d6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0897c226-84d0-4cbb-9cb0-dc5d95e48d6e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0897c226-84d0-4cbb-9cb0-dc5d95e48d6e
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-24d7c710-818c-4c4e-92a4-1659b8b9c5d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24d7c710-818c-4c4e-92a4-1659b8b9c5d2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-24d7c710-818c-4c4e-92a4-1659b8b9c5d2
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-894214a0-37b0-473b-b40e-c23beb8509ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-894214a0-37b0-473b-b40e-c23beb8509ca
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-894214a0-37b0-473b-b40e-c23beb8509ca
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-3e5dc259-4b60-4186-94d9-dbc5b33051ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e5dc259-4b60-4186-94d9-dbc5b33051ca
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e5dc259-4b60-4186-94d9-dbc5b33051ca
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-750ede71-a69d-4dd7-8d51-0e07f74f8167

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-750ede71-a69d-4dd7-8d51-0e07f74f8167
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-750ede71-a69d-4dd7-8d51-0e07f74f8167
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0227fa7-82e9-434b-acd1-7877bc46113e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0227fa7-82e9-434b-acd1-7877bc46113e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0227fa7-82e9-434b-acd1-7877bc46113e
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd4b6ad9-7d24-487b-83f9-a7755e5ee075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd4b6ad9-7d24-487b-83f9-a7755e5ee075
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd4b6ad9-7d24-487b-83f9-a7755e5ee075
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-60432b21-a4e2-40d2-896f-7de37f21aef5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60432b21-a4e2-40d2-896f-7de37f21aef5
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-60432b21-a4e2-40d2-896f-7de37f21aef5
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-b958825b-2713-49f2-b1a0-c6578bb698eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b958825b-2713-49f2-b1a0-c6578bb698eb
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-b958825b-2713-49f2-b1a0-c6578bb698eb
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-491b97dc-bf1f-4053-9978-a580645c8bf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-491b97dc-bf1f-4053-9978-a580645c8bf7
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-491b97dc-bf1f-4053-9978-a580645c8bf7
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-8972e7e4-2840-45c3-8dd4-2858f740a81a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8972e7e4-2840-45c3-8dd4-2858f740a81a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-8972e7e4-2840-45c3-8dd4-2858f740a81a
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-63bf24da-8d55-4e25-8649-6419e53ee940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63bf24da-8d55-4e25-8649-6419e53ee940
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-63bf24da-8d55-4e25-8649-6419e53ee940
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-2cce6cca-5f2e-48ba-a8b0-abdcf7abcc26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cce6cca-5f2e-48ba-a8b0-abdcf7abcc26
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cce6cca-5f2e-48ba-a8b0-abdcf7abcc26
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-29f1ab22-3d54-4969-9161-e0b8990a04df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29f1ab22-3d54-4969-9161-e0b8990a04df
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-29f1ab22-3d54-4969-9161-e0b8990a04df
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-99e90d5b-ca84-44fc-9379-10595e34ea06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99e90d5b-ca84-44fc-9379-10595e34ea06
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-99e90d5b-ca84-44fc-9379-10595e34ea06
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0c28bf7-8e30-42cf-ad29-be563121dc7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0c28bf7-8e30-42cf-ad29-be563121dc7c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0c28bf7-8e30-42cf-ad29-be563121dc7c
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-73fe83a0-2176-4c3f-ac2a-d1e03b4b7bc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73fe83a0-2176-4c3f-ac2a-d1e03b4b7bc0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-73fe83a0-2176-4c3f-ac2a-d1e03b4b7bc0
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a8430e5-0e88-43ef-b45d-e80934abc9a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a8430e5-0e88-43ef-b45d-e80934abc9a8
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a8430e5-0e88-43ef-b45d-e80934abc9a8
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-44c073b4-eaf8-47c7-af8e-8634fc1a805e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44c073b4-eaf8-47c7-af8e-8634fc1a805e
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-44c073b4-eaf8-47c7-af8e-8634fc1a805e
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec0f6c8f-8258-4377-8774-b0875f0bb9c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec0f6c8f-8258-4377-8774-b0875f0bb9c4
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec0f6c8f-8258-4377-8774-b0875f0bb9c4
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-11f82eed-be84-4252-a2c6-7e44eb0040a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11f82eed-be84-4252-a2c6-7e44eb0040a9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-11f82eed-be84-4252-a2c6-7e44eb0040a9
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-7ed82103-79ae-4d7e-b014-c6f7bc83de3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ed82103-79ae-4d7e-b014-c6f7bc83de3e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ed82103-79ae-4d7e-b014-c6f7bc83de3e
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-68b0138b-5e73-4279-809b-196f3497ec0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68b0138b-5e73-4279-809b-196f3497ec0e
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-68b0138b-5e73-4279-809b-196f3497ec0e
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-354c1113-e455-497c-af6d-2bf64b9c0027

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-354c1113-e455-497c-af6d-2bf64b9c0027
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-354c1113-e455-497c-af6d-2bf64b9c0027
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-5daf6cd1-c67b-4b29-bf00-73fc5d584d20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5daf6cd1-c67b-4b29-bf00-73fc5d584d20
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-5daf6cd1-c67b-4b29-bf00-73fc5d584d20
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-b109e9ca-eab2-4d55-b022-8484cb18d817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b109e9ca-eab2-4d55-b022-8484cb18d817
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b109e9ca-eab2-4d55-b022-8484cb18d817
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-c7f77aad-1498-46fc-9fcc-b343c5d3a73a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7f77aad-1498-46fc-9fcc-b343c5d3a73a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7f77aad-1498-46fc-9fcc-b343c5d3a73a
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-09e5827e-5662-443a-99dd-964f000e0a16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09e5827e-5662-443a-99dd-964f000e0a16
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-09e5827e-5662-443a-99dd-964f000e0a16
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4c037da-9db4-4f92-8c4a-f2551364b3ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4c037da-9db4-4f92-8c4a-f2551364b3ca
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4c037da-9db4-4f92-8c4a-f2551364b3ca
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-d386ca28-2650-4e45-a1b7-615f0795de5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d386ca28-2650-4e45-a1b7-615f0795de5c
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d386ca28-2650-4e45-a1b7-615f0795de5c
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-066815d0-dc66-487c-a833-2863a4ff0c9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-066815d0-dc66-487c-a833-2863a4ff0c9f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-066815d0-dc66-487c-a833-2863a4ff0c9f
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-790eff55-2da4-413c-b68a-a688576cfdd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-790eff55-2da4-413c-b68a-a688576cfdd3
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-790eff55-2da4-413c-b68a-a688576cfdd3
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-e976b313-8ec9-4201-8629-fd67dca001de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e976b313-8ec9-4201-8629-fd67dca001de
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e976b313-8ec9-4201-8629-fd67dca001de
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd1653d4-c8e4-4851-983a-053303d22595

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd1653d4-c8e4-4851-983a-053303d22595
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd1653d4-c8e4-4851-983a-053303d22595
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-7ab069e0-631f-46cd-aff6-ce7cfa0c05fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ab069e0-631f-46cd-aff6-ce7cfa0c05fa
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ab069e0-631f-46cd-aff6-ce7cfa0c05fa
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e61e93c-fc11-46b9-9962-0c910cf1c2f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e61e93c-fc11-46b9-9962-0c910cf1c2f4
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e61e93c-fc11-46b9-9962-0c910cf1c2f4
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c34be1c-2f7a-4a06-b669-3611a12ae304

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c34be1c-2f7a-4a06-b669-3611a12ae304
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c34be1c-2f7a-4a06-b669-3611a12ae304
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-ceeb2fc8-dcba-42a3-bc98-a854946cc567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceeb2fc8-dcba-42a3-bc98-a854946cc567
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ceeb2fc8-dcba-42a3-bc98-a854946cc567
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-87aed43c-8b86-4559-beb3-90f24a0cb7d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87aed43c-8b86-4559-beb3-90f24a0cb7d9
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-87aed43c-8b86-4559-beb3-90f24a0cb7d9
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a5cb726-21ac-486e-acfe-aba72140e685

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a5cb726-21ac-486e-acfe-aba72140e685
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a5cb726-21ac-486e-acfe-aba72140e685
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e421ccb-3c76-43b6-9cff-8b47f1e25558

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e421ccb-3c76-43b6-9cff-8b47f1e25558
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e421ccb-3c76-43b6-9cff-8b47f1e25558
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-43e5d9f2-28ef-432a-a0a6-e144ecc3f814

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43e5d9f2-28ef-432a-a0a6-e144ecc3f814
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-43e5d9f2-28ef-432a-a0a6-e144ecc3f814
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6aa1259-7f60-455a-a3a0-b9a12c1adea0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6aa1259-7f60-455a-a3a0-b9a12c1adea0
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6aa1259-7f60-455a-a3a0-b9a12c1adea0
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-3238ce8a-aa07-4e98-81fb-105e2898df6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3238ce8a-aa07-4e98-81fb-105e2898df6f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-3238ce8a-aa07-4e98-81fb-105e2898df6f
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-4ea463ee-9cc0-4fee-8fca-1bbc11f82a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ea463ee-9cc0-4fee-8fca-1bbc11f82a20
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ea463ee-9cc0-4fee-8fca-1bbc11f82a20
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e7f3240-e77b-4d25-9fdd-95a93986ad40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e7f3240-e77b-4d25-9fdd-95a93986ad40
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e7f3240-e77b-4d25-9fdd-95a93986ad40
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-83c6a715-b995-4b99-97e4-59fdc8bef5ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83c6a715-b995-4b99-97e4-59fdc8bef5ac
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-83c6a715-b995-4b99-97e4-59fdc8bef5ac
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-275fda79-9853-4a77-9e93-c13fdc088e45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-275fda79-9853-4a77-9e93-c13fdc088e45
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-275fda79-9853-4a77-9e93-c13fdc088e45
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-275fda79-9853-4a77-9e93-c13fdc088e45"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec374505-c069-4b0c-a61f-8e0a1e3d5826

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec374505-c069-4b0c-a61f-8e0a1e3d5826
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec374505-c069-4b0c-a61f-8e0a1e3d5826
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ec374505-c069-4b0c-a61f-8e0a1e3d5826"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-a3a5335f-4752-4ce1-9f54-53dccae4fa7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3a5335f-4752-4ce1-9f54-53dccae4fa7b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3a5335f-4752-4ce1-9f54-53dccae4fa7b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a3a5335f-4752-4ce1-9f54-53dccae4fa7b"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-c05a8a05-bd22-431d-b191-9a3d8d7bb6ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c05a8a05-bd22-431d-b191-9a3d8d7bb6ce
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c05a8a05-bd22-431d-b191-9a3d8d7bb6ce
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c05a8a05-bd22-431d-b191-9a3d8d7bb6ce"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-4db886ca-669e-4d42-829f-3104df4a906d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4db886ca-669e-4d42-829f-3104df4a906d
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4db886ca-669e-4d42-829f-3104df4a906d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4db886ca-669e-4d42-829f-3104df4a906d"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-682dd7a0-24cf-4394-897c-2a3e3ed19f24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-682dd7a0-24cf-4394-897c-2a3e3ed19f24
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-682dd7a0-24cf-4394-897c-2a3e3ed19f24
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-682dd7a0-24cf-4394-897c-2a3e3ed19f24"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-0545b076-0f88-4457-9389-804097f3bbd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0545b076-0f88-4457-9389-804097f3bbd4
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0545b076-0f88-4457-9389-804097f3bbd4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0545b076-0f88-4457-9389-804097f3bbd4"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-3824774e-c1f7-4f39-8840-b1a2baf9122a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3824774e-c1f7-4f39-8840-b1a2baf9122a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3824774e-c1f7-4f39-8840-b1a2baf9122a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3824774e-c1f7-4f39-8840-b1a2baf9122a"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba6c98cb-a952-4693-b9ee-67019b0b36a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba6c98cb-a952-4693-b9ee-67019b0b36a5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba6c98cb-a952-4693-b9ee-67019b0b36a5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ba6c98cb-a952-4693-b9ee-67019b0b36a5"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-441af91b-c2b1-4364-874c-e936b7484bac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-441af91b-c2b1-4364-874c-e936b7484bac
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-441af91b-c2b1-4364-874c-e936b7484bac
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-441af91b-c2b1-4364-874c-e936b7484bac"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-03607227-9616-4335-bc6c-a339a3344fc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03607227-9616-4335-bc6c-a339a3344fc9
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03607227-9616-4335-bc6c-a339a3344fc9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-03607227-9616-4335-bc6c-a339a3344fc9"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-acb0461d-e825-4118-b559-0599db29ba7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acb0461d-e825-4118-b559-0599db29ba7f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-acb0461d-e825-4118-b559-0599db29ba7f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-acb0461d-e825-4118-b559-0599db29ba7f"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-865d1e8a-1ee6-4b17-b35b-1326ff0f78f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-865d1e8a-1ee6-4b17-b35b-1326ff0f78f9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-865d1e8a-1ee6-4b17-b35b-1326ff0f78f9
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-865d1e8a-1ee6-4b17-b35b-1326ff0f78f9"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-909bd3c8-b5c3-4b2a-935a-8a706ae230de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-909bd3c8-b5c3-4b2a-935a-8a706ae230de
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-909bd3c8-b5c3-4b2a-935a-8a706ae230de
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-909bd3c8-b5c3-4b2a-935a-8a706ae230de"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-797b0d75-066b-4648-80e2-3d7734f1ec78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-797b0d75-066b-4648-80e2-3d7734f1ec78
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-797b0d75-066b-4648-80e2-3d7734f1ec78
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-797b0d75-066b-4648-80e2-3d7734f1ec78"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4637cfd-c94e-4482-ba2d-7830128e831f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4637cfd-c94e-4482-ba2d-7830128e831f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4637cfd-c94e-4482-ba2d-7830128e831f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b4637cfd-c94e-4482-ba2d-7830128e831f"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-56599ec9-95ec-439b-9be5-4628b45d9798

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56599ec9-95ec-439b-9be5-4628b45d9798
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56599ec9-95ec-439b-9be5-4628b45d9798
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-56599ec9-95ec-439b-9be5-4628b45d9798"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1b76654-2838-4bfa-a9e3-e99cf1e66f8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1b76654-2838-4bfa-a9e3-e99cf1e66f8b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1b76654-2838-4bfa-a9e3-e99cf1e66f8b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c1b76654-2838-4bfa-a9e3-e99cf1e66f8b"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-7526ada6-7f7a-464f-92fc-529037fe80cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7526ada6-7f7a-464f-92fc-529037fe80cb
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-7526ada6-7f7a-464f-92fc-529037fe80cb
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

{"id":"acc_5eed0862-c46a-4dbb-a10e-15d80098cb60","handle":"qa-94d5ae06d98e","displayName":"QA 94d5ae06d98e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.057475174Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22f8e53b-83d7-49be-95cd-1857e1fea89c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22f8e53b-83d7-49be-95cd-1857e1fea89c
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22f8e53b-83d7-49be-95cd-1857e1fea89c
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
correlation: qa-ea256219-a589-4d5d-8b34-ea4935d268a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea256219-a589-4d5d-8b34-ea4935d268a4
Content-Type: application/json

--- request body ---
{"handle":"qa-94d5ae06d98e","password":"****"}

--- response: 401 in 2 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea256219-a589-4d5d-8b34-ea4935d268a4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ea256219-a589-4d5d-8b34-ea4935d268a4"}
```
