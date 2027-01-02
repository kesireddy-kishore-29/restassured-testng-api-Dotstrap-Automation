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
| 1 | `POST /v1/accounts` | 201 | 481 | `qa-c26512ea-ea96-49e0-86ef-11d67f1203db` |
| 7 | `POST /v1/auth/token` | 200 | 54 | `qa-3e265a93-220e-410a-b875-a00285d2676d` |
| 2 | `POST /v1/auth/token` | 200 | 71 | `qa-f00e7a28-c7d6-4b57-aa49-91e64ec51914` |
| 4 | `POST /v1/auth/token` | 200 | 72 | `qa-4f22f1fd-dd86-4c56-a5e7-2f81846f0a0c` |
| 5 | `POST /v1/auth/token` | 200 | 71 | `qa-e12fd4b0-8049-4cf4-aa1c-f6b2488479ad` |
| 6 | `POST /v1/auth/token` | 200 | 71 | `qa-6bfffb55-9de3-4009-8f17-73eadd5a4520` |
| 3 | `POST /v1/auth/token` | 200 | 79 | `qa-ab6c485d-8d8f-470e-ba75-e894d064e9dd` |
| 9 | `POST /v1/credits/purchases` | 200 | 49 | `qa-1ac9769b-e789-482c-8621-7061a351459f` |
| 12 | `POST /v1/credits/purchases` | 201 | 37 | `qa-088e003e-383c-4314-a646-c6026ab8a322` |
| 13 | `POST /v1/credits/purchases` | 200 | 30 | `qa-5c28cdae-cda2-4a67-83a2-736bd3a3b424` |
| 11 | `POST /v1/credits/purchases` | 200 | 42 | `qa-c191f81c-80ec-446b-b137-7bb658852201` |
| 8 | `POST /v1/credits/purchases` | 200 | 59 | `qa-3e942757-751b-480e-93e1-860d80d44bee` |
| 10 | `POST /v1/credits/purchases` | 200 | 57 | `qa-114c443f-2e94-4a8c-8fd3-68cc54d15e29` |
| 14 | `POST /v1/auth/token` | 200 | 29 | `qa-aa3e5a8b-2e67-479b-a3a7-806c2cb33924` |
| 15 | `GET /v1/credits/balance` | 200 | 19 | `qa-01dfc6ab-3ef8-4432-9842-d09cc302ed6a` |
| 16 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-9a753c02-695f-4bf9-9f2e-6db2c314e93e` |
| 17 | `POST /v1/auth/token` | 401 | 8 | `qa-214ddf45-0aac-4bf7-a31a-94b6e04aa7bb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c26512ea-ea96-49e0-86ef-11d67f1203db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c26512ea-ea96-49e0-86ef-11d67f1203db
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","displayName":"QA aa2601e7f765","password":"****","region":"eu"}

--- response: 201 in 481 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c26512ea-ea96-49e0-86ef-11d67f1203db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-aa2601e7f765
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5973542c-d32f-4654-9b77-c69ce9a32063","handle":"qa-aa2601e7f765","displayName":"QA aa2601e7f765","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.711976910Z"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-3e265a93-220e-410a-b875-a00285d2676d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e265a93-220e-410a-b875-a00285d2676d
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","password":"****"}

--- response: 200 in 54 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e265a93-220e-410a-b875-a00285d2676d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5973542c-d32f-4654-9b77-c69ce9a32063"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f00e7a28-c7d6-4b57-aa49-91e64ec51914

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f00e7a28-c7d6-4b57-aa49-91e64ec51914
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","password":"****"}

--- response: 200 in 71 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-f00e7a28-c7d6-4b57-aa49-91e64ec51914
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5973542c-d32f-4654-9b77-c69ce9a32063"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4f22f1fd-dd86-4c56-a5e7-2f81846f0a0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f22f1fd-dd86-4c56-a5e7-2f81846f0a0c
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","password":"****"}

--- response: 200 in 72 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f22f1fd-dd86-4c56-a5e7-2f81846f0a0c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5973542c-d32f-4654-9b77-c69ce9a32063"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e12fd4b0-8049-4cf4-aa1c-f6b2488479ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e12fd4b0-8049-4cf4-aa1c-f6b2488479ad
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","password":"****"}

