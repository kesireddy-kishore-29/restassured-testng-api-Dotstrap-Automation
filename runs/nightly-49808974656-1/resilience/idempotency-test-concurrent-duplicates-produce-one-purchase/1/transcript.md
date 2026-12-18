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
| 1 | `POST /v1/accounts` | 201 | 421 | `qa-68158b88-12b3-4ff1-b6b9-7bdf98a2961c` |
| 3 | `POST /v1/auth/token` | 200 | 102 | `qa-006e7595-6252-4604-b95e-391b6898ac71` |
| 4 | `POST /v1/auth/token` | 200 | 96 | `qa-176cc72e-5640-427e-810d-2e8e085de787` |
| 2 | `POST /v1/auth/token` | 200 | 109 | `qa-6f3b64ac-cfdd-4863-8944-f85a81a72de8` |
| 7 | `POST /v1/auth/token` | 200 | 95 | `qa-b981782a-6794-4fc5-bd0e-cacad7a56eca` |
| 5 | `POST /v1/auth/token` | 200 | 103 | `qa-634bea2c-aec5-4049-8a3f-43856c911f3d` |
| 6 | `POST /v1/auth/token` | 200 | 111 | `qa-3de97768-bca7-4444-946a-5a90094456fb` |
| 10 | `POST /v1/credits/purchases` | 200 | 50 | `qa-543c16f6-fbf5-4874-9527-f5bdf5014012` |
| 8 | `POST /v1/credits/purchases` | 200 | 52 | `qa-7c0206c1-7587-44d6-a319-75d4ad46319f` |
| 9 | `POST /v1/credits/purchases` | 200 | 53 | `qa-68b4ecd9-5455-4fda-b9e6-cedaa4f7803a` |
| 11 | `POST /v1/credits/purchases` | 200 | 52 | `qa-76397b9d-b746-4ae0-b516-03cdc9e7e9ef` |
| 13 | `POST /v1/credits/purchases` | 200 | 34 | `qa-71dc1da7-d1f8-4185-85c8-db8875e6fa25` |
| 12 | `POST /v1/credits/purchases` | 201 | 49 | `qa-b20a9a58-e164-4b00-987f-be27c710742f` |
| 14 | `POST /v1/auth/token` | 200 | 35 | `qa-29a4da83-033d-4e88-9cea-939cc3ebb09d` |
| 15 | `GET /v1/credits/balance` | 200 | 13 | `qa-da868375-bbe0-4022-b582-df1ae9ae25c8` |
| 16 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-693b0390-4cbd-4e12-81a1-6335ba68cf45` |
| 17 | `POST /v1/auth/token` | 401 | 11 | `qa-4149ef86-02b2-4a4b-bd16-5a5f0f0c3012` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-68158b88-12b3-4ff1-b6b9-7bdf98a2961c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68158b88-12b3-4ff1-b6b9-7bdf98a2961c
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","displayName":"QA 1327021ac1bb","password":"****","region":"eu"}

--- response: 201 in 421 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-68158b88-12b3-4ff1-b6b9-7bdf98a2961c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-1327021ac1bb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4","handle":"qa-1327021ac1bb","displayName":"QA 1327021ac1bb","region":"eu","role":"user","createdAt":"2026-12-16T13:34:40.313769734Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-006e7595-6252-4604-b95e-391b6898ac71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-006e7595-6252-4604-b95e-391b6898ac71
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","password":"****"}

--- response: 200 in 102 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-006e7595-6252-4604-b95e-391b6898ac71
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-176cc72e-5640-427e-810d-2e8e085de787

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-176cc72e-5640-427e-810d-2e8e085de787
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","password":"****"}

--- response: 200 in 96 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-176cc72e-5640-427e-810d-2e8e085de787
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6f3b64ac-cfdd-4863-8944-f85a81a72de8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f3b64ac-cfdd-4863-8944-f85a81a72de8
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","password":"****"}

--- response: 200 in 109 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f3b64ac-cfdd-4863-8944-f85a81a72de8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-b981782a-6794-4fc5-bd0e-cacad7a56eca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b981782a-6794-4fc5-bd0e-cacad7a56eca
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","password":"****"}

--- response: 200 in 95 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b981782a-6794-4fc5-bd0e-cacad7a56eca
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-634bea2c-aec5-4049-8a3f-43856c911f3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-634bea2c-aec5-4049-8a3f-43856c911f3d
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","password":"****"}

--- response: 200 in 103 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-634bea2c-aec5-4049-8a3f-43856c911f3d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3de97768-bca7-4444-946a-5a90094456fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3de97768-bca7-4444-946a-5a90094456fb
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","password":"****"}

--- response: 200 in 111 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3de97768-bca7-4444-946a-5a90094456fb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-543c16f6-fbf5-4874-9527-f5bdf5014012

--- request headers ---
Accept: application/json
Idempotency-Key: qa-49676a85e123464a88b1d7baab10e876
X-Correlation-Id: qa-543c16f6-fbf5-4874-9527-f5bdf5014012
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 50 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-543c16f6-fbf5-4874-9527-f5bdf5014012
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
Location: /v1/credits/purchases/pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.952410137Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7c0206c1-7587-44d6-a319-75d4ad46319f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-49676a85e123464a88b1d7baab10e876
X-Correlation-Id: qa-7c0206c1-7587-44d6-a319-75d4ad46319f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 52 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c0206c1-7587-44d6-a319-75d4ad46319f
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
Location: /v1/credits/purchases/pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.952410137Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-68b4ecd9-5455-4fda-b9e6-cedaa4f7803a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-49676a85e123464a88b1d7baab10e876
X-Correlation-Id: qa-68b4ecd9-5455-4fda-b9e6-cedaa4f7803a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 53 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-68b4ecd9-5455-4fda-b9e6-cedaa4f7803a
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
Location: /v1/credits/purchases/pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.952410137Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-76397b9d-b746-4ae0-b516-03cdc9e7e9ef

--- request headers ---
Accept: application/json
Idempotency-Key: qa-49676a85e123464a88b1d7baab10e876
X-Correlation-Id: qa-76397b9d-b746-4ae0-b516-03cdc9e7e9ef
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 52 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-76397b9d-b746-4ae0-b516-03cdc9e7e9ef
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
Location: /v1/credits/purchases/pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.952410137Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-71dc1da7-d1f8-4185-85c8-db8875e6fa25

--- request headers ---
Accept: application/json
Idempotency-Key: qa-49676a85e123464a88b1d7baab10e876
X-Correlation-Id: qa-71dc1da7-d1f8-4185-85c8-db8875e6fa25
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 34 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-71dc1da7-d1f8-4185-85c8-db8875e6fa25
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
Location: /v1/credits/purchases/pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.952410137Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b20a9a58-e164-4b00-987f-be27c710742f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-49676a85e123464a88b1d7baab10e876
X-Correlation-Id: qa-b20a9a58-e164-4b00-987f-be27c710742f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 49 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b20a9a58-e164-4b00-987f-be27c710742f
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
Location: /v1/credits/purchases/pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2
Content-Length: 144

{"id":"pur_ec62d85b-701d-4c52-86fa-77b5fcd147f2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.952410137Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-29a4da83-033d-4e88-9cea-939cc3ebb09d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29a4da83-033d-4e88-9cea-939cc3ebb09d
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","password":"****"}

--- response: 200 in 35 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-29a4da83-033d-4e88-9cea-939cc3ebb09d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-da868375-bbe0-4022-b582-df1ae9ae25c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da868375-bbe0-4022-b582-df1ae9ae25c8
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-da868375-bbe0-4022-b582-df1ae9ae25c8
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

{"balance":15,"currency":"credits","accountId":"acc_71d465ef-9c28-4b4c-a709-64223be1e9e4"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-693b0390-4cbd-4e12-81a1-6335ba68cf45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-693b0390-4cbd-4e12-81a1-6335ba68cf45
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-693b0390-4cbd-4e12-81a1-6335ba68cf45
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
correlation: qa-4149ef86-02b2-4a4b-bd16-5a5f0f0c3012

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4149ef86-02b2-4a4b-bd16-5a5f0f0c3012
Content-Type: application/json

--- request body ---
{"handle":"qa-1327021ac1bb","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4149ef86-02b2-4a4b-bd16-5a5f0f0c3012
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4149ef86-02b2-4a4b-bd16-5a5f0f0c3012"}
```
