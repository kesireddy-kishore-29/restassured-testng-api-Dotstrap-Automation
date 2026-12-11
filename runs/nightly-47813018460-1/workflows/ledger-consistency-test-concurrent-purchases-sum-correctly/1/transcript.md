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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-411b6135-e74a-4d79-adbd-2698d62275aa` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-9e07d971-0c8f-4195-be7a-98fe4e80be8e` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-dba6ec98-2802-4d21-b286-99d9bb523d47` |
| 9 | `POST /v1/auth/token` | 200 | 38 | `qa-23814a9e-8b5e-4824-81f3-99608dc828e3` |
| 4 | `POST /v1/auth/token` | 200 | 51 | `qa-0dba072b-c350-4acc-aab5-f566dfaa2fe0` |
| 7 | `POST /v1/auth/token` | 200 | 41 | `qa-c9dfd9a6-63d8-4357-936f-12a3b6649d22` |
| 5 | `POST /v1/auth/token` | 200 | 55 | `qa-33423acb-1a36-4c36-8539-979f8e77c108` |
| 6 | `POST /v1/auth/token` | 200 | 72 | `qa-d88f6725-c469-49a4-b687-eeda52466684` |
| 8 | `POST /v1/auth/token` | 200 | 81 | `qa-15d22bee-45ce-43a4-9637-13c40df45cec` |
| 11 | `POST /v1/auth/token` | 200 | 71 | `qa-191b6772-0462-4b61-b127-6252396ea099` |
| 10 | `POST /v1/auth/token` | 200 | 87 | `qa-32de07bd-fdd5-456f-96b7-f860b7d02741` |
| 15 | `POST /v1/credits/purchases` | 201 | 26 | `qa-a6faf643-1a59-4ccf-96a8-47113a46bd43` |
| 16 | `POST /v1/credits/purchases` | 201 | 26 | `qa-e8d65c39-9491-40ac-81e8-5bc7a1005e68` |
| 12 | `POST /v1/credits/purchases` | 201 | 38 | `qa-f5fc09ea-cd8e-4608-b269-d9ac45bf204f` |
| 13 | `POST /v1/credits/purchases` | 201 | 36 | `qa-015850f9-c57e-4465-8b4e-3f21824ec6c6` |
| 14 | `POST /v1/credits/purchases` | 201 | 36 | `qa-81dbac01-adc7-4967-b18c-5770f7473488` |
| 18 | `POST /v1/credits/purchases` | 201 | 16 | `qa-a292742f-32c2-43ea-bb63-544972409823` |
| 17 | `POST /v1/credits/purchases` | 201 | 39 | `qa-14f01e4e-0e7b-4493-9972-99cc7d4658ed` |
| 21 | `POST /v1/credits/purchases` | 201 | 12 | `qa-5aece08c-d0f5-48ee-9273-0221f98064e7` |
| 19 | `POST /v1/credits/purchases` | 201 | 25 | `qa-6697791f-1e6e-4f64-845b-00c8ba399238` |
| 20 | `POST /v1/credits/purchases` | 201 | 25 | `qa-6379eb3f-4bcc-4ad6-9775-d204b37e1f30` |
| 22 | `POST /v1/auth/token` | 200 | 21 | `qa-a9d12873-c5b4-4afa-b650-15e70bda8296` |
| 23 | `GET /v1/credits/ledger` | 200 | 44 | `qa-9ae1375b-87d0-4c64-bf77-f2e0d3d5280c` |
| 24 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-c5573695-2131-4c8b-9e95-2c2cd9f1581e` |
| 25 | `POST /v1/auth/token` | 401 | 15 | `qa-627e903f-984f-44c5-874a-aca573b97837` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-411b6135-e74a-4d79-adbd-2698d62275aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-411b6135-e74a-4d79-adbd-2698d62275aa
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","displayName":"QA 69fd63d1b518","password":"****","region":"us"}

