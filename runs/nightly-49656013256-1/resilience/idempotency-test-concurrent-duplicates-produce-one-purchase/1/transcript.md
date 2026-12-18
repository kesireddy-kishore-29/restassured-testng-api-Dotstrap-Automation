# Transcript: Six concurrent duplicates: one purchase, five replays, one charge

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#concurrentDuplicatesProduceOnePurchase` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 17 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 462 | `qa-9f4321d7-27c1-416d-bec7-dfb3d4a34abe` |
| 7 | `POST /v1/auth/token` | 200 | 50 | `qa-99010309-71b1-4e3c-bea5-df78b6281678` |
| 3 | `POST /v1/auth/token` | 200 | 65 | `qa-6f4999ee-1fa5-42d7-8a74-5c1d697c4947` |
| 2 | `POST /v1/auth/token` | 200 | 70 | `qa-d1950da8-a8d2-4e69-a0a8-66aad4bc2032` |
| 4 | `POST /v1/auth/token` | 200 | 69 | `qa-ac1f4693-82a1-4788-ac40-5581755f44bd` |
| 5 | `POST /v1/auth/token` | 200 | 65 | `qa-ff49414f-ff81-4094-8e5f-e767c222b453` |
| 6 | `POST /v1/auth/token` | 200 | 69 | `qa-f75063db-c431-4e8a-9424-4a8920c8420d` |
| 10 | `POST /v1/credits/purchases` | 201 | 57 | `qa-77678bdc-1fe8-4c97-a75d-66fb1cdb82c8` |
| 8 | `POST /v1/credits/purchases` | 200 | 71 | `qa-cd7f81c2-f029-4e2f-9dd2-e2da3b4da61b` |
| 11 | `POST /v1/credits/purchases` | 200 | 74 | `qa-276ae0a7-72d9-4b86-b996-61ed94b6ab99` |
| 12 | `POST /v1/credits/purchases` | 200 | 76 | `qa-d4e76d37-bc12-4a78-b9cd-40a197c8fcb4` |
| 9 | `POST /v1/credits/purchases` | 200 | 79 | `qa-a6a2d2f6-ee9b-4d21-81f9-dbeface6a8ed` |
| 13 | `POST /v1/credits/purchases` | 200 | 76 | `qa-7b09e575-8480-423c-916f-6d9edf0be839` |
| 14 | `POST /v1/auth/token` | 200 | 26 | `qa-75d945c5-bc31-4f9d-ae47-f8ef06500c93` |
| 15 | `GET /v1/credits/balance` | 200 | 12 | `qa-59b49acd-1bd4-4bfb-a8a6-89fd9fcaee01` |
| 16 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-0fa8e11f-e0d7-41b4-968a-b90e089e7b7e` |
| 17 | `POST /v1/auth/token` | 401 | 16 | `qa-e04cb271-b25f-44cf-bc7e-40337015601c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9f4321d7-27c1-416d-bec7-dfb3d4a34abe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f4321d7-27c1-416d-bec7-dfb3d4a34abe
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","displayName":"QA 4a5274fcf050","password":"****","region":"eu"}

--- response: 201 in 462 ms ---
Date: Tue, 15 Dec 2026 21:50:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f4321d7-27c1-416d-bec7-dfb3d4a34abe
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
Location: /v1/accounts/qa-4a5274fcf050
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a","handle":"qa-4a5274fcf050","displayName":"QA 4a5274fcf050","region":"eu","role":"user","createdAt":"2026-12-15T21:50:23.841796246Z"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-99010309-71b1-4e3c-bea5-df78b6281678

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99010309-71b1-4e3c-bea5-df78b6281678
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-99010309-71b1-4e3c-bea5-df78b6281678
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6f4999ee-1fa5-42d7-8a74-5c1d697c4947

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f4999ee-1fa5-42d7-8a74-5c1d697c4947
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","password":"****"}

--- response: 200 in 65 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f4999ee-1fa5-42d7-8a74-5c1d697c4947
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d1950da8-a8d2-4e69-a0a8-66aad4bc2032

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1950da8-a8d2-4e69-a0a8-66aad4bc2032
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","password":"****"}

--- response: 200 in 70 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1950da8-a8d2-4e69-a0a8-66aad4bc2032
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ac1f4693-82a1-4788-ac40-5581755f44bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac1f4693-82a1-4788-ac40-5581755f44bd
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","password":"****"}

