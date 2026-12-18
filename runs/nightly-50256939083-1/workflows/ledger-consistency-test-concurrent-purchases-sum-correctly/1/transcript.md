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
| 1 | `POST /v1/accounts` | 201 | 300 | `qa-49787cd7-53c1-46bc-b314-85d962a2f0e3` |
| 5 | `POST /v1/auth/token` | 200 | 51 | `qa-e420b49d-50f1-440b-9054-8042616bdc85` |
| 4 | `POST /v1/auth/token` | 200 | 59 | `qa-f5a68fda-c9e2-4bf3-ba04-9cc15a32b4c1` |
| 2 | `POST /v1/auth/token` | 200 | 71 | `qa-6657ef16-4419-4030-a72f-73d9e875ac1f` |
| 9 | `POST /v1/auth/token` | 200 | 32 | `qa-e9b276a7-6048-48d4-88bd-6a9661121df0` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-998553a5-5039-4340-9be1-7d0ae5540d51` |
| 10 | `POST /v1/auth/token` | 200 | 31 | `qa-ffb20578-465e-4d95-a668-587d95e81b9f` |
| 7 | `POST /v1/auth/token` | 200 | 40 | `qa-c8347fac-55e2-4a1f-bc4c-e5f447c4c8d9` |
| 11 | `POST /v1/auth/token` | 200 | 29 | `qa-96990c2d-014d-475d-90c2-d3f583c22670` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-77106993-1776-48a1-ac93-9fe35000a565` |
| 8 | `POST /v1/auth/token` | 200 | 43 | `qa-0ef7b19b-c16b-4f92-80d2-c00f4c63a350` |
| 13 | `POST /v1/credits/purchases` | 201 | 42 | `qa-8cd28088-41e9-4c0f-8e20-98ea1d92d843` |
| 12 | `POST /v1/credits/purchases` | 201 | 50 | `qa-3838c9b0-e944-4e7e-bc89-9940adffc300` |
| 14 | `POST /v1/credits/purchases` | 201 | 41 | `qa-e1893b7c-6a8f-4a3e-991c-1b001a17977c` |
| 15 | `POST /v1/credits/purchases` | 201 | 41 | `qa-f1b1527e-23e0-4421-97e3-f50cc98f3cc5` |
| 18 | `POST /v1/credits/purchases` | 201 | 27 | `qa-b172cb98-bdf1-49e8-a11d-28d3dc4d8492` |
| 16 | `POST /v1/credits/purchases` | 201 | 47 | `qa-89921ed5-f7ec-4041-83b7-2b304334a758` |
| 20 | `POST /v1/credits/purchases` | 201 | 20 | `qa-cd912e40-7633-4fd4-b57a-535ae8fc91c4` |
| 21 | `POST /v1/credits/purchases` | 201 | 22 | `qa-9063669c-96ed-4b73-bdcd-0c0208126b56` |
| 19 | `POST /v1/credits/purchases` | 201 | 46 | `qa-2525f41f-a4ed-4283-81d3-9891daedaf57` |
| 17 | `POST /v1/credits/purchases` | 201 | 53 | `qa-1f569a12-6320-4fa4-9caf-cdd806d489ab` |
| 22 | `POST /v1/auth/token` | 200 | 27 | `qa-8cd06b0c-cac1-4c21-adb2-704e7416e15a` |
| 23 | `GET /v1/credits/ledger` | 200 | 33 | `qa-629bb6d1-8208-45ea-9b96-d5442200a1a4` |
| 24 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-0b03f677-afe7-428c-9a0d-1afaf6365092` |
| 25 | `POST /v1/auth/token` | 401 | 9 | `qa-21c39ed5-c833-4217-9fcb-9a4b50f3d909` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-49787cd7-53c1-46bc-b314-85d962a2f0e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49787cd7-53c1-46bc-b314-85d962a2f0e3
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","displayName":"QA 62557320b80a","password":"****","region":"us"}

--- response: 201 in 300 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-49787cd7-53c1-46bc-b314-85d962a2f0e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-62557320b80a
X-Served-Region: us
Content-Length: 181

{"id":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a","handle":"qa-62557320b80a","displayName":"QA 62557320b80a","region":"us","role":"user","createdAt":"2026-12-18T08:28:07.613178467Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e420b49d-50f1-440b-9054-8042616bdc85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e420b49d-50f1-440b-9054-8042616bdc85
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 51 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e420b49d-50f1-440b-9054-8042616bdc85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f5a68fda-c9e2-4bf3-ba04-9cc15a32b4c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5a68fda-c9e2-4bf3-ba04-9cc15a32b4c1
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 59 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5a68fda-c9e2-4bf3-ba04-9cc15a32b4c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6657ef16-4419-4030-a72f-73d9e875ac1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6657ef16-4419-4030-a72f-73d9e875ac1f
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 71 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-6657ef16-4419-4030-a72f-73d9e875ac1f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-e9b276a7-6048-48d4-88bd-6a9661121df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9b276a7-6048-48d4-88bd-6a9661121df0
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9b276a7-6048-48d4-88bd-6a9661121df0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-998553a5-5039-4340-9be1-7d0ae5540d51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-998553a5-5039-4340-9be1-7d0ae5540d51
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-998553a5-5039-4340-9be1-7d0ae5540d51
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ffb20578-465e-4d95-a668-587d95e81b9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffb20578-465e-4d95-a668-587d95e81b9f
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffb20578-465e-4d95-a668-587d95e81b9f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-c8347fac-55e2-4a1f-bc4c-e5f447c4c8d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8347fac-55e2-4a1f-bc4c-e5f447c4c8d9
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8347fac-55e2-4a1f-bc4c-e5f447c4c8d9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-96990c2d-014d-475d-90c2-d3f583c22670

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96990c2d-014d-475d-90c2-d3f583c22670
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-96990c2d-014d-475d-90c2-d3f583c22670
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-77106993-1776-48a1-ac93-9fe35000a565

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77106993-1776-48a1-ac93-9fe35000a565
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-77106993-1776-48a1-ac93-9fe35000a565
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-0ef7b19b-c16b-4f92-80d2-c00f4c63a350

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ef7b19b-c16b-4f92-80d2-c00f4c63a350
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ef7b19b-c16b-4f92-80d2-c00f4c63a350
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8cd28088-41e9-4c0f-8e20-98ea1d92d843

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0d9e362781f241ebb36f4d555dd2750c
X-Correlation-Id: qa-8cd28088-41e9-4c0f-8e20-98ea1d92d843
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 42 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cd28088-41e9-4c0f-8e20-98ea1d92d843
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
Location: /v1/credits/purchases/pur_fce5a96e-632c-4baf-8a1e-91d6c135751c
Content-Length: 144

{"id":"pur_fce5a96e-632c-4baf-8a1e-91d6c135751c","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-18T08:28:08.106372213Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3838c9b0-e944-4e7e-bc89-9940adffc300

--- request headers ---
Accept: application/json
Idempotency-Key: qa-81b67420eddb4ea1a6aa5504cdf3c3fa
X-Correlation-Id: qa-3838c9b0-e944-4e7e-bc89-9940adffc300
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 50 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3838c9b0-e944-4e7e-bc89-9940adffc300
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
Location: /v1/credits/purchases/pur_035320be-8a26-4a94-944a-5de0b356d4bd
Content-Length: 144

{"id":"pur_035320be-8a26-4a94-944a-5de0b356d4bd","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:08.103307677Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e1893b7c-6a8f-4a3e-991c-1b001a17977c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8b40404f81884a97872517bdf443e358
X-Correlation-Id: qa-e1893b7c-6a8f-4a3e-991c-1b001a17977c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1893b7c-6a8f-4a3e-991c-1b001a17977c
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
Location: /v1/credits/purchases/pur_79ecf794-86a7-4a20-979b-fbcf5f80264b
Content-Length: 144

{"id":"pur_79ecf794-86a7-4a20-979b-fbcf5f80264b","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-18T08:28:08.108823121Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f1b1527e-23e0-4421-97e3-f50cc98f3cc5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b256509b2118401080426af2f49e82cf
X-Correlation-Id: qa-f1b1527e-23e0-4421-97e3-f50cc98f3cc5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1b1527e-23e0-4421-97e3-f50cc98f3cc5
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
Location: /v1/credits/purchases/pur_6feaadf5-fec7-41b7-9adf-eb2217442979
Content-Length: 144

{"id":"pur_6feaadf5-fec7-41b7-9adf-eb2217442979","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-18T08:28:08.105704949Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b172cb98-bdf1-49e8-a11d-28d3dc4d8492

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2f80d9a58cef440ca92c47470a88b985
X-Correlation-Id: qa-b172cb98-bdf1-49e8-a11d-28d3dc4d8492
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b172cb98-bdf1-49e8-a11d-28d3dc4d8492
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
Location: /v1/credits/purchases/pur_d7cc75e3-d545-42aa-8d6d-4dc00b69151f
Content-Length: 144

{"id":"pur_d7cc75e3-d545-42aa-8d6d-4dc00b69151f","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-18T08:28:08.117549831Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-89921ed5-f7ec-4041-83b7-2b304334a758

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8112e85ae46a4a8ea54f9528c8f0f034
X-Correlation-Id: qa-89921ed5-f7ec-4041-83b7-2b304334a758
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 47 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-89921ed5-f7ec-4041-83b7-2b304334a758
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
Location: /v1/credits/purchases/pur_afaaeb4e-750a-43a8-8807-420a560b28d1
Content-Length: 144

{"id":"pur_afaaeb4e-750a-43a8-8807-420a560b28d1","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-18T08:28:08.122857715Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cd912e40-7633-4fd4-b57a-535ae8fc91c4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8ac1bf25a31c4684ac2b812640e2104c
X-Correlation-Id: qa-cd912e40-7633-4fd4-b57a-535ae8fc91c4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd912e40-7633-4fd4-b57a-535ae8fc91c4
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
Location: /v1/credits/purchases/pur_1f1769a0-f502-40d1-bb51-a6cab9c05b82
Content-Length: 144

{"id":"pur_1f1769a0-f502-40d1-bb51-a6cab9c05b82","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-18T08:28:08.131872145Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9063669c-96ed-4b73-bdcd-0c0208126b56

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a94a7826a7ac4c25a12c2cb21c48387c
X-Correlation-Id: qa-9063669c-96ed-4b73-bdcd-0c0208126b56
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-9063669c-96ed-4b73-bdcd-0c0208126b56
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
Location: /v1/credits/purchases/pur_da9d4de6-3895-48a6-9e44-974dc32b9a9b
Content-Length: 144

{"id":"pur_da9d4de6-3895-48a6-9e44-974dc32b9a9b","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-18T08:28:08.131977787Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2525f41f-a4ed-4283-81d3-9891daedaf57

--- request headers ---
Accept: application/json
Idempotency-Key: qa-be2992fd5c144075a743a2e9f3f1e718
X-Correlation-Id: qa-2525f41f-a4ed-4283-81d3-9891daedaf57
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 46 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2525f41f-a4ed-4283-81d3-9891daedaf57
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
Location: /v1/credits/purchases/pur_47507295-e499-4c25-b60b-aedea57ba823
Content-Length: 144

{"id":"pur_47507295-e499-4c25-b60b-aedea57ba823","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-18T08:28:08.136363095Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1f569a12-6320-4fa4-9caf-cdd806d489ab

--- request headers ---
Accept: application/json
Idempotency-Key: qa-abcc9c7597e54f038bc1239dcce2a2c4
X-Correlation-Id: qa-1f569a12-6320-4fa4-9caf-cdd806d489ab
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f569a12-6320-4fa4-9caf-cdd806d489ab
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
Location: /v1/credits/purchases/pur_836f2c85-7085-4631-b8cc-2aca036d7e96
Content-Length: 145

{"id":"pur_836f2c85-7085-4631-b8cc-2aca036d7e96","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-18T08:28:08.142651189Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-8cd06b0c-cac1-4c21-adb2-704e7416e15a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cd06b0c-cac1-4c21-adb2-704e7416e15a
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cd06b0c-cac1-4c21-adb2-704e7416e15a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ffdfa45-5ce6-40cc-87ea-7956cd8cc83a"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-629bb6d1-8208-45ea-9b96-d5442200a1a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-629bb6d1-8208-45ea-9b96-d5442200a1a4
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-629bb6d1-8208-45ea-9b96-d5442200a1a4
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
Content-Length: 763

{"items":[{"id":"led_0ea0a632-33e9-4116-a4d6-4b0a956cfc40","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-18T08:28:07.613189279Z"},{"id":"led_b5a7b759-dc26-4aea-8c76-400ab425fdc4","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_035320be-8a26-4a94-944a-5de0b356d4bd","createdAt":"2026-12-18T08:28:08.103307677Z"},{"id":"led_ee6d9397-a58c-4484-b541-36ce74c56103","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_6feaadf5-fec7-41b7-9adf-eb2217442979","createdAt":"2026-12-18T08:28:08.105704949Z"},{"id":"led_55132262-0bab-4975-9cda-f2911d23f2c2","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_fce5a96e-632c-4baf-8a1e-91d6c135751c","createdAt":"2026-12-18T08:28:08.106372213Z"},{"id":"led_cfffc9e0-6290-4991-b98f-d3a8de67e9b6","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_79ecf794-86a7-4a20-979b-fbcf5f80264b","createdAt":"2026-12-18T08:28:08.108823121Z"},{"id":"led_54e95e11-2c40-40ea-a17f-c047215ac8c4","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_d7cc75e3-d545-42aa-8d6d-4dc00b69151f","createdAt":"2026-12-18T08:28:08.117549831Z"},{"id":"led_28be5cab-b1a6-44c8-950c-074283e38876","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_afaaeb4e-750a-43a8-8807-420a560b28d1","createdAt":"2026-12-18T08:28:08.122857715Z"},{"id":"led_b1e2256e-736d-4608-b643-aa4025e0d4d8","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_1f1769a0-f502-40d1-bb51-a6cab9c05b82","createdAt":"2026-12-18T08:28:08.131872145Z"},{"id":"led_afcf8dec-f678-4b5e-aab1-e7b7aac3df54","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_da9d4de6-3895-48a6-9e44-974dc32b9a9b","createdAt":"2026-12-18T08:28:08.131977787Z"},{"id":"led_4b575766-9cd2-4f02-b469-d5fee35b5ebb","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_47507295-e499-4c25-b60b-aedea57ba823","createdAt":"2026-12-18T08:28:08.136363095Z"},{"id":"led_7237d237-b05f-4880-a302-595010989829","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_836f2c85-7085-4631-b8cc-2aca036d7e96","createdAt":"2026-12-18T08:28:08.142651189Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b03f677-afe7-428c-9a0d-1afaf6365092

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b03f677-afe7-428c-9a0d-1afaf6365092
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b03f677-afe7-428c-9a0d-1afaf6365092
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
correlation: qa-21c39ed5-c833-4217-9fcb-9a4b50f3d909

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21c39ed5-c833-4217-9fcb-9a4b50f3d909
Content-Type: application/json

--- request body ---
{"handle":"qa-62557320b80a","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21c39ed5-c833-4217-9fcb-9a4b50f3d909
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21c39ed5-c833-4217-9fcb-9a4b50f3d909"}
```
