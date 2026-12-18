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
| 1 | `POST /v1/accounts` | 201 | 480 | `qa-e33bf161-a13c-43a9-ab34-3e28471695b2` |
| 6 | `POST /v1/auth/token` | 200 | 62 | `qa-2f46eb26-19e0-4528-8bd5-27915e867bdc` |
| 3 | `POST /v1/auth/token` | 200 | 73 | `qa-22a8201e-902e-4a96-bd71-83e20e512413` |
| 4 | `POST /v1/auth/token` | 200 | 73 | `qa-873f1598-5f4a-459f-bb8c-d10abbed2a1b` |
| 2 | `POST /v1/auth/token` | 200 | 80 | `qa-315c48f0-2fe1-4cb3-bb4b-45f9ab95e14a` |
| 7 | `POST /v1/auth/token` | 200 | 64 | `qa-400d81d4-c2b0-418d-bb4e-a41ee851233d` |
| 5 | `POST /v1/auth/token` | 200 | 75 | `qa-975ac0e2-a77a-4b31-b2fb-7d437f3230f1` |
| 11 | `POST /v1/credits/purchases` | 200 | 48 | `qa-ed587877-b18a-49d0-9060-279ba5734440` |
| 9 | `POST /v1/credits/purchases` | 200 | 64 | `qa-d509c2ef-0f0d-4202-9255-b6f7b6510c1f` |
| 13 | `POST /v1/credits/purchases` | 200 | 61 | `qa-e4bff794-47bd-400a-beb4-d3d29a9f488f` |
| 10 | `POST /v1/credits/purchases` | 201 | 71 | `qa-c1c9adbc-bca7-43a6-b3f4-7260f602e469` |
| 12 | `POST /v1/credits/purchases` | 200 | 69 | `qa-aca80f73-da5a-4b14-9fb5-da9887c745fc` |
| 8 | `POST /v1/credits/purchases` | 200 | 88 | `qa-6ece3d48-ffa4-42a0-95a6-02ea665b6f05` |
| 14 | `POST /v1/auth/token` | 200 | 27 | `qa-a1bc6dd5-4d0f-4c4d-915e-06f2b1914395` |
| 15 | `GET /v1/credits/balance` | 200 | 9 | `qa-1f65ec19-1d5d-460c-b3b3-cb0a5b1c3d11` |
| 16 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-3d857292-9bd7-4f06-83f0-5897f53a881d` |
| 17 | `POST /v1/auth/token` | 401 | 22 | `qa-ea2e7b98-0c02-49a0-b535-1492866bee53` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e33bf161-a13c-43a9-ab34-3e28471695b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e33bf161-a13c-43a9-ab34-3e28471695b2
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","displayName":"QA 5853352a6f7d","password":"****","region":"eu"}

--- response: 201 in 480 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-e33bf161-a13c-43a9-ab34-3e28471695b2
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
Location: /v1/accounts/qa-5853352a6f7d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157","handle":"qa-5853352a6f7d","displayName":"QA 5853352a6f7d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:44.756794228Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2f46eb26-19e0-4528-8bd5-27915e867bdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f46eb26-19e0-4528-8bd5-27915e867bdc
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f46eb26-19e0-4528-8bd5-27915e867bdc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-22a8201e-902e-4a96-bd71-83e20e512413

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22a8201e-902e-4a96-bd71-83e20e512413
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","password":"****"}

--- response: 200 in 73 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-22a8201e-902e-4a96-bd71-83e20e512413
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-873f1598-5f4a-459f-bb8c-d10abbed2a1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-873f1598-5f4a-459f-bb8c-d10abbed2a1b
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","password":"****"}

--- response: 200 in 73 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-873f1598-5f4a-459f-bb8c-d10abbed2a1b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-315c48f0-2fe1-4cb3-bb4b-45f9ab95e14a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-315c48f0-2fe1-4cb3-bb4b-45f9ab95e14a
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","password":"****"}

--- response: 200 in 80 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-315c48f0-2fe1-4cb3-bb4b-45f9ab95e14a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-400d81d4-c2b0-418d-bb4e-a41ee851233d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-400d81d4-c2b0-418d-bb4e-a41ee851233d
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","password":"****"}

--- response: 200 in 64 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-400d81d4-c2b0-418d-bb4e-a41ee851233d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-975ac0e2-a77a-4b31-b2fb-7d437f3230f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-975ac0e2-a77a-4b31-b2fb-7d437f3230f1
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","password":"****"}

--- response: 200 in 75 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-975ac0e2-a77a-4b31-b2fb-7d437f3230f1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ed587877-b18a-49d0-9060-279ba5734440

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cfbe4e3ae9a64e7792f327354411018c
X-Correlation-Id: qa-ed587877-b18a-49d0-9060-279ba5734440
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 48 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed587877-b18a-49d0-9060-279ba5734440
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
Location: /v1/credits/purchases/pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319486156Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d509c2ef-0f0d-4202-9255-b6f7b6510c1f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cfbe4e3ae9a64e7792f327354411018c
X-Correlation-Id: qa-d509c2ef-0f0d-4202-9255-b6f7b6510c1f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 64 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-d509c2ef-0f0d-4202-9255-b6f7b6510c1f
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
Location: /v1/credits/purchases/pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319486156Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e4bff794-47bd-400a-beb4-d3d29a9f488f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cfbe4e3ae9a64e7792f327354411018c
X-Correlation-Id: qa-e4bff794-47bd-400a-beb4-d3d29a9f488f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 61 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4bff794-47bd-400a-beb4-d3d29a9f488f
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
Location: /v1/credits/purchases/pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319486156Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c1c9adbc-bca7-43a6-b3f4-7260f602e469

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cfbe4e3ae9a64e7792f327354411018c
X-Correlation-Id: qa-c1c9adbc-bca7-43a6-b3f4-7260f602e469
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 71 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1c9adbc-bca7-43a6-b3f4-7260f602e469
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
Location: /v1/credits/purchases/pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c
Content-Length: 144

{"id":"pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319486156Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-aca80f73-da5a-4b14-9fb5-da9887c745fc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cfbe4e3ae9a64e7792f327354411018c
X-Correlation-Id: qa-aca80f73-da5a-4b14-9fb5-da9887c745fc
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 69 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-aca80f73-da5a-4b14-9fb5-da9887c745fc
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
Location: /v1/credits/purchases/pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319486156Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6ece3d48-ffa4-42a0-95a6-02ea665b6f05

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cfbe4e3ae9a64e7792f327354411018c
X-Correlation-Id: qa-6ece3d48-ffa4-42a0-95a6-02ea665b6f05
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 88 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ece3d48-ffa4-42a0-95a6-02ea665b6f05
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
Location: /v1/credits/purchases/pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54c0fe35-5c40-405a-9f94-9c6259a74a4c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319486156Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-a1bc6dd5-4d0f-4c4d-915e-06f2b1914395

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1bc6dd5-4d0f-4c4d-915e-06f2b1914395
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1bc6dd5-4d0f-4c4d-915e-06f2b1914395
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-1f65ec19-1d5d-460c-b3b3-cb0a5b1c3d11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f65ec19-1d5d-460c-b3b3-cb0a5b1c3d11
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f65ec19-1d5d-460c-b3b3-cb0a5b1c3d11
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

{"balance":15,"currency":"credits","accountId":"acc_1aa5a90e-7e56-4772-9eb2-f799ef134157"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d857292-9bd7-4f06-83f0-5897f53a881d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d857292-9bd7-4f06-83f0-5897f53a881d
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d857292-9bd7-4f06-83f0-5897f53a881d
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
correlation: qa-ea2e7b98-0c02-49a0-b535-1492866bee53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea2e7b98-0c02-49a0-b535-1492866bee53
Content-Type: application/json

--- request body ---
{"handle":"qa-5853352a6f7d","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea2e7b98-0c02-49a0-b535-1492866bee53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ea2e7b98-0c02-49a0-b535-1492866bee53"}
```
