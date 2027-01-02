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
| 1 | `POST /v1/accounts` | 201 | 409 | `qa-d8ff7b1b-d693-432b-adad-ebda7bd36b3d` |
| 8 | `POST /v1/auth/token` | 200 | 56 | `qa-dfdea269-a570-49f8-aec3-e13f47d00086` |
| 3 | `POST /v1/auth/token` | 200 | 76 | `qa-57301230-6f91-49e1-a881-d0e7c8aa8f24` |
| 5 | `POST /v1/auth/token` | 200 | 72 | `qa-44316354-527b-4587-8555-ae0364220287` |
| 2 | `POST /v1/auth/token` | 200 | 85 | `qa-ede9066d-6d11-40fb-86c1-4f7e1b844200` |
| 6 | `POST /v1/auth/token` | 200 | 75 | `qa-8fbe875a-482f-4444-87e7-5542c21cb1ac` |
| 10 | `POST /v1/auth/token` | 200 | 42 | `qa-83939ddd-7cb5-4e1a-aad2-98c66b5dc1ee` |
| 4 | `POST /v1/auth/token` | 200 | 84 | `qa-45bb0475-b6ae-484f-9ba4-96cd914b20d6` |
| 9 | `POST /v1/auth/token` | 200 | 62 | `qa-7a01096f-21ce-4ad4-a70b-6e28c9cec432` |
| 11 | `POST /v1/auth/token` | 200 | 46 | `qa-c0bc6fa7-bce3-4562-be9a-49d407f09efd` |
| 7 | `POST /v1/auth/token` | 200 | 96 | `qa-0d4f98f6-5439-48ce-88a5-40a3db8c4a26` |
| 15 | `POST /v1/credits/purchases` | 201 | 58 | `qa-0dfefbf5-347c-4ab4-a6a7-687b09f9eb3f` |
| 20 | `POST /v1/credits/purchases` | 201 | 44 | `qa-af17f95f-853c-48ce-9926-0b851c31f314` |
| 13 | `POST /v1/credits/purchases` | 201 | 69 | `qa-5b9954d5-c2d0-478c-907e-8955efe24eba` |
| 16 | `POST /v1/credits/purchases` | 201 | 48 | `qa-39f43c44-8b47-4866-af40-583c43c8081d` |
| 14 | `POST /v1/credits/purchases` | 201 | 71 | `qa-0d560cda-d9cf-4cef-9643-e680e8e98cf1` |
| 12 | `POST /v1/credits/purchases` | 201 | 73 | `qa-e6187eee-7b95-4b92-bbc2-a11cbf446736` |
| 17 | `POST /v1/credits/purchases` | 201 | 53 | `qa-bfbffd00-3162-4752-9661-5bb1c218191e` |
| 18 | `POST /v1/credits/purchases` | 201 | 53 | `qa-70a96b00-9651-446a-91b6-cf244450fccf` |
| 21 | `POST /v1/credits/purchases` | 201 | 53 | `qa-14a6fb1a-726a-453b-959e-6c568868e8b7` |
| 19 | `POST /v1/credits/purchases` | 201 | 61 | `qa-efdcc010-f1af-4461-8b56-063ca438e5de` |
| 22 | `POST /v1/auth/token` | 200 | 26 | `qa-8756e8b4-dd40-4f36-9a1e-830c9e0ff682` |
| 23 | `GET /v1/credits/ledger` | 200 | 37 | `qa-23ad1052-a9ca-461c-9242-3eec36881ff6` |
| 24 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f2b63f30-6503-490e-af46-ebb7ac2b1046` |
| 25 | `POST /v1/auth/token` | 401 | 11 | `qa-2b3e67b6-33d5-4063-91c2-71b17badc0fe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d8ff7b1b-d693-432b-adad-ebda7bd36b3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8ff7b1b-d693-432b-adad-ebda7bd36b3d
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","displayName":"QA b9dbea8a065d","password":"****","region":"us"}

