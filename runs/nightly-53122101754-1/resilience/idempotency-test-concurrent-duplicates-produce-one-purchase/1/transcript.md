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
| 1 | `POST /v1/accounts` | 201 | 444 | `qa-c6de47e2-08d4-43ab-82d3-6f1772f8b90c` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-6191a190-765e-49df-a9c5-b1eec5d64dd0` |
| 7 | `POST /v1/auth/token` | 200 | 48 | `qa-3f52df0a-44ca-4a47-b061-9e9a7c56ed24` |
| 5 | `POST /v1/auth/token` | 200 | 55 | `qa-37fab094-8e7b-41d5-aed3-511c9915c3eb` |
| 2 | `POST /v1/auth/token` | 200 | 65 | `qa-8eb5e835-99f0-4723-9523-28ee7270ef39` |
| 3 | `POST /v1/auth/token` | 200 | 64 | `qa-22d3bd05-947b-49ed-827e-e210373cfb94` |
| 4 | `POST /v1/auth/token` | 200 | 66 | `qa-70e5d249-80ed-4fc4-855c-750a650f90c0` |
| 9 | `POST /v1/credits/purchases` | 200 | 42 | `qa-66109f25-0e93-4364-8272-5baa0ad88cda` |
| 12 | `POST /v1/credits/purchases` | 200 | 39 | `qa-dd57c604-6982-4fcf-ab73-2d3b8b23b644` |
| 10 | `POST /v1/credits/purchases` | 200 | 46 | `qa-debab660-93bb-4c3d-ab32-1ae9e805592d` |
| 8 | `POST /v1/credits/purchases` | 200 | 49 | `qa-0de4882e-94ea-4517-aa60-5eb64be839c2` |
| 13 | `POST /v1/credits/purchases` | 200 | 42 | `qa-6086fec2-c346-4060-b8e7-af4dba455478` |
| 11 | `POST /v1/credits/purchases` | 201 | 37 | `qa-3e37eec9-89c7-449b-87bb-3248976953d5` |
| 14 | `POST /v1/auth/token` | 200 | 14 | `qa-c29c7a21-7f1b-448e-b500-227c1793f56b` |
| 15 | `GET /v1/credits/balance` | 200 | 17 | `qa-e74de3e8-0de4-4770-bfce-4749d463e9b4` |
| 16 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-38bc26eb-571f-4a13-92c4-022f616e49c0` |
| 17 | `POST /v1/auth/token` | 401 | 8 | `qa-b25e5c83-4fe1-4dfc-8e1a-d9918dbf3bcf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c6de47e2-08d4-43ab-82d3-6f1772f8b90c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6de47e2-08d4-43ab-82d3-6f1772f8b90c
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","displayName":"QA c52dd54a89d8","password":"****","region":"eu"}

--- response: 201 in 444 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6de47e2-08d4-43ab-82d3-6f1772f8b90c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-c52dd54a89d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd","handle":"qa-c52dd54a89d8","displayName":"QA c52dd54a89d8","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.038322264Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6191a190-765e-49df-a9c5-b1eec5d64dd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6191a190-765e-49df-a9c5-b1eec5d64dd0
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","password":"****"}

--- response: 200 in 48 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-6191a190-765e-49df-a9c5-b1eec5d64dd0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-3f52df0a-44ca-4a47-b061-9e9a7c56ed24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f52df0a-44ca-4a47-b061-9e9a7c56ed24
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","password":"****"}

--- response: 200 in 48 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f52df0a-44ca-4a47-b061-9e9a7c56ed24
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-37fab094-8e7b-41d5-aed3-511c9915c3eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37fab094-8e7b-41d5-aed3-511c9915c3eb
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-37fab094-8e7b-41d5-aed3-511c9915c3eb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8eb5e835-99f0-4723-9523-28ee7270ef39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eb5e835-99f0-4723-9523-28ee7270ef39
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","password":"****"}

--- response: 200 in 65 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8eb5e835-99f0-4723-9523-28ee7270ef39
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-22d3bd05-947b-49ed-827e-e210373cfb94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22d3bd05-947b-49ed-827e-e210373cfb94
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","password":"****"}

--- response: 200 in 64 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-22d3bd05-947b-49ed-827e-e210373cfb94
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-70e5d249-80ed-4fc4-855c-750a650f90c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70e5d249-80ed-4fc4-855c-750a650f90c0
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","password":"****"}

--- response: 200 in 66 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-70e5d249-80ed-4fc4-855c-750a650f90c0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-66109f25-0e93-4364-8272-5baa0ad88cda

--- request headers ---
Accept: application/json
Idempotency-Key: qa-28bca1fb38234327936e44fc2929351c
X-Correlation-Id: qa-66109f25-0e93-4364-8272-5baa0ad88cda
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-66109f25-0e93-4364-8272-5baa0ad88cda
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
Location: /v1/credits/purchases/pur_20d54ef2-d1d9-4356-a151-7e836137cc42
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_20d54ef2-d1d9-4356-a151-7e836137cc42","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.606043655Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dd57c604-6982-4fcf-ab73-2d3b8b23b644

--- request headers ---
Accept: application/json
Idempotency-Key: qa-28bca1fb38234327936e44fc2929351c
X-Correlation-Id: qa-dd57c604-6982-4fcf-ab73-2d3b8b23b644
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 39 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd57c604-6982-4fcf-ab73-2d3b8b23b644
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
Location: /v1/credits/purchases/pur_20d54ef2-d1d9-4356-a151-7e836137cc42
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_20d54ef2-d1d9-4356-a151-7e836137cc42","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.606043655Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-debab660-93bb-4c3d-ab32-1ae9e805592d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-28bca1fb38234327936e44fc2929351c
X-Correlation-Id: qa-debab660-93bb-4c3d-ab32-1ae9e805592d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 46 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-debab660-93bb-4c3d-ab32-1ae9e805592d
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
Location: /v1/credits/purchases/pur_20d54ef2-d1d9-4356-a151-7e836137cc42
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_20d54ef2-d1d9-4356-a151-7e836137cc42","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.606043655Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0de4882e-94ea-4517-aa60-5eb64be839c2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-28bca1fb38234327936e44fc2929351c
X-Correlation-Id: qa-0de4882e-94ea-4517-aa60-5eb64be839c2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 49 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-0de4882e-94ea-4517-aa60-5eb64be839c2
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
Location: /v1/credits/purchases/pur_20d54ef2-d1d9-4356-a151-7e836137cc42
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_20d54ef2-d1d9-4356-a151-7e836137cc42","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.606043655Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6086fec2-c346-4060-b8e7-af4dba455478

--- request headers ---
Accept: application/json
Idempotency-Key: qa-28bca1fb38234327936e44fc2929351c
X-Correlation-Id: qa-6086fec2-c346-4060-b8e7-af4dba455478
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-6086fec2-c346-4060-b8e7-af4dba455478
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
Location: /v1/credits/purchases/pur_20d54ef2-d1d9-4356-a151-7e836137cc42
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_20d54ef2-d1d9-4356-a151-7e836137cc42","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.606043655Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3e37eec9-89c7-449b-87bb-3248976953d5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-28bca1fb38234327936e44fc2929351c
X-Correlation-Id: qa-3e37eec9-89c7-449b-87bb-3248976953d5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e37eec9-89c7-449b-87bb-3248976953d5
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
Location: /v1/credits/purchases/pur_20d54ef2-d1d9-4356-a151-7e836137cc42
Content-Length: 144

{"id":"pur_20d54ef2-d1d9-4356-a151-7e836137cc42","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.606043655Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-c29c7a21-7f1b-448e-b500-227c1793f56b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c29c7a21-7f1b-448e-b500-227c1793f56b
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c29c7a21-7f1b-448e-b500-227c1793f56b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-e74de3e8-0de4-4770-bfce-4749d463e9b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e74de3e8-0de4-4770-bfce-4749d463e9b4
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e74de3e8-0de4-4770-bfce-4749d463e9b4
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

{"balance":15,"currency":"credits","accountId":"acc_abb7fbba-13be-463f-a2bd-8f36e7efebdd"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38bc26eb-571f-4a13-92c4-022f616e49c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38bc26eb-571f-4a13-92c4-022f616e49c0
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38bc26eb-571f-4a13-92c4-022f616e49c0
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
correlation: qa-b25e5c83-4fe1-4dfc-8e1a-d9918dbf3bcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b25e5c83-4fe1-4dfc-8e1a-d9918dbf3bcf
Content-Type: application/json

--- request body ---
{"handle":"qa-c52dd54a89d8","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b25e5c83-4fe1-4dfc-8e1a-d9918dbf3bcf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b25e5c83-4fe1-4dfc-8e1a-d9918dbf3bcf"}
```
