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
| 1 | `POST /v1/accounts` | 201 | 276 | `qa-8a5861c8-abe0-4700-86de-7159eca88b0c` |
| 7 | `POST /v1/auth/token` | 200 | 37 | `qa-8e56d157-4c0c-44f3-8f0c-277728bbef98` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-eb933ee1-873f-430c-94cd-26cb0b29de91` |
| 2 | `POST /v1/auth/token` | 200 | 52 | `qa-6c025373-6ad5-40e2-9cd5-083c5b701169` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-6c7dcf4a-5dbb-4af7-ac83-788e9ceace09` |
| 4 | `POST /v1/auth/token` | 200 | 52 | `qa-ada77dd7-b501-4be2-96de-13a50c698348` |
| 5 | `POST /v1/auth/token` | 200 | 54 | `qa-2f014bbc-3f54-4504-892d-4933f6cfe881` |
| 13 | `POST /v1/credits/purchases` | 201 | 24 | `qa-dcd05a0b-8aae-4ed8-8f00-1d03aa0ab98b` |
| 10 | `POST /v1/credits/purchases` | 200 | 34 | `qa-a1e027ca-0017-4371-8ab6-91ee032c2128` |
| 8 | `POST /v1/credits/purchases` | 200 | 40 | `qa-e8b1ea91-ec23-4bd2-8ffc-be0da5944d7b` |
| 12 | `POST /v1/credits/purchases` | 200 | 29 | `qa-d22f0e25-fd03-4eb2-b87f-637daae6f20e` |
| 11 | `POST /v1/credits/purchases` | 200 | 36 | `qa-9a94aae1-58e1-4805-be17-af4b6dd7b3a9` |
| 9 | `POST /v1/credits/purchases` | 200 | 43 | `qa-16c78774-5fa0-4c61-baa4-73c616c71c69` |
| 14 | `POST /v1/auth/token` | 200 | 15 | `qa-4e7121fd-5082-491b-97ca-fbbfc6ae9a67` |
| 15 | `GET /v1/credits/balance` | 200 | 13 | `qa-fcf4fa66-540d-4053-85d8-258d08c59a3c` |
| 16 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-af427905-fa69-4a80-b643-5c99ad61916f` |
| 17 | `POST /v1/auth/token` | 401 | 7 | `qa-e322c746-78eb-4598-a2f0-2b946ae0892b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8a5861c8-abe0-4700-86de-7159eca88b0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a5861c8-abe0-4700-86de-7159eca88b0c
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","displayName":"QA a5213e69f046","password":"****","region":"eu"}

--- response: 201 in 276 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a5861c8-abe0-4700-86de-7159eca88b0c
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
Location: /v1/accounts/qa-a5213e69f046
X-Served-Region: eu
Content-Length: 181

