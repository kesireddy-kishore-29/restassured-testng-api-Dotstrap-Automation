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
| 1 | `POST /v1/accounts` | 201 | 451 | `qa-06d412ac-8015-4c60-b807-aad89ae2189a` |
| 6 | `POST /v1/auth/token` | 200 | 75 | `qa-374a39e4-5d66-4633-9a16-f12199eee03d` |
| 3 | `POST /v1/auth/token` | 200 | 82 | `qa-e1be56db-0ba3-4961-b31d-ebf25f437db8` |
| 5 | `POST /v1/auth/token` | 200 | 85 | `qa-14a8c27f-8583-49ea-ba2b-30ded63d545b` |
| 2 | `POST /v1/auth/token` | 200 | 90 | `qa-6bb945f6-10d5-4441-9f63-5e8f3d4c91d9` |
| 4 | `POST /v1/auth/token` | 200 | 89 | `qa-5cfe9c29-44d6-4f04-8276-24fb4bad35f7` |
| 7 | `POST /v1/auth/token` | 200 | 84 | `qa-6bf2e59e-2f52-4793-9800-9cb6f0e28baa` |
| 11 | `POST /v1/credits/purchases` | 200 | 20 | `qa-d1e86a70-a6b7-41dd-855e-3143157f4606` |
| 8 | `POST /v1/credits/purchases` | 201 | 41 | `qa-23cb23b1-4786-41a1-97ce-bacc015abcda` |
| 12 | `POST /v1/credits/purchases` | 200 | 23 | `qa-29b60734-3375-4d5a-a0d9-5d46771cb33a` |
| 9 | `POST /v1/credits/purchases` | 200 | 43 | `qa-c17e91ea-df20-4b85-9c6b-5bea52357152` |
| 10 | `POST /v1/credits/purchases` | 200 | 46 | `qa-1a9c6e7b-c804-4b9c-a2ed-50df9d58b27b` |
| 13 | `POST /v1/credits/purchases` | 200 | 32 | `qa-c0c1213a-e752-409b-b25a-b5753cec8ada` |
| 14 | `POST /v1/auth/token` | 200 | 34 | `qa-3e9d7b56-2896-4131-b9ff-539f2dc6e347` |
| 15 | `GET /v1/credits/balance` | 200 | 16 | `qa-82d7be09-b2f9-487c-b73a-e938d4cfe599` |
| 16 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-50895b96-e42b-45b6-96d5-407d81e40a3a` |
| 17 | `POST /v1/auth/token` | 401 | 11 | `qa-ea479091-8978-47ea-a3aa-be74a277a6f1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-06d412ac-8015-4c60-b807-aad89ae2189a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06d412ac-8015-4c60-b807-aad89ae2189a
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","displayName":"QA 84578fcbc757","password":"****","region":"eu"}

--- response: 201 in 451 ms ---
Date: Fri, 11 Dec 2026 18:22:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-06d412ac-8015-4c60-b807-aad89ae2189a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 11
Location: /v1/accounts/qa-84578fcbc757
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f91faf97-f0b7-45da-a904-65ea70187815","handle":"qa-84578fcbc757","displayName":"QA 84578fcbc757","region":"eu","role":"user","createdAt":"2026-12-11T18:22:14.824627832Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-374a39e4-5d66-4633-9a16-f12199eee03d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-374a39e4-5d66-4633-9a16-f12199eee03d
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","password":"****"}

--- response: 200 in 75 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-374a39e4-5d66-4633-9a16-f12199eee03d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f91faf97-f0b7-45da-a904-65ea70187815"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1be56db-0ba3-4961-b31d-ebf25f437db8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1be56db-0ba3-4961-b31d-ebf25f437db8
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","password":"****"}

--- response: 200 in 82 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1be56db-0ba3-4961-b31d-ebf25f437db8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f91faf97-f0b7-45da-a904-65ea70187815"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-14a8c27f-8583-49ea-ba2b-30ded63d545b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14a8c27f-8583-49ea-ba2b-30ded63d545b
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","password":"****"}

--- response: 200 in 85 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-14a8c27f-8583-49ea-ba2b-30ded63d545b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f91faf97-f0b7-45da-a904-65ea70187815"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6bb945f6-10d5-4441-9f63-5e8f3d4c91d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bb945f6-10d5-4441-9f63-5e8f3d4c91d9
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","password":"****"}

--- response: 200 in 90 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bb945f6-10d5-4441-9f63-5e8f3d4c91d9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f91faf97-f0b7-45da-a904-65ea70187815"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5cfe9c29-44d6-4f04-8276-24fb4bad35f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cfe9c29-44d6-4f04-8276-24fb4bad35f7
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","password":"****"}

