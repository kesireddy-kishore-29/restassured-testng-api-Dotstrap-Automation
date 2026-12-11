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
| 1 | `POST /v1/accounts` | 201 | 345 | `qa-29aa279f-6653-40c2-92af-8bc1cfcaa0c8` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-c098ce1d-db38-4f34-a066-5950b6acfc98` |
| 4 | `POST /v1/auth/token` | 200 | 39 | `qa-15c874cf-6cb1-4993-b0fa-1850eaf096db` |
| 5 | `POST /v1/auth/token` | 200 | 39 | `qa-186320ef-73f1-43e4-b0fe-2d5636e36add` |
| 7 | `POST /v1/auth/token` | 200 | 36 | `qa-8f45c840-5016-4f98-8ba7-6848a59776d5` |
| 2 | `POST /v1/auth/token` | 200 | 50 | `qa-2fe2b4fc-1970-4cab-8c94-22a64172d14c` |
| 6 | `POST /v1/auth/token` | 200 | 51 | `qa-d92ecfd2-a79c-4be4-873e-62d908d4b5ea` |
| 9 | `POST /v1/credits/purchases` | 200 | 38 | `qa-b998c23b-5aff-4e47-8d0c-b45c7f18297e` |
| 8 | `POST /v1/credits/purchases` | 200 | 46 | `qa-8049aa13-c00e-4b3e-927c-1fafcf506d5a` |
| 10 | `POST /v1/credits/purchases` | 201 | 36 | `qa-c6868a70-4ab3-4a8e-ae26-6b211a6bf887` |
| 12 | `POST /v1/credits/purchases` | 200 | 36 | `qa-fc14da32-4730-41b4-b52c-a906c975eab2` |
| 11 | `POST /v1/credits/purchases` | 200 | 43 | `qa-81dd72c0-236b-4cd4-bfef-981fe978a6ad` |
| 13 | `POST /v1/credits/purchases` | 200 | 40 | `qa-daaa9c5e-2077-4eb4-8e9f-e845af788f80` |
| 14 | `POST /v1/auth/token` | 200 | 32 | `qa-3714ca43-c57b-4bf3-8cdf-ed8e74a683e8` |
| 15 | `GET /v1/credits/balance` | 200 | 16 | `qa-a7271336-7a64-489c-8c8b-0645f921a052` |
| 16 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-eaf9c630-7c03-4a62-ab51-e06e3fd3c319` |
| 17 | `POST /v1/auth/token` | 401 | 11 | `qa-9b157dd1-5903-4100-b68e-334950fc4fff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-29aa279f-6653-40c2-92af-8bc1cfcaa0c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29aa279f-6653-40c2-92af-8bc1cfcaa0c8
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","displayName":"QA ab6918980227","password":"****","region":"eu"}

--- response: 201 in 345 ms ---
Date: Sat, 05 Dec 2026 10:53:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-29aa279f-6653-40c2-92af-8bc1cfcaa0c8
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
Location: /v1/accounts/qa-ab6918980227
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842","handle":"qa-ab6918980227","displayName":"QA ab6918980227","region":"eu","role":"user","createdAt":"2026-12-05T10:53:41.757720397Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c098ce1d-db38-4f34-a066-5950b6acfc98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c098ce1d-db38-4f34-a066-5950b6acfc98
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c098ce1d-db38-4f34-a066-5950b6acfc98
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-15c874cf-6cb1-4993-b0fa-1850eaf096db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15c874cf-6cb1-4993-b0fa-1850eaf096db
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-15c874cf-6cb1-4993-b0fa-1850eaf096db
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-186320ef-73f1-43e4-b0fe-2d5636e36add

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-186320ef-73f1-43e4-b0fe-2d5636e36add
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-186320ef-73f1-43e4-b0fe-2d5636e36add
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-8f45c840-5016-4f98-8ba7-6848a59776d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f45c840-5016-4f98-8ba7-6848a59776d5
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f45c840-5016-4f98-8ba7-6848a59776d5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2fe2b4fc-1970-4cab-8c94-22a64172d14c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe2b4fc-1970-4cab-8c94-22a64172d14c
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","password":"****"}

--- response: 200 in 50 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fe2b4fc-1970-4cab-8c94-22a64172d14c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d92ecfd2-a79c-4be4-873e-62d908d4b5ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d92ecfd2-a79c-4be4-873e-62d908d4b5ea
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","password":"****"}

--- response: 200 in 51 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d92ecfd2-a79c-4be4-873e-62d908d4b5ea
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b998c23b-5aff-4e47-8d0c-b45c7f18297e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7abcd24f1ac94922987bd4357dc5f8ff
X-Correlation-Id: qa-b998c23b-5aff-4e47-8d0c-b45c7f18297e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 38 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b998c23b-5aff-4e47-8d0c-b45c7f18297e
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
Location: /v1/credits/purchases/pur_a3813034-c538-4487-8759-43d124af24ea
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_a3813034-c538-4487-8759-43d124af24ea","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.190729735Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8049aa13-c00e-4b3e-927c-1fafcf506d5a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7abcd24f1ac94922987bd4357dc5f8ff
X-Correlation-Id: qa-8049aa13-c00e-4b3e-927c-1fafcf506d5a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 46 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8049aa13-c00e-4b3e-927c-1fafcf506d5a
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
Location: /v1/credits/purchases/pur_a3813034-c538-4487-8759-43d124af24ea
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_a3813034-c538-4487-8759-43d124af24ea","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.190729735Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c6868a70-4ab3-4a8e-ae26-6b211a6bf887

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7abcd24f1ac94922987bd4357dc5f8ff
X-Correlation-Id: qa-c6868a70-4ab3-4a8e-ae26-6b211a6bf887
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6868a70-4ab3-4a8e-ae26-6b211a6bf887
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
Location: /v1/credits/purchases/pur_a3813034-c538-4487-8759-43d124af24ea
Content-Length: 144

{"id":"pur_a3813034-c538-4487-8759-43d124af24ea","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.190729735Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fc14da32-4730-41b4-b52c-a906c975eab2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7abcd24f1ac94922987bd4357dc5f8ff
X-Correlation-Id: qa-fc14da32-4730-41b4-b52c-a906c975eab2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc14da32-4730-41b4-b52c-a906c975eab2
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
Location: /v1/credits/purchases/pur_a3813034-c538-4487-8759-43d124af24ea
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_a3813034-c538-4487-8759-43d124af24ea","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.190729735Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-81dd72c0-236b-4cd4-bfef-981fe978a6ad

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7abcd24f1ac94922987bd4357dc5f8ff
X-Correlation-Id: qa-81dd72c0-236b-4cd4-bfef-981fe978a6ad
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 43 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-81dd72c0-236b-4cd4-bfef-981fe978a6ad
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
Location: /v1/credits/purchases/pur_a3813034-c538-4487-8759-43d124af24ea
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_a3813034-c538-4487-8759-43d124af24ea","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.190729735Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-daaa9c5e-2077-4eb4-8e9f-e845af788f80

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7abcd24f1ac94922987bd4357dc5f8ff
X-Correlation-Id: qa-daaa9c5e-2077-4eb4-8e9f-e845af788f80
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 40 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-daaa9c5e-2077-4eb4-8e9f-e845af788f80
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
Location: /v1/credits/purchases/pur_a3813034-c538-4487-8759-43d124af24ea
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_a3813034-c538-4487-8759-43d124af24ea","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.190729735Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-3714ca43-c57b-4bf3-8cdf-ed8e74a683e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3714ca43-c57b-4bf3-8cdf-ed8e74a683e8
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3714ca43-c57b-4bf3-8cdf-ed8e74a683e8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-a7271336-7a64-489c-8c8b-0645f921a052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7271336-7a64-489c-8c8b-0645f921a052
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7271336-7a64-489c-8c8b-0645f921a052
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

{"balance":15,"currency":"credits","accountId":"acc_2aa3ead2-0802-4d7f-9551-4061f77c6842"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eaf9c630-7c03-4a62-ab51-e06e3fd3c319

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaf9c630-7c03-4a62-ab51-e06e3fd3c319
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eaf9c630-7c03-4a62-ab51-e06e3fd3c319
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
correlation: qa-9b157dd1-5903-4100-b68e-334950fc4fff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b157dd1-5903-4100-b68e-334950fc4fff
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6918980227","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b157dd1-5903-4100-b68e-334950fc4fff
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b157dd1-5903-4100-b68e-334950fc4fff"}
```
