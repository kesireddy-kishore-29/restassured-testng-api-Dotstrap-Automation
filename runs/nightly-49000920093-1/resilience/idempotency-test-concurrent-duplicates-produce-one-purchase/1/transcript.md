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
| 1 | `POST /v1/accounts` | 201 | 325 | `qa-814d2d7a-d9d3-4234-9e51-d7c1d9823959` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-f26d8bfb-22b4-48e3-b8ba-9f58fe333e10` |
| 5 | `POST /v1/auth/token` | 200 | 44 | `qa-83ac4171-4553-49ea-818a-e4d60b1ceb13` |
| 4 | `POST /v1/auth/token` | 200 | 46 | `qa-8454b16b-db53-4877-ba30-e1d6a27e0ebf` |
| 7 | `POST /v1/auth/token` | 200 | 46 | `qa-f9d7aaf1-8e11-4605-9894-3cf76d177792` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-74eeb745-1ee7-415b-87aa-b4aa2499292d` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-413b0001-3e6a-435e-b846-1e17da569fc9` |
| 13 | `POST /v1/credits/purchases` | 200 | 45 | `qa-70ce6546-77d9-40a5-86b7-6a5cad4f5e46` |
| 12 | `POST /v1/credits/purchases` | 200 | 47 | `qa-92df512c-396a-422a-b5bd-8e31ba79f5e2` |
| 9 | `POST /v1/credits/purchases` | 200 | 55 | `qa-2fc7903a-6482-4be7-8006-d58dcbdb5ba9` |
| 8 | `POST /v1/credits/purchases` | 200 | 56 | `qa-c85a5f76-d6fd-4fe8-a338-5876733e95c2` |
| 10 | `POST /v1/credits/purchases` | 201 | 54 | `qa-c123da55-eee9-4ad8-82ff-f2668fccfcd8` |
| 11 | `POST /v1/credits/purchases` | 200 | 58 | `qa-de715b29-d8dc-45f1-adca-56edd33b1920` |
| 14 | `POST /v1/auth/token` | 200 | 18 | `qa-b3b06314-fb3a-4fe2-b434-4a9a547692e2` |
| 15 | `GET /v1/credits/balance` | 200 | 8 | `qa-b85a9767-ecab-428e-9955-380d9cc86212` |
| 16 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8936335d-d254-4b75-840e-13344696b185` |
| 17 | `POST /v1/auth/token` | 401 | 12 | `qa-8afb7581-9866-45e5-a6a7-6edebed489a5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-814d2d7a-d9d3-4234-9e51-d7c1d9823959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-814d2d7a-d9d3-4234-9e51-d7c1d9823959
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","displayName":"QA f57557efe893","password":"****","region":"eu"}

--- response: 201 in 325 ms ---
Date: Sat, 12 Dec 2026 16:59:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-814d2d7a-d9d3-4234-9e51-d7c1d9823959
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
Location: /v1/accounts/qa-f57557efe893
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5","handle":"qa-f57557efe893","displayName":"QA f57557efe893","region":"eu","role":"user","createdAt":"2026-12-12T16:59:59.799106644Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f26d8bfb-22b4-48e3-b8ba-9f58fe333e10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f26d8bfb-22b4-48e3-b8ba-9f58fe333e10
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f26d8bfb-22b4-48e3-b8ba-9f58fe333e10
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-83ac4171-4553-49ea-818a-e4d60b1ceb13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83ac4171-4553-49ea-818a-e4d60b1ceb13
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-83ac4171-4553-49ea-818a-e4d60b1ceb13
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-8454b16b-db53-4877-ba30-e1d6a27e0ebf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8454b16b-db53-4877-ba30-e1d6a27e0ebf
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8454b16b-db53-4877-ba30-e1d6a27e0ebf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f9d7aaf1-8e11-4605-9894-3cf76d177792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9d7aaf1-8e11-4605-9894-3cf76d177792
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9d7aaf1-8e11-4605-9894-3cf76d177792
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-74eeb745-1ee7-415b-87aa-b4aa2499292d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74eeb745-1ee7-415b-87aa-b4aa2499292d
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","password":"****"}

--- response: 200 in 49 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-74eeb745-1ee7-415b-87aa-b4aa2499292d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-413b0001-3e6a-435e-b846-1e17da569fc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-413b0001-3e6a-435e-b846-1e17da569fc9
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-413b0001-3e6a-435e-b846-1e17da569fc9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-70ce6546-77d9-40a5-86b7-6a5cad4f5e46

--- request headers ---
Accept: application/json
Idempotency-Key: qa-527936dbbbe948dbab432095b1e4954c
X-Correlation-Id: qa-70ce6546-77d9-40a5-86b7-6a5cad4f5e46
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 45 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-70ce6546-77d9-40a5-86b7-6a5cad4f5e46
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
Location: /v1/credits/purchases/pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.194723436Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-92df512c-396a-422a-b5bd-8e31ba79f5e2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-527936dbbbe948dbab432095b1e4954c
X-Correlation-Id: qa-92df512c-396a-422a-b5bd-8e31ba79f5e2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 47 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-92df512c-396a-422a-b5bd-8e31ba79f5e2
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
Location: /v1/credits/purchases/pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.194723436Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2fc7903a-6482-4be7-8006-d58dcbdb5ba9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-527936dbbbe948dbab432095b1e4954c
X-Correlation-Id: qa-2fc7903a-6482-4be7-8006-d58dcbdb5ba9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 55 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fc7903a-6482-4be7-8006-d58dcbdb5ba9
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
Location: /v1/credits/purchases/pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.194723436Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c85a5f76-d6fd-4fe8-a338-5876733e95c2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-527936dbbbe948dbab432095b1e4954c
X-Correlation-Id: qa-c85a5f76-d6fd-4fe8-a338-5876733e95c2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 56 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c85a5f76-d6fd-4fe8-a338-5876733e95c2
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
Location: /v1/credits/purchases/pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.194723436Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c123da55-eee9-4ad8-82ff-f2668fccfcd8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-527936dbbbe948dbab432095b1e4954c
X-Correlation-Id: qa-c123da55-eee9-4ad8-82ff-f2668fccfcd8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 54 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c123da55-eee9-4ad8-82ff-f2668fccfcd8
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
Location: /v1/credits/purchases/pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de
Content-Length: 144

{"id":"pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.194723436Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-de715b29-d8dc-45f1-adca-56edd33b1920

--- request headers ---
Accept: application/json
Idempotency-Key: qa-527936dbbbe948dbab432095b1e4954c
X-Correlation-Id: qa-de715b29-d8dc-45f1-adca-56edd33b1920
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 58 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-de715b29-d8dc-45f1-adca-56edd33b1920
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
Location: /v1/credits/purchases/pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_10ee7e1b-6c5e-4044-a1e8-512391fca0de","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.194723436Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-b3b06314-fb3a-4fe2-b434-4a9a547692e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3b06314-fb3a-4fe2-b434-4a9a547692e2
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3b06314-fb3a-4fe2-b434-4a9a547692e2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-b85a9767-ecab-428e-9955-380d9cc86212

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b85a9767-ecab-428e-9955-380d9cc86212
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b85a9767-ecab-428e-9955-380d9cc86212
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

{"balance":15,"currency":"credits","accountId":"acc_9581c0b2-4e37-40f1-8f0d-5cf8510f1eb5"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8936335d-d254-4b75-840e-13344696b185

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8936335d-d254-4b75-840e-13344696b185
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8936335d-d254-4b75-840e-13344696b185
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
correlation: qa-8afb7581-9866-45e5-a6a7-6edebed489a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8afb7581-9866-45e5-a6a7-6edebed489a5
Content-Type: application/json

--- request body ---
{"handle":"qa-f57557efe893","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8afb7581-9866-45e5-a6a7-6edebed489a5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8afb7581-9866-45e5-a6a7-6edebed489a5"}
```
