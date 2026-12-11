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
| 1 | `POST /v1/accounts` | 201 | 449 | `qa-220c6bee-3839-4308-b1ef-cfccd2c30834` |
| 2 | `POST /v1/auth/token` | 200 | 77 | `qa-ac229951-3c5b-4ff9-bc9e-a2b4a97051b4` |
| 6 | `POST /v1/auth/token` | 200 | 68 | `qa-9faaa327-6419-4f96-8307-46d9a0d658a2` |
| 4 | `POST /v1/auth/token` | 200 | 78 | `qa-2605eb72-1fcf-4294-9a29-186500799dd3` |
| 3 | `POST /v1/auth/token` | 200 | 83 | `qa-c7e16105-26f8-48be-b98b-8394c80d3e90` |
| 5 | `POST /v1/auth/token` | 200 | 74 | `qa-f59138f6-49c3-439f-be6a-217507cc960c` |
| 7 | `POST /v1/auth/token` | 200 | 72 | `qa-f87b754d-5c42-4512-8c3b-0e02bd372c8a` |
| 10 | `POST /v1/credits/purchases` | 200 | 40 | `qa-dc068951-ee53-4dfd-bf56-795154db6122` |
| 11 | `POST /v1/credits/purchases` | 200 | 41 | `qa-644043b7-976f-403b-b494-dfb54974063a` |
| 13 | `POST /v1/credits/purchases` | 201 | 36 | `qa-c379bc7c-251b-4ba9-a71d-747f6bc9961e` |
| 12 | `POST /v1/credits/purchases` | 200 | 37 | `qa-5d454b18-c627-4b96-9768-a2933d4c0c9d` |
| 8 | `POST /v1/credits/purchases` | 200 | 57 | `qa-604ec6e8-df07-4ef5-b63e-0b130002e42a` |
| 9 | `POST /v1/credits/purchases` | 200 | 50 | `qa-8b16c681-524f-4a1b-833f-c8c1da0d2c87` |
| 14 | `POST /v1/auth/token` | 200 | 31 | `qa-6b3bdd8c-eb0a-411e-ae47-934832a4a6db` |
| 15 | `GET /v1/credits/balance` | 200 | 12 | `qa-59ea5abe-135a-4178-a759-e08faa7538c5` |
| 16 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d6878166-1376-4b9d-9469-266d9875ff03` |
| 17 | `POST /v1/auth/token` | 401 | 15 | `qa-0de9fc95-5818-45f1-a3dc-858a0eb768fe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-220c6bee-3839-4308-b1ef-cfccd2c30834

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-220c6bee-3839-4308-b1ef-cfccd2c30834
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","displayName":"QA 71ee9ff2247e","password":"****","region":"eu"}

--- response: 201 in 449 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-220c6bee-3839-4308-b1ef-cfccd2c30834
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
Location: /v1/accounts/qa-71ee9ff2247e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b","handle":"qa-71ee9ff2247e","displayName":"QA 71ee9ff2247e","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.480656242Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ac229951-3c5b-4ff9-bc9e-a2b4a97051b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac229951-3c5b-4ff9-bc9e-a2b4a97051b4
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","password":"****"}

--- response: 200 in 77 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac229951-3c5b-4ff9-bc9e-a2b4a97051b4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9faaa327-6419-4f96-8307-46d9a0d658a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9faaa327-6419-4f96-8307-46d9a0d658a2
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","password":"****"}

--- response: 200 in 68 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9faaa327-6419-4f96-8307-46d9a0d658a2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-2605eb72-1fcf-4294-9a29-186500799dd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2605eb72-1fcf-4294-9a29-186500799dd3
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","password":"****"}

--- response: 200 in 78 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-2605eb72-1fcf-4294-9a29-186500799dd3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c7e16105-26f8-48be-b98b-8394c80d3e90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7e16105-26f8-48be-b98b-8394c80d3e90
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","password":"****"}

--- response: 200 in 83 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7e16105-26f8-48be-b98b-8394c80d3e90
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f59138f6-49c3-439f-be6a-217507cc960c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f59138f6-49c3-439f-be6a-217507cc960c
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","password":"****"}

--- response: 200 in 74 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f59138f6-49c3-439f-be6a-217507cc960c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f87b754d-5c42-4512-8c3b-0e02bd372c8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f87b754d-5c42-4512-8c3b-0e02bd372c8a
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","password":"****"}

