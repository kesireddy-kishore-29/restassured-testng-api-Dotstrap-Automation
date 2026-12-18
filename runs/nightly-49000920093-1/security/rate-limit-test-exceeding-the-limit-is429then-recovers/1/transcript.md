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
| 1 | `POST /v1/accounts` | 201 | 323 | `qa-b24d6564-188d-40b6-b18c-8fb30979efb1` |
| 2 | `POST /v1/auth/token` | 200 | 73 | `qa-47d63e0f-0755-4b80-84ec-3c01e74e2853` |
| 3 | `GET /v1/accounts/me` | 200 | 49 | `qa-43a9dd7e-47a2-48a5-b695-8b9a77453cd1` |
| 4 | `GET /v1/accounts/me` | 200 | 15 | `qa-0c4d203c-0716-4a9f-b3ce-b7cbf08586d5` |
| 5 | `GET /v1/accounts/me` | 200 | 12 | `qa-f651e11b-a4d7-4263-a572-90cf890bc213` |
| 6 | `GET /v1/accounts/me` | 200 | 8 | `qa-e5bb787a-138d-4134-a3ba-038bb8d4cdf0` |
| 7 | `GET /v1/accounts/me` | 200 | 14 | `qa-51c57e96-85a1-403d-bb2f-a943c74a2e71` |
| 8 | `GET /v1/accounts/me` | 200 | 12 | `qa-8cbe0add-1d19-48e2-9b38-43ec461c68d4` |
| 9 | `GET /v1/accounts/me` | 200 | 14 | `qa-0a13e9e2-4c29-4949-8cfc-6be285eaaab1` |
| 10 | `GET /v1/accounts/me` | 200 | 10 | `qa-c8203e8d-1641-4c77-9a16-3efed7ac2cfa` |
| 11 | `GET /v1/accounts/me` | 200 | 12 | `qa-88dea483-5191-4909-9a75-7c8aa6cf63e6` |
| 12 | `GET /v1/accounts/me` | 200 | 9 | `qa-5d0144d2-6d04-4a89-bb12-b5a03abfdad5` |
| 13 | `GET /v1/accounts/me` | 200 | 17 | `qa-4e17dbfd-fe45-4c96-a49f-89a038baca43` |
| 14 | `GET /v1/accounts/me` | 200 | 9 | `qa-2fe63913-8690-4753-84e1-a9d44a182f92` |
| 15 | `GET /v1/accounts/me` | 200 | 6 | `qa-4f6acba6-dc8b-4621-b402-170ae3120436` |
| 16 | `GET /v1/accounts/me` | 200 | 6 | `qa-3c17b806-80e0-4dee-80c7-65425c90bd05` |
| 17 | `GET /v1/accounts/me` | 200 | 9 | `qa-360c562a-71ac-449d-a68e-c99ddafec1c4` |
| 18 | `GET /v1/accounts/me` | 200 | 12 | `qa-0b5cf8e3-9172-4a74-8070-f1225a6da6e9` |
| 19 | `GET /v1/accounts/me` | 200 | 8 | `qa-7d08e9cb-70b7-42a5-922e-d8da208df998` |
| 20 | `GET /v1/accounts/me` | 200 | 9 | `qa-b6e70747-ed1c-4aa2-99eb-486db7445fbc` |
| 21 | `GET /v1/accounts/me` | 200 | 12 | `qa-aa1fbbfa-f9c3-4e58-9d51-00fdbcf6c22e` |
| 22 | `GET /v1/accounts/me` | 200 | 9 | `qa-a7784b59-3d9a-4b57-8973-0d86d32c169e` |
| 23 | `GET /v1/accounts/me` | 200 | 10 | `qa-09abe46e-8f09-4765-b7a2-a1d848228d66` |
| 24 | `GET /v1/accounts/me` | 200 | 7 | `qa-895ebb1b-d3fa-482a-bceb-1ea20a62f603` |
| 25 | `GET /v1/accounts/me` | 200 | 6 | `qa-241de8cd-7f3d-41ad-a0bb-5241e4187f75` |
| 26 | `GET /v1/accounts/me` | 200 | 6 | `qa-b6e0a188-f690-430f-a34a-17b2ad6bc177` |
| 27 | `GET /v1/accounts/me` | 200 | 5 | `qa-69eac214-a70f-422f-9e6b-0988af535706` |
| 28 | `GET /v1/accounts/me` | 200 | 5 | `qa-0a4def6a-6e5e-45c7-be52-1f694527ca30` |
| 29 | `GET /v1/accounts/me` | 200 | 5 | `qa-fd02d47a-d27b-49af-ab63-00ae550bf926` |
| 30 | `GET /v1/accounts/me` | 200 | 7 | `qa-61fbe492-66e0-408e-af87-860024c54371` |
| 31 | `GET /v1/accounts/me` | 200 | 6 | `qa-f40688c1-2aca-4e9c-b620-b619c63c2f6c` |
| 32 | `GET /v1/accounts/me` | 200 | 9 | `qa-9e354a22-0cf6-4f50-8440-699a96187813` |
| 33 | `GET /v1/accounts/me` | 200 | 4 | `qa-7a26411d-1acf-4aea-a83f-6009822b8d70` |
| 34 | `GET /v1/accounts/me` | 200 | 6 | `qa-9d1e90ae-c9d3-4d44-9113-244637a25f7a` |
| 35 | `GET /v1/accounts/me` | 200 | 6 | `qa-c6191be6-56da-4da2-9144-2fa83c1d0779` |
| 36 | `GET /v1/accounts/me` | 200 | 5 | `qa-cc98deb8-5967-47c1-bbd4-ba79983e1857` |
| 37 | `GET /v1/accounts/me` | 200 | 7 | `qa-23a6ed90-76c6-4e89-afc2-f04179f718b5` |
| 38 | `GET /v1/accounts/me` | 200 | 4 | `qa-5a65e503-0b1f-4b85-8d90-aafb902cedc6` |
| 39 | `GET /v1/accounts/me` | 200 | 5 | `qa-a8d8d038-4c4a-4218-9f3f-2825fae6843e` |
| 40 | `GET /v1/accounts/me` | 200 | 4 | `qa-90b5922d-77c5-4728-aca8-d24602e50c73` |
| 41 | `GET /v1/accounts/me` | 200 | 3 | `qa-177b20f7-3e66-4b9f-aea7-c443730cb559` |
| 42 | `GET /v1/accounts/me` | 200 | 4 | `qa-4b5cc53f-caa3-4844-a603-9342d542ea09` |
| 43 | `GET /v1/accounts/me` | 200 | 3 | `qa-ea154f51-8b6c-4b91-8957-8b4278bac916` |
| 44 | `GET /v1/accounts/me` | 200 | 3 | `qa-52262c4f-24d6-43ef-a8ad-1ca1e15c0e98` |
| 45 | `GET /v1/accounts/me` | 200 | 3 | `qa-0098d19d-2614-44a0-9d0a-c9f41eb01d81` |
| 46 | `GET /v1/accounts/me` | 200 | 3 | `qa-f5a0adb0-147d-4f30-8916-bb410a3fb57a` |
| 47 | `GET /v1/accounts/me` | 200 | 7 | `qa-ab30b702-2e75-4502-8c3e-4ce60d577015` |
| 48 | `GET /v1/accounts/me` | 200 | 4 | `qa-188c3fe4-f61e-4d90-8aa9-9df4ca2786ff` |
| 49 | `GET /v1/accounts/me` | 200 | 5 | `qa-7a7853cf-4057-4f17-a17e-749f2cc016c1` |
| 50 | `GET /v1/accounts/me` | 200 | 5 | `qa-dbed7f3b-be5c-4e39-89bf-030e6664fc34` |
| 51 | `GET /v1/accounts/me` | 200 | 3 | `qa-22fdad0f-1130-4896-830d-e16d59b90e31` |
| 52 | `GET /v1/accounts/me` | 200 | 3 | `qa-e7368e3f-1ed5-4d43-aac6-d31bfa14acd3` |
| 53 | `GET /v1/accounts/me` | 200 | 3 | `qa-75e9df48-c0ff-4ab1-9060-cf3fbdcfcbc7` |
| 54 | `GET /v1/accounts/me` | 200 | 4 | `qa-485f1366-342d-4d0d-9a1d-7037f9ec9bb5` |
| 55 | `GET /v1/accounts/me` | 200 | 3 | `qa-1579e678-acc4-4e7c-8f84-ef8d9da34eec` |
| 56 | `GET /v1/accounts/me` | 200 | 4 | `qa-64e6138b-fa78-4806-b451-166fef671bcd` |
| 57 | `GET /v1/accounts/me` | 200 | 3 | `qa-ae1390aa-1697-40a0-b81f-62fd066f358c` |
| 58 | `GET /v1/accounts/me` | 200 | 3 | `qa-cd2ce239-2812-4720-8b08-3c08384dae24` |
| 59 | `GET /v1/accounts/me` | 200 | 4 | `qa-f7297114-9d56-437e-b7e7-cb5f5bdf06c6` |
| 60 | `GET /v1/accounts/me` | 200 | 3 | `qa-4acb5d13-9d7d-469c-bcce-9565ae7b4a24` |
| 61 | `GET /v1/accounts/me` | 200 | 3 | `qa-680b1b5c-c8c6-4086-8241-3e997cc28f8d` |
| 62 | `GET /v1/accounts/me` | 200 | 3 | `qa-9b1501a0-f99e-4b1d-94b7-8ba24aa86848` |
| 63 | `GET /v1/accounts/me` | 429 | 3 | `qa-ba1c6519-fa1f-4366-9134-02a26d436e47` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-8a1fa712-766f-4956-99f7-57b5189b5683` |
| 65 | `GET /v1/accounts/me` | 429 | 5 | `qa-6c881ab5-f7f7-4f75-b623-2ae380638284` |
| 66 | `GET /v1/accounts/me` | 429 | 5 | `qa-95aa788f-a295-49f5-943f-ca4ba89be98e` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-cd587262-1dd8-403b-b0fe-77f08500a61f` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-db54b2d9-552c-4ca0-a3e0-b7f900277027` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-ca2a31d6-21d9-4bcf-9137-f215648f0bd5` |
| 70 | `GET /v1/accounts/me` | 429 | 5 | `qa-1fab8525-5fec-47f1-8ef3-b1a92f1f9c77` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-33a77130-f4ab-4473-b992-2b88ee97d76f` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-a69a1ae6-c60e-4232-ae74-977ebb90aff7` |
| 73 | `GET /v1/accounts/me` | 429 | 5 | `qa-59449ab3-1caf-4163-ab60-345fde01af92` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-76037134-6411-4c54-94cd-6e9540a6b92e` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-a50e75c3-00e5-4f0c-a029-e0bb70ed4237` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-70e4fd5a-5656-425c-b6e0-b3e0d23a1293` |
| 77 | `GET /v1/accounts/me` | 429 | 5 | `qa-b0dd40ec-9962-4dd4-a9e9-2369586f96e7` |
| 78 | `GET /v1/accounts/me` | 429 | 5 | `qa-c1c9094c-cb75-49f0-9e34-ea498ee7794b` |
| 79 | `GET /v1/accounts/me` | 429 | 5 | `qa-771a411c-7569-49e2-99eb-18a39db82402` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-bedeca29-7ebb-487f-93f3-e2fbf8de56a8` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-dff0187e-f3c1-4aef-8307-450af0dbf485` |
| 82 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-33d46f84-01ee-40ab-b188-5c1662cf025b` |
| 83 | `POST /v1/auth/token` | 401 | 5 | `qa-9e0793c6-9f62-4509-a30c-1326ac563af1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b24d6564-188d-40b6-b18c-8fb30979efb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b24d6564-188d-40b6-b18c-8fb30979efb1
Content-Type: application/json

--- request body ---
{"handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","password":"****","region":"eu"}

--- response: 201 in 323 ms ---
Date: Sat, 12 Dec 2026 17:00:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-b24d6564-188d-40b6-b18c-8fb30979efb1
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
Location: /v1/accounts/qa-fc934f5c0b84
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-47d63e0f-0755-4b80-84ec-3c01e74e2853

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47d63e0f-0755-4b80-84ec-3c01e74e2853
Content-Type: application/json

--- request body ---
{"handle":"qa-fc934f5c0b84","password":"****"}

--- response: 200 in 73 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-47d63e0f-0755-4b80-84ec-3c01e74e2853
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-43a9dd7e-47a2-48a5-b695-8b9a77453cd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43a9dd7e-47a2-48a5-b695-8b9a77453cd1
Content-Type: application/json

--- response: 200 in 49 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-43a9dd7e-47a2-48a5-b695-8b9a77453cd1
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c4d203c-0716-4a9f-b3ce-b7cbf08586d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c4d203c-0716-4a9f-b3ce-b7cbf08586d5
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c4d203c-0716-4a9f-b3ce-b7cbf08586d5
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f651e11b-a4d7-4263-a572-90cf890bc213

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f651e11b-a4d7-4263-a572-90cf890bc213
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-f651e11b-a4d7-4263-a572-90cf890bc213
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5bb787a-138d-4134-a3ba-038bb8d4cdf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5bb787a-138d-4134-a3ba-038bb8d4cdf0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5bb787a-138d-4134-a3ba-038bb8d4cdf0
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-51c57e96-85a1-403d-bb2f-a943c74a2e71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51c57e96-85a1-403d-bb2f-a943c74a2e71
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-51c57e96-85a1-403d-bb2f-a943c74a2e71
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-8cbe0add-1d19-48e2-9b38-43ec461c68d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cbe0add-1d19-48e2-9b38-43ec461c68d4
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cbe0add-1d19-48e2-9b38-43ec461c68d4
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a13e9e2-4c29-4949-8cfc-6be285eaaab1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a13e9e2-4c29-4949-8cfc-6be285eaaab1
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a13e9e2-4c29-4949-8cfc-6be285eaaab1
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-c8203e8d-1641-4c77-9a16-3efed7ac2cfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8203e8d-1641-4c77-9a16-3efed7ac2cfa
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8203e8d-1641-4c77-9a16-3efed7ac2cfa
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-88dea483-5191-4909-9a75-7c8aa6cf63e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88dea483-5191-4909-9a75-7c8aa6cf63e6
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-88dea483-5191-4909-9a75-7c8aa6cf63e6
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d0144d2-6d04-4a89-bb12-b5a03abfdad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d0144d2-6d04-4a89-bb12-b5a03abfdad5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d0144d2-6d04-4a89-bb12-b5a03abfdad5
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e17dbfd-fe45-4c96-a49f-89a038baca43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e17dbfd-fe45-4c96-a49f-89a038baca43
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e17dbfd-fe45-4c96-a49f-89a038baca43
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-2fe63913-8690-4753-84e1-a9d44a182f92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe63913-8690-4753-84e1-a9d44a182f92
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fe63913-8690-4753-84e1-a9d44a182f92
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f6acba6-dc8b-4621-b402-170ae3120436

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f6acba6-dc8b-4621-b402-170ae3120436
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f6acba6-dc8b-4621-b402-170ae3120436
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c17b806-80e0-4dee-80c7-65425c90bd05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c17b806-80e0-4dee-80c7-65425c90bd05
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c17b806-80e0-4dee-80c7-65425c90bd05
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-360c562a-71ac-449d-a68e-c99ddafec1c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-360c562a-71ac-449d-a68e-c99ddafec1c4
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-360c562a-71ac-449d-a68e-c99ddafec1c4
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b5cf8e3-9172-4a74-8070-f1225a6da6e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b5cf8e3-9172-4a74-8070-f1225a6da6e9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b5cf8e3-9172-4a74-8070-f1225a6da6e9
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d08e9cb-70b7-42a5-922e-d8da208df998

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d08e9cb-70b7-42a5-922e-d8da208df998
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d08e9cb-70b7-42a5-922e-d8da208df998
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6e70747-ed1c-4aa2-99eb-486db7445fbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6e70747-ed1c-4aa2-99eb-486db7445fbc
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6e70747-ed1c-4aa2-99eb-486db7445fbc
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa1fbbfa-f9c3-4e58-9d51-00fdbcf6c22e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa1fbbfa-f9c3-4e58-9d51-00fdbcf6c22e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa1fbbfa-f9c3-4e58-9d51-00fdbcf6c22e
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7784b59-3d9a-4b57-8973-0d86d32c169e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7784b59-3d9a-4b57-8973-0d86d32c169e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7784b59-3d9a-4b57-8973-0d86d32c169e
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-09abe46e-8f09-4765-b7a2-a1d848228d66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09abe46e-8f09-4765-b7a2-a1d848228d66
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-09abe46e-8f09-4765-b7a2-a1d848228d66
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-895ebb1b-d3fa-482a-bceb-1ea20a62f603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-895ebb1b-d3fa-482a-bceb-1ea20a62f603
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-895ebb1b-d3fa-482a-bceb-1ea20a62f603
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-241de8cd-7f3d-41ad-a0bb-5241e4187f75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-241de8cd-7f3d-41ad-a0bb-5241e4187f75
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-241de8cd-7f3d-41ad-a0bb-5241e4187f75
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6e0a188-f690-430f-a34a-17b2ad6bc177

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6e0a188-f690-430f-a34a-17b2ad6bc177
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6e0a188-f690-430f-a34a-17b2ad6bc177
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-69eac214-a70f-422f-9e6b-0988af535706

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69eac214-a70f-422f-9e6b-0988af535706
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-69eac214-a70f-422f-9e6b-0988af535706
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-0a4def6a-6e5e-45c7-be52-1f694527ca30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a4def6a-6e5e-45c7-be52-1f694527ca30
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a4def6a-6e5e-45c7-be52-1f694527ca30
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd02d47a-d27b-49af-ab63-00ae550bf926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd02d47a-d27b-49af-ab63-00ae550bf926
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd02d47a-d27b-49af-ab63-00ae550bf926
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-61fbe492-66e0-408e-af87-860024c54371

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61fbe492-66e0-408e-af87-860024c54371
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-61fbe492-66e0-408e-af87-860024c54371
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-f40688c1-2aca-4e9c-b620-b619c63c2f6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f40688c1-2aca-4e9c-b620-b619c63c2f6c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-f40688c1-2aca-4e9c-b620-b619c63c2f6c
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e354a22-0cf6-4f50-8440-699a96187813

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e354a22-0cf6-4f50-8440-699a96187813
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e354a22-0cf6-4f50-8440-699a96187813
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a26411d-1acf-4aea-a83f-6009822b8d70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a26411d-1acf-4aea-a83f-6009822b8d70
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a26411d-1acf-4aea-a83f-6009822b8d70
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-9d1e90ae-c9d3-4d44-9113-244637a25f7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d1e90ae-c9d3-4d44-9113-244637a25f7a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d1e90ae-c9d3-4d44-9113-244637a25f7a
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6191be6-56da-4da2-9144-2fa83c1d0779

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6191be6-56da-4da2-9144-2fa83c1d0779
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6191be6-56da-4da2-9144-2fa83c1d0779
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc98deb8-5967-47c1-bbd4-ba79983e1857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc98deb8-5967-47c1-bbd4-ba79983e1857
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc98deb8-5967-47c1-bbd4-ba79983e1857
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-23a6ed90-76c6-4e89-afc2-f04179f718b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23a6ed90-76c6-4e89-afc2-f04179f718b5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-23a6ed90-76c6-4e89-afc2-f04179f718b5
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a65e503-0b1f-4b85-8d90-aafb902cedc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a65e503-0b1f-4b85-8d90-aafb902cedc6
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a65e503-0b1f-4b85-8d90-aafb902cedc6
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8d8d038-4c4a-4218-9f3f-2825fae6843e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8d8d038-4c4a-4218-9f3f-2825fae6843e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8d8d038-4c4a-4218-9f3f-2825fae6843e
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-90b5922d-77c5-4728-aca8-d24602e50c73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90b5922d-77c5-4728-aca8-d24602e50c73
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-90b5922d-77c5-4728-aca8-d24602e50c73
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-177b20f7-3e66-4b9f-aea7-c443730cb559

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-177b20f7-3e66-4b9f-aea7-c443730cb559
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-177b20f7-3e66-4b9f-aea7-c443730cb559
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b5cc53f-caa3-4844-a603-9342d542ea09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b5cc53f-caa3-4844-a603-9342d542ea09
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b5cc53f-caa3-4844-a603-9342d542ea09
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea154f51-8b6c-4b91-8957-8b4278bac916

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea154f51-8b6c-4b91-8957-8b4278bac916
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea154f51-8b6c-4b91-8957-8b4278bac916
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-52262c4f-24d6-43ef-a8ad-1ca1e15c0e98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52262c4f-24d6-43ef-a8ad-1ca1e15c0e98
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-52262c4f-24d6-43ef-a8ad-1ca1e15c0e98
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-0098d19d-2614-44a0-9d0a-c9f41eb01d81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0098d19d-2614-44a0-9d0a-c9f41eb01d81
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-0098d19d-2614-44a0-9d0a-c9f41eb01d81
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5a0adb0-147d-4f30-8916-bb410a3fb57a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5a0adb0-147d-4f30-8916-bb410a3fb57a
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5a0adb0-147d-4f30-8916-bb410a3fb57a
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-ab30b702-2e75-4502-8c3e-4ce60d577015

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab30b702-2e75-4502-8c3e-4ce60d577015
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab30b702-2e75-4502-8c3e-4ce60d577015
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-188c3fe4-f61e-4d90-8aa9-9df4ca2786ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-188c3fe4-f61e-4d90-8aa9-9df4ca2786ff
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-188c3fe4-f61e-4d90-8aa9-9df4ca2786ff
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-7a7853cf-4057-4f17-a17e-749f2cc016c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a7853cf-4057-4f17-a17e-749f2cc016c1
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a7853cf-4057-4f17-a17e-749f2cc016c1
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-dbed7f3b-be5c-4e39-89bf-030e6664fc34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbed7f3b-be5c-4e39-89bf-030e6664fc34
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbed7f3b-be5c-4e39-89bf-030e6664fc34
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-22fdad0f-1130-4896-830d-e16d59b90e31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22fdad0f-1130-4896-830d-e16d59b90e31
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-22fdad0f-1130-4896-830d-e16d59b90e31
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7368e3f-1ed5-4d43-aac6-d31bfa14acd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7368e3f-1ed5-4d43-aac6-d31bfa14acd3
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7368e3f-1ed5-4d43-aac6-d31bfa14acd3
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-75e9df48-c0ff-4ab1-9060-cf3fbdcfcbc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75e9df48-c0ff-4ab1-9060-cf3fbdcfcbc7
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-75e9df48-c0ff-4ab1-9060-cf3fbdcfcbc7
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-485f1366-342d-4d0d-9a1d-7037f9ec9bb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-485f1366-342d-4d0d-9a1d-7037f9ec9bb5
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-485f1366-342d-4d0d-9a1d-7037f9ec9bb5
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-1579e678-acc4-4e7c-8f84-ef8d9da34eec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1579e678-acc4-4e7c-8f84-ef8d9da34eec
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-1579e678-acc4-4e7c-8f84-ef8d9da34eec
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-64e6138b-fa78-4806-b451-166fef671bcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64e6138b-fa78-4806-b451-166fef671bcd
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-64e6138b-fa78-4806-b451-166fef671bcd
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae1390aa-1697-40a0-b81f-62fd066f358c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae1390aa-1697-40a0-b81f-62fd066f358c
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae1390aa-1697-40a0-b81f-62fd066f358c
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd2ce239-2812-4720-8b08-3c08384dae24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd2ce239-2812-4720-8b08-3c08384dae24
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd2ce239-2812-4720-8b08-3c08384dae24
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-f7297114-9d56-437e-b7e7-cb5f5bdf06c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7297114-9d56-437e-b7e7-cb5f5bdf06c6
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7297114-9d56-437e-b7e7-cb5f5bdf06c6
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-4acb5d13-9d7d-469c-bcce-9565ae7b4a24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4acb5d13-9d7d-469c-bcce-9565ae7b4a24
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-4acb5d13-9d7d-469c-bcce-9565ae7b4a24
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-680b1b5c-c8c6-4086-8241-3e997cc28f8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-680b1b5c-c8c6-4086-8241-3e997cc28f8d
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-680b1b5c-c8c6-4086-8241-3e997cc28f8d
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b1501a0-f99e-4b1d-94b7-8ba24aa86848

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b1501a0-f99e-4b1d-94b7-8ba24aa86848
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b1501a0-f99e-4b1d-94b7-8ba24aa86848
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-ba1c6519-fa1f-4366-9134-02a26d436e47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba1c6519-fa1f-4366-9134-02a26d436e47
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba1c6519-fa1f-4366-9134-02a26d436e47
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ba1c6519-fa1f-4366-9134-02a26d436e47"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a1fa712-766f-4956-99f7-57b5189b5683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a1fa712-766f-4956-99f7-57b5189b5683
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a1fa712-766f-4956-99f7-57b5189b5683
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-8a1fa712-766f-4956-99f7-57b5189b5683"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c881ab5-f7f7-4f75-b623-2ae380638284

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c881ab5-f7f7-4f75-b623-2ae380638284
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c881ab5-f7f7-4f75-b623-2ae380638284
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6c881ab5-f7f7-4f75-b623-2ae380638284"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-95aa788f-a295-49f5-943f-ca4ba89be98e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95aa788f-a295-49f5-943f-ca4ba89be98e
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95aa788f-a295-49f5-943f-ca4ba89be98e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-95aa788f-a295-49f5-943f-ca4ba89be98e"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd587262-1dd8-403b-b0fe-77f08500a61f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd587262-1dd8-403b-b0fe-77f08500a61f
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd587262-1dd8-403b-b0fe-77f08500a61f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-cd587262-1dd8-403b-b0fe-77f08500a61f"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-db54b2d9-552c-4ca0-a3e0-b7f900277027

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db54b2d9-552c-4ca0-a3e0-b7f900277027
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db54b2d9-552c-4ca0-a3e0-b7f900277027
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-db54b2d9-552c-4ca0-a3e0-b7f900277027"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-ca2a31d6-21d9-4bcf-9137-f215648f0bd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca2a31d6-21d9-4bcf-9137-f215648f0bd5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca2a31d6-21d9-4bcf-9137-f215648f0bd5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ca2a31d6-21d9-4bcf-9137-f215648f0bd5"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-1fab8525-5fec-47f1-8ef3-b1a92f1f9c77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fab8525-5fec-47f1-8ef3-b1a92f1f9c77
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1fab8525-5fec-47f1-8ef3-b1a92f1f9c77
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1fab8525-5fec-47f1-8ef3-b1a92f1f9c77"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-33a77130-f4ab-4473-b992-2b88ee97d76f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33a77130-f4ab-4473-b992-2b88ee97d76f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33a77130-f4ab-4473-b992-2b88ee97d76f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-33a77130-f4ab-4473-b992-2b88ee97d76f"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-a69a1ae6-c60e-4232-ae74-977ebb90aff7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a69a1ae6-c60e-4232-ae74-977ebb90aff7
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a69a1ae6-c60e-4232-ae74-977ebb90aff7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a69a1ae6-c60e-4232-ae74-977ebb90aff7"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-59449ab3-1caf-4163-ab60-345fde01af92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59449ab3-1caf-4163-ab60-345fde01af92
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59449ab3-1caf-4163-ab60-345fde01af92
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-59449ab3-1caf-4163-ab60-345fde01af92"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-76037134-6411-4c54-94cd-6e9540a6b92e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76037134-6411-4c54-94cd-6e9540a6b92e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76037134-6411-4c54-94cd-6e9540a6b92e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-76037134-6411-4c54-94cd-6e9540a6b92e"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-a50e75c3-00e5-4f0c-a029-e0bb70ed4237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a50e75c3-00e5-4f0c-a029-e0bb70ed4237
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a50e75c3-00e5-4f0c-a029-e0bb70ed4237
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a50e75c3-00e5-4f0c-a029-e0bb70ed4237"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-70e4fd5a-5656-425c-b6e0-b3e0d23a1293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70e4fd5a-5656-425c-b6e0-b3e0d23a1293
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70e4fd5a-5656-425c-b6e0-b3e0d23a1293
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-70e4fd5a-5656-425c-b6e0-b3e0d23a1293"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-b0dd40ec-9962-4dd4-a9e9-2369586f96e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0dd40ec-9962-4dd4-a9e9-2369586f96e7
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0dd40ec-9962-4dd4-a9e9-2369586f96e7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b0dd40ec-9962-4dd4-a9e9-2369586f96e7"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1c9094c-cb75-49f0-9e34-ea498ee7794b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1c9094c-cb75-49f0-9e34-ea498ee7794b
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1c9094c-cb75-49f0-9e34-ea498ee7794b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c1c9094c-cb75-49f0-9e34-ea498ee7794b"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-771a411c-7569-49e2-99eb-18a39db82402

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-771a411c-7569-49e2-99eb-18a39db82402
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-771a411c-7569-49e2-99eb-18a39db82402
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-771a411c-7569-49e2-99eb-18a39db82402"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-bedeca29-7ebb-487f-93f3-e2fbf8de56a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bedeca29-7ebb-487f-93f3-e2fbf8de56a8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bedeca29-7ebb-487f-93f3-e2fbf8de56a8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bedeca29-7ebb-487f-93f3-e2fbf8de56a8"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-dff0187e-f3c1-4aef-8307-450af0dbf485

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dff0187e-f3c1-4aef-8307-450af0dbf485
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-dff0187e-f3c1-4aef-8307-450af0dbf485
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

{"id":"acc_47306e94-afa6-4de3-91c5-5583190d9e7b","handle":"qa-fc934f5c0b84","displayName":"QA fc934f5c0b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:04.882394163Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33d46f84-01ee-40ab-b188-5c1662cf025b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33d46f84-01ee-40ab-b188-5c1662cf025b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33d46f84-01ee-40ab-b188-5c1662cf025b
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
correlation: qa-9e0793c6-9f62-4509-a30c-1326ac563af1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e0793c6-9f62-4509-a30c-1326ac563af1
Content-Type: application/json

--- request body ---
{"handle":"qa-fc934f5c0b84","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e0793c6-9f62-4509-a30c-1326ac563af1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e0793c6-9f62-4509-a30c-1326ac563af1"}
```