--- response: 200 in 71 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-e12fd4b0-8049-4cf4-aa1c-f6b2488479ad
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5973542c-d32f-4654-9b77-c69ce9a32063"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6bfffb55-9de3-4009-8f17-73eadd5a4520

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bfffb55-9de3-4009-8f17-73eadd5a4520
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","password":"****"}

--- response: 200 in 71 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bfffb55-9de3-4009-8f17-73eadd5a4520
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5973542c-d32f-4654-9b77-c69ce9a32063"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ab6c485d-8d8f-470e-ba75-e894d064e9dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab6c485d-8d8f-470e-ba75-e894d064e9dd
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","password":"****"}

--- response: 200 in 79 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab6c485d-8d8f-470e-ba75-e894d064e9dd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5973542c-d32f-4654-9b77-c69ce9a32063"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1ac9769b-e789-482c-8621-7061a351459f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d49af81122414259b864b382f19b8d53
X-Correlation-Id: qa-1ac9769b-e789-482c-8621-7061a351459f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 49 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ac9769b-e789-482c-8621-7061a351459f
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
Location: /v1/credits/purchases/pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.351289243Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-088e003e-383c-4314-a646-c6026ab8a322

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d49af81122414259b864b382f19b8d53
X-Correlation-Id: qa-088e003e-383c-4314-a646-c6026ab8a322
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-088e003e-383c-4314-a646-c6026ab8a322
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
Location: /v1/credits/purchases/pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a
Content-Length: 144

{"id":"pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.351289243Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5c28cdae-cda2-4a67-83a2-736bd3a3b424

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d49af81122414259b864b382f19b8d53
X-Correlation-Id: qa-5c28cdae-cda2-4a67-83a2-736bd3a3b424
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c28cdae-cda2-4a67-83a2-736bd3a3b424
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
Location: /v1/credits/purchases/pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.351289243Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c191f81c-80ec-446b-b137-7bb658852201

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d49af81122414259b864b382f19b8d53
X-Correlation-Id: qa-c191f81c-80ec-446b-b137-7bb658852201
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-c191f81c-80ec-446b-b137-7bb658852201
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
Location: /v1/credits/purchases/pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.351289243Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3e942757-751b-480e-93e1-860d80d44bee

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d49af81122414259b864b382f19b8d53
X-Correlation-Id: qa-3e942757-751b-480e-93e1-860d80d44bee
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 59 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e942757-751b-480e-93e1-860d80d44bee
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
Location: /v1/credits/purchases/pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.351289243Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-114c443f-2e94-4a8c-8fd3-68cc54d15e29

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d49af81122414259b864b382f19b8d53
X-Correlation-Id: qa-114c443f-2e94-4a8c-8fd3-68cc54d15e29
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 57 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-114c443f-2e94-4a8c-8fd3-68cc54d15e29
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
Location: /v1/credits/purchases/pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c32a60d0-5bdb-4d2c-ac83-baf08a6c3b5a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.351289243Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-aa3e5a8b-2e67-479b-a3a7-806c2cb33924

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa3e5a8b-2e67-479b-a3a7-806c2cb33924
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa3e5a8b-2e67-479b-a3a7-806c2cb33924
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5973542c-d32f-4654-9b77-c69ce9a32063"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-01dfc6ab-3ef8-4432-9842-d09cc302ed6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01dfc6ab-3ef8-4432-9842-d09cc302ed6a
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-01dfc6ab-3ef8-4432-9842-d09cc302ed6a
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

{"balance":15,"currency":"credits","accountId":"acc_5973542c-d32f-4654-9b77-c69ce9a32063"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9a753c02-695f-4bf9-9f2e-6db2c314e93e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a753c02-695f-4bf9-9f2e-6db2c314e93e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9a753c02-695f-4bf9-9f2e-6db2c314e93e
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
correlation: qa-214ddf45-0aac-4bf7-a31a-94b6e04aa7bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-214ddf45-0aac-4bf7-a31a-94b6e04aa7bb
Content-Type: application/json

--- request body ---
{"handle":"qa-aa2601e7f765","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-214ddf45-0aac-4bf7-a31a-94b6e04aa7bb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-214ddf45-0aac-4bf7-a31a-94b6e04aa7bb"}
```
