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
| 1 | `POST /v1/accounts` | 201 | 451 | `qa-349cd2d2-8799-4020-b847-3a14640582e6` |
| 2 | `POST /v1/auth/token` | 200 | 90 | `qa-be1dda91-bdc4-4a85-bf0e-e03db694f3e6` |
| 6 | `POST /v1/auth/token` | 200 | 71 | `qa-c245bc4c-87c7-4407-9adb-f2bb7e1b6ba3` |
| 3 | `POST /v1/auth/token` | 200 | 89 | `qa-f0f3290e-e210-42b3-b4da-9885d0f4af54` |
| 7 | `POST /v1/auth/token` | 200 | 73 | `qa-f39d0ac5-a35e-4bce-b7ef-aff51000df5a` |
| 5 | `POST /v1/auth/token` | 200 | 88 | `qa-83c82e0f-bd02-4e28-a698-aedfa129b9bf` |
| 4 | `POST /v1/auth/token` | 200 | 91 | `qa-54e89af5-556a-4776-87ad-a19ad71e2072` |
| 13 | `POST /v1/credits/purchases` | 200 | 53 | `qa-3e13d858-201a-4110-b764-b49523e38154` |
| 11 | `POST /v1/credits/purchases` | 201 | 59 | `qa-e66dec56-535e-490e-bda6-b6a257325856` |
| 10 | `POST /v1/credits/purchases` | 200 | 64 | `qa-450f0957-2cc8-4911-b860-8c632734454e` |
| 8 | `POST /v1/credits/purchases` | 200 | 71 | `qa-904bdae0-be5e-46d8-a4d6-f578869f602f` |
| 12 | `POST /v1/credits/purchases` | 200 | 60 | `qa-e28c3f97-5436-4990-82fe-7fabe7fe5d00` |
| 9 | `POST /v1/credits/purchases` | 200 | 72 | `qa-748342bd-91dc-4918-a448-768122bf3208` |
| 14 | `POST /v1/auth/token` | 200 | 39 | `qa-247467e7-bad3-4c3a-b4e2-1e6f209b5e8f` |
| 15 | `GET /v1/credits/balance` | 200 | 19 | `qa-085d8e95-d287-4eab-9db1-f3aee62f4ba9` |
| 16 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-b7a8c982-6b0c-4fd4-a615-2f870a4a06ec` |
| 17 | `POST /v1/auth/token` | 401 | 10 | `qa-ac629dcc-a392-440c-8d3c-18f21338fd8d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-349cd2d2-8799-4020-b847-3a14640582e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-349cd2d2-8799-4020-b847-3a14640582e6
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","displayName":"QA 302fc34d8b50","password":"****","region":"eu"}

--- response: 201 in 451 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-349cd2d2-8799-4020-b847-3a14640582e6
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
Location: /v1/accounts/qa-302fc34d8b50
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8","handle":"qa-302fc34d8b50","displayName":"QA 302fc34d8b50","region":"eu","role":"user","createdAt":"2026-12-07T11:44:44.766548280Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-be1dda91-bdc4-4a85-bf0e-e03db694f3e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be1dda91-bdc4-4a85-bf0e-e03db694f3e6
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","password":"****"}

--- response: 200 in 90 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-be1dda91-bdc4-4a85-bf0e-e03db694f3e6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c245bc4c-87c7-4407-9adb-f2bb7e1b6ba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c245bc4c-87c7-4407-9adb-f2bb7e1b6ba3
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","password":"****"}

--- response: 200 in 71 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-c245bc4c-87c7-4407-9adb-f2bb7e1b6ba3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f0f3290e-e210-42b3-b4da-9885d0f4af54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0f3290e-e210-42b3-b4da-9885d0f4af54
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","password":"****"}

--- response: 200 in 89 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0f3290e-e210-42b3-b4da-9885d0f4af54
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f39d0ac5-a35e-4bce-b7ef-aff51000df5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f39d0ac5-a35e-4bce-b7ef-aff51000df5a
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","password":"****"}

