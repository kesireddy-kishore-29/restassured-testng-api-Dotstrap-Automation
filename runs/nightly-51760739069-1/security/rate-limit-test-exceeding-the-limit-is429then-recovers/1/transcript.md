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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-429657e1-d637-405f-b24d-c43af75035fc` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-324ef5af-11e9-43bf-9ee5-38966a39d2f9` |
| 3 | `GET /v1/accounts/me` | 200 | 14 | `qa-dca22cc1-7b45-49df-ab5a-57405a07cdb1` |
| 4 | `GET /v1/accounts/me` | 200 | 17 | `qa-388cd196-aa52-45c1-9150-868dca5533f1` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-5e77c04c-4a65-42d6-a1fd-f78a4e62014a` |
| 6 | `GET /v1/accounts/me` | 200 | 11 | `qa-eb5dc0bc-6213-4255-a394-a50ab1f5a7ea` |
| 7 | `GET /v1/accounts/me` | 200 | 9 | `qa-430c757c-1b20-41af-afb8-6222f40b7de6` |
| 8 | `GET /v1/accounts/me` | 200 | 14 | `qa-0e641c23-a7b0-4144-9050-6379f90b43ac` |
| 9 | `GET /v1/accounts/me` | 200 | 9 | `qa-8c016708-d040-40be-a0fd-e70067bd9480` |
| 10 | `GET /v1/accounts/me` | 200 | 9 | `qa-272dc007-51ba-44b1-9b65-0c4dd87cf659` |
| 11 | `GET /v1/accounts/me` | 200 | 11 | `qa-08f316bd-843d-468f-9835-f7315044b923` |
| 12 | `GET /v1/accounts/me` | 200 | 12 | `qa-3fd3da59-8f87-4193-b34e-fb2da0ba0757` |
| 13 | `GET /v1/accounts/me` | 200 | 9 | `qa-aca708cf-3df6-4435-9327-5556fc5dd703` |
| 14 | `GET /v1/accounts/me` | 200 | 9 | `qa-88ee59fd-b15b-4e4d-b6dc-74f627ff6756` |
| 15 | `GET /v1/accounts/me` | 200 | 9 | `qa-9be418ee-2236-4a56-9779-68a07091a9d0` |
| 16 | `GET /v1/accounts/me` | 200 | 8 | `qa-61dea6b2-bbeb-4291-8aac-12c9f0b8ea75` |
| 17 | `GET /v1/accounts/me` | 200 | 7 | `qa-77e22e0c-61b0-4ef9-9c2a-ced0c0ec3f68` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-2f498fb9-ab96-459a-8d61-e05c03062d2a` |
| 19 | `GET /v1/accounts/me` | 200 | 8 | `qa-16a60e14-117a-4e5f-9a2d-a59399733233` |
| 20 | `GET /v1/accounts/me` | 200 | 8 | `qa-284542ea-3f47-4a2d-a80e-a788bda89251` |
| 21 | `GET /v1/accounts/me` | 200 | 8 | `qa-16b9c3ee-ab52-4522-a5ee-8da97e17ae5a` |
| 22 | `GET /v1/accounts/me` | 200 | 7 | `qa-caae712b-d10e-4b6d-9ca9-583a4a54d7bd` |
| 23 | `GET /v1/accounts/me` | 200 | 7 | `qa-c0924c17-43c6-467a-8669-6e93e54bd27e` |
| 24 | `GET /v1/accounts/me` | 200 | 10 | `qa-a12c1262-00a7-465b-ab6a-2a90a99bc98b` |
| 25 | `GET /v1/accounts/me` | 200 | 5 | `qa-0dad438b-e02c-4e35-88c6-d2622f7f0e40` |
| 26 | `GET /v1/accounts/me` | 200 | 8 | `qa-080f5b61-a4d5-4d75-afa1-b4c6036b6124` |
| 27 | `GET /v1/accounts/me` | 200 | 6 | `qa-53e7a137-446b-4a15-8575-6e3209037908` |
| 28 | `GET /v1/accounts/me` | 200 | 5 | `qa-ef61b81c-10ac-459c-afb3-9808ab96aa53` |
| 29 | `GET /v1/accounts/me` | 200 | 10 | `qa-51153af8-bee6-4d4a-8a0d-2ec2935842c0` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-aacf67a7-96ee-47fa-ad32-0fc33d6cabc6` |
| 31 | `GET /v1/accounts/me` | 200 | 14 | `qa-f2a2c0e9-8447-4a63-8fbc-8086960d9a97` |
| 32 | `GET /v1/accounts/me` | 200 | 12 | `qa-584034bb-f800-409e-9977-86b32d66adbb` |
| 33 | `GET /v1/accounts/me` | 200 | 6 | `qa-4cc72f10-5911-465b-b728-c467ff8bd6ea` |
| 34 | `GET /v1/accounts/me` | 200 | 5 | `qa-20b472a2-83d8-4ad8-a49d-b2307c1a7b3a` |
| 35 | `GET /v1/accounts/me` | 200 | 7 | `qa-95af0bc1-b856-4295-a5cc-010aeef3f5c0` |
| 36 | `GET /v1/accounts/me` | 200 | 13 | `qa-36022f5c-4dee-4065-b24d-5d14c6676a05` |
| 37 | `GET /v1/accounts/me` | 200 | 12 | `qa-f3cb0d9e-88aa-4f2f-ba1e-48000d437db9` |
| 38 | `GET /v1/accounts/me` | 200 | 7 | `qa-6e27d4ed-f3ae-4d65-a44d-8ed08fba31ec` |
| 39 | `GET /v1/accounts/me` | 200 | 10 | `qa-80b00bc0-b02f-4ba7-901c-4a72e45ad178` |
| 40 | `GET /v1/accounts/me` | 200 | 8 | `qa-6e64d52b-403e-4c6a-a3d2-300bb604811b` |
| 41 | `GET /v1/accounts/me` | 200 | 7 | `qa-cfa42244-8ee8-4795-8084-d226963d4b62` |
| 42 | `GET /v1/accounts/me` | 200 | 5 | `qa-426d7112-ebe0-4be9-b0e5-0fd908d2cea0` |
| 43 | `GET /v1/accounts/me` | 200 | 6 | `qa-9cf26700-a074-4b27-ab99-522e3423b895` |
| 44 | `GET /v1/accounts/me` | 200 | 4 | `qa-d4095cc5-cbed-4972-99b2-25cc77f065e8` |
| 45 | `GET /v1/accounts/me` | 200 | 4 | `qa-59804596-d804-4834-87ab-3b33056363f9` |
| 46 | `GET /v1/accounts/me` | 200 | 4 | `qa-2273a623-167a-45f5-b019-02c215810274` |
| 47 | `GET /v1/accounts/me` | 200 | 4 | `qa-23fcb896-f704-4cbc-9c41-47de9588268b` |
| 48 | `GET /v1/accounts/me` | 200 | 4 | `qa-b1454a26-e6f4-4f3a-b767-f70e517b62ef` |
| 49 | `GET /v1/accounts/me` | 200 | 4 | `qa-18c05476-96ae-4405-92fe-f7c17f2a893f` |
| 50 | `GET /v1/accounts/me` | 200 | 4 | `qa-348803f3-ccfa-419c-9469-c2208de5e1ba` |
| 51 | `GET /v1/accounts/me` | 200 | 5 | `qa-6c4f0190-2bf0-48a7-91f7-910d1882496a` |
| 52 | `GET /v1/accounts/me` | 200 | 5 | `qa-a1c1afb7-b4f2-481e-923d-7afb88aaa3e5` |
| 53 | `GET /v1/accounts/me` | 200 | 5 | `qa-75c3b42e-5622-4e74-bdc1-100502fbbe00` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-b60c6145-a614-4cd8-ae29-4385dc5c7ea1` |
| 55 | `GET /v1/accounts/me` | 200 | 9 | `qa-57ea1172-bbdd-4a14-a8d0-9c0f27095856` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-53a6485c-dfbd-47aa-a5ad-707b37cd9713` |
| 57 | `GET /v1/accounts/me` | 200 | 6 | `qa-1ef39ca4-1da7-4a14-8dc2-94aa6dc2c179` |
| 58 | `GET /v1/accounts/me` | 200 | 6 | `qa-7c20f15b-798c-4664-8a26-4a744674ce67` |
| 59 | `GET /v1/accounts/me` | 200 | 10 | `qa-7fa0eea8-8a58-4ff4-91c6-0f2cf5f75595` |
| 60 | `GET /v1/accounts/me` | 200 | 4 | `qa-2144ad0d-f6cb-4e65-8c79-de47691bb1e7` |
| 61 | `GET /v1/accounts/me` | 200 | 9 | `qa-9c265d2f-ca25-42e6-bf92-690c4d83f3e4` |
| 62 | `GET /v1/accounts/me` | 200 | 6 | `qa-c0cd71bb-57bf-4fb2-bd8c-4bd54ee3d574` |
| 63 | `GET /v1/accounts/me` | 429 | 13 | `qa-5405ccb1-7d00-455a-9375-8f1c6329622d` |
| 64 | `GET /v1/accounts/me` | 429 | 6 | `qa-85df7113-1c3d-4b37-b276-99738ed32f0c` |
| 65 | `GET /v1/accounts/me` | 429 | 8 | `qa-476ca33c-e4d0-400c-a219-2428fb8d5edb` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-902905f0-4c9b-4d7e-beab-539f927dbf88` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-c528de1b-ebdf-41c1-9c57-51d3d33ad21d` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-20bdafd7-3699-4b68-970d-daabc3f4938a` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-0f7cbb65-66ee-4231-9461-be259aa71bdc` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-c9ac1ce3-430b-41dd-8c84-2d97f8cd262d` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-d8737ba1-d5fb-4900-af9f-2fe2cba4bcbb` |
| 72 | `GET /v1/accounts/me` | 429 | 5 | `qa-744a2fbb-a5d1-4d6e-8203-ed59cfdea0f0` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-192899b0-ee90-48c3-819f-6c897a77e6f5` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-e13d9980-d59c-4378-b08e-e3aef790fa8b` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-1085826e-f1ab-4cf6-8ea9-5b84a0e60f48` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-7d1c2a6c-28b2-4048-8756-3e521f267a2c` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-04f7abe3-a664-47f8-9fde-b001c4208de1` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-a84ca8ce-c248-4740-8f90-dbde0a0544ba` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-b8e50105-e6a1-4ed2-8d1e-8459ca965b8b` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-e173bd7d-05b6-497b-ba81-15f61205ec83` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-ffa64278-351a-46a2-8389-5635e4e84ef5` |
| 82 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-65e18677-d82a-46d5-a267-f1c0d179fbe1` |
| 83 | `POST /v1/auth/token` | 401 | 6 | `qa-47eaaef8-475a-4630-9a9a-737bc9a0f88a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-429657e1-d637-405f-b24d-c43af75035fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-429657e1-d637-405f-b24d-c43af75035fc
Content-Type: application/json

