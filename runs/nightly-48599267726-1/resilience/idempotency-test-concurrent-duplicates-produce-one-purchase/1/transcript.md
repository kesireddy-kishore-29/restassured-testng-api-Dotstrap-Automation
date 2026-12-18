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
| 1 | `POST /v1/accounts` | 201 | 466 | `qa-6215d8f2-49d2-438f-89e7-6e1534b75e28` |
| 2 | `POST /v1/auth/token` | 200 | 71 | `qa-14f52bfd-cc55-47a0-a0b8-546535faab5d` |
| 3 | `POST /v1/auth/token` | 200 | 76 | `qa-60d0a4ad-8bb4-49cb-9d5b-7666e0a6b60e` |
| 4 | `POST /v1/auth/token` | 200 | 80 | `qa-81038646-4c89-4ad8-8454-9e63c3ffc824` |
| 7 | `POST /v1/auth/token` | 200 | 67 | `qa-b24ddf1f-fe21-448a-b99c-227b9b509ef0` |
| 6 | `POST /v1/auth/token` | 200 | 77 | `qa-afec94d5-1de8-43a2-bf39-3427a9bd21fa` |
| 5 | `POST /v1/auth/token` | 200 | 80 | `qa-75f3a0e8-3d04-4de7-917c-1a095feeff7f` |
| 12 | `POST /v1/credits/purchases` | 200 | 58 | `qa-de248587-47af-4b26-ae5e-53295fd7b871` |
| 8 | `POST /v1/credits/purchases` | 200 | 77 | `qa-0557f3e8-68c9-4c1f-8157-a52d6dc0c8ed` |
| 13 | `POST /v1/credits/purchases` | 200 | 68 | `qa-633808e2-03e2-4c2d-a69b-11d6397953ca` |
| 9 | `POST /v1/credits/purchases` | 201 | 78 | `qa-ecdd6cc6-e23f-481c-8afc-9f16e75bc8b5` |
| 11 | `POST /v1/credits/purchases` | 200 | 59 | `qa-50839def-0d38-426a-9cb9-e627c45815ee` |
| 10 | `POST /v1/credits/purchases` | 200 | 67 | `qa-68ae3c2b-d35d-4dac-9974-a22a5d99edb8` |
| 14 | `POST /v1/auth/token` | 200 | 23 | `qa-24a2b790-473f-4df6-997e-f7e4c5f9e969` |
| 15 | `GET /v1/credits/balance` | 200 | 9 | `qa-f8d687f7-7d88-4397-948b-2cd08db519c3` |
| 16 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-782a042f-3d39-4a15-857d-deb70bd0eaf3` |
| 17 | `POST /v1/auth/token` | 401 | 10 | `qa-6e9c129a-2b7f-42bc-82ea-b1d2d23fb228` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6215d8f2-49d2-438f-89e7-6e1534b75e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6215d8f2-49d2-438f-89e7-6e1534b75e28
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","displayName":"QA a73dd319f80e","password":"****","region":"eu"}

--- response: 201 in 466 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6215d8f2-49d2-438f-89e7-6e1534b75e28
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
Location: /v1/accounts/qa-a73dd319f80e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81af0c84-3c59-4477-9db3-13361718ec17","handle":"qa-a73dd319f80e","displayName":"QA a73dd319f80e","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.464163288Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-14f52bfd-cc55-47a0-a0b8-546535faab5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14f52bfd-cc55-47a0-a0b8-546535faab5d
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","password":"****"}

--- response: 200 in 71 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-14f52bfd-cc55-47a0-a0b8-546535faab5d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81af0c84-3c59-4477-9db3-13361718ec17"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-60d0a4ad-8bb4-49cb-9d5b-7666e0a6b60e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60d0a4ad-8bb4-49cb-9d5b-7666e0a6b60e
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","password":"****"}

--- response: 200 in 76 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-60d0a4ad-8bb4-49cb-9d5b-7666e0a6b60e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81af0c84-3c59-4477-9db3-13361718ec17"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-81038646-4c89-4ad8-8454-9e63c3ffc824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81038646-4c89-4ad8-8454-9e63c3ffc824
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","password":"****"}

--- response: 200 in 80 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-81038646-4c89-4ad8-8454-9e63c3ffc824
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81af0c84-3c59-4477-9db3-13361718ec17"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-b24ddf1f-fe21-448a-b99c-227b9b509ef0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b24ddf1f-fe21-448a-b99c-227b9b509ef0
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","password":"****"}

--- response: 200 in 67 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b24ddf1f-fe21-448a-b99c-227b9b509ef0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81af0c84-3c59-4477-9db3-13361718ec17"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-afec94d5-1de8-43a2-bf39-3427a9bd21fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afec94d5-1de8-43a2-bf39-3427a9bd21fa
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","password":"****"}

--- response: 200 in 77 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-afec94d5-1de8-43a2-bf39-3427a9bd21fa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81af0c84-3c59-4477-9db3-13361718ec17"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-75f3a0e8-3d04-4de7-917c-1a095feeff7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75f3a0e8-3d04-4de7-917c-1a095feeff7f
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","password":"****"}

--- response: 200 in 80 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-75f3a0e8-3d04-4de7-917c-1a095feeff7f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81af0c84-3c59-4477-9db3-13361718ec17"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-de248587-47af-4b26-ae5e-53295fd7b871

--- request headers ---
Accept: application/json
Idempotency-Key: qa-296c304f7c5f40a4ac9b7572aa72dc31
X-Correlation-Id: qa-de248587-47af-4b26-ae5e-53295fd7b871
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 58 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-de248587-47af-4b26-ae5e-53295fd7b871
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
Location: /v1/credits/purchases/pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.086769278Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0557f3e8-68c9-4c1f-8157-a52d6dc0c8ed

--- request headers ---
Accept: application/json
Idempotency-Key: qa-296c304f7c5f40a4ac9b7572aa72dc31
X-Correlation-Id: qa-0557f3e8-68c9-4c1f-8157-a52d6dc0c8ed
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 77 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0557f3e8-68c9-4c1f-8157-a52d6dc0c8ed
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
Location: /v1/credits/purchases/pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.086769278Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-633808e2-03e2-4c2d-a69b-11d6397953ca

--- request headers ---
Accept: application/json
Idempotency-Key: qa-296c304f7c5f40a4ac9b7572aa72dc31
X-Correlation-Id: qa-633808e2-03e2-4c2d-a69b-11d6397953ca
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 68 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-633808e2-03e2-4c2d-a69b-11d6397953ca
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
Location: /v1/credits/purchases/pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.086769278Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ecdd6cc6-e23f-481c-8afc-9f16e75bc8b5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-296c304f7c5f40a4ac9b7572aa72dc31
X-Correlation-Id: qa-ecdd6cc6-e23f-481c-8afc-9f16e75bc8b5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 78 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecdd6cc6-e23f-481c-8afc-9f16e75bc8b5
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
Location: /v1/credits/purchases/pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4
Content-Length: 144

{"id":"pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.086769278Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-50839def-0d38-426a-9cb9-e627c45815ee

--- request headers ---
Accept: application/json
Idempotency-Key: qa-296c304f7c5f40a4ac9b7572aa72dc31
X-Correlation-Id: qa-50839def-0d38-426a-9cb9-e627c45815ee
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 59 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-50839def-0d38-426a-9cb9-e627c45815ee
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
Location: /v1/credits/purchases/pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.086769278Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-68ae3c2b-d35d-4dac-9974-a22a5d99edb8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-296c304f7c5f40a4ac9b7572aa72dc31
X-Correlation-Id: qa-68ae3c2b-d35d-4dac-9974-a22a5d99edb8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 67 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-68ae3c2b-d35d-4dac-9974-a22a5d99edb8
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
Location: /v1/credits/purchases/pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_4fdcbcbc-bfa5-4ec5-af20-f5a52fcb3ce4","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.086769278Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-24a2b790-473f-4df6-997e-f7e4c5f9e969

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24a2b790-473f-4df6-997e-f7e4c5f9e969
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-24a2b790-473f-4df6-997e-f7e4c5f9e969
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81af0c84-3c59-4477-9db3-13361718ec17"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-f8d687f7-7d88-4397-948b-2cd08db519c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8d687f7-7d88-4397-948b-2cd08db519c3
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8d687f7-7d88-4397-948b-2cd08db519c3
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

{"balance":15,"currency":"credits","accountId":"acc_81af0c84-3c59-4477-9db3-13361718ec17"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-782a042f-3d39-4a15-857d-deb70bd0eaf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-782a042f-3d39-4a15-857d-deb70bd0eaf3
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-782a042f-3d39-4a15-857d-deb70bd0eaf3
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
correlation: qa-6e9c129a-2b7f-42bc-82ea-b1d2d23fb228

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e9c129a-2b7f-42bc-82ea-b1d2d23fb228
Content-Type: application/json

--- request body ---
{"handle":"qa-a73dd319f80e","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e9c129a-2b7f-42bc-82ea-b1d2d23fb228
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6e9c129a-2b7f-42bc-82ea-b1d2d23fb228"}
```
