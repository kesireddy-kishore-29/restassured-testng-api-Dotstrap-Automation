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
| 1 | `POST /v1/accounts` | 201 | 380 | `qa-1dd204da-836a-4c32-8348-c14e8be35385` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-40ec9ab0-8603-44d4-8f81-c9a225c2081c` |
| 7 | `POST /v1/auth/token` | 200 | 37 | `qa-e39b883a-53ed-4b65-a311-9b69ef9d634a` |
| 5 | `POST /v1/auth/token` | 200 | 47 | `qa-98484cc8-4c99-456a-856c-b8ec4f6ae0d5` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-051bb68b-b240-428d-a65c-7f3e4794bee2` |
| 2 | `POST /v1/auth/token` | 200 | 52 | `qa-61cdbc9e-9409-46cf-8019-b51d96a5c08a` |
| 4 | `POST /v1/auth/token` | 200 | 50 | `qa-ace88500-fbe4-45c4-b1ae-72c48f9d5e0d` |
| 9 | `POST /v1/credits/purchases` | 201 | 47 | `qa-d2c3ec5d-3d79-4f44-813e-98802be52a75` |
| 10 | `POST /v1/credits/purchases` | 200 | 43 | `qa-4a7e7ae1-ec1b-4a37-9339-d3f25f37faca` |
| 11 | `POST /v1/credits/purchases` | 200 | 42 | `qa-8011201e-603b-4488-8b71-42a2a1c3ec4a` |
| 8 | `POST /v1/credits/purchases` | 200 | 50 | `qa-737118e0-8599-498f-ab6e-59f976a67aab` |
| 13 | `POST /v1/credits/purchases` | 200 | 39 | `qa-89bb7a8d-79ba-4462-8916-e9277ccd30d5` |
| 12 | `POST /v1/credits/purchases` | 200 | 38 | `qa-32426ccb-6688-424c-93c5-8d7da1207cdd` |
| 14 | `POST /v1/auth/token` | 200 | 17 | `qa-dcb3891e-9a51-4bf8-b060-962aa9864326` |
| 15 | `GET /v1/credits/balance` | 200 | 10 | `qa-0b9e4bdd-84b5-4300-b8be-9b2922e93c39` |
| 16 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-71dcc38d-ce6e-499f-9762-c0f9905d3174` |
| 17 | `POST /v1/auth/token` | 401 | 13 | `qa-79f17220-1454-4afa-92b0-a9cf15f4bc3d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1dd204da-836a-4c32-8348-c14e8be35385

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dd204da-836a-4c32-8348-c14e8be35385
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","displayName":"QA fe7143f87e86","password":"****","region":"eu"}

--- response: 201 in 380 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dd204da-836a-4c32-8348-c14e8be35385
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
Location: /v1/accounts/qa-fe7143f87e86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4b675966-9990-4a56-a61b-1761136c5d2b","handle":"qa-fe7143f87e86","displayName":"QA fe7143f87e86","region":"eu","role":"user","createdAt":"2026-12-06T10:32:53.794620464Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-40ec9ab0-8603-44d4-8f81-c9a225c2081c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40ec9ab0-8603-44d4-8f81-c9a225c2081c
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-40ec9ab0-8603-44d4-8f81-c9a225c2081c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b675966-9990-4a56-a61b-1761136c5d2b"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-e39b883a-53ed-4b65-a311-9b69ef9d634a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e39b883a-53ed-4b65-a311-9b69ef9d634a
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e39b883a-53ed-4b65-a311-9b69ef9d634a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b675966-9990-4a56-a61b-1761136c5d2b"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-98484cc8-4c99-456a-856c-b8ec4f6ae0d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98484cc8-4c99-456a-856c-b8ec4f6ae0d5
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","password":"****"}

--- response: 200 in 47 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-98484cc8-4c99-456a-856c-b8ec4f6ae0d5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b675966-9990-4a56-a61b-1761136c5d2b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-051bb68b-b240-428d-a65c-7f3e4794bee2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-051bb68b-b240-428d-a65c-7f3e4794bee2
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","password":"****"}