--- response: 201 in 409 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8ff7b1b-d693-432b-adad-ebda7bd36b3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-b9dbea8a065d
X-Served-Region: us
Content-Length: 181

{"id":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8","handle":"qa-b9dbea8a065d","displayName":"QA b9dbea8a065d","region":"us","role":"user","createdAt":"2026-12-27T08:59:06.121312065Z"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-dfdea269-a570-49f8-aec3-e13f47d00086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfdea269-a570-49f8-aec3-e13f47d00086
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 56 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfdea269-a570-49f8-aec3-e13f47d00086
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-57301230-6f91-49e1-a881-d0e7c8aa8f24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57301230-6f91-49e1-a881-d0e7c8aa8f24
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 76 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-57301230-6f91-49e1-a881-d0e7c8aa8f24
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-44316354-527b-4587-8555-ae0364220287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44316354-527b-4587-8555-ae0364220287
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 72 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-44316354-527b-4587-8555-ae0364220287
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ede9066d-6d11-40fb-86c1-4f7e1b844200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ede9066d-6d11-40fb-86c1-4f7e1b844200
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 85 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-ede9066d-6d11-40fb-86c1-4f7e1b844200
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8fbe875a-482f-4444-87e7-5542c21cb1ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fbe875a-482f-4444-87e7-5542c21cb1ac
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 75 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fbe875a-482f-4444-87e7-5542c21cb1ac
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-83939ddd-7cb5-4e1a-aad2-98c66b5dc1ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83939ddd-7cb5-4e1a-aad2-98c66b5dc1ee
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-83939ddd-7cb5-4e1a-aad2-98c66b5dc1ee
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-45bb0475-b6ae-484f-9ba4-96cd914b20d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45bb0475-b6ae-484f-9ba4-96cd914b20d6
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 84 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-45bb0475-b6ae-484f-9ba4-96cd914b20d6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-7a01096f-21ce-4ad4-a70b-6e28c9cec432

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a01096f-21ce-4ad4-a70b-6e28c9cec432
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 62 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a01096f-21ce-4ad4-a70b-6e28c9cec432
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-c0bc6fa7-bce3-4562-be9a-49d407f09efd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0bc6fa7-bce3-4562-be9a-49d407f09efd
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 46 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0bc6fa7-bce3-4562-be9a-49d407f09efd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-0d4f98f6-5439-48ce-88a5-40a3db8c4a26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d4f98f6-5439-48ce-88a5-40a3db8c4a26
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 96 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d4f98f6-5439-48ce-88a5-40a3db8c4a26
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0dfefbf5-347c-4ab4-a6a7-687b09f9eb3f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f90fe47a383e41cabff23ab85caf12e0
X-Correlation-Id: qa-0dfefbf5-347c-4ab4-a6a7-687b09f9eb3f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 58 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dfefbf5-347c-4ab4-a6a7-687b09f9eb3f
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
Location: /v1/credits/purchases/pur_9731885a-a5c2-4950-8735-de2566b9e9a9
Content-Length: 144

{"id":"pur_9731885a-a5c2-4950-8735-de2566b9e9a9","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-27T08:59:06.687736155Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-af17f95f-853c-48ce-9926-0b851c31f314

--- request headers ---
Accept: application/json
Idempotency-Key: qa-00956601d7f842eb906d31e33829deaa
X-Correlation-Id: qa-af17f95f-853c-48ce-9926-0b851c31f314
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 44 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-af17f95f-853c-48ce-9926-0b851c31f314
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
Location: /v1/credits/purchases/pur_b4b2ab84-b3dc-4ef8-bb4f-f31529b635c5
Content-Length: 144

{"id":"pur_b4b2ab84-b3dc-4ef8-bb4f-f31529b635c5","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-27T08:59:06.687576961Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5b9954d5-c2d0-478c-907e-8955efe24eba

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0b5c0ae7cf5b41928054e09febc10e02
X-Correlation-Id: qa-5b9954d5-c2d0-478c-907e-8955efe24eba
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 69 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b9954d5-c2d0-478c-907e-8955efe24eba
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
Location: /v1/credits/purchases/pur_814010f0-8dc6-407d-badf-7f6377a86eac
Content-Length: 144

{"id":"pur_814010f0-8dc6-407d-badf-7f6377a86eac","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-27T08:59:06.691466870Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-39f43c44-8b47-4866-af40-583c43c8081d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fa15596218bb426ab7fc88a75269f840
X-Correlation-Id: qa-39f43c44-8b47-4866-af40-583c43c8081d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 48 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-39f43c44-8b47-4866-af40-583c43c8081d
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
Location: /v1/credits/purchases/pur_c07cad9b-d8b7-4eeb-a084-83cdc85eb4f0
Content-Length: 144

{"id":"pur_c07cad9b-d8b7-4eeb-a084-83cdc85eb4f0","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-27T08:59:06.693417047Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0d560cda-d9cf-4cef-9643-e680e8e98cf1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d6c38f50d00a4833807ac25f6714a69a
X-Correlation-Id: qa-0d560cda-d9cf-4cef-9643-e680e8e98cf1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 71 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d560cda-d9cf-4cef-9643-e680e8e98cf1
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
Location: /v1/credits/purchases/pur_254a18f3-fff6-4c4b-b239-3d3c92478d1e
Content-Length: 144

{"id":"pur_254a18f3-fff6-4c4b-b239-3d3c92478d1e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:06.687262005Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e6187eee-7b95-4b92-bbc2-a11cbf446736

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cecfb77818524b45bb5e887278c53440
X-Correlation-Id: qa-e6187eee-7b95-4b92-bbc2-a11cbf446736
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 73 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6187eee-7b95-4b92-bbc2-a11cbf446736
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
Location: /v1/credits/purchases/pur_cd486ddf-c586-4e86-b135-c67cd3b785fb
Content-Length: 144

{"id":"pur_cd486ddf-c586-4e86-b135-c67cd3b785fb","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-27T08:59:06.689992100Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-bfbffd00-3162-4752-9661-5bb1c218191e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2be1048929be4afbbabb9d4269b32b58
X-Correlation-Id: qa-bfbffd00-3162-4752-9661-5bb1c218191e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfbffd00-3162-4752-9661-5bb1c218191e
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
Location: /v1/credits/purchases/pur_3058ba84-be9c-40c3-8b1d-68ba9aa364a6
Content-Length: 144

{"id":"pur_3058ba84-be9c-40c3-8b1d-68ba9aa364a6","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-27T08:59:06.691333548Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-70a96b00-9651-446a-91b6-cf244450fccf

--- request headers ---
Accept: application/json
Idempotency-Key: qa-081827aeba7b4826b35e3472f2770fd2
X-Correlation-Id: qa-70a96b00-9651-446a-91b6-cf244450fccf
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-70a96b00-9651-446a-91b6-cf244450fccf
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
Location: /v1/credits/purchases/pur_9988a9ea-910d-4d76-ae43-b57b764942a4
Content-Length: 144

{"id":"pur_9988a9ea-910d-4d76-ae43-b57b764942a4","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-27T08:59:06.687460078Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-14a6fb1a-726a-453b-959e-6c568868e8b7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-715b2e0af16a44a88d148caf8a3914aa
X-Correlation-Id: qa-14a6fb1a-726a-453b-959e-6c568868e8b7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-14a6fb1a-726a-453b-959e-6c568868e8b7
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
Location: /v1/credits/purchases/pur_ed78123b-501e-4eeb-854d-7d8454832c45
Content-Length: 144

{"id":"pur_ed78123b-501e-4eeb-854d-7d8454832c45","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-27T08:59:06.704438205Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-efdcc010-f1af-4461-8b56-063ca438e5de

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e59113a2ca7642438854f60515da311e
X-Correlation-Id: qa-efdcc010-f1af-4461-8b56-063ca438e5de
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-efdcc010-f1af-4461-8b56-063ca438e5de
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
Location: /v1/credits/purchases/pur_89602e33-ace1-4631-a284-fc3781923385
Content-Length: 145

{"id":"pur_89602e33-ace1-4631-a284-fc3781923385","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-27T08:59:06.708061144Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-8756e8b4-dd40-4f36-9a1e-830c9e0ff682

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8756e8b4-dd40-4f36-9a1e-830c9e0ff682
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 200 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-8756e8b4-dd40-4f36-9a1e-830c9e0ff682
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb86435b-7705-4457-8be5-c8a6cd6d0fd8"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-23ad1052-a9ca-461c-9242-3eec36881ff6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23ad1052-a9ca-461c-9242-3eec36881ff6
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-23ad1052-a9ca-461c-9242-3eec36881ff6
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
Content-Length: 754

{"items":[{"id":"led_09f191e4-82c7-448b-b9a4-82c26fed05dc","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-27T08:59:06.121574790Z"},{"id":"led_8a4b1f1d-c921-42f6-ac15-6f40ac3c783c","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_254a18f3-fff6-4c4b-b239-3d3c92478d1e","createdAt":"2026-12-27T08:59:06.687262005Z"},{"id":"led_f78b3555-11e4-4ee8-b7a6-905fbf24cc8d","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_9988a9ea-910d-4d76-ae43-b57b764942a4","createdAt":"2026-12-27T08:59:06.687460078Z"},{"id":"led_d34a8c80-c9ac-4824-9698-ad0a70316f35","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_b4b2ab84-b3dc-4ef8-bb4f-f31529b635c5","createdAt":"2026-12-27T08:59:06.687576961Z"},{"id":"led_2fbcb251-d69e-4e08-aa53-b1412da5dd90","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_9731885a-a5c2-4950-8735-de2566b9e9a9","createdAt":"2026-12-27T08:59:06.687736155Z"},{"id":"led_a3c58a6d-8726-465f-bf54-71a8a95d88e5","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_cd486ddf-c586-4e86-b135-c67cd3b785fb","createdAt":"2026-12-27T08:59:06.689992100Z"},{"id":"led_0eb375ce-734e-41fa-92af-9cb3d3d793eb","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_3058ba84-be9c-40c3-8b1d-68ba9aa364a6","createdAt":"2026-12-27T08:59:06.691333548Z"},{"id":"led_e51e9228-ed0d-49e4-89e4-766a800aaf35","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_814010f0-8dc6-407d-badf-7f6377a86eac","createdAt":"2026-12-27T08:59:06.691466870Z"},{"id":"led_7d29b704-2882-451c-9406-4705cad4c18b","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_c07cad9b-d8b7-4eeb-a084-83cdc85eb4f0","createdAt":"2026-12-27T08:59:06.693417047Z"},{"id":"led_f58c1299-78b0-4623-a8c2-1e35787cc49f","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_ed78123b-501e-4eeb-854d-7d8454832c45","createdAt":"2026-12-27T08:59:06.704438205Z"},{"id":"led_1c31a6b2-9301-4488-847b-5cd4ab289328","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_89602e33-ace1-4631-a284-fc3781923385","createdAt":"2026-12-27T08:59:06.708061144Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2b63f30-6503-490e-af46-ebb7ac2b1046

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2b63f30-6503-490e-af46-ebb7ac2b1046
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2b63f30-6503-490e-af46-ebb7ac2b1046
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
correlation: qa-2b3e67b6-33d5-4063-91c2-71b17badc0fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b3e67b6-33d5-4063-91c2-71b17badc0fe
Content-Type: application/json

--- request body ---
{"handle":"qa-b9dbea8a065d","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b3e67b6-33d5-4063-91c2-71b17badc0fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2b3e67b6-33d5-4063-91c2-71b17badc0fe"}
```
