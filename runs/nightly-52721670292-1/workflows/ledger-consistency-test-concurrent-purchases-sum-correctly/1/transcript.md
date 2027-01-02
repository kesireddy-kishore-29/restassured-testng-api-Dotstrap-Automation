# Transcript: Ten concurrent purchases are all counted, exactly once

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.LedgerConsistencyTest#concurrentPurchasesSumCorrectly` |
| Features | FEAT-LEDGER-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 25 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 400 | `qa-5ef03375-03c8-44ae-82cc-606e978ccd39` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-e0c61447-638e-44d7-85b8-a8d03fcc358d` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-4ffb975b-b8b0-412d-a01a-e4454a20f4b4` |
| 7 | `POST /v1/auth/token` | 200 | 31 | `qa-acd6a57f-c09e-4a5a-a06d-cb1e152ef98e` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-55fe87f8-ce1f-47d4-b541-938b741976bf` |
| 4 | `POST /v1/auth/token` | 200 | 50 | `qa-e626e382-2e74-4521-ae31-f0fb01b54c6f` |
| 9 | `POST /v1/auth/token` | 200 | 46 | `qa-fbd72f4a-bc37-46be-ab1a-87d617a0aff1` |
| 11 | `POST /v1/auth/token` | 200 | 30 | `qa-5c5dcf0d-5255-4efb-99c9-498cccdfa506` |
| 10 | `POST /v1/auth/token` | 200 | 38 | `qa-07b66f60-b75c-467b-8cee-a2c0d4f374ec` |
| 5 | `POST /v1/auth/token` | 200 | 89 | `qa-16712385-4bed-412a-b63d-8b252fc71b2b` |
| 8 | `POST /v1/auth/token` | 200 | 70 | `qa-6555ab32-5347-4444-bb32-79713a65c127` |
| 12 | `POST /v1/credits/purchases` | 201 | 48 | `qa-7069e31a-ec46-4070-bcbb-91a861bbb830` |
| 16 | `POST /v1/credits/purchases` | 201 | 52 | `qa-d730b0d0-abb3-463a-a592-7b441c2e7b12` |
| 14 | `POST /v1/credits/purchases` | 201 | 57 | `qa-e5b66cfb-bbc9-4f1b-9ca4-2a9dd56992a9` |
| 21 | `POST /v1/credits/purchases` | 201 | 20 | `qa-59737216-464b-4d4b-a812-f1ae9566f0a7` |
| 13 | `POST /v1/credits/purchases` | 201 | 60 | `qa-f8943b1c-cc3b-4210-931a-35ffe7abeb5a` |
| 18 | `POST /v1/credits/purchases` | 201 | 35 | `qa-18abaa64-b29f-4ffb-9239-da465de77abb` |
| 17 | `POST /v1/credits/purchases` | 201 | 36 | `qa-834e9ee3-ec00-4592-b07e-b31a1dd33820` |
| 15 | `POST /v1/credits/purchases` | 201 | 65 | `qa-49049a01-77ee-43b4-8e26-9da65b2af8e6` |
| 19 | `POST /v1/credits/purchases` | 201 | 41 | `qa-6d296706-b2c6-4fcc-89b5-2b3c50d1b749` |
| 20 | `POST /v1/credits/purchases` | 201 | 42 | `qa-1df9b7bc-d44d-4d02-8cfc-1123f7b15214` |
| 22 | `POST /v1/auth/token` | 200 | 38 | `qa-b5156a1c-4180-437d-a84c-1a184285eebc` |
| 23 | `GET /v1/credits/ledger` | 200 | 31 | `qa-200f57ef-bbe1-46f0-a2a7-ea09639231ba` |
| 24 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-69695366-1226-41bb-9aa8-55b46740fe53` |
| 25 | `POST /v1/auth/token` | 401 | 9 | `qa-40aeaf30-90d4-47ac-9f3c-1dc4e7631805` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ef03375-03c8-44ae-82cc-606e978ccd39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ef03375-03c8-44ae-82cc-606e978ccd39
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","displayName":"QA b851c71fdb15","password":"****","region":"us"}

