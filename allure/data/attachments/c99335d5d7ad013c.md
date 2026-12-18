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
| 1 | `POST /v1/accounts` | 201 | 289 | `qa-7e47c1e5-827b-499c-acc4-2efec83fabd2` |
| 4 | `POST /v1/auth/token` | 200 | 68 | `qa-240bddcb-9826-4196-8f40-e16a58d08c2e` |
| 5 | `POST /v1/auth/token` | 200 | 66 | `qa-94053ec8-475e-40fb-a61a-c10c463bde29` |
| 7 | `POST /v1/auth/token` | 200 | 66 | `qa-4de03289-9b54-41b8-9497-d01e36951fbb` |
| 3 | `POST /v1/auth/token` | 200 | 74 | `qa-d7dda84d-08cf-49ca-88d3-cfac88c75d60` |
| 6 | `POST /v1/auth/token` | 200 | 68 | `qa-ccab7c24-e8a1-4f4e-9be7-828659d4fd09` |
| 2 | `POST /v1/auth/token` | 200 | 72 | `qa-2abe2c5e-d07d-4a8b-9a64-737f9d33d157` |
| 9 | `POST /v1/credits/purchases` | 201 | 31 | `qa-37ce20b3-9520-4656-afd9-94a8122858d3` |
| 13 | `POST /v1/credits/purchases` | 200 | 14 | `qa-bf3a8c04-550a-4167-bb3d-1e784f5a7883` |
| 11 | `POST /v1/credits/purchases` | 200 | 31 | `qa-11f34c0c-7531-46ca-ae56-b120c0b66655` |
| 12 | `POST /v1/credits/purchases` | 200 | 24 | `qa-d876ab21-c495-4c78-b4b9-622513dc0a39` |
| 8 | `POST /v1/credits/purchases` | 200 | 38 | `qa-e7b1169d-9c34-4e4f-a7ab-19ed391acb88` |
| 10 | `POST /v1/credits/purchases` | 200 | 37 | `qa-74f95fad-8b75-40a4-b85f-dc88d0d028a0` |
| 14 | `POST /v1/auth/token` | 200 | 13 | `qa-c17600b0-cdec-480f-8f25-34f2400301f1` |
| 15 | `GET /v1/credits/balance` | 200 | 7 | `qa-b47bb13d-d79d-4ea4-b5ec-95241801bea6` |
| 16 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d79fd376-f84a-4e82-bf1b-fb43c52cf407` |
| 17 | `POST /v1/auth/token` | 401 | 6 | `qa-6d40c6e8-d6f7-4013-a35a-dfbc840a60b0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7e47c1e5-827b-499c-acc4-2efec83fabd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e47c1e5-827b-499c-acc4-2efec83fabd2
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","displayName":"QA 90af4772e4e3","password":"****","region":"eu"}

--- response: 201 in 289 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e47c1e5-827b-499c-acc4-2efec83fabd2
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
Location: /v1/accounts/qa-90af4772e4e3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a","handle":"qa-90af4772e4e3","displayName":"QA 90af4772e4e3","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.175760699Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-240bddcb-9826-4196-8f40-e16a58d08c2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-240bddcb-9826-4196-8f40-e16a58d08c2e
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","password":"****"}

--- response: 200 in 68 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-240bddcb-9826-4196-8f40-e16a58d08c2e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-94053ec8-475e-40fb-a61a-c10c463bde29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94053ec8-475e-40fb-a61a-c10c463bde29
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","password":"****"}

--- response: 200 in 66 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-94053ec8-475e-40fb-a61a-c10c463bde29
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-4de03289-9b54-41b8-9497-d01e36951fbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4de03289-9b54-41b8-9497-d01e36951fbb
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","password":"****"}

--- response: 200 in 66 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4de03289-9b54-41b8-9497-d01e36951fbb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d7dda84d-08cf-49ca-88d3-cfac88c75d60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7dda84d-08cf-49ca-88d3-cfac88c75d60
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","password":"****"}

--- response: 200 in 74 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7dda84d-08cf-49ca-88d3-cfac88c75d60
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ccab7c24-e8a1-4f4e-9be7-828659d4fd09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccab7c24-e8a1-4f4e-9be7-828659d4fd09
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","password":"****"}

--- response: 200 in 68 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccab7c24-e8a1-4f4e-9be7-828659d4fd09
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2abe2c5e-d07d-4a8b-9a64-737f9d33d157

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2abe2c5e-d07d-4a8b-9a64-737f9d33d157
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","password":"****"}

