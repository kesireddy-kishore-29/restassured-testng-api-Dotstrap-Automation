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
| 1 | `POST /v1/accounts` | 201 | 62 | `qa-ad707dea-fa16-4e57-996d-709bfa20bf8a` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-f41be45c-6cd0-44e4-976f-7557ec60ef25` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-2bda2ad0-0331-4ebe-b25e-09be4b36a8ec` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-cae242c9-2497-46b7-aedb-696d9e5ed6e8` |
| 5 | `POST /v1/auth/token` | 200 | 49 | `qa-a24e597b-a744-42a0-ab0b-aed2860ac3a8` |
| 8 | `POST /v1/auth/token` | 200 | 58 | `qa-72157b9b-4991-4902-a3c0-0df1db89d3d3` |
| 4 | `POST /v1/auth/token` | 200 | 71 | `qa-acbba704-cfab-498c-95c3-197d7e94ccd2` |
| 11 | `POST /v1/auth/token` | 200 | 58 | `qa-eb36e7cc-1b3f-43a8-9cc3-0b9c8a78ebfa` |
| 10 | `POST /v1/auth/token` | 200 | 62 | `qa-3992ee5b-6310-4c4e-bf19-7fdb5bd49448` |
| 9 | `POST /v1/auth/token` | 200 | 74 | `qa-39dfc422-16fe-4a4b-9388-a4a97efdc917` |
| 7 | `POST /v1/auth/token` | 200 | 79 | `qa-6c4fc81d-b5f4-47dc-91d1-cbe3b58f24fa` |
| 15 | `POST /v1/credits/purchases` | 201 | 30 | `qa-b260d1fe-6477-43d2-a04d-49fe62374755` |
| 17 | `POST /v1/credits/purchases` | 201 | 26 | `qa-ab9f3274-2a1f-4e34-a2cf-1a7722b17454` |
| 18 | `POST /v1/credits/purchases` | 201 | 20 | `qa-87dd214e-46a6-4af6-9df1-13c72e515f9b` |
| 12 | `POST /v1/credits/purchases` | 201 | 59 | `qa-d9fc72c9-cd32-4aab-bb45-53d9e4e0c258` |
| 16 | `POST /v1/credits/purchases` | 201 | 33 | `qa-40c5af3f-3194-411b-8070-bfea90459767` |
| 14 | `POST /v1/credits/purchases` | 201 | 45 | `qa-699f71df-f376-4d5c-ad67-8b6a87e5b85a` |
| 13 | `POST /v1/credits/purchases` | 201 | 63 | `qa-7c80e6c5-7294-4b24-8227-3f9bb4b548d5` |
| 19 | `POST /v1/credits/purchases` | 201 | 26 | `qa-67dd5f82-0ecf-4479-abf1-0fe3dcb03879` |
| 20 | `POST /v1/credits/purchases` | 201 | 20 | `qa-ad3d96ce-d369-40eb-bbb5-3c2b3c138c9b` |
| 21 | `POST /v1/credits/purchases` | 201 | 30 | `qa-40369020-75b9-46dd-a67d-bdd7ce52dd66` |
| 22 | `POST /v1/auth/token` | 200 | 32 | `qa-aa459d97-e117-4a88-8707-48ea66593a99` |
| 23 | `GET /v1/credits/ledger` | 200 | 58 | `qa-3626f157-9174-49c4-905e-4d72b3ad0098` |
| 24 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-3f039c28-b019-4100-9316-0ef23dd0f2d5` |
| 25 | `POST /v1/auth/token` | 401 | 14 | `qa-b6e1d93a-18d4-4167-9a07-98177a609088` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ad707dea-fa16-4e57-996d-709bfa20bf8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad707dea-fa16-4e57-996d-709bfa20bf8a
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","displayName":"QA 740728c2ad98","password":"****","region":"us"}

--- response: 201 in 62 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad707dea-fa16-4e57-996d-709bfa20bf8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-740728c2ad98
X-Served-Region: us
Content-Length: 181

