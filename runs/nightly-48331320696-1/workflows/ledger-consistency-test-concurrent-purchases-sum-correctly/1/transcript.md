# Transcript: Ten concurrent purchases are all counted, exactly once

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.LedgerConsistencyTest#concurrentPurchasesSumCorrectly` |
| Features | FEAT-LEDGER-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 25 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 410 | `qa-98066eed-a8dd-49d3-9674-d2f03a36e173` |
| 7 | `POST /v1/auth/token` | 200 | 43 | `qa-2dca05b7-a1bd-4e45-804a-e0540f46e0a6` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-ef208538-d29c-4d97-83f9-37b01a4c30f2` |
| 10 | `POST /v1/auth/token` | 200 | 37 | `qa-7d12dcab-e051-4f4b-8309-53d3c2a2566f` |
| 8 | `POST /v1/auth/token` | 200 | 39 | `qa-592a9e03-4902-4ac2-8d55-0992c7e54723` |
| 11 | `POST /v1/auth/token` | 200 | 36 | `qa-41011129-a008-4aef-beb7-8f6e183b5dd6` |
| 9 | `POST /v1/auth/token` | 200 | 37 | `qa-e3afc8c6-8ab7-4ab8-8fbb-82c269a4ee72` |
| 5 | `POST /v1/auth/token` | 200 | 56 | `qa-56e892b1-f79a-431c-bf81-5234bb3f0db4` |
| 4 | `POST /v1/auth/token` | 200 | 65 | `qa-126ea7da-5d92-4c66-9710-f25be3955aea` |
| 2 | `POST /v1/auth/token` | 200 | 82 | `qa-77cc58db-cf59-490a-a241-c451b51a5882` |
| 3 | `POST /v1/auth/token` | 200 | 78 | `qa-5689128d-b3d3-48b2-b304-157595de089d` |
| 12 | `POST /v1/credits/purchases` | 201 | 65 | `qa-e31cd16e-af28-46bb-80ab-976d4261988b` |
| 15 | `POST /v1/credits/purchases` | 201 | 62 | `qa-236105a2-5471-4a3b-a628-8401439bf11c` |
| 19 | `POST /v1/credits/purchases` | 201 | 52 | `qa-7107e2eb-b84f-4c4b-b2f3-f047c102b38b` |
| 13 | `POST /v1/credits/purchases` | 201 | 67 | `qa-44dae546-8343-46d8-9562-2064290c6948` |
| 16 | `POST /v1/credits/purchases` | 201 | 64 | `qa-e50f7372-6a95-4fc4-a4c9-baffdb24208a` |
| 20 | `POST /v1/credits/purchases` | 201 | 49 | `qa-f471481d-9834-4c80-b0d9-7324cd67d563` |
| 14 | `POST /v1/credits/purchases` | 201 | 66 | `qa-e54c44f8-bb56-4fd3-835b-f886235efda1` |
| 17 | `POST /v1/credits/purchases` | 201 | 63 | `qa-bfec1cd2-d8d5-480b-bb67-4e97c09c2786` |
| 21 | `POST /v1/credits/purchases` | 201 | 42 | `qa-27a4a70f-8082-4a2d-9537-d4d1bf949199` |
| 18 | `POST /v1/credits/purchases` | 201 | 59 | `qa-d4de3409-681f-4b08-b9c6-948530456ec2` |
| 22 | `POST /v1/auth/token` | 200 | 23 | `qa-7853fd8a-843d-4e8e-b04b-8214e68ae1b5` |
| 23 | `GET /v1/credits/ledger` | 200 | 31 | `qa-959d8f03-52ff-4c14-b58d-7a234467ec06` |
| 24 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-05651340-5802-499f-bee3-1baf9efcdd05` |
| 25 | `POST /v1/auth/token` | 401 | 10 | `qa-76dbc59d-fd88-4030-9156-57ba4d51cd76` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-98066eed-a8dd-49d3-9674-d2f03a36e173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98066eed-a8dd-49d3-9674-d2f03a36e173
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","displayName":"QA a101de0248d7","password":"****","region":"us"}

--- response: 201 in 410 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-98066eed-a8dd-49d3-9674-d2f03a36e173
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
Location: /v1/accounts/qa-a101de0248d7
X-Served-Region: us
Content-Length: 181