--- response: 201 in 400 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ef03375-03c8-44ae-82cc-606e978ccd39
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
Location: /v1/accounts/qa-b851c71fdb15
X-Served-Region: us
Content-Length: 181

{"id":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b","handle":"qa-b851c71fdb15","displayName":"QA b851c71fdb15","region":"us","role":"user","createdAt":"2026-12-30T09:31:14.969834766Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e0c61447-638e-44d7-85b8-a8d03fcc358d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0c61447-638e-44d7-85b8-a8d03fcc358d
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 41 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0c61447-638e-44d7-85b8-a8d03fcc358d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4ffb975b-b8b0-412d-a01a-e4454a20f4b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ffb975b-b8b0-412d-a01a-e4454a20f4b4
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ffb975b-b8b0-412d-a01a-e4454a20f4b4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-acd6a57f-c09e-4a5a-a06d-cb1e152ef98e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acd6a57f-c09e-4a5a-a06d-cb1e152ef98e
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-acd6a57f-c09e-4a5a-a06d-cb1e152ef98e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-55fe87f8-ce1f-47d4-b541-938b741976bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55fe87f8-ce1f-47d4-b541-938b741976bf
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 39 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-55fe87f8-ce1f-47d4-b541-938b741976bf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e626e382-2e74-4521-ae31-f0fb01b54c6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e626e382-2e74-4521-ae31-f0fb01b54c6f
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 50 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e626e382-2e74-4521-ae31-f0fb01b54c6f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-fbd72f4a-bc37-46be-ab1a-87d617a0aff1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbd72f4a-bc37-46be-ab1a-87d617a0aff1
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 46 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbd72f4a-bc37-46be-ab1a-87d617a0aff1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-5c5dcf0d-5255-4efb-99c9-498cccdfa506

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c5dcf0d-5255-4efb-99c9-498cccdfa506
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c5dcf0d-5255-4efb-99c9-498cccdfa506
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-07b66f60-b75c-467b-8cee-a2c0d4f374ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07b66f60-b75c-467b-8cee-a2c0d4f374ec
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-07b66f60-b75c-467b-8cee-a2c0d4f374ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-16712385-4bed-412a-b63d-8b252fc71b2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16712385-4bed-412a-b63d-8b252fc71b2b
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 89 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-16712385-4bed-412a-b63d-8b252fc71b2b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-6555ab32-5347-4444-bb32-79713a65c127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6555ab32-5347-4444-bb32-79713a65c127
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 70 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6555ab32-5347-4444-bb32-79713a65c127
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7069e31a-ec46-4070-bcbb-91a861bbb830

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7943c7e86079442fa8817a661bdb60db
X-Correlation-Id: qa-7069e31a-ec46-4070-bcbb-91a861bbb830
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 48 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7069e31a-ec46-4070-bcbb-91a861bbb830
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_d653f9d3-822a-4ade-b5e4-c150df1282bd
Content-Length: 144

{"id":"pur_d653f9d3-822a-4ade-b5e4-c150df1282bd","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:15.435231433Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d730b0d0-abb3-463a-a592-7b441c2e7b12

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4d44b7b038864bdeb2fc10d6f1782fa4
X-Correlation-Id: qa-d730b0d0-abb3-463a-a592-7b441c2e7b12
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 52 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d730b0d0-abb3-463a-a592-7b441c2e7b12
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_95aaf9ef-4fde-4a4b-9e6a-96aa9e7dc969
Content-Length: 144

{"id":"pur_95aaf9ef-4fde-4a4b-9e6a-96aa9e7dc969","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-30T09:31:15.465001281Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e5b66cfb-bbc9-4f1b-9ca4-2a9dd56992a9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2cc251cc0e6542e5bbe07a87f68d9927
X-Correlation-Id: qa-e5b66cfb-bbc9-4f1b-9ca4-2a9dd56992a9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 57 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5b66cfb-bbc9-4f1b-9ca4-2a9dd56992a9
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_1004c724-e76c-48ae-bd6a-74d7e147d204
Content-Length: 144

{"id":"pur_1004c724-e76c-48ae-bd6a-74d7e147d204","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-30T09:31:15.463707588Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-59737216-464b-4d4b-a812-f1ae9566f0a7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9ff330b4fc364d078305a1f82c12759c
X-Correlation-Id: qa-59737216-464b-4d4b-a812-f1ae9566f0a7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-59737216-464b-4d4b-a812-f1ae9566f0a7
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_6e0dc55a-19cd-44eb-a44e-f3d0309c0a96
Content-Length: 144

{"id":"pur_6e0dc55a-19cd-44eb-a44e-f3d0309c0a96","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-30T09:31:15.464539665Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f8943b1c-cc3b-4210-931a-35ffe7abeb5a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e9746add391f4920961ba47ea74e9716
X-Correlation-Id: qa-f8943b1c-cc3b-4210-931a-35ffe7abeb5a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 60 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8943b1c-cc3b-4210-931a-35ffe7abeb5a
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_125974bb-d5dc-4abd-ba2a-ac8fbbd53ed0
Content-Length: 144

{"id":"pur_125974bb-d5dc-4abd-ba2a-ac8fbbd53ed0","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-30T09:31:15.466400665Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-18abaa64-b29f-4ffb-9239-da465de77abb

--- request headers ---
Accept: application/json
Idempotency-Key: qa-df55a54ed1ae4bdabd6301d391446334
X-Correlation-Id: qa-18abaa64-b29f-4ffb-9239-da465de77abb
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-18abaa64-b29f-4ffb-9239-da465de77abb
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_46656c96-61de-40b1-8191-761a23060c39
Content-Length: 144

{"id":"pur_46656c96-61de-40b1-8191-761a23060c39","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-30T09:31:15.472080229Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-834e9ee3-ec00-4592-b07e-b31a1dd33820

--- request headers ---
Accept: application/json
Idempotency-Key: qa-08a7c37b61ea4943b87279034d52fd87
X-Correlation-Id: qa-834e9ee3-ec00-4592-b07e-b31a1dd33820
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-834e9ee3-ec00-4592-b07e-b31a1dd33820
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_d01a0ee4-0068-499a-97ab-a3e37b6a48ec
Content-Length: 144

{"id":"pur_d01a0ee4-0068-499a-97ab-a3e37b6a48ec","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-30T09:31:15.473168786Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-49049a01-77ee-43b4-8e26-9da65b2af8e6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3488f263c5594983b1d23478fa06175a
X-Correlation-Id: qa-49049a01-77ee-43b4-8e26-9da65b2af8e6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 65 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-49049a01-77ee-43b4-8e26-9da65b2af8e6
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_b2bf3b0d-50b3-47de-85a6-ddbbfd093637
Content-Length: 144

{"id":"pur_b2bf3b0d-50b3-47de-85a6-ddbbfd093637","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-30T09:31:15.474439524Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6d296706-b2c6-4fcc-89b5-2b3c50d1b749

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e0efbea6d7fe447189b94e927e1d1c36
X-Correlation-Id: qa-6d296706-b2c6-4fcc-89b5-2b3c50d1b749
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d296706-b2c6-4fcc-89b5-2b3c50d1b749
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_b88dac08-5b63-464a-9e1f-8e6e6eaa0ace
Content-Length: 144

{"id":"pur_b88dac08-5b63-464a-9e1f-8e6e6eaa0ace","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-30T09:31:15.478333841Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1df9b7bc-d44d-4d02-8cfc-1123f7b15214

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6da91b3667e04c91ac090813a8719ff7
X-Correlation-Id: qa-1df9b7bc-d44d-4d02-8cfc-1123f7b15214
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-1df9b7bc-d44d-4d02-8cfc-1123f7b15214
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_d1474fc7-ce43-4602-abee-deea8175ca9d
Content-Length: 145

{"id":"pur_d1474fc7-ce43-4602-abee-deea8175ca9d","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-30T09:31:15.480735289Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-b5156a1c-4180-437d-a84c-1a184285eebc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5156a1c-4180-437d-a84c-1a184285eebc
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 200 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5156a1c-4180-437d-a84c-1a184285eebc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3728b85a-f12f-4f35-958b-f734e4355a8b"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-200f57ef-bbe1-46f0-a2a7-ea09639231ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-200f57ef-bbe1-46f0-a2a7-ea09639231ba
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-200f57ef-bbe1-46f0-a2a7-ea09639231ba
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
X-Served-Region: us
Content-Encoding: gzip
Content-Length: 765

{"items":[{"id":"led_5834003b-ecb0-4068-9f9d-39ca54534076","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-30T09:31:14.969846944Z"},{"id":"led_93804a30-c200-4acd-8fee-9e5246416a81","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_d653f9d3-822a-4ade-b5e4-c150df1282bd","createdAt":"2026-12-30T09:31:15.435231433Z"},{"id":"led_65a2b3b5-2e9f-4201-81b8-d2af72afe6be","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_1004c724-e76c-48ae-bd6a-74d7e147d204","createdAt":"2026-12-30T09:31:15.463707588Z"},{"id":"led_f7550a95-75a3-4f25-8868-05633ff32300","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_6e0dc55a-19cd-44eb-a44e-f3d0309c0a96","createdAt":"2026-12-30T09:31:15.464539665Z"},{"id":"led_dbf98764-72b8-4d67-9f2e-7c83123c7d50","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_95aaf9ef-4fde-4a4b-9e6a-96aa9e7dc969","createdAt":"2026-12-30T09:31:15.465001281Z"},{"id":"led_d03e7cdf-258e-4bb6-aa44-2d9981b20164","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_125974bb-d5dc-4abd-ba2a-ac8fbbd53ed0","createdAt":"2026-12-30T09:31:15.466400665Z"},{"id":"led_865975a5-da50-4fe1-8438-8a15da57f7a7","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_46656c96-61de-40b1-8191-761a23060c39","createdAt":"2026-12-30T09:31:15.472080229Z"},{"id":"led_4d7b2cd4-1764-4a07-9430-1d8d1f90376e","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_d01a0ee4-0068-499a-97ab-a3e37b6a48ec","createdAt":"2026-12-30T09:31:15.473168786Z"},{"id":"led_fcce094d-7401-4b0e-a71c-c5cac5137bbf","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_b2bf3b0d-50b3-47de-85a6-ddbbfd093637","createdAt":"2026-12-30T09:31:15.474439524Z"},{"id":"led_4b9bddbe-b535-4726-957c-bda02a12121f","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_b88dac08-5b63-464a-9e1f-8e6e6eaa0ace","createdAt":"2026-12-30T09:31:15.478333841Z"},{"id":"led_dec1e4b6-a728-4ae8-8323-e14296f8e9b5","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_d1474fc7-ce43-4602-abee-deea8175ca9d","createdAt":"2026-12-30T09:31:15.480735289Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69695366-1226-41bb-9aa8-55b46740fe53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69695366-1226-41bb-9aa8-55b46740fe53
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69695366-1226-41bb-9aa8-55b46740fe53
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
X-Served-Region: us
```

## 25. POST /v1/auth/token

```text
#25 POST http://localhost:7070/v1/auth/token
correlation: qa-40aeaf30-90d4-47ac-9f3c-1dc4e7631805

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40aeaf30-90d4-47ac-9f3c-1dc4e7631805
Content-Type: application/json

--- request body ---
{"handle":"qa-b851c71fdb15","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40aeaf30-90d4-47ac-9f3c-1dc4e7631805
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40aeaf30-90d4-47ac-9f3c-1dc4e7631805"}
```
