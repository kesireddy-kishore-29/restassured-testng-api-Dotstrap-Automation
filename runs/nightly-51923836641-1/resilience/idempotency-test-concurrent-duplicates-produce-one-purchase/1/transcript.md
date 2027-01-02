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
| 1 | `POST /v1/accounts` | 201 | 337 | `qa-a8512f5b-0c5e-44a7-80ec-6ee0a72a2a94` |
| 4 | `POST /v1/auth/token` | 200 | 60 | `qa-76fb47ee-25f3-45d7-b60d-717360f589e5` |
| 5 | `POST /v1/auth/token` | 200 | 63 | `qa-a1dd68d6-d2fd-43bf-b424-a7f701528162` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-9f312f8a-1f6b-4065-a20f-b113257c5007` |
| 2 | `POST /v1/auth/token` | 200 | 70 | `qa-408fff5f-a07c-407e-bde6-a3c655e87c9a` |
| 3 | `POST /v1/auth/token` | 200 | 71 | `qa-1b99af38-3f8a-4d4c-8b74-3330c46124aa` |
| 7 | `POST /v1/auth/token` | 200 | 65 | `qa-e825e544-eb9c-4d5d-bd10-9cfeed362a84` |
| 12 | `POST /v1/credits/purchases` | 200 | 46 | `qa-2a2f0bf4-29cb-401d-9219-831ab0e870ab` |
| 10 | `POST /v1/credits/purchases` | 200 | 51 | `qa-e0134a92-b187-479e-a106-4ca17a14ec4b` |
| 13 | `POST /v1/credits/purchases` | 200 | 48 | `qa-7fec3ab1-d633-4251-a645-bfbfd26e0f66` |
| 8 | `POST /v1/credits/purchases` | 200 | 58 | `qa-c69e3d4d-30b6-48a6-8c66-17f2874a2c4e` |
| 9 | `POST /v1/credits/purchases` | 200 | 57 | `qa-0a46780e-4205-4bf8-8753-ec7c1dc2861c` |
| 11 | `POST /v1/credits/purchases` | 201 | 64 | `qa-3e3e45e8-6169-439f-982f-521b41f28c60` |
| 14 | `POST /v1/auth/token` | 200 | 8 | `qa-fcea320c-7426-4736-910d-a0fe063be64a` |
| 15 | `GET /v1/credits/balance` | 200 | 8 | `qa-df4eebf8-fd29-4dee-a6a4-22e3cf4c4099` |
| 16 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-4106e1c8-773f-4a10-8917-b5a4f9c35d5a` |
| 17 | `POST /v1/auth/token` | 401 | 6 | `qa-9c362b8d-a4b9-488f-ab32-e66cde00eccb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a8512f5b-0c5e-44a7-80ec-6ee0a72a2a94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8512f5b-0c5e-44a7-80ec-6ee0a72a2a94
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","displayName":"QA c8aa41c17891","password":"****","region":"eu"}

--- response: 201 in 337 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8512f5b-0c5e-44a7-80ec-6ee0a72a2a94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-c8aa41c17891
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940","handle":"qa-c8aa41c17891","displayName":"QA c8aa41c17891","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.091649230Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-76fb47ee-25f3-45d7-b60d-717360f589e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76fb47ee-25f3-45d7-b60d-717360f589e5
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","password":"****"}

--- response: 200 in 60 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-76fb47ee-25f3-45d7-b60d-717360f589e5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a1dd68d6-d2fd-43bf-b424-a7f701528162

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1dd68d6-d2fd-43bf-b424-a7f701528162
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","password":"****"}

--- response: 200 in 63 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1dd68d6-d2fd-43bf-b424-a7f701528162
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9f312f8a-1f6b-4065-a20f-b113257c5007

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f312f8a-1f6b-4065-a20f-b113257c5007
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","password":"****"}

--- response: 200 in 63 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f312f8a-1f6b-4065-a20f-b113257c5007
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-408fff5f-a07c-407e-bde6-a3c655e87c9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-408fff5f-a07c-407e-bde6-a3c655e87c9a
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","password":"****"}

--- response: 200 in 70 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-408fff5f-a07c-407e-bde6-a3c655e87c9a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1b99af38-3f8a-4d4c-8b74-3330c46124aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b99af38-3f8a-4d4c-8b74-3330c46124aa
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","password":"****"}

--- response: 200 in 71 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b99af38-3f8a-4d4c-8b74-3330c46124aa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-e825e544-eb9c-4d5d-bd10-9cfeed362a84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e825e544-eb9c-4d5d-bd10-9cfeed362a84
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","password":"****"}

--- response: 200 in 65 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e825e544-eb9c-4d5d-bd10-9cfeed362a84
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2a2f0bf4-29cb-401d-9219-831ab0e870ab

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b1faafd0220343c08a0f03e57d43a104
X-Correlation-Id: qa-2a2f0bf4-29cb-401d-9219-831ab0e870ab
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 46 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a2f0bf4-29cb-401d-9219-831ab0e870ab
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
Location: /v1/credits/purchases/pur_ee0d78d4-7566-4006-a1a6-074625d05e2b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ee0d78d4-7566-4006-a1a6-074625d05e2b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.601689738Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e0134a92-b187-479e-a106-4ca17a14ec4b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b1faafd0220343c08a0f03e57d43a104
X-Correlation-Id: qa-e0134a92-b187-479e-a106-4ca17a14ec4b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 51 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0134a92-b187-479e-a106-4ca17a14ec4b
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
Location: /v1/credits/purchases/pur_ee0d78d4-7566-4006-a1a6-074625d05e2b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ee0d78d4-7566-4006-a1a6-074625d05e2b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.601689738Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7fec3ab1-d633-4251-a645-bfbfd26e0f66

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b1faafd0220343c08a0f03e57d43a104
X-Correlation-Id: qa-7fec3ab1-d633-4251-a645-bfbfd26e0f66
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 48 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fec3ab1-d633-4251-a645-bfbfd26e0f66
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
Location: /v1/credits/purchases/pur_ee0d78d4-7566-4006-a1a6-074625d05e2b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ee0d78d4-7566-4006-a1a6-074625d05e2b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.601689738Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c69e3d4d-30b6-48a6-8c66-17f2874a2c4e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b1faafd0220343c08a0f03e57d43a104
X-Correlation-Id: qa-c69e3d4d-30b6-48a6-8c66-17f2874a2c4e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 58 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c69e3d4d-30b6-48a6-8c66-17f2874a2c4e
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
Location: /v1/credits/purchases/pur_ee0d78d4-7566-4006-a1a6-074625d05e2b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ee0d78d4-7566-4006-a1a6-074625d05e2b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.601689738Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0a46780e-4205-4bf8-8753-ec7c1dc2861c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b1faafd0220343c08a0f03e57d43a104
X-Correlation-Id: qa-0a46780e-4205-4bf8-8753-ec7c1dc2861c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 57 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a46780e-4205-4bf8-8753-ec7c1dc2861c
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
Location: /v1/credits/purchases/pur_ee0d78d4-7566-4006-a1a6-074625d05e2b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ee0d78d4-7566-4006-a1a6-074625d05e2b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.601689738Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3e3e45e8-6169-439f-982f-521b41f28c60

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b1faafd0220343c08a0f03e57d43a104
X-Correlation-Id: qa-3e3e45e8-6169-439f-982f-521b41f28c60
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 64 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e3e45e8-6169-439f-982f-521b41f28c60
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
Location: /v1/credits/purchases/pur_ee0d78d4-7566-4006-a1a6-074625d05e2b
Content-Length: 144

{"id":"pur_ee0d78d4-7566-4006-a1a6-074625d05e2b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.601689738Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-fcea320c-7426-4736-910d-a0fe063be64a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcea320c-7426-4736-910d-a0fe063be64a
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcea320c-7426-4736-910d-a0fe063be64a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-df4eebf8-fd29-4dee-a6a4-22e3cf4c4099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df4eebf8-fd29-4dee-a6a4-22e3cf4c4099
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-df4eebf8-fd29-4dee-a6a4-22e3cf4c4099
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

{"balance":15,"currency":"credits","accountId":"acc_1a5dc32f-9d0b-4d78-ac55-7fedee7c5940"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4106e1c8-773f-4a10-8917-b5a4f9c35d5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4106e1c8-773f-4a10-8917-b5a4f9c35d5a
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4106e1c8-773f-4a10-8917-b5a4f9c35d5a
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
correlation: qa-9c362b8d-a4b9-488f-ab32-e66cde00eccb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c362b8d-a4b9-488f-ab32-e66cde00eccb
Content-Type: application/json

--- request body ---
{"handle":"qa-c8aa41c17891","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c362b8d-a4b9-488f-ab32-e66cde00eccb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c362b8d-a4b9-488f-ab32-e66cde00eccb"}
```