--- response: 200 in 72 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f87b754d-5c42-4512-8c3b-0e02bd372c8a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dc068951-ee53-4dfd-bf56-795154db6122

--- request headers ---
Accept: application/json
Idempotency-Key: qa-88b935ee916a4a339b6e473b00bad747
X-Correlation-Id: qa-dc068951-ee53-4dfd-bf56-795154db6122
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc068951-ee53-4dfd-bf56-795154db6122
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
Location: /v1/credits/purchases/pur_2171c11e-ae13-48f5-8003-c4e84ffafd54
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_2171c11e-ae13-48f5-8003-c4e84ffafd54","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.077869928Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-644043b7-976f-403b-b494-dfb54974063a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-88b935ee916a4a339b6e473b00bad747
X-Correlation-Id: qa-644043b7-976f-403b-b494-dfb54974063a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 41 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-644043b7-976f-403b-b494-dfb54974063a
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
Location: /v1/credits/purchases/pur_2171c11e-ae13-48f5-8003-c4e84ffafd54
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_2171c11e-ae13-48f5-8003-c4e84ffafd54","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.077869928Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c379bc7c-251b-4ba9-a71d-747f6bc9961e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-88b935ee916a4a339b6e473b00bad747
X-Correlation-Id: qa-c379bc7c-251b-4ba9-a71d-747f6bc9961e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c379bc7c-251b-4ba9-a71d-747f6bc9961e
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
Location: /v1/credits/purchases/pur_2171c11e-ae13-48f5-8003-c4e84ffafd54
Content-Length: 144

{"id":"pur_2171c11e-ae13-48f5-8003-c4e84ffafd54","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.077869928Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5d454b18-c627-4b96-9768-a2933d4c0c9d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-88b935ee916a4a339b6e473b00bad747
X-Correlation-Id: qa-5d454b18-c627-4b96-9768-a2933d4c0c9d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d454b18-c627-4b96-9768-a2933d4c0c9d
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
Location: /v1/credits/purchases/pur_2171c11e-ae13-48f5-8003-c4e84ffafd54
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_2171c11e-ae13-48f5-8003-c4e84ffafd54","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.077869928Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-604ec6e8-df07-4ef5-b63e-0b130002e42a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-88b935ee916a4a339b6e473b00bad747
X-Correlation-Id: qa-604ec6e8-df07-4ef5-b63e-0b130002e42a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 57 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-604ec6e8-df07-4ef5-b63e-0b130002e42a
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
Location: /v1/credits/purchases/pur_2171c11e-ae13-48f5-8003-c4e84ffafd54
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_2171c11e-ae13-48f5-8003-c4e84ffafd54","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.077869928Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8b16c681-524f-4a1b-833f-c8c1da0d2c87

--- request headers ---
Accept: application/json
Idempotency-Key: qa-88b935ee916a4a339b6e473b00bad747
X-Correlation-Id: qa-8b16c681-524f-4a1b-833f-c8c1da0d2c87
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b16c681-524f-4a1b-833f-c8c1da0d2c87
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
Location: /v1/credits/purchases/pur_2171c11e-ae13-48f5-8003-c4e84ffafd54
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_2171c11e-ae13-48f5-8003-c4e84ffafd54","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.077869928Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-6b3bdd8c-eb0a-411e-ae47-934832a4a6db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b3bdd8c-eb0a-411e-ae47-934832a4a6db
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b3bdd8c-eb0a-411e-ae47-934832a4a6db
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-59ea5abe-135a-4178-a759-e08faa7538c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59ea5abe-135a-4178-a759-e08faa7538c5
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-59ea5abe-135a-4178-a759-e08faa7538c5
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

{"balance":15,"currency":"credits","accountId":"acc_cfa03ef2-3a3a-43ac-9c2a-fb70e7d76f4b"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6878166-1376-4b9d-9469-266d9875ff03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6878166-1376-4b9d-9469-266d9875ff03
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6878166-1376-4b9d-9469-266d9875ff03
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
correlation: qa-0de9fc95-5818-45f1-a3dc-858a0eb768fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0de9fc95-5818-45f1-a3dc-858a0eb768fe
Content-Type: application/json

--- request body ---
{"handle":"qa-71ee9ff2247e","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0de9fc95-5818-45f1-a3dc-858a0eb768fe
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0de9fc95-5818-45f1-a3dc-858a0eb768fe"}
```
