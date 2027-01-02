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
| 1 | `POST /v1/accounts` | 201 | 369 | `qa-bdd0f781-80b2-4d8c-aaac-52e838b59389` |
| 4 | `POST /v1/auth/token` | 200 | 54 | `qa-04d501e7-30fa-4933-91fa-4ce94816ad93` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-0555d3ac-52f0-4277-a399-1b4410a223c2` |
| 5 | `POST /v1/auth/token` | 200 | 57 | `qa-0df67925-3e68-4b0f-8a0e-cfb3996d293f` |
| 6 | `POST /v1/auth/token` | 200 | 58 | `qa-fb1fa0d5-195a-4c3f-aabb-88b47998fb5a` |
| 2 | `POST /v1/auth/token` | 200 | 67 | `qa-5e8bb1c6-1772-4508-8a2d-014f4b49380b` |
| 7 | `POST /v1/auth/token` | 200 | 63 | `qa-7d832760-1d0a-4739-b91c-ec11c87bf6a4` |
| 11 | `POST /v1/credits/purchases` | 200 | 28 | `qa-c9a02ab9-a7c3-40d9-b010-42a398e8293c` |
| 8 | `POST /v1/credits/purchases` | 201 | 49 | `qa-ec2927fe-2382-44d1-9cc1-d3f8adaef77a` |
| 10 | `POST /v1/credits/purchases` | 200 | 43 | `qa-34249881-f4c1-4162-a8b2-1a64d303c172` |
| 9 | `POST /v1/credits/purchases` | 200 | 46 | `qa-c32f2a63-2303-4de8-aa97-06041199a343` |
| 12 | `POST /v1/credits/purchases` | 200 | 37 | `qa-b3282e76-021a-49f3-bed7-1b597933173b` |
| 13 | `POST /v1/credits/purchases` | 200 | 33 | `qa-81613e4e-1771-49a0-a7af-1e591774a897` |
| 14 | `POST /v1/auth/token` | 200 | 9 | `qa-6d2f26c8-086d-4c04-88d4-0fcfa1b22e25` |
| 15 | `GET /v1/credits/balance` | 200 | 8 | `qa-0f760384-7f0b-4e88-b15f-c351644bff59` |
| 16 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8b78c10d-7276-44ba-b9bf-e04d94e8a2eb` |
| 17 | `POST /v1/auth/token` | 401 | 5 | `qa-8a1cb4c5-5a30-44a1-96fa-18fa017013fc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bdd0f781-80b2-4d8c-aaac-52e838b59389

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdd0f781-80b2-4d8c-aaac-52e838b59389
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","displayName":"QA fb2b448c00f8","password":"****","region":"eu"}

--- response: 201 in 369 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdd0f781-80b2-4d8c-aaac-52e838b59389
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
Location: /v1/accounts/qa-fb2b448c00f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1","handle":"qa-fb2b448c00f8","displayName":"QA fb2b448c00f8","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.878832132Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-04d501e7-30fa-4933-91fa-4ce94816ad93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04d501e7-30fa-4933-91fa-4ce94816ad93
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-04d501e7-30fa-4933-91fa-4ce94816ad93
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0555d3ac-52f0-4277-a399-1b4410a223c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0555d3ac-52f0-4277-a399-1b4410a223c2
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","password":"****"}

--- response: 200 in 56 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0555d3ac-52f0-4277-a399-1b4410a223c2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0df67925-3e68-4b0f-8a0e-cfb3996d293f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df67925-3e68-4b0f-8a0e-cfb3996d293f
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","password":"****"}

--- response: 200 in 57 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0df67925-3e68-4b0f-8a0e-cfb3996d293f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fb1fa0d5-195a-4c3f-aabb-88b47998fb5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb1fa0d5-195a-4c3f-aabb-88b47998fb5a
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","password":"****"}

--- response: 200 in 58 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb1fa0d5-195a-4c3f-aabb-88b47998fb5a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5e8bb1c6-1772-4508-8a2d-014f4b49380b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e8bb1c6-1772-4508-8a2d-014f4b49380b
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","password":"****"}

--- response: 200 in 67 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e8bb1c6-1772-4508-8a2d-014f4b49380b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-7d832760-1d0a-4739-b91c-ec11c87bf6a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d832760-1d0a-4739-b91c-ec11c87bf6a4
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","password":"****"}

--- response: 200 in 63 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d832760-1d0a-4739-b91c-ec11c87bf6a4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c9a02ab9-a7c3-40d9-b010-42a398e8293c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-33f02bac671b463289c62a1033bf8ed9
X-Correlation-Id: qa-c9a02ab9-a7c3-40d9-b010-42a398e8293c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9a02ab9-a7c3-40d9-b010-42a398e8293c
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
Location: /v1/credits/purchases/pur_da8d8619-aefc-47fe-9bb6-d1985084764e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_da8d8619-aefc-47fe-9bb6-d1985084764e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.484610916Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ec2927fe-2382-44d1-9cc1-d3f8adaef77a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-33f02bac671b463289c62a1033bf8ed9
X-Correlation-Id: qa-ec2927fe-2382-44d1-9cc1-d3f8adaef77a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 49 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec2927fe-2382-44d1-9cc1-d3f8adaef77a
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
Location: /v1/credits/purchases/pur_da8d8619-aefc-47fe-9bb6-d1985084764e
Content-Length: 144

{"id":"pur_da8d8619-aefc-47fe-9bb6-d1985084764e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.484610916Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-34249881-f4c1-4162-a8b2-1a64d303c172

--- request headers ---
Accept: application/json
Idempotency-Key: qa-33f02bac671b463289c62a1033bf8ed9
X-Correlation-Id: qa-34249881-f4c1-4162-a8b2-1a64d303c172
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 43 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-34249881-f4c1-4162-a8b2-1a64d303c172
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
Location: /v1/credits/purchases/pur_da8d8619-aefc-47fe-9bb6-d1985084764e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_da8d8619-aefc-47fe-9bb6-d1985084764e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.484610916Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c32f2a63-2303-4de8-aa97-06041199a343

--- request headers ---
Accept: application/json
Idempotency-Key: qa-33f02bac671b463289c62a1033bf8ed9
X-Correlation-Id: qa-c32f2a63-2303-4de8-aa97-06041199a343
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 46 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c32f2a63-2303-4de8-aa97-06041199a343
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
Location: /v1/credits/purchases/pur_da8d8619-aefc-47fe-9bb6-d1985084764e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_da8d8619-aefc-47fe-9bb6-d1985084764e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.484610916Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b3282e76-021a-49f3-bed7-1b597933173b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-33f02bac671b463289c62a1033bf8ed9
X-Correlation-Id: qa-b3282e76-021a-49f3-bed7-1b597933173b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3282e76-021a-49f3-bed7-1b597933173b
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
Location: /v1/credits/purchases/pur_da8d8619-aefc-47fe-9bb6-d1985084764e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_da8d8619-aefc-47fe-9bb6-d1985084764e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.484610916Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-81613e4e-1771-49a0-a7af-1e591774a897

--- request headers ---
Accept: application/json
Idempotency-Key: qa-33f02bac671b463289c62a1033bf8ed9
X-Correlation-Id: qa-81613e4e-1771-49a0-a7af-1e591774a897
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-81613e4e-1771-49a0-a7af-1e591774a897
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
Location: /v1/credits/purchases/pur_da8d8619-aefc-47fe-9bb6-d1985084764e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_da8d8619-aefc-47fe-9bb6-d1985084764e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.484610916Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-6d2f26c8-086d-4c04-88d4-0fcfa1b22e25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d2f26c8-086d-4c04-88d4-0fcfa1b22e25
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","password":"****"}

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d2f26c8-086d-4c04-88d4-0fcfa1b22e25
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-0f760384-7f0b-4e88-b15f-c351644bff59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f760384-7f0b-4e88-b15f-c351644bff59
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f760384-7f0b-4e88-b15f-c351644bff59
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

{"balance":15,"currency":"credits","accountId":"acc_5a43a077-0fa6-4804-9aa4-646a03b45df1"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b78c10d-7276-44ba-b9bf-e04d94e8a2eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b78c10d-7276-44ba-b9bf-e04d94e8a2eb
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b78c10d-7276-44ba-b9bf-e04d94e8a2eb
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
correlation: qa-8a1cb4c5-5a30-44a1-96fa-18fa017013fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a1cb4c5-5a30-44a1-96fa-18fa017013fc
Content-Type: application/json

--- request body ---
{"handle":"qa-fb2b448c00f8","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a1cb4c5-5a30-44a1-96fa-18fa017013fc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a1cb4c5-5a30-44a1-96fa-18fa017013fc"}
```