--- response: 200 in 46 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-051bb68b-b240-428d-a65c-7f3e4794bee2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b675966-9990-4a56-a61b-1761136c5d2b"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-61cdbc9e-9409-46cf-8019-b51d96a5c08a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61cdbc9e-9409-46cf-8019-b51d96a5c08a
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","password":"****"}

--- response: 200 in 52 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-61cdbc9e-9409-46cf-8019-b51d96a5c08a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b675966-9990-4a56-a61b-1761136c5d2b"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ace88500-fbe4-45c4-b1ae-72c48f9d5e0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ace88500-fbe4-45c4-b1ae-72c48f9d5e0d
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","password":"****"}

--- response: 200 in 50 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-ace88500-fbe4-45c4-b1ae-72c48f9d5e0d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b675966-9990-4a56-a61b-1761136c5d2b"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d2c3ec5d-3d79-4f44-813e-98802be52a75

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e1e1e7bc42349d49c51e45af31b7b23
X-Correlation-Id: qa-d2c3ec5d-3d79-4f44-813e-98802be52a75
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 47 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2c3ec5d-3d79-4f44-813e-98802be52a75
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
Location: /v1/credits/purchases/pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b
Content-Length: 144

{"id":"pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.253483350Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4a7e7ae1-ec1b-4a37-9339-d3f25f37faca

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e1e1e7bc42349d49c51e45af31b7b23
X-Correlation-Id: qa-4a7e7ae1-ec1b-4a37-9339-d3f25f37faca
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 43 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a7e7ae1-ec1b-4a37-9339-d3f25f37faca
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
Location: /v1/credits/purchases/pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.253483350Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8011201e-603b-4488-8b71-42a2a1c3ec4a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e1e1e7bc42349d49c51e45af31b7b23
X-Correlation-Id: qa-8011201e-603b-4488-8b71-42a2a1c3ec4a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 42 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-8011201e-603b-4488-8b71-42a2a1c3ec4a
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
Location: /v1/credits/purchases/pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.253483350Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-737118e0-8599-498f-ab6e-59f976a67aab

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e1e1e7bc42349d49c51e45af31b7b23
X-Correlation-Id: qa-737118e0-8599-498f-ab6e-59f976a67aab
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 50 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-737118e0-8599-498f-ab6e-59f976a67aab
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
Location: /v1/credits/purchases/pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.253483350Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-89bb7a8d-79ba-4462-8916-e9277ccd30d5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e1e1e7bc42349d49c51e45af31b7b23
X-Correlation-Id: qa-89bb7a8d-79ba-4462-8916-e9277ccd30d5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 39 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-89bb7a8d-79ba-4462-8916-e9277ccd30d5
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
Location: /v1/credits/purchases/pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.253483350Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-32426ccb-6688-424c-93c5-8d7da1207cdd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e1e1e7bc42349d49c51e45af31b7b23
X-Correlation-Id: qa-32426ccb-6688-424c-93c5-8d7da1207cdd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 38 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-32426ccb-6688-424c-93c5-8d7da1207cdd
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
Location: /v1/credits/purchases/pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d300c9ad-ffe0-46b7-8509-aac44eb2527b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.253483350Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-dcb3891e-9a51-4bf8-b060-962aa9864326

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcb3891e-9a51-4bf8-b060-962aa9864326
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcb3891e-9a51-4bf8-b060-962aa9864326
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b675966-9990-4a56-a61b-1761136c5d2b"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-0b9e4bdd-84b5-4300-b8be-9b2922e93c39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b9e4bdd-84b5-4300-b8be-9b2922e93c39
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b9e4bdd-84b5-4300-b8be-9b2922e93c39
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

{"balance":15,"currency":"credits","accountId":"acc_4b675966-9990-4a56-a61b-1761136c5d2b"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-71dcc38d-ce6e-499f-9762-c0f9905d3174

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71dcc38d-ce6e-499f-9762-c0f9905d3174
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-71dcc38d-ce6e-499f-9762-c0f9905d3174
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
correlation: qa-79f17220-1454-4afa-92b0-a9cf15f4bc3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79f17220-1454-4afa-92b0-a9cf15f4bc3d
Content-Type: application/json

--- request body ---
{"handle":"qa-fe7143f87e86","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79f17220-1454-4afa-92b0-a9cf15f4bc3d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-79f17220-1454-4afa-92b0-a9cf15f4bc3d"}
```