{"id":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0","handle":"qa-740728c2ad98","displayName":"QA 740728c2ad98","region":"us","role":"user","createdAt":"2026-12-17T08:35:50.256514240Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f41be45c-6cd0-44e4-976f-7557ec60ef25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f41be45c-6cd0-44e4-976f-7557ec60ef25
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f41be45c-6cd0-44e4-976f-7557ec60ef25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2bda2ad0-0331-4ebe-b25e-09be4b36a8ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bda2ad0-0331-4ebe-b25e-09be4b36a8ec
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bda2ad0-0331-4ebe-b25e-09be4b36a8ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cae242c9-2497-46b7-aedb-696d9e5ed6e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cae242c9-2497-46b7-aedb-696d9e5ed6e8
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 53 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-cae242c9-2497-46b7-aedb-696d9e5ed6e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a24e597b-a744-42a0-ab0b-aed2860ac3a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a24e597b-a744-42a0-ab0b-aed2860ac3a8
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a24e597b-a744-42a0-ab0b-aed2860ac3a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-72157b9b-4991-4902-a3c0-0df1db89d3d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72157b9b-4991-4902-a3c0-0df1db89d3d3
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-72157b9b-4991-4902-a3c0-0df1db89d3d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-acbba704-cfab-498c-95c3-197d7e94ccd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acbba704-cfab-498c-95c3-197d7e94ccd2
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 71 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-acbba704-cfab-498c-95c3-197d7e94ccd2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-eb36e7cc-1b3f-43a8-9cc3-0b9c8a78ebfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb36e7cc-1b3f-43a8-9cc3-0b9c8a78ebfa
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb36e7cc-1b3f-43a8-9cc3-0b9c8a78ebfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-3992ee5b-6310-4c4e-bf19-7fdb5bd49448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3992ee5b-6310-4c4e-bf19-7fdb5bd49448
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-3992ee5b-6310-4c4e-bf19-7fdb5bd49448
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-39dfc422-16fe-4a4b-9388-a4a97efdc917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39dfc422-16fe-4a4b-9388-a4a97efdc917
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 74 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-39dfc422-16fe-4a4b-9388-a4a97efdc917
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-6c4fc81d-b5f4-47dc-91d1-cbe3b58f24fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c4fc81d-b5f4-47dc-91d1-cbe3b58f24fa
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 79 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c4fc81d-b5f4-47dc-91d1-cbe3b58f24fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b260d1fe-6477-43d2-a04d-49fe62374755

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e01cc6ba47dc4be28727b51c19b3e928
X-Correlation-Id: qa-b260d1fe-6477-43d2-a04d-49fe62374755
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b260d1fe-6477-43d2-a04d-49fe62374755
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
Location: /v1/credits/purchases/pur_6c426a50-bd41-4800-9206-45ac76a4e08b
Content-Length: 144

{"id":"pur_6c426a50-bd41-4800-9206-45ac76a4e08b","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-17T08:35:50.435057766Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ab9f3274-2a1f-4e34-a2cf-1a7722b17454

--- request headers ---
Accept: application/json
Idempotency-Key: qa-62c71c17c80d404b830432a4c519ddf7
X-Correlation-Id: qa-ab9f3274-2a1f-4e34-a2cf-1a7722b17454
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab9f3274-2a1f-4e34-a2cf-1a7722b17454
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
Location: /v1/credits/purchases/pur_57fdf82b-f40d-4b2f-b7ad-dbf2e58b6021
Content-Length: 144

{"id":"pur_57fdf82b-f40d-4b2f-b7ad-dbf2e58b6021","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-17T08:35:50.437817531Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-87dd214e-46a6-4af6-9df1-13c72e515f9b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-37b05a1a91a24ec3b4fdb1f68576eb61
X-Correlation-Id: qa-87dd214e-46a6-4af6-9df1-13c72e515f9b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-87dd214e-46a6-4af6-9df1-13c72e515f9b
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
Location: /v1/credits/purchases/pur_5d7738c3-b14f-4041-a8d9-410ccd028b94
Content-Length: 144

{"id":"pur_5d7738c3-b14f-4041-a8d9-410ccd028b94","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-17T08:35:50.436467096Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d9fc72c9-cd32-4aab-bb45-53d9e4e0c258

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ba4c1af5d1d845209561bb9c5145db47
X-Correlation-Id: qa-d9fc72c9-cd32-4aab-bb45-53d9e4e0c258
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 59 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9fc72c9-cd32-4aab-bb45-53d9e4e0c258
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
Location: /v1/credits/purchases/pur_f3830dd7-0971-4bdf-906e-1217fff16c81
Content-Length: 144

{"id":"pur_f3830dd7-0971-4bdf-906e-1217fff16c81","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:50.417151015Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-40c5af3f-3194-411b-8070-bfea90459767

--- request headers ---
Accept: application/json
Idempotency-Key: qa-92326f61f2a14c33919bfcd435dde59c
X-Correlation-Id: qa-40c5af3f-3194-411b-8070-bfea90459767
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 33 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-40c5af3f-3194-411b-8070-bfea90459767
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
Location: /v1/credits/purchases/pur_06a89c3e-5f1e-4404-ac0c-26551b1aa6a9
Content-Length: 144

{"id":"pur_06a89c3e-5f1e-4404-ac0c-26551b1aa6a9","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-17T08:35:50.436482007Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-699f71df-f376-4d5c-ad67-8b6a87e5b85a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a805c90c2c7d4019a8b7dd84c64a511b
X-Correlation-Id: qa-699f71df-f376-4d5c-ad67-8b6a87e5b85a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 45 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-699f71df-f376-4d5c-ad67-8b6a87e5b85a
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
Location: /v1/credits/purchases/pur_c013608b-e978-461e-a35f-9160ce2d4007
Content-Length: 144

{"id":"pur_c013608b-e978-461e-a35f-9160ce2d4007","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-17T08:35:50.426163273Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7c80e6c5-7294-4b24-8227-3f9bb4b548d5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-480c8dfdf85c4f37b7e30392d7611702
X-Correlation-Id: qa-7c80e6c5-7294-4b24-8227-3f9bb4b548d5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 63 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c80e6c5-7294-4b24-8227-3f9bb4b548d5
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
Location: /v1/credits/purchases/pur_3e572652-1294-4f24-8f2e-fc5f85b6d2fd
Content-Length: 144

{"id":"pur_3e572652-1294-4f24-8f2e-fc5f85b6d2fd","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-17T08:35:50.418490695Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-67dd5f82-0ecf-4479-abf1-0fe3dcb03879

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8a06c4cd2d38444eab7ff1e2271ac422
X-Correlation-Id: qa-67dd5f82-0ecf-4479-abf1-0fe3dcb03879
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-67dd5f82-0ecf-4479-abf1-0fe3dcb03879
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
Location: /v1/credits/purchases/pur_3944641f-bbdd-43c7-aa62-a0aab13225c7
Content-Length: 144

{"id":"pur_3944641f-bbdd-43c7-aa62-a0aab13225c7","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-17T08:35:50.442124823Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ad3d96ce-d369-40eb-bbb5-3c2b3c138c9b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f54a53ddc4684a42bfd9a811090afcc2
X-Correlation-Id: qa-ad3d96ce-d369-40eb-bbb5-3c2b3c138c9b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad3d96ce-d369-40eb-bbb5-3c2b3c138c9b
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
Location: /v1/credits/purchases/pur_1ae79043-469b-440b-8e70-ec0459a85649
Content-Length: 144

{"id":"pur_1ae79043-469b-440b-8e70-ec0459a85649","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-17T08:35:50.445707188Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-40369020-75b9-46dd-a67d-bdd7ce52dd66

--- request headers ---
Accept: application/json
Idempotency-Key: qa-907624a75797446a998c866b931760af
X-Correlation-Id: qa-40369020-75b9-46dd-a67d-bdd7ce52dd66
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-40369020-75b9-46dd-a67d-bdd7ce52dd66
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
Location: /v1/credits/purchases/pur_0e34a682-ea41-40d1-b5a5-3926de2f4b6c
Content-Length: 145

{"id":"pur_0e34a682-ea41-40d1-b5a5-3926de2f4b6c","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-17T08:35:50.462299661Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-aa459d97-e117-4a88-8707-48ea66593a99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa459d97-e117-4a88-8707-48ea66593a99
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa459d97-e117-4a88-8707-48ea66593a99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06b2fb1a-6191-44d3-b0b8-10047adf1ad0"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3626f157-9174-49c4-905e-4d72b3ad0098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3626f157-9174-49c4-905e-4d72b3ad0098
Content-Type: application/json

--- response: 200 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-3626f157-9174-49c4-905e-4d72b3ad0098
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
Content-Length: 760

{"items":[{"id":"led_a7d37b3f-88f2-4d08-b5ac-33110cc5d8e9","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-17T08:35:50.256531562Z"},{"id":"led_0de7f118-a7f5-4422-8395-59e2d05dc1a9","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_f3830dd7-0971-4bdf-906e-1217fff16c81","createdAt":"2026-12-17T08:35:50.417151015Z"},{"id":"led_cbb701c5-567f-4930-9eeb-4879dcc4f34a","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_3e572652-1294-4f24-8f2e-fc5f85b6d2fd","createdAt":"2026-12-17T08:35:50.418490695Z"},{"id":"led_679a0a46-5100-4a18-9bb7-aa82c07c175e","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_c013608b-e978-461e-a35f-9160ce2d4007","createdAt":"2026-12-17T08:35:50.426163273Z"},{"id":"led_e8614165-dc6b-4435-9b5b-dd5c4986e4d4","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_6c426a50-bd41-4800-9206-45ac76a4e08b","createdAt":"2026-12-17T08:35:50.435057766Z"},{"id":"led_f1a1ba23-cec2-4430-a5b3-73b39fb51995","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_5d7738c3-b14f-4041-a8d9-410ccd028b94","createdAt":"2026-12-17T08:35:50.436467096Z"},{"id":"led_ae50b1ad-8535-498c-81f2-c0a98eca2b83","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_57fdf82b-f40d-4b2f-b7ad-dbf2e58b6021","createdAt":"2026-12-17T08:35:50.437817531Z"},{"id":"led_c057abc8-9504-4145-9568-39f89d1c6259","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_06a89c3e-5f1e-4404-ac0c-26551b1aa6a9","createdAt":"2026-12-17T08:35:50.436482007Z"},{"id":"led_efe2a4cf-499d-4529-813c-7426dd2b3e2e","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_3944641f-bbdd-43c7-aa62-a0aab13225c7","createdAt":"2026-12-17T08:35:50.442124823Z"},{"id":"led_a86f0f0c-81fb-49c0-8a93-c8a8f203f576","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_1ae79043-469b-440b-8e70-ec0459a85649","createdAt":"2026-12-17T08:35:50.445707188Z"},{"id":"led_acf92066-bf05-47b6-af5d-e3408d21fd34","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_0e34a682-ea41-40d1-b5a5-3926de2f4b6c","createdAt":"2026-12-17T08:35:50.462299661Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3f039c28-b019-4100-9316-0ef23dd0f2d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f039c28-b019-4100-9316-0ef23dd0f2d5
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3f039c28-b019-4100-9316-0ef23dd0f2d5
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
correlation: qa-b6e1d93a-18d4-4167-9a07-98177a609088

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6e1d93a-18d4-4167-9a07-98177a609088
Content-Type: application/json

--- request body ---
{"handle":"qa-740728c2ad98","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6e1d93a-18d4-4167-9a07-98177a609088
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b6e1d93a-18d4-4167-9a07-98177a609088"}
```