--- response: 200 in 69 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac1f4693-82a1-4788-ac40-5581755f44bd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-ff49414f-ff81-4094-8e5f-e767c222b453

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff49414f-ff81-4094-8e5f-e767c222b453
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","password":"****"}

--- response: 200 in 65 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff49414f-ff81-4094-8e5f-e767c222b453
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f75063db-c431-4e8a-9424-4a8920c8420d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f75063db-c431-4e8a-9424-4a8920c8420d
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","password":"****"}

--- response: 200 in 69 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f75063db-c431-4e8a-9424-4a8920c8420d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-77678bdc-1fe8-4c97-a75d-66fb1cdb82c8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c3c791a78c58461f9d0ddf2cc192bf48
X-Correlation-Id: qa-77678bdc-1fe8-4c97-a75d-66fb1cdb82c8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 57 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-77678bdc-1fe8-4c97-a75d-66fb1cdb82c8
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
Location: /v1/credits/purchases/pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2
Content-Length: 144

{"id":"pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.415851214Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cd7f81c2-f029-4e2f-9dd2-e2da3b4da61b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c3c791a78c58461f9d0ddf2cc192bf48
X-Correlation-Id: qa-cd7f81c2-f029-4e2f-9dd2-e2da3b4da61b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 71 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd7f81c2-f029-4e2f-9dd2-e2da3b4da61b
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
Location: /v1/credits/purchases/pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.415851214Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-276ae0a7-72d9-4b86-b996-61ed94b6ab99

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c3c791a78c58461f9d0ddf2cc192bf48
X-Correlation-Id: qa-276ae0a7-72d9-4b86-b996-61ed94b6ab99
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 74 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-276ae0a7-72d9-4b86-b996-61ed94b6ab99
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
Location: /v1/credits/purchases/pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.415851214Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d4e76d37-bc12-4a78-b9cd-40a197c8fcb4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c3c791a78c58461f9d0ddf2cc192bf48
X-Correlation-Id: qa-d4e76d37-bc12-4a78-b9cd-40a197c8fcb4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 76 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4e76d37-bc12-4a78-b9cd-40a197c8fcb4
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
Location: /v1/credits/purchases/pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.415851214Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a6a2d2f6-ee9b-4d21-81f9-dbeface6a8ed

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c3c791a78c58461f9d0ddf2cc192bf48
X-Correlation-Id: qa-a6a2d2f6-ee9b-4d21-81f9-dbeface6a8ed
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 79 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6a2d2f6-ee9b-4d21-81f9-dbeface6a8ed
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
Location: /v1/credits/purchases/pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.415851214Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7b09e575-8480-423c-916f-6d9edf0be839

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c3c791a78c58461f9d0ddf2cc192bf48
X-Correlation-Id: qa-7b09e575-8480-423c-916f-6d9edf0be839
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 76 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b09e575-8480-423c-916f-6d9edf0be839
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
Location: /v1/credits/purchases/pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_79eee5fa-84ab-42fd-8548-5db711a0a9b2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.415851214Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-75d945c5-bc31-4f9d-ae47-f8ef06500c93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75d945c5-bc31-4f9d-ae47-f8ef06500c93
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-75d945c5-bc31-4f9d-ae47-f8ef06500c93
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-59b49acd-1bd4-4bfb-a8a6-89fd9fcaee01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59b49acd-1bd4-4bfb-a8a6-89fd9fcaee01
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-59b49acd-1bd4-4bfb-a8a6-89fd9fcaee01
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
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_2dacf7f5-1e49-4ffe-a144-2e3ed7f5951a"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0fa8e11f-e0d7-41b4-968a-b90e089e7b7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fa8e11f-e0d7-41b4-968a-b90e089e7b7e
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0fa8e11f-e0d7-41b4-968a-b90e089e7b7e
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

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-e04cb271-b25f-44cf-bc7e-40337015601c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e04cb271-b25f-44cf-bc7e-40337015601c
Content-Type: application/json

--- request body ---
{"handle":"qa-4a5274fcf050","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e04cb271-b25f-44cf-bc7e-40337015601c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e04cb271-b25f-44cf-bc7e-40337015601c"}
```
