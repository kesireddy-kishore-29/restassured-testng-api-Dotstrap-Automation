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
| 1 | `POST /v1/accounts` | 201 | 408 | `qa-e48a1e9e-cf42-4bc0-a987-b3341f73a14d` |
| 6 | `POST /v1/auth/token` | 200 | 79 | `qa-8c0b9784-6525-4e10-a107-e04822e47983` |
| 5 | `POST /v1/auth/token` | 200 | 92 | `qa-6ac4af64-d6a2-4d4e-ae37-b00c1d562081` |
| 8 | `POST /v1/auth/token` | 200 | 81 | `qa-85a995ab-27ec-4141-933a-9767e9294e30` |
| 9 | `POST /v1/auth/token` | 200 | 74 | `qa-3d707815-b894-45a1-9f3c-24f641dd9d21` |
| 2 | `POST /v1/auth/token` | 200 | 120 | `qa-b246b2ba-be26-4ba6-a56c-629c7c8cdc64` |
| 10 | `POST /v1/auth/token` | 200 | 84 | `qa-4f4714ac-c73a-4e8a-8372-f5819f2c6f11` |
| 7 | `POST /v1/auth/token` | 200 | 109 | `qa-fe7eb75e-4d0e-42f8-a387-8a95170e6567` |
| 11 | `POST /v1/auth/token` | 200 | 85 | `qa-dd74427e-b2e9-4d1e-bb30-ba1bd0f2bfb1` |
| 3 | `POST /v1/auth/token` | 200 | 130 | `qa-54a9a34b-089b-4453-a0eb-63794e64e9b4` |
| 4 | `POST /v1/auth/token` | 200 | 132 | `qa-e02ba18e-86fe-4536-ac67-30a32bb731b9` |
| 18 | `POST /v1/credits/purchases` | 201 | 47 | `qa-d7c5225f-4c2d-4b95-9148-dc6368807468` |
| 12 | `POST /v1/credits/purchases` | 201 | 70 | `qa-78ed0908-26ed-493a-92f6-16702e39323e` |
| 15 | `POST /v1/credits/purchases` | 201 | 61 | `qa-b154ba33-b3d8-4203-9e33-60732623e3de` |
| 13 | `POST /v1/credits/purchases` | 201 | 67 | `qa-84cfe798-1642-4fee-b8e6-49d71d56a732` |
| 17 | `POST /v1/credits/purchases` | 201 | 57 | `qa-018f1df1-47b4-4df9-935d-f346fa44ba7f` |
| 16 | `POST /v1/credits/purchases` | 201 | 63 | `qa-1013312b-4d4e-4084-acb1-7cf2658c960a` |
| 14 | `POST /v1/credits/purchases` | 201 | 61 | `qa-31aa415d-a676-4f71-ad93-b1cf93206ebe` |
| 21 | `POST /v1/credits/purchases` | 201 | 37 | `qa-9709beb9-ecea-4118-9503-e9681db222db` |
| 19 | `POST /v1/credits/purchases` | 201 | 50 | `qa-68df93b1-1821-40ae-9043-274ef15e8d1a` |
| 20 | `POST /v1/credits/purchases` | 201 | 44 | `qa-b911f25f-96a7-4a87-aa43-9d5d099cdc57` |
| 22 | `POST /v1/auth/token` | 200 | 45 | `qa-d1854eee-8027-4e26-a28e-b5f6003c50d5` |
| 23 | `GET /v1/credits/ledger` | 200 | 65 | `qa-42143545-3b28-47ba-b6fd-50664170c5a3` |
| 24 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-dc02b961-653d-4bec-aefb-84b3a4fa10d5` |
| 25 | `POST /v1/auth/token` | 401 | 22 | `qa-9a94148e-bc50-4d79-bfb5-2e7fc5385c20` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e48a1e9e-cf42-4bc0-a987-b3341f73a14d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e48a1e9e-cf42-4bc0-a987-b3341f73a14d
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","displayName":"QA 2146c5c3fcac","password":"****","region":"us"}

--- response: 201 in 408 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e48a1e9e-cf42-4bc0-a987-b3341f73a14d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-2146c5c3fcac
X-Served-Region: us
Content-Length: 181

{"id":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511","handle":"qa-2146c5c3fcac","displayName":"QA 2146c5c3fcac","region":"us","role":"user","createdAt":"2027-01-01T09:55:08.274830267Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8c0b9784-6525-4e10-a107-e04822e47983

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c0b9784-6525-4e10-a107-e04822e47983
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 79 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c0b9784-6525-4e10-a107-e04822e47983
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6ac4af64-d6a2-4d4e-ae37-b00c1d562081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ac4af64-d6a2-4d4e-ae37-b00c1d562081
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 92 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ac4af64-d6a2-4d4e-ae37-b00c1d562081
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-85a995ab-27ec-4141-933a-9767e9294e30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85a995ab-27ec-4141-933a-9767e9294e30
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 81 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-85a995ab-27ec-4141-933a-9767e9294e30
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3d707815-b894-45a1-9f3c-24f641dd9d21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d707815-b894-45a1-9f3c-24f641dd9d21
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 74 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d707815-b894-45a1-9f3c-24f641dd9d21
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b246b2ba-be26-4ba6-a56c-629c7c8cdc64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b246b2ba-be26-4ba6-a56c-629c7c8cdc64
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 120 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b246b2ba-be26-4ba6-a56c-629c7c8cdc64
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-4f4714ac-c73a-4e8a-8372-f5819f2c6f11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f4714ac-c73a-4e8a-8372-f5819f2c6f11
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 84 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f4714ac-c73a-4e8a-8372-f5819f2c6f11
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-fe7eb75e-4d0e-42f8-a387-8a95170e6567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe7eb75e-4d0e-42f8-a387-8a95170e6567
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 109 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe7eb75e-4d0e-42f8-a387-8a95170e6567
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-dd74427e-b2e9-4d1e-bb30-ba1bd0f2bfb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd74427e-b2e9-4d1e-bb30-ba1bd0f2bfb1
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 85 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd74427e-b2e9-4d1e-bb30-ba1bd0f2bfb1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-54a9a34b-089b-4453-a0eb-63794e64e9b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54a9a34b-089b-4453-a0eb-63794e64e9b4
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 130 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-54a9a34b-089b-4453-a0eb-63794e64e9b4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e02ba18e-86fe-4536-ac67-30a32bb731b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e02ba18e-86fe-4536-ac67-30a32bb731b9
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 132 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e02ba18e-86fe-4536-ac67-30a32bb731b9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d7c5225f-4c2d-4b95-9148-dc6368807468

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d9537edd684c424491e1490a3183a26e
X-Correlation-Id: qa-d7c5225f-4c2d-4b95-9148-dc6368807468
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 47 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7c5225f-4c2d-4b95-9148-dc6368807468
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
Location: /v1/credits/purchases/pur_192fa209-2064-4529-a436-83158e337cd9
Content-Length: 144

{"id":"pur_192fa209-2064-4529-a436-83158e337cd9","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.986561887Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-78ed0908-26ed-493a-92f6-16702e39323e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7e097d250ba640e4a0a78849f4bf0d1f
X-Correlation-Id: qa-78ed0908-26ed-493a-92f6-16702e39323e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 70 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-78ed0908-26ed-493a-92f6-16702e39323e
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
Location: /v1/credits/purchases/pur_95998249-ac24-43fe-9353-291aa6cc7a8a
Content-Length: 144

{"id":"pur_95998249-ac24-43fe-9353-291aa6cc7a8a","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2027-01-01T09:55:08.990764360Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b154ba33-b3d8-4203-9e33-60732623e3de

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7bc1c79da1b945c4bfd3b99224f1d6f4
X-Correlation-Id: qa-b154ba33-b3d8-4203-9e33-60732623e3de
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b154ba33-b3d8-4203-9e33-60732623e3de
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
Location: /v1/credits/purchases/pur_e82f87a7-fb50-4dfe-8bad-63723e0e2e33
Content-Length: 144

{"id":"pur_e82f87a7-fb50-4dfe-8bad-63723e0e2e33","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2027-01-01T09:55:08.989332425Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-84cfe798-1642-4fee-b8e6-49d71d56a732

--- request headers ---
Accept: application/json
Idempotency-Key: qa-11d0de9cf2c34e2385a8356318ea60f0
X-Correlation-Id: qa-84cfe798-1642-4fee-b8e6-49d71d56a732
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 67 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-84cfe798-1642-4fee-b8e6-49d71d56a732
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
Location: /v1/credits/purchases/pur_91996a77-ae23-4ce4-b8af-70efb7f680f2
Content-Length: 144

{"id":"pur_91996a77-ae23-4ce4-b8af-70efb7f680f2","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2027-01-01T09:55:08.990989383Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-018f1df1-47b4-4df9-935d-f346fa44ba7f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e14f1548bbfa441c9a2d2790b50f44e1
X-Correlation-Id: qa-018f1df1-47b4-4df9-935d-f346fa44ba7f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 57 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-018f1df1-47b4-4df9-935d-f346fa44ba7f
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
Location: /v1/credits/purchases/pur_4d320e7a-4637-4efc-b8b4-2c2258957594
Content-Length: 144

{"id":"pur_4d320e7a-4637-4efc-b8b4-2c2258957594","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2027-01-01T09:55:08.996584358Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1013312b-4d4e-4084-acb1-7cf2658c960a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-428edc01004e477eb67d67241c5bd6d1
X-Correlation-Id: qa-1013312b-4d4e-4084-acb1-7cf2658c960a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 63 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1013312b-4d4e-4084-acb1-7cf2658c960a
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
Location: /v1/credits/purchases/pur_e7430f3e-87e7-419f-8a55-ebd85673d6e8
Content-Length: 144

{"id":"pur_e7430f3e-87e7-419f-8a55-ebd85673d6e8","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2027-01-01T09:55:08.995842236Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-31aa415d-a676-4f71-ad93-b1cf93206ebe

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b0eeecfd3d964587be40aa9d241fc68f
X-Correlation-Id: qa-31aa415d-a676-4f71-ad93-b1cf93206ebe
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-31aa415d-a676-4f71-ad93-b1cf93206ebe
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
Location: /v1/credits/purchases/pur_823444c1-4ff8-4671-91a2-4f9cc090dc44
Content-Length: 144

{"id":"pur_823444c1-4ff8-4671-91a2-4f9cc090dc44","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2027-01-01T09:55:08.990327260Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9709beb9-ecea-4118-9503-e9681db222db

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a90c3e0b36664902837c1ca962f9ce77
X-Correlation-Id: qa-9709beb9-ecea-4118-9503-e9681db222db
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-9709beb9-ecea-4118-9503-e9681db222db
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
Location: /v1/credits/purchases/pur_b1994431-a1cf-4d22-b628-87d986edaab2
Content-Length: 144

{"id":"pur_b1994431-a1cf-4d22-b628-87d986edaab2","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2027-01-01T09:55:08.987945439Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-68df93b1-1821-40ae-9043-274ef15e8d1a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a2042b4080f9487fb1da0fce3a3cfad3
X-Correlation-Id: qa-68df93b1-1821-40ae-9043-274ef15e8d1a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 50 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-68df93b1-1821-40ae-9043-274ef15e8d1a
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
Location: /v1/credits/purchases/pur_b5598672-e4f3-468e-9f7b-a6d1d37de9d5
Content-Length: 144

{"id":"pur_b5598672-e4f3-468e-9f7b-a6d1d37de9d5","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2027-01-01T09:55:08.989725027Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b911f25f-96a7-4a87-aa43-9d5d099cdc57

--- request headers ---
Accept: application/json
Idempotency-Key: qa-912f9ff1091e406a85a98170a84a82d2
X-Correlation-Id: qa-b911f25f-96a7-4a87-aa43-9d5d099cdc57
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 44 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b911f25f-96a7-4a87-aa43-9d5d099cdc57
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
Location: /v1/credits/purchases/pur_86d75fc4-d715-42f2-bbf0-0843420fd1cf
Content-Length: 145

{"id":"pur_86d75fc4-d715-42f2-bbf0-0843420fd1cf","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2027-01-01T09:55:09.003122074Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-d1854eee-8027-4e26-a28e-b5f6003c50d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1854eee-8027-4e26-a28e-b5f6003c50d5
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1854eee-8027-4e26-a28e-b5f6003c50d5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_396a79d5-203f-454f-87fc-1ba7fbe53511"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-42143545-3b28-47ba-b6fd-50664170c5a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42143545-3b28-47ba-b6fd-50664170c5a3
Content-Type: application/json

--- response: 200 in 65 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-42143545-3b28-47ba-b6fd-50664170c5a3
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

{"items":[{"id":"led_5611e819-eda4-4e08-a810-f0fee7fa624b","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-01T09:55:08.274842610Z"},{"id":"led_ec733037-a94a-4847-87e3-abb952c9f68b","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_192fa209-2064-4529-a436-83158e337cd9","createdAt":"2027-01-01T09:55:08.986561887Z"},{"id":"led_99e567ea-6141-4728-8153-bfabcc2c414b","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_b1994431-a1cf-4d22-b628-87d986edaab2","createdAt":"2027-01-01T09:55:08.987945439Z"},{"id":"led_1201e915-95d0-4325-b733-122fc0b24b48","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_e82f87a7-fb50-4dfe-8bad-63723e0e2e33","createdAt":"2027-01-01T09:55:08.989332425Z"},{"id":"led_e5d72c5f-2e57-4103-a475-0d7989544714","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_b5598672-e4f3-468e-9f7b-a6d1d37de9d5","createdAt":"2027-01-01T09:55:08.989725027Z"},{"id":"led_fb69826b-72d1-4e90-acd6-6a319c0201ec","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_823444c1-4ff8-4671-91a2-4f9cc090dc44","createdAt":"2027-01-01T09:55:08.990327260Z"},{"id":"led_0731a617-6434-467b-9e07-463d00c02572","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_95998249-ac24-43fe-9353-291aa6cc7a8a","createdAt":"2027-01-01T09:55:08.990764360Z"},{"id":"led_3d20db84-2c92-4d99-98d7-cb62a00e54fb","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_91996a77-ae23-4ce4-b8af-70efb7f680f2","createdAt":"2027-01-01T09:55:08.990989383Z"},{"id":"led_68340c68-a11f-4508-abb6-e3d05dc91a58","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_e7430f3e-87e7-419f-8a55-ebd85673d6e8","createdAt":"2027-01-01T09:55:08.995842236Z"},{"id":"led_1f858c5f-7bd2-49b0-94f9-5d3a48f15eb5","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_4d320e7a-4637-4efc-b8b4-2c2258957594","createdAt":"2027-01-01T09:55:08.996584358Z"},{"id":"led_6e0347f3-e527-4b9f-b8e0-196d034d3884","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_86d75fc4-d715-42f2-bbf0-0843420fd1cf","createdAt":"2027-01-01T09:55:09.003122074Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dc02b961-653d-4bec-aefb-84b3a4fa10d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc02b961-653d-4bec-aefb-84b3a4fa10d5
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dc02b961-653d-4bec-aefb-84b3a4fa10d5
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
correlation: qa-9a94148e-bc50-4d79-bfb5-2e7fc5385c20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a94148e-bc50-4d79-bfb5-2e7fc5385c20
Content-Type: application/json

--- request body ---
{"handle":"qa-2146c5c3fcac","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a94148e-bc50-4d79-bfb5-2e7fc5385c20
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9a94148e-bc50-4d79-bfb5-2e7fc5385c20"}
```