--- response: 201 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-411b6135-e74a-4d79-adbd-2698d62275aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-69fd63d1b518
X-Served-Region: us
Content-Length: 181

{"id":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40","handle":"qa-69fd63d1b518","displayName":"QA 69fd63d1b518","region":"us","role":"user","createdAt":"2026-12-07T11:44:50.894346239Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9e07d971-0c8f-4195-be7a-98fe4e80be8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e07d971-0c8f-4195-be7a-98fe4e80be8e
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e07d971-0c8f-4195-be7a-98fe4e80be8e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dba6ec98-2802-4d21-b286-99d9bb523d47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dba6ec98-2802-4d21-b286-99d9bb523d47
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 49 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-dba6ec98-2802-4d21-b286-99d9bb523d47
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-23814a9e-8b5e-4824-81f3-99608dc828e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23814a9e-8b5e-4824-81f3-99608dc828e3
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-23814a9e-8b5e-4824-81f3-99608dc828e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-0dba072b-c350-4acc-aab5-f566dfaa2fe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dba072b-c350-4acc-aab5-f566dfaa2fe0
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 51 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dba072b-c350-4acc-aab5-f566dfaa2fe0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-c9dfd9a6-63d8-4357-936f-12a3b6649d22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9dfd9a6-63d8-4357-936f-12a3b6649d22
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 41 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9dfd9a6-63d8-4357-936f-12a3b6649d22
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-33423acb-1a36-4c36-8539-979f8e77c108

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33423acb-1a36-4c36-8539-979f8e77c108
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 55 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-33423acb-1a36-4c36-8539-979f8e77c108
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d88f6725-c469-49a4-b687-eeda52466684

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d88f6725-c469-49a4-b687-eeda52466684
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 72 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d88f6725-c469-49a4-b687-eeda52466684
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-15d22bee-45ce-43a4-9637-13c40df45cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15d22bee-45ce-43a4-9637-13c40df45cec
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 81 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-15d22bee-45ce-43a4-9637-13c40df45cec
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-191b6772-0462-4b61-b127-6252396ea099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-191b6772-0462-4b61-b127-6252396ea099
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 71 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-191b6772-0462-4b61-b127-6252396ea099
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-32de07bd-fdd5-456f-96b7-f860b7d02741

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32de07bd-fdd5-456f-96b7-f860b7d02741
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 87 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-32de07bd-fdd5-456f-96b7-f860b7d02741
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a6faf643-1a59-4ccf-96a8-47113a46bd43

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5b38d32a60544348a01c97671956bc30
X-Correlation-Id: qa-a6faf643-1a59-4ccf-96a8-47113a46bd43
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6faf643-1a59-4ccf-96a8-47113a46bd43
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
Location: /v1/credits/purchases/pur_714fc321-c723-4d3a-9711-abe02a0468c6
Content-Length: 144

{"id":"pur_714fc321-c723-4d3a-9711-abe02a0468c6","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-07T11:44:51.031388237Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e8d65c39-9491-40ac-81e8-5bc7a1005e68

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cc9d60a37cdb4d2abfdd8e8c8e4c5959
X-Correlation-Id: qa-e8d65c39-9491-40ac-81e8-5bc7a1005e68
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8d65c39-9491-40ac-81e8-5bc7a1005e68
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
Location: /v1/credits/purchases/pur_b6e8626d-3e17-4b13-93b4-2e210c1df485
Content-Length: 144

{"id":"pur_b6e8626d-3e17-4b13-93b4-2e210c1df485","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-07T11:44:51.033949147Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f5fc09ea-cd8e-4608-b269-d9ac45bf204f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cdfd322d312f408fa2ca6d322a6e7c64
X-Correlation-Id: qa-f5fc09ea-cd8e-4608-b269-d9ac45bf204f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5fc09ea-cd8e-4608-b269-d9ac45bf204f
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
Location: /v1/credits/purchases/pur_1b6fe02f-d15f-4630-89c9-8524b8de99df
Content-Length: 144

{"id":"pur_1b6fe02f-d15f-4630-89c9-8524b8de99df","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-07T11:44:51.035613351Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-015850f9-c57e-4465-8b4e-3f21824ec6c6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f0860ab59ea24441a3d458c425335222
X-Correlation-Id: qa-015850f9-c57e-4465-8b4e-3f21824ec6c6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-015850f9-c57e-4465-8b4e-3f21824ec6c6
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
Location: /v1/credits/purchases/pur_d1a14dd8-09dc-4e6d-906d-d7d753f4bba4
Content-Length: 144

{"id":"pur_d1a14dd8-09dc-4e6d-906d-d7d753f4bba4","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:51.029657357Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-81dbac01-adc7-4967-b18c-5770f7473488

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ff844a39e5a24b86bd805db67b530d9e
X-Correlation-Id: qa-81dbac01-adc7-4967-b18c-5770f7473488
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-81dbac01-adc7-4967-b18c-5770f7473488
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
Location: /v1/credits/purchases/pur_c755ed15-6fe5-4d0f-98d7-aca21edb0f4d
Content-Length: 144

{"id":"pur_c755ed15-6fe5-4d0f-98d7-aca21edb0f4d","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-07T11:44:51.036198513Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a292742f-32c2-43ea-bb63-544972409823

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b150222940c547e78f620bcbe50436fa
X-Correlation-Id: qa-a292742f-32c2-43ea-bb63-544972409823
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a292742f-32c2-43ea-bb63-544972409823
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
Location: /v1/credits/purchases/pur_885cf6ba-0479-4104-be14-dc57c4fcfbd0
Content-Length: 144

{"id":"pur_885cf6ba-0479-4104-be14-dc57c4fcfbd0","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-07T11:44:51.040303219Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-14f01e4e-0e7b-4493-9972-99cc7d4658ed

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f47fc50e529f47738adcfe550e52981c
X-Correlation-Id: qa-14f01e4e-0e7b-4493-9972-99cc7d4658ed
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 39 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-14f01e4e-0e7b-4493-9972-99cc7d4658ed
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
Location: /v1/credits/purchases/pur_d2d5e13d-0c7d-4b67-9c12-5a0fc560550d
Content-Length: 144

{"id":"pur_d2d5e13d-0c7d-4b67-9c12-5a0fc560550d","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-07T11:44:51.047594786Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5aece08c-d0f5-48ee-9273-0221f98064e7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-225843978aad4ae790b227fa876135ac
X-Correlation-Id: qa-5aece08c-d0f5-48ee-9273-0221f98064e7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-5aece08c-d0f5-48ee-9273-0221f98064e7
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
Location: /v1/credits/purchases/pur_8f6e7827-e927-48d9-bba6-b25bb2d2f240
Content-Length: 144

{"id":"pur_8f6e7827-e927-48d9-bba6-b25bb2d2f240","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-07T11:44:51.059041249Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6697791f-1e6e-4f64-845b-00c8ba399238

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b40d905f9cc479c8dc12e4ab20a3f00
X-Correlation-Id: qa-6697791f-1e6e-4f64-845b-00c8ba399238
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6697791f-1e6e-4f64-845b-00c8ba399238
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
Location: /v1/credits/purchases/pur_d5db73cb-2358-4ecc-b013-f106b546d4e2
Content-Length: 144

{"id":"pur_d5db73cb-2358-4ecc-b013-f106b546d4e2","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-07T11:44:51.065079073Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6379eb3f-4bcc-4ad6-9775-d204b37e1f30

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e1ee7712afe4c2d9e951fbfaa63e462
X-Correlation-Id: qa-6379eb3f-4bcc-4ad6-9775-d204b37e1f30
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6379eb3f-4bcc-4ad6-9775-d204b37e1f30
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
Location: /v1/credits/purchases/pur_0c50ca67-2091-4abe-8ef5-07114f27f77a
Content-Length: 145

{"id":"pur_0c50ca67-2091-4abe-8ef5-07114f27f77a","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-07T11:44:51.065632857Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-a9d12873-c5b4-4afa-b650-15e70bda8296

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9d12873-c5b4-4afa-b650-15e70bda8296
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9d12873-c5b4-4afa-b650-15e70bda8296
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dd3dd2d-3756-4cbf-a62b-23f4592ead40"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-9ae1375b-87d0-4c64-bf77-f2e0d3d5280c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ae1375b-87d0-4c64-bf77-f2e0d3d5280c
Content-Type: application/json

--- response: 200 in 44 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ae1375b-87d0-4c64-bf77-f2e0d3d5280c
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
Content-Length: 765

{"items":[{"id":"led_829a56a7-2d2a-445a-8e2a-64a38461748d","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-07T11:44:50.894359152Z"},{"id":"led_216a0d25-cd7e-4a0f-9dd2-c2a95df729b7","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_d1a14dd8-09dc-4e6d-906d-d7d753f4bba4","createdAt":"2026-12-07T11:44:51.029657357Z"},{"id":"led_c7355bf6-b3bd-4408-b8f9-63d1f38b8f49","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_714fc321-c723-4d3a-9711-abe02a0468c6","createdAt":"2026-12-07T11:44:51.031388237Z"},{"id":"led_d721eb8d-eac8-43e4-b46d-08b5bea61f5f","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_b6e8626d-3e17-4b13-93b4-2e210c1df485","createdAt":"2026-12-07T11:44:51.033949147Z"},{"id":"led_d5f81baf-27ae-4840-bbce-3e66ad8c2156","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_1b6fe02f-d15f-4630-89c9-8524b8de99df","createdAt":"2026-12-07T11:44:51.035613351Z"},{"id":"led_f9168a50-f1f0-49bf-88d5-4f1db2eeaf01","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_c755ed15-6fe5-4d0f-98d7-aca21edb0f4d","createdAt":"2026-12-07T11:44:51.036198513Z"},{"id":"led_94f4f859-8bde-4078-bfbb-aa5051d5ccf6","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_885cf6ba-0479-4104-be14-dc57c4fcfbd0","createdAt":"2026-12-07T11:44:51.040303219Z"},{"id":"led_3e967d13-73f2-4d1f-bf47-4c853667a4c8","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_d2d5e13d-0c7d-4b67-9c12-5a0fc560550d","createdAt":"2026-12-07T11:44:51.047594786Z"},{"id":"led_c816c557-3e4b-473d-892d-189b8d71b25a","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_8f6e7827-e927-48d9-bba6-b25bb2d2f240","createdAt":"2026-12-07T11:44:51.059041249Z"},{"id":"led_3f8d5de8-bf5a-4e3b-8186-796cdc362789","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_d5db73cb-2358-4ecc-b013-f106b546d4e2","createdAt":"2026-12-07T11:44:51.065079073Z"},{"id":"led_4e24204b-b438-420f-978f-b816a059d945","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_0c50ca67-2091-4abe-8ef5-07114f27f77a","createdAt":"2026-12-07T11:44:51.065632857Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c5573695-2131-4c8b-9e95-2c2cd9f1581e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5573695-2131-4c8b-9e95-2c2cd9f1581e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c5573695-2131-4c8b-9e95-2c2cd9f1581e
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
correlation: qa-627e903f-984f-44c5-874a-aca573b97837

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-627e903f-984f-44c5-874a-aca573b97837
Content-Type: application/json

--- request body ---
{"handle":"qa-69fd63d1b518","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-627e903f-984f-44c5-874a-aca573b97837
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-627e903f-984f-44c5-874a-aca573b97837"}
```