--- request body ---
{"handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-429657e1-d637-405f-b24d-c43af75035fc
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
Location: /v1/accounts/qa-edf697aab62c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-324ef5af-11e9-43bf-9ee5-38966a39d2f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-324ef5af-11e9-43bf-9ee5-38966a39d2f9
Content-Type: application/json

--- request body ---
{"handle":"qa-edf697aab62c","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-324ef5af-11e9-43bf-9ee5-38966a39d2f9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-dca22cc1-7b45-49df-ab5a-57405a07cdb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dca22cc1-7b45-49df-ab5a-57405a07cdb1
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-dca22cc1-7b45-49df-ab5a-57405a07cdb1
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-388cd196-aa52-45c1-9150-868dca5533f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-388cd196-aa52-45c1-9150-868dca5533f1
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-388cd196-aa52-45c1-9150-868dca5533f1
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-5e77c04c-4a65-42d6-a1fd-f78a4e62014a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e77c04c-4a65-42d6-a1fd-f78a4e62014a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e77c04c-4a65-42d6-a1fd-f78a4e62014a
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-eb5dc0bc-6213-4255-a394-a50ab1f5a7ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb5dc0bc-6213-4255-a394-a50ab1f5a7ea
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb5dc0bc-6213-4255-a394-a50ab1f5a7ea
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-430c757c-1b20-41af-afb8-6222f40b7de6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-430c757c-1b20-41af-afb8-6222f40b7de6
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-430c757c-1b20-41af-afb8-6222f40b7de6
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e641c23-a7b0-4144-9050-6379f90b43ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e641c23-a7b0-4144-9050-6379f90b43ac
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e641c23-a7b0-4144-9050-6379f90b43ac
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-8c016708-d040-40be-a0fd-e70067bd9480

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c016708-d040-40be-a0fd-e70067bd9480
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c016708-d040-40be-a0fd-e70067bd9480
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-272dc007-51ba-44b1-9b65-0c4dd87cf659

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272dc007-51ba-44b1-9b65-0c4dd87cf659
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-272dc007-51ba-44b1-9b65-0c4dd87cf659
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-08f316bd-843d-468f-9835-f7315044b923

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08f316bd-843d-468f-9835-f7315044b923
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-08f316bd-843d-468f-9835-f7315044b923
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-3fd3da59-8f87-4193-b34e-fb2da0ba0757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fd3da59-8f87-4193-b34e-fb2da0ba0757
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fd3da59-8f87-4193-b34e-fb2da0ba0757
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-aca708cf-3df6-4435-9327-5556fc5dd703

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aca708cf-3df6-4435-9327-5556fc5dd703
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-aca708cf-3df6-4435-9327-5556fc5dd703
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-88ee59fd-b15b-4e4d-b6dc-74f627ff6756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88ee59fd-b15b-4e4d-b6dc-74f627ff6756
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-88ee59fd-b15b-4e4d-b6dc-74f627ff6756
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-9be418ee-2236-4a56-9779-68a07091a9d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be418ee-2236-4a56-9779-68a07091a9d0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9be418ee-2236-4a56-9779-68a07091a9d0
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-61dea6b2-bbeb-4291-8aac-12c9f0b8ea75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61dea6b2-bbeb-4291-8aac-12c9f0b8ea75
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-61dea6b2-bbeb-4291-8aac-12c9f0b8ea75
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-77e22e0c-61b0-4ef9-9c2a-ced0c0ec3f68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77e22e0c-61b0-4ef9-9c2a-ced0c0ec3f68
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-77e22e0c-61b0-4ef9-9c2a-ced0c0ec3f68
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f498fb9-ab96-459a-8d61-e05c03062d2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f498fb9-ab96-459a-8d61-e05c03062d2a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f498fb9-ab96-459a-8d61-e05c03062d2a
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-16a60e14-117a-4e5f-9a2d-a59399733233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16a60e14-117a-4e5f-9a2d-a59399733233
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-16a60e14-117a-4e5f-9a2d-a59399733233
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-284542ea-3f47-4a2d-a80e-a788bda89251

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-284542ea-3f47-4a2d-a80e-a788bda89251
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-284542ea-3f47-4a2d-a80e-a788bda89251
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-16b9c3ee-ab52-4522-a5ee-8da97e17ae5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16b9c3ee-ab52-4522-a5ee-8da97e17ae5a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-16b9c3ee-ab52-4522-a5ee-8da97e17ae5a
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-caae712b-d10e-4b6d-9ca9-583a4a54d7bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caae712b-d10e-4b6d-9ca9-583a4a54d7bd
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-caae712b-d10e-4b6d-9ca9-583a4a54d7bd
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-c0924c17-43c6-467a-8669-6e93e54bd27e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0924c17-43c6-467a-8669-6e93e54bd27e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0924c17-43c6-467a-8669-6e93e54bd27e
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-a12c1262-00a7-465b-ab6a-2a90a99bc98b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a12c1262-00a7-465b-ab6a-2a90a99bc98b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a12c1262-00a7-465b-ab6a-2a90a99bc98b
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-0dad438b-e02c-4e35-88c6-d2622f7f0e40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dad438b-e02c-4e35-88c6-d2622f7f0e40
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dad438b-e02c-4e35-88c6-d2622f7f0e40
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-080f5b61-a4d5-4d75-afa1-b4c6036b6124

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-080f5b61-a4d5-4d75-afa1-b4c6036b6124
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-080f5b61-a4d5-4d75-afa1-b4c6036b6124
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-53e7a137-446b-4a15-8575-6e3209037908

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53e7a137-446b-4a15-8575-6e3209037908
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-53e7a137-446b-4a15-8575-6e3209037908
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef61b81c-10ac-459c-afb3-9808ab96aa53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef61b81c-10ac-459c-afb3-9808ab96aa53
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef61b81c-10ac-459c-afb3-9808ab96aa53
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-51153af8-bee6-4d4a-8a0d-2ec2935842c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51153af8-bee6-4d4a-8a0d-2ec2935842c0
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-51153af8-bee6-4d4a-8a0d-2ec2935842c0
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-aacf67a7-96ee-47fa-ad32-0fc33d6cabc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aacf67a7-96ee-47fa-ad32-0fc33d6cabc6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-aacf67a7-96ee-47fa-ad32-0fc33d6cabc6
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-f2a2c0e9-8447-4a63-8fbc-8086960d9a97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2a2c0e9-8447-4a63-8fbc-8086960d9a97
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2a2c0e9-8447-4a63-8fbc-8086960d9a97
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-584034bb-f800-409e-9977-86b32d66adbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584034bb-f800-409e-9977-86b32d66adbb
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-584034bb-f800-409e-9977-86b32d66adbb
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-4cc72f10-5911-465b-b728-c467ff8bd6ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cc72f10-5911-465b-b728-c467ff8bd6ea
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cc72f10-5911-465b-b728-c467ff8bd6ea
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-20b472a2-83d8-4ad8-a49d-b2307c1a7b3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20b472a2-83d8-4ad8-a49d-b2307c1a7b3a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-20b472a2-83d8-4ad8-a49d-b2307c1a7b3a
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-95af0bc1-b856-4295-a5cc-010aeef3f5c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95af0bc1-b856-4295-a5cc-010aeef3f5c0
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-95af0bc1-b856-4295-a5cc-010aeef3f5c0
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-36022f5c-4dee-4065-b24d-5d14c6676a05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36022f5c-4dee-4065-b24d-5d14c6676a05
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-36022f5c-4dee-4065-b24d-5d14c6676a05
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3cb0d9e-88aa-4f2f-ba1e-48000d437db9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3cb0d9e-88aa-4f2f-ba1e-48000d437db9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3cb0d9e-88aa-4f2f-ba1e-48000d437db9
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e27d4ed-f3ae-4d65-a44d-8ed08fba31ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e27d4ed-f3ae-4d65-a44d-8ed08fba31ec
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e27d4ed-f3ae-4d65-a44d-8ed08fba31ec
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-80b00bc0-b02f-4ba7-901c-4a72e45ad178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80b00bc0-b02f-4ba7-901c-4a72e45ad178
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-80b00bc0-b02f-4ba7-901c-4a72e45ad178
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e64d52b-403e-4c6a-a3d2-300bb604811b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e64d52b-403e-4c6a-a3d2-300bb604811b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e64d52b-403e-4c6a-a3d2-300bb604811b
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-cfa42244-8ee8-4795-8084-d226963d4b62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfa42244-8ee8-4795-8084-d226963d4b62
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfa42244-8ee8-4795-8084-d226963d4b62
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-426d7112-ebe0-4be9-b0e5-0fd908d2cea0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426d7112-ebe0-4be9-b0e5-0fd908d2cea0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-426d7112-ebe0-4be9-b0e5-0fd908d2cea0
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-9cf26700-a074-4b27-ab99-522e3423b895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cf26700-a074-4b27-ab99-522e3423b895
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cf26700-a074-4b27-ab99-522e3423b895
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-d4095cc5-cbed-4972-99b2-25cc77f065e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4095cc5-cbed-4972-99b2-25cc77f065e8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4095cc5-cbed-4972-99b2-25cc77f065e8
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-59804596-d804-4834-87ab-3b33056363f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59804596-d804-4834-87ab-3b33056363f9
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-59804596-d804-4834-87ab-3b33056363f9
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-2273a623-167a-45f5-b019-02c215810274

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2273a623-167a-45f5-b019-02c215810274
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2273a623-167a-45f5-b019-02c215810274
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-23fcb896-f704-4cbc-9c41-47de9588268b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23fcb896-f704-4cbc-9c41-47de9588268b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-23fcb896-f704-4cbc-9c41-47de9588268b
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-b1454a26-e6f4-4f3a-b767-f70e517b62ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1454a26-e6f4-4f3a-b767-f70e517b62ef
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1454a26-e6f4-4f3a-b767-f70e517b62ef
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-18c05476-96ae-4405-92fe-f7c17f2a893f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18c05476-96ae-4405-92fe-f7c17f2a893f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-18c05476-96ae-4405-92fe-f7c17f2a893f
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-348803f3-ccfa-419c-9469-c2208de5e1ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-348803f3-ccfa-419c-9469-c2208de5e1ba
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-348803f3-ccfa-419c-9469-c2208de5e1ba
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c4f0190-2bf0-48a7-91f7-910d1882496a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c4f0190-2bf0-48a7-91f7-910d1882496a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c4f0190-2bf0-48a7-91f7-910d1882496a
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1c1afb7-b4f2-481e-923d-7afb88aaa3e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1c1afb7-b4f2-481e-923d-7afb88aaa3e5
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1c1afb7-b4f2-481e-923d-7afb88aaa3e5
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-75c3b42e-5622-4e74-bdc1-100502fbbe00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75c3b42e-5622-4e74-bdc1-100502fbbe00
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-75c3b42e-5622-4e74-bdc1-100502fbbe00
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-b60c6145-a614-4cd8-ae29-4385dc5c7ea1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b60c6145-a614-4cd8-ae29-4385dc5c7ea1
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b60c6145-a614-4cd8-ae29-4385dc5c7ea1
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-57ea1172-bbdd-4a14-a8d0-9c0f27095856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57ea1172-bbdd-4a14-a8d0-9c0f27095856
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-57ea1172-bbdd-4a14-a8d0-9c0f27095856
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-53a6485c-dfbd-47aa-a5ad-707b37cd9713

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53a6485c-dfbd-47aa-a5ad-707b37cd9713
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-53a6485c-dfbd-47aa-a5ad-707b37cd9713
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-1ef39ca4-1da7-4a14-8dc2-94aa6dc2c179

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ef39ca4-1da7-4a14-8dc2-94aa6dc2c179
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ef39ca4-1da7-4a14-8dc2-94aa6dc2c179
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c20f15b-798c-4664-8a26-4a744674ce67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c20f15b-798c-4664-8a26-4a744674ce67
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c20f15b-798c-4664-8a26-4a744674ce67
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-7fa0eea8-8a58-4ff4-91c6-0f2cf5f75595

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fa0eea8-8a58-4ff4-91c6-0f2cf5f75595
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fa0eea8-8a58-4ff4-91c6-0f2cf5f75595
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-2144ad0d-f6cb-4e65-8c79-de47691bb1e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2144ad0d-f6cb-4e65-8c79-de47691bb1e7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2144ad0d-f6cb-4e65-8c79-de47691bb1e7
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c265d2f-ca25-42e6-bf92-690c4d83f3e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c265d2f-ca25-42e6-bf92-690c4d83f3e4
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c265d2f-ca25-42e6-bf92-690c4d83f3e4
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-c0cd71bb-57bf-4fb2-bd8c-4bd54ee3d574

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0cd71bb-57bf-4fb2-bd8c-4bd54ee3d574
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0cd71bb-57bf-4fb2-bd8c-4bd54ee3d574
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-5405ccb1-7d00-455a-9375-8f1c6329622d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5405ccb1-7d00-455a-9375-8f1c6329622d
Content-Type: application/json

--- response: 429 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5405ccb1-7d00-455a-9375-8f1c6329622d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5405ccb1-7d00-455a-9375-8f1c6329622d"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-85df7113-1c3d-4b37-b276-99738ed32f0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85df7113-1c3d-4b37-b276-99738ed32f0c
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85df7113-1c3d-4b37-b276-99738ed32f0c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-85df7113-1c3d-4b37-b276-99738ed32f0c"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-476ca33c-e4d0-400c-a219-2428fb8d5edb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-476ca33c-e4d0-400c-a219-2428fb8d5edb
Content-Type: application/json

--- response: 429 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-476ca33c-e4d0-400c-a219-2428fb8d5edb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-476ca33c-e4d0-400c-a219-2428fb8d5edb"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-902905f0-4c9b-4d7e-beab-539f927dbf88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-902905f0-4c9b-4d7e-beab-539f927dbf88
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-902905f0-4c9b-4d7e-beab-539f927dbf88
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-902905f0-4c9b-4d7e-beab-539f927dbf88"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-c528de1b-ebdf-41c1-9c57-51d3d33ad21d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c528de1b-ebdf-41c1-9c57-51d3d33ad21d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c528de1b-ebdf-41c1-9c57-51d3d33ad21d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c528de1b-ebdf-41c1-9c57-51d3d33ad21d"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-20bdafd7-3699-4b68-970d-daabc3f4938a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20bdafd7-3699-4b68-970d-daabc3f4938a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20bdafd7-3699-4b68-970d-daabc3f4938a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-20bdafd7-3699-4b68-970d-daabc3f4938a"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f7cbb65-66ee-4231-9461-be259aa71bdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f7cbb65-66ee-4231-9461-be259aa71bdc
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f7cbb65-66ee-4231-9461-be259aa71bdc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0f7cbb65-66ee-4231-9461-be259aa71bdc"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9ac1ce3-430b-41dd-8c84-2d97f8cd262d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9ac1ce3-430b-41dd-8c84-2d97f8cd262d
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9ac1ce3-430b-41dd-8c84-2d97f8cd262d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c9ac1ce3-430b-41dd-8c84-2d97f8cd262d"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-d8737ba1-d5fb-4900-af9f-2fe2cba4bcbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8737ba1-d5fb-4900-af9f-2fe2cba4bcbb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8737ba1-d5fb-4900-af9f-2fe2cba4bcbb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d8737ba1-d5fb-4900-af9f-2fe2cba4bcbb"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-744a2fbb-a5d1-4d6e-8203-ed59cfdea0f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-744a2fbb-a5d1-4d6e-8203-ed59cfdea0f0
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-744a2fbb-a5d1-4d6e-8203-ed59cfdea0f0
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-744a2fbb-a5d1-4d6e-8203-ed59cfdea0f0"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-192899b0-ee90-48c3-819f-6c897a77e6f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-192899b0-ee90-48c3-819f-6c897a77e6f5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-192899b0-ee90-48c3-819f-6c897a77e6f5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-192899b0-ee90-48c3-819f-6c897a77e6f5"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-e13d9980-d59c-4378-b08e-e3aef790fa8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e13d9980-d59c-4378-b08e-e3aef790fa8b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e13d9980-d59c-4378-b08e-e3aef790fa8b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e13d9980-d59c-4378-b08e-e3aef790fa8b"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-1085826e-f1ab-4cf6-8ea9-5b84a0e60f48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1085826e-f1ab-4cf6-8ea9-5b84a0e60f48
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1085826e-f1ab-4cf6-8ea9-5b84a0e60f48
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1085826e-f1ab-4cf6-8ea9-5b84a0e60f48"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d1c2a6c-28b2-4048-8756-3e521f267a2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d1c2a6c-28b2-4048-8756-3e521f267a2c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d1c2a6c-28b2-4048-8756-3e521f267a2c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7d1c2a6c-28b2-4048-8756-3e521f267a2c"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-04f7abe3-a664-47f8-9fde-b001c4208de1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04f7abe3-a664-47f8-9fde-b001c4208de1
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04f7abe3-a664-47f8-9fde-b001c4208de1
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-04f7abe3-a664-47f8-9fde-b001c4208de1"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-a84ca8ce-c248-4740-8f90-dbde0a0544ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a84ca8ce-c248-4740-8f90-dbde0a0544ba
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a84ca8ce-c248-4740-8f90-dbde0a0544ba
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a84ca8ce-c248-4740-8f90-dbde0a0544ba"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-b8e50105-e6a1-4ed2-8d1e-8459ca965b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8e50105-e6a1-4ed2-8d1e-8459ca965b8b
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8e50105-e6a1-4ed2-8d1e-8459ca965b8b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b8e50105-e6a1-4ed2-8d1e-8459ca965b8b"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-e173bd7d-05b6-497b-ba81-15f61205ec83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e173bd7d-05b6-497b-ba81-15f61205ec83
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e173bd7d-05b6-497b-ba81-15f61205ec83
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e173bd7d-05b6-497b-ba81-15f61205ec83"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-ffa64278-351a-46a2-8389-5635e4e84ef5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffa64278-351a-46a2-8389-5635e4e84ef5
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffa64278-351a-46a2-8389-5635e4e84ef5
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

{"id":"acc_661c0fc0-fb9c-4104-a39f-f39d52c7517c","handle":"qa-edf697aab62c","displayName":"QA edf697aab62c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:19.143898397Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65e18677-d82a-46d5-a267-f1c0d179fbe1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65e18677-d82a-46d5-a267-f1c0d179fbe1
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65e18677-d82a-46d5-a267-f1c0d179fbe1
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
correlation: qa-47eaaef8-475a-4630-9a9a-737bc9a0f88a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47eaaef8-475a-4630-9a9a-737bc9a0f88a
Content-Type: application/json

--- request body ---
{"handle":"qa-edf697aab62c","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47eaaef8-475a-4630-9a9a-737bc9a0f88a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-47eaaef8-475a-4630-9a9a-737bc9a0f88a"}
```