{"id":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8","handle":"qa-a5213e69f046","displayName":"QA a5213e69f046","region":"eu","role":"user","createdAt":"2026-12-01T19:31:27.449782154Z"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-8e56d157-4c0c-44f3-8f0c-277728bbef98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e56d157-4c0c-44f3-8f0c-277728bbef98
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e56d157-4c0c-44f3-8f0c-277728bbef98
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eb933ee1-873f-430c-94cd-26cb0b29de91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb933ee1-873f-430c-94cd-26cb0b29de91
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","password":"****"}

--- response: 200 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb933ee1-873f-430c-94cd-26cb0b29de91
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6c025373-6ad5-40e2-9cd5-083c5b701169

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c025373-6ad5-40e2-9cd5-083c5b701169
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","password":"****"}

--- response: 200 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c025373-6ad5-40e2-9cd5-083c5b701169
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6c7dcf4a-5dbb-4af7-ac83-788e9ceace09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c7dcf4a-5dbb-4af7-ac83-788e9ceace09
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","password":"****"}

--- response: 200 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c7dcf4a-5dbb-4af7-ac83-788e9ceace09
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ada77dd7-b501-4be2-96de-13a50c698348

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ada77dd7-b501-4be2-96de-13a50c698348
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","password":"****"}

--- response: 200 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ada77dd7-b501-4be2-96de-13a50c698348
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2f014bbc-3f54-4504-892d-4933f6cfe881

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f014bbc-3f54-4504-892d-4933f6cfe881
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","password":"****"}

--- response: 200 in 54 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f014bbc-3f54-4504-892d-4933f6cfe881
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dcd05a0b-8aae-4ed8-8f00-1d03aa0ab98b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cae519b515ad4e4d82c9e4597d1e5b22
X-Correlation-Id: qa-dcd05a0b-8aae-4ed8-8f00-1d03aa0ab98b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcd05a0b-8aae-4ed8-8f00-1d03aa0ab98b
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
Location: /v1/credits/purchases/pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29
Content-Length: 144

{"id":"pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.794779150Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a1e027ca-0017-4371-8ab6-91ee032c2128

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cae519b515ad4e4d82c9e4597d1e5b22
X-Correlation-Id: qa-a1e027ca-0017-4371-8ab6-91ee032c2128
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1e027ca-0017-4371-8ab6-91ee032c2128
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
Location: /v1/credits/purchases/pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.794779150Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e8b1ea91-ec23-4bd2-8ffc-be0da5944d7b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cae519b515ad4e4d82c9e4597d1e5b22
X-Correlation-Id: qa-e8b1ea91-ec23-4bd2-8ffc-be0da5944d7b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8b1ea91-ec23-4bd2-8ffc-be0da5944d7b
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
Location: /v1/credits/purchases/pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.794779150Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d22f0e25-fd03-4eb2-b87f-637daae6f20e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cae519b515ad4e4d82c9e4597d1e5b22
X-Correlation-Id: qa-d22f0e25-fd03-4eb2-b87f-637daae6f20e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-d22f0e25-fd03-4eb2-b87f-637daae6f20e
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
Location: /v1/credits/purchases/pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.794779150Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9a94aae1-58e1-4805-be17-af4b6dd7b3a9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cae519b515ad4e4d82c9e4597d1e5b22
X-Correlation-Id: qa-9a94aae1-58e1-4805-be17-af4b6dd7b3a9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a94aae1-58e1-4805-be17-af4b6dd7b3a9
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
Location: /v1/credits/purchases/pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.794779150Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-16c78774-5fa0-4c61-baa4-73c616c71c69

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cae519b515ad4e4d82c9e4597d1e5b22
X-Correlation-Id: qa-16c78774-5fa0-4c61-baa4-73c616c71c69
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-16c78774-5fa0-4c61-baa4-73c616c71c69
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
Location: /v1/credits/purchases/pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d86eb82b-53c3-428c-91e9-c0e51e3acc29","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.794779150Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-4e7121fd-5082-491b-97ca-fbbfc6ae9a67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e7121fd-5082-491b-97ca-fbbfc6ae9a67
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e7121fd-5082-491b-97ca-fbbfc6ae9a67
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-fcf4fa66-540d-4053-85d8-258d08c59a3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcf4fa66-540d-4053-85d8-258d08c59a3c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcf4fa66-540d-4053-85d8-258d08c59a3c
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

{"balance":15,"currency":"credits","accountId":"acc_93b6ba5e-9829-4b85-94c9-ef055e29a8c8"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af427905-fa69-4a80-b643-5c99ad61916f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af427905-fa69-4a80-b643-5c99ad61916f
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af427905-fa69-4a80-b643-5c99ad61916f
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
correlation: qa-e322c746-78eb-4598-a2f0-2b946ae0892b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e322c746-78eb-4598-a2f0-2b946ae0892b
Content-Type: application/json

--- request body ---
{"handle":"qa-a5213e69f046","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e322c746-78eb-4598-a2f0-2b946ae0892b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e322c746-78eb-4598-a2f0-2b946ae0892b"}
```