--- response: 200 in 72 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2abe2c5e-d07d-4a8b-9a64-737f9d33d157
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-37ce20b3-9520-4656-afd9-94a8122858d3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-197758f045394cd08be6bc3b3791eeac
X-Correlation-Id: qa-37ce20b3-9520-4656-afd9-94a8122858d3
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-37ce20b3-9520-4656-afd9-94a8122858d3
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
Location: /v1/credits/purchases/pur_1bdd0623-e483-4552-bbb2-1764c951c049
Content-Length: 144

{"id":"pur_1bdd0623-e483-4552-bbb2-1764c951c049","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.652453397Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-bf3a8c04-550a-4167-bb3d-1e784f5a7883

--- request headers ---
Accept: application/json
Idempotency-Key: qa-197758f045394cd08be6bc3b3791eeac
X-Correlation-Id: qa-bf3a8c04-550a-4167-bb3d-1e784f5a7883
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf3a8c04-550a-4167-bb3d-1e784f5a7883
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
Location: /v1/credits/purchases/pur_1bdd0623-e483-4552-bbb2-1764c951c049
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_1bdd0623-e483-4552-bbb2-1764c951c049","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.652453397Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-11f34c0c-7531-46ca-ae56-b120c0b66655

--- request headers ---
Accept: application/json
Idempotency-Key: qa-197758f045394cd08be6bc3b3791eeac
X-Correlation-Id: qa-11f34c0c-7531-46ca-ae56-b120c0b66655
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-11f34c0c-7531-46ca-ae56-b120c0b66655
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
Location: /v1/credits/purchases/pur_1bdd0623-e483-4552-bbb2-1764c951c049
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_1bdd0623-e483-4552-bbb2-1764c951c049","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.652453397Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d876ab21-c495-4c78-b4b9-622513dc0a39

--- request headers ---
Accept: application/json
Idempotency-Key: qa-197758f045394cd08be6bc3b3791eeac
X-Correlation-Id: qa-d876ab21-c495-4c78-b4b9-622513dc0a39
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d876ab21-c495-4c78-b4b9-622513dc0a39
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
Location: /v1/credits/purchases/pur_1bdd0623-e483-4552-bbb2-1764c951c049
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_1bdd0623-e483-4552-bbb2-1764c951c049","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.652453397Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e7b1169d-9c34-4e4f-a7ab-19ed391acb88

--- request headers ---
Accept: application/json
Idempotency-Key: qa-197758f045394cd08be6bc3b3791eeac
X-Correlation-Id: qa-e7b1169d-9c34-4e4f-a7ab-19ed391acb88
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 38 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7b1169d-9c34-4e4f-a7ab-19ed391acb88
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
Location: /v1/credits/purchases/pur_1bdd0623-e483-4552-bbb2-1764c951c049
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_1bdd0623-e483-4552-bbb2-1764c951c049","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.652453397Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-74f95fad-8b75-40a4-b85f-dc88d0d028a0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-197758f045394cd08be6bc3b3791eeac
X-Correlation-Id: qa-74f95fad-8b75-40a4-b85f-dc88d0d028a0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 37 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-74f95fad-8b75-40a4-b85f-dc88d0d028a0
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
Location: /v1/credits/purchases/pur_1bdd0623-e483-4552-bbb2-1764c951c049
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_1bdd0623-e483-4552-bbb2-1764c951c049","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.652453397Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-c17600b0-cdec-480f-8f25-34f2400301f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c17600b0-cdec-480f-8f25-34f2400301f1
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c17600b0-cdec-480f-8f25-34f2400301f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-b47bb13d-d79d-4ea4-b5ec-95241801bea6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b47bb13d-d79d-4ea4-b5ec-95241801bea6
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b47bb13d-d79d-4ea4-b5ec-95241801bea6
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

{"balance":15,"currency":"credits","accountId":"acc_06f9fb84-2baa-4e2a-8760-28047439a56a"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d79fd376-f84a-4e82-bf1b-fb43c52cf407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d79fd376-f84a-4e82-bf1b-fb43c52cf407
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d79fd376-f84a-4e82-bf1b-fb43c52cf407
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
correlation: qa-6d40c6e8-d6f7-4013-a35a-dfbc840a60b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d40c6e8-d6f7-4013-a35a-dfbc840a60b0
Content-Type: application/json

--- request body ---
{"handle":"qa-90af4772e4e3","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d40c6e8-d6f7-4013-a35a-dfbc840a60b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d40c6e8-d6f7-4013-a35a-dfbc840a60b0"}
```