{"id":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143","handle":"qa-a101de0248d7","displayName":"QA a101de0248d7","region":"us","role":"user","createdAt":"2026-12-09T15:03:24.305873976Z"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-2dca05b7-a1bd-4e45-804a-e0540f46e0a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dca05b7-a1bd-4e45-804a-e0540f46e0a6
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 43 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dca05b7-a1bd-4e45-804a-e0540f46e0a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ef208538-d29c-4d97-83f9-37b01a4c30f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef208538-d29c-4d97-83f9-37b01a4c30f2
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 46 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef208538-d29c-4d97-83f9-37b01a4c30f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7d12dcab-e051-4f4b-8309-53d3c2a2566f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d12dcab-e051-4f4b-8309-53d3c2a2566f
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 37 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d12dcab-e051-4f4b-8309-53d3c2a2566f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-592a9e03-4902-4ac2-8d55-0992c7e54723

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-592a9e03-4902-4ac2-8d55-0992c7e54723
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-592a9e03-4902-4ac2-8d55-0992c7e54723
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-41011129-a008-4aef-beb7-8f6e183b5dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41011129-a008-4aef-beb7-8f6e183b5dd6
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 36 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-41011129-a008-4aef-beb7-8f6e183b5dd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-e3afc8c6-8ab7-4ab8-8fbb-82c269a4ee72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3afc8c6-8ab7-4ab8-8fbb-82c269a4ee72
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 37 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3afc8c6-8ab7-4ab8-8fbb-82c269a4ee72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-56e892b1-f79a-431c-bf81-5234bb3f0db4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56e892b1-f79a-431c-bf81-5234bb3f0db4
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 56 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-56e892b1-f79a-431c-bf81-5234bb3f0db4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-126ea7da-5d92-4c66-9710-f25be3955aea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-126ea7da-5d92-4c66-9710-f25be3955aea
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 65 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-126ea7da-5d92-4c66-9710-f25be3955aea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-77cc58db-cf59-490a-a241-c451b51a5882

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77cc58db-cf59-490a-a241-c451b51a5882
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 82 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-77cc58db-cf59-490a-a241-c451b51a5882
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5689128d-b3d3-48b2-b304-157595de089d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5689128d-b3d3-48b2-b304-157595de089d
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 78 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5689128d-b3d3-48b2-b304-157595de089d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e31cd16e-af28-46bb-80ab-976d4261988b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e68f1180b98240188842a4b055d3b16e
X-Correlation-Id: qa-e31cd16e-af28-46bb-80ab-976d4261988b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 65 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e31cd16e-af28-46bb-80ab-976d4261988b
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_6365bfd0-a690-4347-9cc3-7610fae3f783
Content-Length: 144

{"id":"pur_6365bfd0-a690-4347-9cc3-7610fae3f783","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-09T15:03:24.847116171Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-236105a2-5471-4a3b-a628-8401439bf11c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5a7a3e6e99fe42a6b10a7109ebcfa158
X-Correlation-Id: qa-236105a2-5471-4a3b-a628-8401439bf11c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 62 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-236105a2-5471-4a3b-a628-8401439bf11c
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_78d0ed10-4faa-41e4-8408-9a2e18955b0f
Content-Length: 144

{"id":"pur_78d0ed10-4faa-41e4-8408-9a2e18955b0f","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-09T15:03:24.845774701Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7107e2eb-b84f-4c4b-b2f3-f047c102b38b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ea282a553cb54f9182ba16479055efff
X-Correlation-Id: qa-7107e2eb-b84f-4c4b-b2f3-f047c102b38b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 52 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7107e2eb-b84f-4c4b-b2f3-f047c102b38b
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_c2437a66-41eb-400b-8893-71760d4be461
Content-Length: 144

{"id":"pur_c2437a66-41eb-400b-8893-71760d4be461","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-09T15:03:24.846799301Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-44dae546-8343-46d8-9562-2064290c6948

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7c264152176f4ec5b379571d081174a8
X-Correlation-Id: qa-44dae546-8343-46d8-9562-2064290c6948
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 67 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-44dae546-8343-46d8-9562-2064290c6948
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_c22dee3a-469d-4cef-ab86-bd69e9bc3bb0
Content-Length: 144

{"id":"pur_c22dee3a-469d-4cef-ab86-bd69e9bc3bb0","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-09T15:03:24.847232263Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e50f7372-6a95-4fc4-a4c9-baffdb24208a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cb6df5e9a0a44e4193515168c4ecfe22
X-Correlation-Id: qa-e50f7372-6a95-4fc4-a4c9-baffdb24208a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 64 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e50f7372-6a95-4fc4-a4c9-baffdb24208a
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_af9429ec-d3d1-498a-b039-1d84efb81644
Content-Length: 144

{"id":"pur_af9429ec-d3d1-498a-b039-1d84efb81644","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-09T15:03:24.847042848Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f471481d-9834-4c80-b0d9-7324cd67d563

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ca0fc3834ef64ab88b28488674a954cc
X-Correlation-Id: qa-f471481d-9834-4c80-b0d9-7324cd67d563
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 49 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f471481d-9834-4c80-b0d9-7324cd67d563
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_d51c0850-fdad-4398-9db8-ce7461b6658a
Content-Length: 144

{"id":"pur_d51c0850-fdad-4398-9db8-ce7461b6658a","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-09T15:03:24.846780925Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e54c44f8-bb56-4fd3-835b-f886235efda1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-494dac641340437cb92de723665e4d14
X-Correlation-Id: qa-e54c44f8-bb56-4fd3-835b-f886235efda1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 66 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e54c44f8-bb56-4fd3-835b-f886235efda1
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_15de9469-8c5b-4c14-b839-5851cafb2ddf
Content-Length: 145

{"id":"pur_15de9469-8c5b-4c14-b839-5851cafb2ddf","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-09T15:03:24.855603233Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-bfec1cd2-d8d5-480b-bb67-4e97c09c2786

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b8ca898188d74b1395d62284518766c2
X-Correlation-Id: qa-bfec1cd2-d8d5-480b-bb67-4e97c09c2786
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 63 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfec1cd2-d8d5-480b-bb67-4e97c09c2786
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_6889770f-7707-4ea9-b686-e5599e6ba604
Content-Length: 144

{"id":"pur_6889770f-7707-4ea9-b686-e5599e6ba604","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-09T15:03:24.846929006Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-27a4a70f-8082-4a2d-9537-d4d1bf949199

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3b25d973e7af46b8b330985999bfc639
X-Correlation-Id: qa-27a4a70f-8082-4a2d-9537-d4d1bf949199
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 42 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-27a4a70f-8082-4a2d-9537-d4d1bf949199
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_ed08439f-725a-4998-a460-1528470a7a30
Content-Length: 144

{"id":"pur_ed08439f-725a-4998-a460-1528470a7a30","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-09T15:03:24.849470381Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d4de3409-681f-4b08-b9c6-948530456ec2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cc7e8a89c8f44183adf0ce14d22f1f81
X-Correlation-Id: qa-d4de3409-681f-4b08-b9c6-948530456ec2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 59 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4de3409-681f-4b08-b9c6-948530456ec2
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_9b4c7a3b-0176-4972-9c56-83111715582d
Content-Length: 144

{"id":"pur_9b4c7a3b-0176-4972-9c56-83111715582d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-09T15:03:24.844838330Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-7853fd8a-843d-4e8e-b04b-8214e68ae1b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7853fd8a-843d-4e8e-b04b-8214e68ae1b5
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7853fd8a-843d-4e8e-b04b-8214e68ae1b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b9e2a-aef2-464b-b26b-fc5a218d3143"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-959d8f03-52ff-4c14-b58d-7a234467ec06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-959d8f03-52ff-4c14-b58d-7a234467ec06
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-959d8f03-52ff-4c14-b58d-7a234467ec06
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
X-Served-Region: us
Content-Encoding: gzip
Content-Length: 759

{"items":[{"id":"led_dcd0bff6-7727-4ba4-97cf-77924d600828","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-09T15:03:24.305889177Z"},{"id":"led_14dba14b-c495-4ec1-9f70-2fcbefee4993","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_9b4c7a3b-0176-4972-9c56-83111715582d","createdAt":"2026-12-09T15:03:24.844838330Z"},{"id":"led_f52ec17b-2dd2-468d-a1d2-c0a5e8cc1cb1","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_78d0ed10-4faa-41e4-8408-9a2e18955b0f","createdAt":"2026-12-09T15:03:24.845774701Z"},{"id":"led_63ce39d8-fb2b-491a-aaac-b3bbeb45529e","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_d51c0850-fdad-4398-9db8-ce7461b6658a","createdAt":"2026-12-09T15:03:24.846780925Z"},{"id":"led_137f81d9-c005-401a-a089-3cb79688ac44","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_c2437a66-41eb-400b-8893-71760d4be461","createdAt":"2026-12-09T15:03:24.846799301Z"},{"id":"led_cd3b0670-84f7-49f0-9c2a-f080df22f67e","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_6889770f-7707-4ea9-b686-e5599e6ba604","createdAt":"2026-12-09T15:03:24.846929006Z"},{"id":"led_3e47024c-1a7a-4c11-8637-1dd9bd340eb6","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_af9429ec-d3d1-498a-b039-1d84efb81644","createdAt":"2026-12-09T15:03:24.847042848Z"},{"id":"led_3f49532d-2f1e-4d3a-8c55-a3e7e9092e55","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_6365bfd0-a690-4347-9cc3-7610fae3f783","createdAt":"2026-12-09T15:03:24.847116171Z"},{"id":"led_32fa3b11-3380-47f3-bf8d-7e3549d57b99","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_c22dee3a-469d-4cef-ab86-bd69e9bc3bb0","createdAt":"2026-12-09T15:03:24.847232263Z"},{"id":"led_d31b4169-d20b-441b-8c5f-91bcd958c52a","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_ed08439f-725a-4998-a460-1528470a7a30","createdAt":"2026-12-09T15:03:24.849470381Z"},{"id":"led_b5a80438-ddcd-4279-a9c3-75d3c6f2b32d","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_15de9469-8c5b-4c14-b839-5851cafb2ddf","createdAt":"2026-12-09T15:03:24.855603233Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05651340-5802-499f-bee3-1baf9efcdd05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05651340-5802-499f-bee3-1baf9efcdd05
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05651340-5802-499f-bee3-1baf9efcdd05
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
X-Served-Region: us
```

## 25. POST /v1/auth/token

```text
#25 POST http://localhost:7070/v1/auth/token
correlation: qa-76dbc59d-fd88-4030-9156-57ba4d51cd76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76dbc59d-fd88-4030-9156-57ba4d51cd76
Content-Type: application/json

--- request body ---
{"handle":"qa-a101de0248d7","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76dbc59d-fd88-4030-9156-57ba4d51cd76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-76dbc59d-fd88-4030-9156-57ba4d51cd76"}
```
