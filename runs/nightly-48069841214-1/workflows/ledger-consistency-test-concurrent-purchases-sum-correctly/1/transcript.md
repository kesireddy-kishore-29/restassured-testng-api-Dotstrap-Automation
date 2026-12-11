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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-9e34a4ff-0c6d-4e28-8d71-3e7975803a24` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-6aede6e3-a3e1-4362-a72c-b64318a578cf` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-3e521678-7f79-489e-8af4-2dea07b8d930` |
| 10 | `POST /v1/auth/token` | 200 | 41 | `qa-073dcd6e-65e2-43d3-8e6a-1493ebb139be` |
| 11 | `POST /v1/auth/token` | 200 | 45 | `qa-81c28641-e582-47f5-a69e-e46cd5767219` |
| 9 | `POST /v1/auth/token` | 200 | 51 | `qa-3f4b831a-de52-428c-9dc5-05118c17d686` |
| 4 | `POST /v1/auth/token` | 200 | 69 | `qa-d749f05e-45f4-4218-89de-1ec3dd0c1d19` |
| 7 | `POST /v1/auth/token` | 200 | 67 | `qa-7227af57-0ad2-4baf-89f2-e64dc62a5530` |
| 5 | `POST /v1/auth/token` | 200 | 71 | `qa-b25c1a7a-e5b2-4be4-8dbb-73bd1bf5cdca` |
| 6 | `POST /v1/auth/token` | 200 | 71 | `qa-87237a9a-2514-4ae0-a5c5-4b3877ed2443` |
| 8 | `POST /v1/auth/token` | 200 | 71 | `qa-31143526-30e8-48b9-89cb-6c435628b67a` |
| 13 | `POST /v1/credits/purchases` | 201 | 36 | `qa-4d108365-dcd6-4252-b033-4aeb2400b5a5` |
| 15 | `POST /v1/credits/purchases` | 201 | 28 | `qa-c3414183-91d2-4b0f-a3b6-91969139292d` |
| 12 | `POST /v1/credits/purchases` | 201 | 58 | `qa-8f044c69-bfe1-445e-acf5-74d2d6ba235f` |
| 16 | `POST /v1/credits/purchases` | 201 | 35 | `qa-0e410e9a-df65-428b-ad22-e450763f3ad1` |
| 17 | `POST /v1/credits/purchases` | 201 | 27 | `qa-bd5cf008-6e70-41a2-99cf-98cf37d146f0` |
| 14 | `POST /v1/credits/purchases` | 201 | 43 | `qa-6dcd9d22-14fa-4a27-b870-1574866200bc` |
| 18 | `POST /v1/credits/purchases` | 201 | 27 | `qa-512be524-4283-4f2f-839d-479b4c3f7bc6` |
| 19 | `POST /v1/credits/purchases` | 201 | 28 | `qa-c0855712-2e20-4bab-9931-a8a9e378c73c` |
| 21 | `POST /v1/credits/purchases` | 201 | 33 | `qa-728c9a02-ff47-4fbf-9e46-6f1a35898aa1` |
| 20 | `POST /v1/credits/purchases` | 201 | 42 | `qa-d5a562a9-40fd-42c5-857e-405460619ef4` |
| 22 | `POST /v1/auth/token` | 200 | 33 | `qa-2bbbd707-6c29-4afb-ab5a-60187a5df7a1` |
| 23 | `GET /v1/credits/ledger` | 200 | 43 | `qa-dd1741e6-132c-4b4a-a0fb-df8d6bd2b161` |
| 24 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-7e0e3917-da55-4aa4-9784-892e1427e1a0` |
| 25 | `POST /v1/auth/token` | 401 | 14 | `qa-ddcbdeac-1bac-44d7-bd86-b0c83700c2d4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e34a4ff-0c6d-4e28-8d71-3e7975803a24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e34a4ff-0c6d-4e28-8d71-3e7975803a24
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","displayName":"QA 62148069d920","password":"****","region":"us"}

--- response: 201 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e34a4ff-0c6d-4e28-8d71-3e7975803a24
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
Location: /v1/accounts/qa-62148069d920
X-Served-Region: us
Content-Length: 181

{"id":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d","handle":"qa-62148069d920","displayName":"QA 62148069d920","region":"us","role":"user","createdAt":"2026-12-08T13:25:22.168833188Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6aede6e3-a3e1-4362-a72c-b64318a578cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aede6e3-a3e1-4362-a72c-b64318a578cf
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6aede6e3-a3e1-4362-a72c-b64318a578cf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3e521678-7f79-489e-8af4-2dea07b8d930

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e521678-7f79-489e-8af4-2dea07b8d930
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 54 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e521678-7f79-489e-8af4-2dea07b8d930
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-073dcd6e-65e2-43d3-8e6a-1493ebb139be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-073dcd6e-65e2-43d3-8e6a-1493ebb139be
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-073dcd6e-65e2-43d3-8e6a-1493ebb139be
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-81c28641-e582-47f5-a69e-e46cd5767219

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81c28641-e582-47f5-a69e-e46cd5767219
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 45 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-81c28641-e582-47f5-a69e-e46cd5767219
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3f4b831a-de52-428c-9dc5-05118c17d686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f4b831a-de52-428c-9dc5-05118c17d686
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 51 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f4b831a-de52-428c-9dc5-05118c17d686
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d749f05e-45f4-4218-89de-1ec3dd0c1d19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d749f05e-45f4-4218-89de-1ec3dd0c1d19
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 69 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d749f05e-45f4-4218-89de-1ec3dd0c1d19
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-7227af57-0ad2-4baf-89f2-e64dc62a5530

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7227af57-0ad2-4baf-89f2-e64dc62a5530
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 67 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7227af57-0ad2-4baf-89f2-e64dc62a5530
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b25c1a7a-e5b2-4be4-8dbb-73bd1bf5cdca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b25c1a7a-e5b2-4be4-8dbb-73bd1bf5cdca
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 71 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b25c1a7a-e5b2-4be4-8dbb-73bd1bf5cdca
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-87237a9a-2514-4ae0-a5c5-4b3877ed2443

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87237a9a-2514-4ae0-a5c5-4b3877ed2443
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 71 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-87237a9a-2514-4ae0-a5c5-4b3877ed2443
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-31143526-30e8-48b9-89cb-6c435628b67a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31143526-30e8-48b9-89cb-6c435628b67a
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 71 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-31143526-30e8-48b9-89cb-6c435628b67a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4d108365-dcd6-4252-b033-4aeb2400b5a5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d483cd15370f4fbaa2e411872e19e638
X-Correlation-Id: qa-4d108365-dcd6-4252-b033-4aeb2400b5a5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d108365-dcd6-4252-b033-4aeb2400b5a5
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
Location: /v1/credits/purchases/pur_f9cea306-e637-4fbf-ac63-7bab4fb0980b
Content-Length: 144

{"id":"pur_f9cea306-e637-4fbf-ac63-7bab4fb0980b","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-08T13:25:22.297867811Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c3414183-91d2-4b0f-a3b6-91969139292d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a6ed5e579d2f4443976a61d472b30559
X-Correlation-Id: qa-c3414183-91d2-4b0f-a3b6-91969139292d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3414183-91d2-4b0f-a3b6-91969139292d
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
Location: /v1/credits/purchases/pur_1b6f3dd5-2ac0-4938-8298-d31c9465eefa
Content-Length: 144

{"id":"pur_1b6f3dd5-2ac0-4938-8298-d31c9465eefa","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-08T13:25:22.295360949Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8f044c69-bfe1-445e-acf5-74d2d6ba235f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-acfd6d8f3c864599a2130f5a46a10a99
X-Correlation-Id: qa-8f044c69-bfe1-445e-acf5-74d2d6ba235f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 58 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f044c69-bfe1-445e-acf5-74d2d6ba235f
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
Location: /v1/credits/purchases/pur_d8db9421-b86c-476c-8610-cfe381a8bf69
Content-Length: 144

{"id":"pur_d8db9421-b86c-476c-8610-cfe381a8bf69","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:22.293622805Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0e410e9a-df65-428b-ad22-e450763f3ad1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5c8714efcd0d43cf9c2deae9e3fb2b76
X-Correlation-Id: qa-0e410e9a-df65-428b-ad22-e450763f3ad1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e410e9a-df65-428b-ad22-e450763f3ad1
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
Location: /v1/credits/purchases/pur_4f906e8e-bea5-4625-8b0e-8cabf2b7a848
Content-Length: 144

{"id":"pur_4f906e8e-bea5-4625-8b0e-8cabf2b7a848","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-08T13:25:22.312437685Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-bd5cf008-6e70-41a2-99cf-98cf37d146f0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fac087ae66b04446a978ce332dfb5376
X-Correlation-Id: qa-bd5cf008-6e70-41a2-99cf-98cf37d146f0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd5cf008-6e70-41a2-99cf-98cf37d146f0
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
Location: /v1/credits/purchases/pur_a8b05f1d-51d6-4704-b6ab-b363df6ebf3d
Content-Length: 144

{"id":"pur_a8b05f1d-51d6-4704-b6ab-b363df6ebf3d","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-08T13:25:22.314308487Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6dcd9d22-14fa-4a27-b870-1574866200bc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1415a52e4da94c3590f877dbcc840047
X-Correlation-Id: qa-6dcd9d22-14fa-4a27-b870-1574866200bc
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 43 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6dcd9d22-14fa-4a27-b870-1574866200bc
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
Location: /v1/credits/purchases/pur_32182e8a-726d-4977-afea-b3459dcd5c35
Content-Length: 144

{"id":"pur_32182e8a-726d-4977-afea-b3459dcd5c35","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-08T13:25:22.317319106Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-512be524-4283-4f2f-839d-479b4c3f7bc6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4766606466a84456bd8fddd51ce259fb
X-Correlation-Id: qa-512be524-4283-4f2f-839d-479b4c3f7bc6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-512be524-4283-4f2f-839d-479b4c3f7bc6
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
Location: /v1/credits/purchases/pur_bbf5b05c-f73b-4788-ae55-b18930fd1f10
Content-Length: 144

{"id":"pur_bbf5b05c-f73b-4788-ae55-b18930fd1f10","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-08T13:25:22.328754655Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c0855712-2e20-4bab-9931-a8a9e378c73c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d43cf92b51384d648bbc6466c4914cc3
X-Correlation-Id: qa-c0855712-2e20-4bab-9931-a8a9e378c73c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0855712-2e20-4bab-9931-a8a9e378c73c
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
Location: /v1/credits/purchases/pur_47284be9-ce33-4700-9e35-0b0308608e13
Content-Length: 144

{"id":"pur_47284be9-ce33-4700-9e35-0b0308608e13","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-08T13:25:22.327693095Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-728c9a02-ff47-4fbf-9e46-6f1a35898aa1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1e96603a8e994c4d99a9da1b042d7465
X-Correlation-Id: qa-728c9a02-ff47-4fbf-9e46-6f1a35898aa1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-728c9a02-ff47-4fbf-9e46-6f1a35898aa1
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
Location: /v1/credits/purchases/pur_fa831eb7-19af-49fb-bcf4-5b4f6cef5ec5
Content-Length: 145

{"id":"pur_fa831eb7-19af-49fb-bcf4-5b4f6cef5ec5","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-08T13:25:22.336150777Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d5a562a9-40fd-42c5-857e-405460619ef4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-04a0623a0e064954a14479f2c20aa453
X-Correlation-Id: qa-d5a562a9-40fd-42c5-857e-405460619ef4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5a562a9-40fd-42c5-857e-405460619ef4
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
Location: /v1/credits/purchases/pur_52448970-714c-47d6-b29c-f32ddbc0502b
Content-Length: 144

{"id":"pur_52448970-714c-47d6-b29c-f32ddbc0502b","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-08T13:25:22.334950172Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-2bbbd707-6c29-4afb-ab5a-60187a5df7a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bbbd707-6c29-4afb-ab5a-60187a5df7a1
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bbbd707-6c29-4afb-ab5a-60187a5df7a1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e9653e7-ea9d-426f-ba2c-cbbdffb2c84d"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-dd1741e6-132c-4b4a-a0fb-df8d6bd2b161

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd1741e6-132c-4b4a-a0fb-df8d6bd2b161
Content-Type: application/json

--- response: 200 in 43 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd1741e6-132c-4b4a-a0fb-df8d6bd2b161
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

{"items":[{"id":"led_bfc23b42-fbd8-45c7-9f76-ff7c842fbd53","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-08T13:25:22.168848617Z"},{"id":"led_dd2fb31e-fa52-4690-ac9c-c9219e17be7b","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_d8db9421-b86c-476c-8610-cfe381a8bf69","createdAt":"2026-12-08T13:25:22.293622805Z"},{"id":"led_7bf6969a-bfe7-4f70-b268-2ef47ce345b8","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_1b6f3dd5-2ac0-4938-8298-d31c9465eefa","createdAt":"2026-12-08T13:25:22.295360949Z"},{"id":"led_12f054bd-3a3d-4399-9fa7-d9021a825789","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_f9cea306-e637-4fbf-ac63-7bab4fb0980b","createdAt":"2026-12-08T13:25:22.297867811Z"},{"id":"led_51cbf8c1-052e-48b8-8471-b6dc86293091","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_4f906e8e-bea5-4625-8b0e-8cabf2b7a848","createdAt":"2026-12-08T13:25:22.312437685Z"},{"id":"led_2eef8e37-e92f-4cb1-99de-e9aed848e3fb","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_a8b05f1d-51d6-4704-b6ab-b363df6ebf3d","createdAt":"2026-12-08T13:25:22.314308487Z"},{"id":"led_e94eef11-91ab-4924-ba54-4d30a5bc5fb5","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_32182e8a-726d-4977-afea-b3459dcd5c35","createdAt":"2026-12-08T13:25:22.317319106Z"},{"id":"led_74358c2b-3d2d-4e81-bb31-9449845da0e3","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_47284be9-ce33-4700-9e35-0b0308608e13","createdAt":"2026-12-08T13:25:22.327693095Z"},{"id":"led_007071c0-8d7d-4eec-9df4-da3865027e97","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_bbf5b05c-f73b-4788-ae55-b18930fd1f10","createdAt":"2026-12-08T13:25:22.328754655Z"},{"id":"led_6641565f-4b38-4366-a5de-8b010328f6cc","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_52448970-714c-47d6-b29c-f32ddbc0502b","createdAt":"2026-12-08T13:25:22.334950172Z"},{"id":"led_8a0a4c94-0119-42b6-a2e0-794f20d71368","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_fa831eb7-19af-49fb-bcf4-5b4f6cef5ec5","createdAt":"2026-12-08T13:25:22.336150777Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7e0e3917-da55-4aa4-9784-892e1427e1a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e0e3917-da55-4aa4-9784-892e1427e1a0
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7e0e3917-da55-4aa4-9784-892e1427e1a0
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
correlation: qa-ddcbdeac-1bac-44d7-bd86-b0c83700c2d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddcbdeac-1bac-44d7-bd86-b0c83700c2d4
Content-Type: application/json

--- request body ---
{"handle":"qa-62148069d920","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ddcbdeac-1bac-44d7-bd86-b0c83700c2d4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ddcbdeac-1bac-44d7-bd86-b0c83700c2d4"}
```