--- response: 200 in 73 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-f39d0ac5-a35e-4bce-b7ef-aff51000df5a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-83c82e0f-bd02-4e28-a698-aedfa129b9bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83c82e0f-bd02-4e28-a698-aedfa129b9bf
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","password":"****"}

--- response: 200 in 88 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-83c82e0f-bd02-4e28-a698-aedfa129b9bf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-54e89af5-556a-4776-87ad-a19ad71e2072

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54e89af5-556a-4776-87ad-a19ad71e2072
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","password":"****"}

--- response: 200 in 91 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-54e89af5-556a-4776-87ad-a19ad71e2072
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3e13d858-201a-4110-b764-b49523e38154

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1999ce52b574559af83469fb7acd5e2
X-Correlation-Id: qa-3e13d858-201a-4110-b764-b49523e38154
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 53 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e13d858-201a-4110-b764-b49523e38154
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
Location: /v1/credits/purchases/pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.348239376Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e66dec56-535e-490e-bda6-b6a257325856

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1999ce52b574559af83469fb7acd5e2
X-Correlation-Id: qa-e66dec56-535e-490e-bda6-b6a257325856
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 59 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e66dec56-535e-490e-bda6-b6a257325856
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
Location: /v1/credits/purchases/pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf
Content-Length: 144

{"id":"pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.348239376Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-450f0957-2cc8-4911-b860-8c632734454e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1999ce52b574559af83469fb7acd5e2
X-Correlation-Id: qa-450f0957-2cc8-4911-b860-8c632734454e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 64 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-450f0957-2cc8-4911-b860-8c632734454e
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
Location: /v1/credits/purchases/pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.348239376Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-904bdae0-be5e-46d8-a4d6-f578869f602f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1999ce52b574559af83469fb7acd5e2
X-Correlation-Id: qa-904bdae0-be5e-46d8-a4d6-f578869f602f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 71 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-904bdae0-be5e-46d8-a4d6-f578869f602f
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
Location: /v1/credits/purchases/pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.348239376Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e28c3f97-5436-4990-82fe-7fabe7fe5d00

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1999ce52b574559af83469fb7acd5e2
X-Correlation-Id: qa-e28c3f97-5436-4990-82fe-7fabe7fe5d00
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 60 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e28c3f97-5436-4990-82fe-7fabe7fe5d00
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
Location: /v1/credits/purchases/pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.348239376Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-748342bd-91dc-4918-a448-768122bf3208

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1999ce52b574559af83469fb7acd5e2
X-Correlation-Id: qa-748342bd-91dc-4918-a448-768122bf3208
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 72 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-748342bd-91dc-4918-a448-768122bf3208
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
Location: /v1/credits/purchases/pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_e0f80f8d-8e6c-472b-9de0-2d9b63bf1fdf","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.348239376Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-247467e7-bad3-4c3a-b4e2-1e6f209b5e8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-247467e7-bad3-4c3a-b4e2-1e6f209b5e8f
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-247467e7-bad3-4c3a-b4e2-1e6f209b5e8f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-085d8e95-d287-4eab-9db1-f3aee62f4ba9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-085d8e95-d287-4eab-9db1-f3aee62f4ba9
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-085d8e95-d287-4eab-9db1-f3aee62f4ba9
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

{"balance":15,"currency":"credits","accountId":"acc_18e5d0b6-5f55-4544-89e8-f92e19e697d8"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b7a8c982-6b0c-4fd4-a615-2f870a4a06ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7a8c982-6b0c-4fd4-a615-2f870a4a06ec
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b7a8c982-6b0c-4fd4-a615-2f870a4a06ec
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
correlation: qa-ac629dcc-a392-440c-8d3c-18f21338fd8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac629dcc-a392-440c-8d3c-18f21338fd8d
Content-Type: application/json

--- request body ---
{"handle":"qa-302fc34d8b50","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac629dcc-a392-440c-8d3c-18f21338fd8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ac629dcc-a392-440c-8d3c-18f21338fd8d"}
```
