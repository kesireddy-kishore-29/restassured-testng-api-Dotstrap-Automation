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
| 1 | `POST /v1/accounts` | 201 | 434 | `qa-7fa78f02-0d14-4a9a-8737-df7c01cf83ff` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-34ce5886-247b-4c29-b7a6-f2b997b934f9` |
| 3 | `GET /v1/accounts/me` | 200 | 69 | `qa-6c3cc818-e82e-4fdb-93cf-9589a7bbe090` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-9c184794-e2db-4995-8e00-d252656221f1` |
| 5 | `GET /v1/accounts/me` | 200 | 21 | `qa-574cfaee-1c81-4f57-975b-dbc34959d762` |
| 6 | `GET /v1/accounts/me` | 200 | 15 | `qa-a7636bea-7d50-4906-8b47-a7cd4b113a1f` |
| 7 | `GET /v1/accounts/me` | 200 | 18 | `qa-db0050ad-2856-475e-ab2e-9f9f7793db6e` |
| 8 | `GET /v1/accounts/me` | 200 | 15 | `qa-a4b8889e-3ba3-4120-b4cf-f8437b99eb14` |
| 9 | `GET /v1/accounts/me` | 200 | 13 | `qa-757f9c0a-9a26-4ee0-b929-ac95b038d109` |
| 10 | `GET /v1/accounts/me` | 200 | 19 | `qa-12707a02-1751-4d31-820d-8b65e903e782` |
| 11 | `GET /v1/accounts/me` | 200 | 14 | `qa-8a0db23b-b500-4269-a9a4-cab30cf97475` |
| 12 | `GET /v1/accounts/me` | 200 | 9 | `qa-820f7736-d2c5-4a12-bc1b-945e7462f420` |
| 13 | `GET /v1/accounts/me` | 200 | 8 | `qa-62dace23-d4f5-4469-90ce-e34acba64f14` |
| 14 | `GET /v1/accounts/me` | 200 | 10 | `qa-b9c48069-93ff-4770-83d8-6d10d3100903` |
| 15 | `GET /v1/accounts/me` | 200 | 7 | `qa-162db663-5e56-42fc-8a2c-44bf25fc3bab` |
| 16 | `GET /v1/accounts/me` | 200 | 13 | `qa-008f59ac-8a92-421d-bf18-e958d7447d12` |
| 17 | `GET /v1/accounts/me` | 200 | 11 | `qa-3d888580-6059-4087-b540-0a4c8f99c4d3` |
| 18 | `GET /v1/accounts/me` | 200 | 18 | `qa-0df6e220-3a4d-487b-a0ca-abc3db096b4a` |
| 19 | `GET /v1/accounts/me` | 200 | 6 | `qa-f526d58a-17f9-4eba-ad43-c9943fd7d777` |
| 20 | `GET /v1/accounts/me` | 200 | 11 | `qa-bafc8963-a486-42f1-ab82-180e7c480da7` |
| 21 | `GET /v1/accounts/me` | 200 | 9 | `qa-4f5ac33f-57cd-4074-81e4-78923d07f38d` |
| 22 | `GET /v1/accounts/me` | 200 | 8 | `qa-a8559e8c-7014-4e23-807d-dd4b65d5ee83` |
| 23 | `GET /v1/accounts/me` | 200 | 6 | `qa-4d48c6e2-1dc0-4c7b-8764-cd364b0271f2` |
| 24 | `GET /v1/accounts/me` | 200 | 6 | `qa-c50ca002-20d8-4bdd-be05-b3313a20ce2f` |
| 25 | `GET /v1/accounts/me` | 200 | 6 | `qa-08846c29-68d3-4147-8b26-88acc8210e95` |
| 26 | `GET /v1/accounts/me` | 200 | 5 | `qa-36e9e64b-3363-4cb4-b6a0-68b31aea82f1` |
| 27 | `GET /v1/accounts/me` | 200 | 9 | `qa-54385025-4b8a-4b2e-8674-38c0672d70e0` |
| 28 | `GET /v1/accounts/me` | 200 | 7 | `qa-b43ae7a6-8f64-4b5c-802a-e0d584142189` |
| 29 | `GET /v1/accounts/me` | 200 | 7 | `qa-27d5fbdf-a1ba-4bb1-a3bc-108f4789fad0` |
| 30 | `GET /v1/accounts/me` | 200 | 7 | `qa-114a5f88-096c-48bf-b694-27a4506c8962` |
| 31 | `GET /v1/accounts/me` | 200 | 12 | `qa-4e329754-1863-4dcc-b90f-f9fa730047e8` |
| 32 | `GET /v1/accounts/me` | 200 | 12 | `qa-07ec127b-05ae-40b8-b819-497d5a9f3266` |
| 33 | `GET /v1/accounts/me` | 200 | 11 | `qa-7cc881d6-a268-4e8d-9f13-405fff4a6914` |
| 34 | `GET /v1/accounts/me` | 200 | 12 | `qa-87dd96fe-9b7c-43a7-ba28-9bdc4ca7c2ee` |
| 35 | `GET /v1/accounts/me` | 200 | 6 | `qa-84d4971c-26d1-4edb-b8ed-69ded1d5e521` |
| 36 | `GET /v1/accounts/me` | 200 | 11 | `qa-bf93f8d1-9b62-4e78-9052-dca8ac055fd8` |
| 37 | `GET /v1/accounts/me` | 200 | 10 | `qa-d3ecba66-5b16-47ce-865a-a1d0cfe75c49` |
| 38 | `GET /v1/accounts/me` | 200 | 11 | `qa-3c2b2d2d-fe2a-462b-96f9-fab167e367b5` |
| 39 | `GET /v1/accounts/me` | 200 | 13 | `qa-5f7dd0d5-e0f0-4f06-ae10-f7fd91e580a4` |
| 40 | `GET /v1/accounts/me` | 200 | 7 | `qa-9cd85c18-201f-493d-85df-d50d9298cf8d` |
| 41 | `GET /v1/accounts/me` | 200 | 6 | `qa-9b48c131-b286-4219-ab42-76ccba198b50` |
| 42 | `GET /v1/accounts/me` | 200 | 7 | `qa-b1028eff-b378-4a35-b3e6-829391c9838b` |
| 43 | `GET /v1/accounts/me` | 200 | 5 | `qa-056bbe6d-3e4e-426a-9f4c-976ecffb30e9` |
| 44 | `GET /v1/accounts/me` | 200 | 5 | `qa-29f6448d-2bf7-454d-b19d-4f194647b677` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-7924b3e0-2ce3-4d56-9c3a-0f2af0ae38c7` |
| 46 | `GET /v1/accounts/me` | 200 | 5 | `qa-bcf8b0d6-7b4e-49a3-98be-da061625ba81` |
| 47 | `GET /v1/accounts/me` | 200 | 4 | `qa-4fca944f-fdb4-410b-a2a6-cd9c4bd58b51` |
| 48 | `GET /v1/accounts/me` | 200 | 5 | `qa-edbab98c-92de-4e75-a7b5-4a5ef3846c62` |
| 49 | `GET /v1/accounts/me` | 200 | 9 | `qa-526a0708-b4b1-4bfa-a250-38b475b19615` |
| 50 | `GET /v1/accounts/me` | 200 | 8 | `qa-afccd61d-f813-4486-ba0c-79791aeb354f` |
| 51 | `GET /v1/accounts/me` | 200 | 8 | `qa-7e7e524f-adad-4610-9c14-39b1d6bf54de` |
| 52 | `GET /v1/accounts/me` | 200 | 7 | `qa-78db3db5-24e3-408b-922d-de1fa579e7e5` |
| 53 | `GET /v1/accounts/me` | 200 | 6 | `qa-a1c23452-030d-4cf3-af65-05705a1c2ed5` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-03cd4825-ff10-4d80-b710-8ea5a0cb6922` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-710afee6-5a34-4fd6-a4ba-3ba90bdcc1d7` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-aa7f1467-6ded-435e-aba0-2a69e7012e00` |
| 57 | `GET /v1/accounts/me` | 200 | 5 | `qa-aab94113-4c39-4a01-9150-18f2c03b85dd` |
| 58 | `GET /v1/accounts/me` | 200 | 6 | `qa-c175551d-8549-495f-87c2-24d311b649ef` |
| 59 | `GET /v1/accounts/me` | 200 | 6 | `qa-65355ad1-8179-46f3-b13a-a1bfe472bc09` |
| 60 | `GET /v1/accounts/me` | 200 | 6 | `qa-100e62f9-dda8-4ed5-8708-c68c45d25773` |
| 61 | `GET /v1/accounts/me` | 200 | 5 | `qa-95044524-7e6d-4c4b-bbcf-7a9959f9d83e` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-4d60c8e1-e4a8-4ff0-99d4-b7f173521f16` |
| 63 | `GET /v1/accounts/me` | 429 | 7 | `qa-922137e3-8f84-4059-b6cb-46171b661c06` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-22bcb5b3-d915-4ff3-91d4-5c092e9f4213` |
| 65 | `GET /v1/accounts/me` | 429 | 4 | `qa-17371db4-6bd1-490b-83c2-7430d1760e02` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-5b09b686-3283-423e-af3d-5649675bb6ce` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-018493c9-01f3-413a-a021-3219641b39e5` |
| 68 | `GET /v1/accounts/me` | 429 | 6 | `qa-bd300310-1648-4bcf-8285-6224ee2da8db` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-2c134676-570b-4217-b30e-a62e7eaf085c` |
| 70 | `GET /v1/accounts/me` | 429 | 5 | `qa-f120f475-4096-4d94-bb72-b8ff0824459f` |
| 71 | `GET /v1/accounts/me` | 429 | 5 | `qa-951342b4-4764-410f-bce0-174aa09ce6f8` |
| 72 | `GET /v1/accounts/me` | 429 | 5 | `qa-2452c962-055e-487f-8a27-a4c8e77bd701` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-5d6fc1d8-f5bf-4db6-a783-a1096cf5fb85` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-86d75a12-ffd6-4b61-8130-39a0231385f5` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-b4eeab05-5b80-406e-a8f5-bd24e1077c05` |
| 76 | `GET /v1/accounts/me` | 429 | 5 | `qa-3753e12f-ca18-45d9-9031-81bba1a4e993` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-18f75580-b8ec-495c-9b12-01db35774a76` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-7987eccb-77b7-4801-8c3f-8ab7106d6a05` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-51620b09-7ed9-4a37-80e7-392cd2db552b` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-c703b7a4-2222-4c5d-a821-d3bd9cd46376` |
| 81 | `GET /v1/accounts/me` | 200 | 5 | `qa-c6891a1f-4613-483e-8236-3ec0d11fd110` |
| 82 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-2869984d-2d06-432d-b672-46558c0ee857` |
| 83 | `POST /v1/auth/token` | 401 | 4 | `qa-4f674f77-5482-4f1a-9e58-52f5a35cb643` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7fa78f02-0d14-4a9a-8737-df7c01cf83ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fa78f02-0d14-4a9a-8737-df7c01cf83ff
Content-Type: application/json

--- request body ---
{"handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","password":"****","region":"eu"}

--- response: 201 in 434 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fa78f02-0d14-4a9a-8737-df7c01cf83ff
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
Location: /v1/accounts/qa-94c1d38d7934
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-34ce5886-247b-4c29-b7a6-f2b997b934f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34ce5886-247b-4c29-b7a6-f2b997b934f9
Content-Type: application/json

--- request body ---
{"handle":"qa-94c1d38d7934","password":"****"}

--- response: 200 in 49 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-34ce5886-247b-4c29-b7a6-f2b997b934f9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47889460-9272-477d-b4eb-aed975020e5b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c3cc818-e82e-4fdb-93cf-9589a7bbe090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c3cc818-e82e-4fdb-93cf-9589a7bbe090
Content-Type: application/json

--- response: 200 in 69 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c3cc818-e82e-4fdb-93cf-9589a7bbe090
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c184794-e2db-4995-8e00-d252656221f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c184794-e2db-4995-8e00-d252656221f1
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c184794-e2db-4995-8e00-d252656221f1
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-574cfaee-1c81-4f57-975b-dbc34959d762

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-574cfaee-1c81-4f57-975b-dbc34959d762
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-574cfaee-1c81-4f57-975b-dbc34959d762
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7636bea-7d50-4906-8b47-a7cd4b113a1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7636bea-7d50-4906-8b47-a7cd4b113a1f
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7636bea-7d50-4906-8b47-a7cd4b113a1f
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-db0050ad-2856-475e-ab2e-9f9f7793db6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db0050ad-2856-475e-ab2e-9f9f7793db6e
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-db0050ad-2856-475e-ab2e-9f9f7793db6e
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-a4b8889e-3ba3-4120-b4cf-f8437b99eb14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4b8889e-3ba3-4120-b4cf-f8437b99eb14
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4b8889e-3ba3-4120-b4cf-f8437b99eb14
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-757f9c0a-9a26-4ee0-b929-ac95b038d109

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-757f9c0a-9a26-4ee0-b929-ac95b038d109
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-757f9c0a-9a26-4ee0-b929-ac95b038d109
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-12707a02-1751-4d31-820d-8b65e903e782

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12707a02-1751-4d31-820d-8b65e903e782
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-12707a02-1751-4d31-820d-8b65e903e782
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a0db23b-b500-4269-a9a4-cab30cf97475

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a0db23b-b500-4269-a9a4-cab30cf97475
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a0db23b-b500-4269-a9a4-cab30cf97475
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-820f7736-d2c5-4a12-bc1b-945e7462f420

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-820f7736-d2c5-4a12-bc1b-945e7462f420
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-820f7736-d2c5-4a12-bc1b-945e7462f420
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-62dace23-d4f5-4469-90ce-e34acba64f14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62dace23-d4f5-4469-90ce-e34acba64f14
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-62dace23-d4f5-4469-90ce-e34acba64f14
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9c48069-93ff-4770-83d8-6d10d3100903

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9c48069-93ff-4770-83d8-6d10d3100903
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9c48069-93ff-4770-83d8-6d10d3100903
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-162db663-5e56-42fc-8a2c-44bf25fc3bab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-162db663-5e56-42fc-8a2c-44bf25fc3bab
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-162db663-5e56-42fc-8a2c-44bf25fc3bab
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-008f59ac-8a92-421d-bf18-e958d7447d12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-008f59ac-8a92-421d-bf18-e958d7447d12
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-008f59ac-8a92-421d-bf18-e958d7447d12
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-3d888580-6059-4087-b540-0a4c8f99c4d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d888580-6059-4087-b540-0a4c8f99c4d3
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d888580-6059-4087-b540-0a4c8f99c4d3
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-0df6e220-3a4d-487b-a0ca-abc3db096b4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df6e220-3a4d-487b-a0ca-abc3db096b4a
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0df6e220-3a4d-487b-a0ca-abc3db096b4a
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-f526d58a-17f9-4eba-ad43-c9943fd7d777

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f526d58a-17f9-4eba-ad43-c9943fd7d777
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f526d58a-17f9-4eba-ad43-c9943fd7d777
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-bafc8963-a486-42f1-ab82-180e7c480da7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bafc8963-a486-42f1-ab82-180e7c480da7
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bafc8963-a486-42f1-ab82-180e7c480da7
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f5ac33f-57cd-4074-81e4-78923d07f38d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f5ac33f-57cd-4074-81e4-78923d07f38d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f5ac33f-57cd-4074-81e4-78923d07f38d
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8559e8c-7014-4e23-807d-dd4b65d5ee83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8559e8c-7014-4e23-807d-dd4b65d5ee83
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8559e8c-7014-4e23-807d-dd4b65d5ee83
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-4d48c6e2-1dc0-4c7b-8764-cd364b0271f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d48c6e2-1dc0-4c7b-8764-cd364b0271f2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d48c6e2-1dc0-4c7b-8764-cd364b0271f2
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-c50ca002-20d8-4bdd-be05-b3313a20ce2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c50ca002-20d8-4bdd-be05-b3313a20ce2f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c50ca002-20d8-4bdd-be05-b3313a20ce2f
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-08846c29-68d3-4147-8b26-88acc8210e95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08846c29-68d3-4147-8b26-88acc8210e95
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-08846c29-68d3-4147-8b26-88acc8210e95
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-36e9e64b-3363-4cb4-b6a0-68b31aea82f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36e9e64b-3363-4cb4-b6a0-68b31aea82f1
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-36e9e64b-3363-4cb4-b6a0-68b31aea82f1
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-54385025-4b8a-4b2e-8674-38c0672d70e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54385025-4b8a-4b2e-8674-38c0672d70e0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-54385025-4b8a-4b2e-8674-38c0672d70e0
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-b43ae7a6-8f64-4b5c-802a-e0d584142189

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b43ae7a6-8f64-4b5c-802a-e0d584142189
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b43ae7a6-8f64-4b5c-802a-e0d584142189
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-27d5fbdf-a1ba-4bb1-a3bc-108f4789fad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27d5fbdf-a1ba-4bb1-a3bc-108f4789fad0
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-27d5fbdf-a1ba-4bb1-a3bc-108f4789fad0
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-114a5f88-096c-48bf-b694-27a4506c8962

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-114a5f88-096c-48bf-b694-27a4506c8962
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-114a5f88-096c-48bf-b694-27a4506c8962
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e329754-1863-4dcc-b90f-f9fa730047e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e329754-1863-4dcc-b90f-f9fa730047e8
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e329754-1863-4dcc-b90f-f9fa730047e8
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-07ec127b-05ae-40b8-b819-497d5a9f3266

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07ec127b-05ae-40b8-b819-497d5a9f3266
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-07ec127b-05ae-40b8-b819-497d5a9f3266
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-7cc881d6-a268-4e8d-9f13-405fff4a6914

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cc881d6-a268-4e8d-9f13-405fff4a6914
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cc881d6-a268-4e8d-9f13-405fff4a6914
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-87dd96fe-9b7c-43a7-ba28-9bdc4ca7c2ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87dd96fe-9b7c-43a7-ba28-9bdc4ca7c2ee
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-87dd96fe-9b7c-43a7-ba28-9bdc4ca7c2ee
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-84d4971c-26d1-4edb-b8ed-69ded1d5e521

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84d4971c-26d1-4edb-b8ed-69ded1d5e521
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-84d4971c-26d1-4edb-b8ed-69ded1d5e521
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf93f8d1-9b62-4e78-9052-dca8ac055fd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf93f8d1-9b62-4e78-9052-dca8ac055fd8
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf93f8d1-9b62-4e78-9052-dca8ac055fd8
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3ecba66-5b16-47ce-865a-a1d0cfe75c49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3ecba66-5b16-47ce-865a-a1d0cfe75c49
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3ecba66-5b16-47ce-865a-a1d0cfe75c49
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-3c2b2d2d-fe2a-462b-96f9-fab167e367b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c2b2d2d-fe2a-462b-96f9-fab167e367b5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c2b2d2d-fe2a-462b-96f9-fab167e367b5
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f7dd0d5-e0f0-4f06-ae10-f7fd91e580a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f7dd0d5-e0f0-4f06-ae10-f7fd91e580a4
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f7dd0d5-e0f0-4f06-ae10-f7fd91e580a4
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-9cd85c18-201f-493d-85df-d50d9298cf8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cd85c18-201f-493d-85df-d50d9298cf8d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cd85c18-201f-493d-85df-d50d9298cf8d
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b48c131-b286-4219-ab42-76ccba198b50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b48c131-b286-4219-ab42-76ccba198b50
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b48c131-b286-4219-ab42-76ccba198b50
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-b1028eff-b378-4a35-b3e6-829391c9838b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1028eff-b378-4a35-b3e6-829391c9838b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1028eff-b378-4a35-b3e6-829391c9838b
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-056bbe6d-3e4e-426a-9f4c-976ecffb30e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-056bbe6d-3e4e-426a-9f4c-976ecffb30e9
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-056bbe6d-3e4e-426a-9f4c-976ecffb30e9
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-29f6448d-2bf7-454d-b19d-4f194647b677

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29f6448d-2bf7-454d-b19d-4f194647b677
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-29f6448d-2bf7-454d-b19d-4f194647b677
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-7924b3e0-2ce3-4d56-9c3a-0f2af0ae38c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7924b3e0-2ce3-4d56-9c3a-0f2af0ae38c7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7924b3e0-2ce3-4d56-9c3a-0f2af0ae38c7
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-bcf8b0d6-7b4e-49a3-98be-da061625ba81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf8b0d6-7b4e-49a3-98be-da061625ba81
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcf8b0d6-7b4e-49a3-98be-da061625ba81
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-4fca944f-fdb4-410b-a2a6-cd9c4bd58b51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fca944f-fdb4-410b-a2a6-cd9c4bd58b51
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fca944f-fdb4-410b-a2a6-cd9c4bd58b51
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-edbab98c-92de-4e75-a7b5-4a5ef3846c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edbab98c-92de-4e75-a7b5-4a5ef3846c62
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-edbab98c-92de-4e75-a7b5-4a5ef3846c62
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-526a0708-b4b1-4bfa-a250-38b475b19615

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-526a0708-b4b1-4bfa-a250-38b475b19615
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-526a0708-b4b1-4bfa-a250-38b475b19615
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-afccd61d-f813-4486-ba0c-79791aeb354f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afccd61d-f813-4486-ba0c-79791aeb354f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-afccd61d-f813-4486-ba0c-79791aeb354f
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e7e524f-adad-4610-9c14-39b1d6bf54de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e7e524f-adad-4610-9c14-39b1d6bf54de
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e7e524f-adad-4610-9c14-39b1d6bf54de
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-78db3db5-24e3-408b-922d-de1fa579e7e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78db3db5-24e3-408b-922d-de1fa579e7e5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-78db3db5-24e3-408b-922d-de1fa579e7e5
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1c23452-030d-4cf3-af65-05705a1c2ed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1c23452-030d-4cf3-af65-05705a1c2ed5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1c23452-030d-4cf3-af65-05705a1c2ed5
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-03cd4825-ff10-4d80-b710-8ea5a0cb6922

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03cd4825-ff10-4d80-b710-8ea5a0cb6922
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-03cd4825-ff10-4d80-b710-8ea5a0cb6922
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-710afee6-5a34-4fd6-a4ba-3ba90bdcc1d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-710afee6-5a34-4fd6-a4ba-3ba90bdcc1d7
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-710afee6-5a34-4fd6-a4ba-3ba90bdcc1d7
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa7f1467-6ded-435e-aba0-2a69e7012e00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa7f1467-6ded-435e-aba0-2a69e7012e00
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa7f1467-6ded-435e-aba0-2a69e7012e00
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-aab94113-4c39-4a01-9150-18f2c03b85dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aab94113-4c39-4a01-9150-18f2c03b85dd
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-aab94113-4c39-4a01-9150-18f2c03b85dd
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-c175551d-8549-495f-87c2-24d311b649ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c175551d-8549-495f-87c2-24d311b649ef
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c175551d-8549-495f-87c2-24d311b649ef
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-65355ad1-8179-46f3-b13a-a1bfe472bc09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65355ad1-8179-46f3-b13a-a1bfe472bc09
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-65355ad1-8179-46f3-b13a-a1bfe472bc09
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-100e62f9-dda8-4ed5-8708-c68c45d25773

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-100e62f9-dda8-4ed5-8708-c68c45d25773
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-100e62f9-dda8-4ed5-8708-c68c45d25773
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-95044524-7e6d-4c4b-bbcf-7a9959f9d83e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95044524-7e6d-4c4b-bbcf-7a9959f9d83e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-95044524-7e6d-4c4b-bbcf-7a9959f9d83e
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-4d60c8e1-e4a8-4ff0-99d4-b7f173521f16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d60c8e1-e4a8-4ff0-99d4-b7f173521f16
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d60c8e1-e4a8-4ff0-99d4-b7f173521f16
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-922137e3-8f84-4059-b6cb-46171b661c06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-922137e3-8f84-4059-b6cb-46171b661c06
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-922137e3-8f84-4059-b6cb-46171b661c06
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-922137e3-8f84-4059-b6cb-46171b661c06"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-22bcb5b3-d915-4ff3-91d4-5c092e9f4213

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22bcb5b3-d915-4ff3-91d4-5c092e9f4213
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22bcb5b3-d915-4ff3-91d4-5c092e9f4213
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-22bcb5b3-d915-4ff3-91d4-5c092e9f4213"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-17371db4-6bd1-490b-83c2-7430d1760e02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17371db4-6bd1-490b-83c2-7430d1760e02
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17371db4-6bd1-490b-83c2-7430d1760e02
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-17371db4-6bd1-490b-83c2-7430d1760e02"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b09b686-3283-423e-af3d-5649675bb6ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b09b686-3283-423e-af3d-5649675bb6ce
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b09b686-3283-423e-af3d-5649675bb6ce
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5b09b686-3283-423e-af3d-5649675bb6ce"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-018493c9-01f3-413a-a021-3219641b39e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-018493c9-01f3-413a-a021-3219641b39e5
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-018493c9-01f3-413a-a021-3219641b39e5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-018493c9-01f3-413a-a021-3219641b39e5"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd300310-1648-4bcf-8285-6224ee2da8db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd300310-1648-4bcf-8285-6224ee2da8db
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd300310-1648-4bcf-8285-6224ee2da8db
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bd300310-1648-4bcf-8285-6224ee2da8db"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c134676-570b-4217-b30e-a62e7eaf085c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c134676-570b-4217-b30e-a62e7eaf085c
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c134676-570b-4217-b30e-a62e7eaf085c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2c134676-570b-4217-b30e-a62e7eaf085c"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-f120f475-4096-4d94-bb72-b8ff0824459f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f120f475-4096-4d94-bb72-b8ff0824459f
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f120f475-4096-4d94-bb72-b8ff0824459f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f120f475-4096-4d94-bb72-b8ff0824459f"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-951342b4-4764-410f-bce0-174aa09ce6f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-951342b4-4764-410f-bce0-174aa09ce6f8
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-951342b4-4764-410f-bce0-174aa09ce6f8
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-951342b4-4764-410f-bce0-174aa09ce6f8"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-2452c962-055e-487f-8a27-a4c8e77bd701

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2452c962-055e-487f-8a27-a4c8e77bd701
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2452c962-055e-487f-8a27-a4c8e77bd701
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2452c962-055e-487f-8a27-a4c8e77bd701"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d6fc1d8-f5bf-4db6-a783-a1096cf5fb85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d6fc1d8-f5bf-4db6-a783-a1096cf5fb85
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d6fc1d8-f5bf-4db6-a783-a1096cf5fb85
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5d6fc1d8-f5bf-4db6-a783-a1096cf5fb85"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-86d75a12-ffd6-4b61-8130-39a0231385f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86d75a12-ffd6-4b61-8130-39a0231385f5
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86d75a12-ffd6-4b61-8130-39a0231385f5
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-86d75a12-ffd6-4b61-8130-39a0231385f5"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4eeab05-5b80-406e-a8f5-bd24e1077c05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4eeab05-5b80-406e-a8f5-bd24e1077c05
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4eeab05-5b80-406e-a8f5-bd24e1077c05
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b4eeab05-5b80-406e-a8f5-bd24e1077c05"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-3753e12f-ca18-45d9-9031-81bba1a4e993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3753e12f-ca18-45d9-9031-81bba1a4e993
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3753e12f-ca18-45d9-9031-81bba1a4e993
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3753e12f-ca18-45d9-9031-81bba1a4e993"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-18f75580-b8ec-495c-9b12-01db35774a76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18f75580-b8ec-495c-9b12-01db35774a76
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18f75580-b8ec-495c-9b12-01db35774a76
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-18f75580-b8ec-495c-9b12-01db35774a76"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-7987eccb-77b7-4801-8c3f-8ab7106d6a05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7987eccb-77b7-4801-8c3f-8ab7106d6a05
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7987eccb-77b7-4801-8c3f-8ab7106d6a05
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7987eccb-77b7-4801-8c3f-8ab7106d6a05"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-51620b09-7ed9-4a37-80e7-392cd2db552b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51620b09-7ed9-4a37-80e7-392cd2db552b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51620b09-7ed9-4a37-80e7-392cd2db552b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-51620b09-7ed9-4a37-80e7-392cd2db552b"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-c703b7a4-2222-4c5d-a821-d3bd9cd46376

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c703b7a4-2222-4c5d-a821-d3bd9cd46376
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c703b7a4-2222-4c5d-a821-d3bd9cd46376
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c703b7a4-2222-4c5d-a821-d3bd9cd46376"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6891a1f-4613-483e-8236-3ec0d11fd110

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6891a1f-4613-483e-8236-3ec0d11fd110
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6891a1f-4613-483e-8236-3ec0d11fd110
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

{"id":"acc_47889460-9272-477d-b4eb-aed975020e5b","handle":"qa-94c1d38d7934","displayName":"QA 94c1d38d7934","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.104263739Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2869984d-2d06-432d-b672-46558c0ee857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2869984d-2d06-432d-b672-46558c0ee857
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2869984d-2d06-432d-b672-46558c0ee857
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
correlation: qa-4f674f77-5482-4f1a-9e58-52f5a35cb643

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f674f77-5482-4f1a-9e58-52f5a35cb643
Content-Type: application/json

--- request body ---
{"handle":"qa-94c1d38d7934","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f674f77-5482-4f1a-9e58-52f5a35cb643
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f674f77-5482-4f1a-9e58-52f5a35cb643"}
```