--- response: 200 in 89 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cfe9c29-44d6-4f04-8276-24fb4bad35f7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f91faf97-f0b7-45da-a904-65ea70187815"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-6bf2e59e-2f52-4793-9800-9cb6f0e28baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bf2e59e-2f52-4793-9800-9cb6f0e28baa
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","password":"****"}

--- response: 200 in 84 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bf2e59e-2f52-4793-9800-9cb6f0e28baa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f91faf97-f0b7-45da-a904-65ea70187815"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d1e86a70-a6b7-41dd-855e-3143157f4606

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ecc43ba0f740498b8a6c151a6d422355
X-Correlation-Id: qa-d1e86a70-a6b7-41dd-855e-3143157f4606
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1e86a70-a6b7-41dd-855e-3143157f4606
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
Location: /v1/credits/purchases/pur_64f1d200-1617-4895-8b29-c7c5cd05a95a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_64f1d200-1617-4895-8b29-c7c5cd05a95a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.428159127Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-23cb23b1-4786-41a1-97ce-bacc015abcda

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ecc43ba0f740498b8a6c151a6d422355
X-Correlation-Id: qa-23cb23b1-4786-41a1-97ce-bacc015abcda
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-23cb23b1-4786-41a1-97ce-bacc015abcda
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
Location: /v1/credits/purchases/pur_64f1d200-1617-4895-8b29-c7c5cd05a95a
Content-Length: 144

{"id":"pur_64f1d200-1617-4895-8b29-c7c5cd05a95a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.428159127Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-29b60734-3375-4d5a-a0d9-5d46771cb33a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ecc43ba0f740498b8a6c151a6d422355
X-Correlation-Id: qa-29b60734-3375-4d5a-a0d9-5d46771cb33a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-29b60734-3375-4d5a-a0d9-5d46771cb33a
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
Location: /v1/credits/purchases/pur_64f1d200-1617-4895-8b29-c7c5cd05a95a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_64f1d200-1617-4895-8b29-c7c5cd05a95a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.428159127Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c17e91ea-df20-4b85-9c6b-5bea52357152

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ecc43ba0f740498b8a6c151a6d422355
X-Correlation-Id: qa-c17e91ea-df20-4b85-9c6b-5bea52357152
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 43 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c17e91ea-df20-4b85-9c6b-5bea52357152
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
Location: /v1/credits/purchases/pur_64f1d200-1617-4895-8b29-c7c5cd05a95a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_64f1d200-1617-4895-8b29-c7c5cd05a95a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.428159127Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1a9c6e7b-c804-4b9c-a2ed-50df9d58b27b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ecc43ba0f740498b8a6c151a6d422355
X-Correlation-Id: qa-1a9c6e7b-c804-4b9c-a2ed-50df9d58b27b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a9c6e7b-c804-4b9c-a2ed-50df9d58b27b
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
Location: /v1/credits/purchases/pur_64f1d200-1617-4895-8b29-c7c5cd05a95a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_64f1d200-1617-4895-8b29-c7c5cd05a95a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.428159127Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c0c1213a-e752-409b-b25a-b5753cec8ada

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ecc43ba0f740498b8a6c151a6d422355
X-Correlation-Id: qa-c0c1213a-e752-409b-b25a-b5753cec8ada
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0c1213a-e752-409b-b25a-b5753cec8ada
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
Location: /v1/credits/purchases/pur_64f1d200-1617-4895-8b29-c7c5cd05a95a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_64f1d200-1617-4895-8b29-c7c5cd05a95a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.428159127Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-3e9d7b56-2896-4131-b9ff-539f2dc6e347

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e9d7b56-2896-4131-b9ff-539f2dc6e347
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e9d7b56-2896-4131-b9ff-539f2dc6e347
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f91faf97-f0b7-45da-a904-65ea70187815"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-82d7be09-b2f9-487c-b73a-e938d4cfe599

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82d7be09-b2f9-487c-b73a-e938d4cfe599
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-82d7be09-b2f9-487c-b73a-e938d4cfe599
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

{"balance":15,"currency":"credits","accountId":"acc_f91faf97-f0b7-45da-a904-65ea70187815"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50895b96-e42b-45b6-96d5-407d81e40a3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50895b96-e42b-45b6-96d5-407d81e40a3a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50895b96-e42b-45b6-96d5-407d81e40a3a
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
correlation: qa-ea479091-8978-47ea-a3aa-be74a277a6f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea479091-8978-47ea-a3aa-be74a277a6f1
Content-Type: application/json

--- request body ---
{"handle":"qa-84578fcbc757","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea479091-8978-47ea-a3aa-be74a277a6f1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ea479091-8978-47ea-a3aa-be74a277a6f1"}
```
