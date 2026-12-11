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
| 1 | `POST /v1/accounts` | 201 | 327 | `qa-5ae13a22-9e4a-4453-bdbd-156075eca265` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-ec6ad3dc-23f9-4146-911b-a8af8a7ea63f` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-99aaf443-5073-4ca6-ace8-c4ebcc1379fb` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-b0029c0b-44ae-4fd5-93c3-015dbf229d8a` |
| 5 | `POST /v1/auth/token` | 200 | 41 | `qa-9cea0d6e-c0cd-4adc-b739-dc2c8d430196` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-7af5f56e-c1fa-448a-b828-0b13e396f84a` |
| 7 | `POST /v1/auth/token` | 200 | 43 | `qa-dc39ca3d-16f5-4b78-88bd-fafb81acc1ec` |
| 8 | `POST /v1/credits/purchases` | 200 | 32 | `qa-0f7e710e-df97-438a-90ec-0506a359c27c` |
| 11 | `POST /v1/credits/purchases` | 201 | 26 | `qa-e970df66-418b-43fc-ae76-d53942fa1ecd` |
| 9 | `POST /v1/credits/purchases` | 200 | 33 | `qa-97863119-10f8-42c2-be18-702a1207e504` |
| 10 | `POST /v1/credits/purchases` | 200 | 34 | `qa-4abedd7b-045d-4404-95e3-a9e2906f492e` |
| 13 | `POST /v1/credits/purchases` | 200 | 13 | `qa-4729fb9a-a94e-4747-9475-44b8f2a4ab1d` |
| 12 | `POST /v1/credits/purchases` | 200 | 14 | `qa-8e89bbf6-2180-4e2e-9621-4a0cade7b8ac` |
| 14 | `POST /v1/auth/token` | 200 | 12 | `qa-b777c6f2-1ee9-4599-be22-5c4dcd40368e` |
| 15 | `GET /v1/credits/balance` | 200 | 14 | `qa-1d19cc44-e791-4db4-bd85-f82fa838a568` |
| 16 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-621872d1-3ac3-4b21-8543-03c169e10960` |
| 17 | `POST /v1/auth/token` | 401 | 12 | `qa-602419a4-9a2a-46d1-978b-40995ddc1c0f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ae13a22-9e4a-4453-bdbd-156075eca265

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ae13a22-9e4a-4453-bdbd-156075eca265
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","displayName":"QA d5a996828a5f","password":"****","region":"eu"}

--- response: 201 in 327 ms ---
Date: Thu, 03 Dec 2026 00:40:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ae13a22-9e4a-4453-bdbd-156075eca265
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
Location: /v1/accounts/qa-d5a996828a5f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7","handle":"qa-d5a996828a5f","displayName":"QA d5a996828a5f","region":"eu","role":"user","createdAt":"2026-12-03T00:40:46.943030319Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ec6ad3dc-23f9-4146-911b-a8af8a7ea63f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec6ad3dc-23f9-4146-911b-a8af8a7ea63f
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec6ad3dc-23f9-4146-911b-a8af8a7ea63f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-99aaf443-5073-4ca6-ace8-c4ebcc1379fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99aaf443-5073-4ca6-ace8-c4ebcc1379fb
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-99aaf443-5073-4ca6-ace8-c4ebcc1379fb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b0029c0b-44ae-4fd5-93c3-015dbf229d8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0029c0b-44ae-4fd5-93c3-015dbf229d8a
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0029c0b-44ae-4fd5-93c3-015dbf229d8a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9cea0d6e-c0cd-4adc-b739-dc2c8d430196

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cea0d6e-c0cd-4adc-b739-dc2c8d430196
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cea0d6e-c0cd-4adc-b739-dc2c8d430196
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7af5f56e-c1fa-448a-b828-0b13e396f84a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7af5f56e-c1fa-448a-b828-0b13e396f84a
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-7af5f56e-c1fa-448a-b828-0b13e396f84a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-dc39ca3d-16f5-4b78-88bd-fafb81acc1ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc39ca3d-16f5-4b78-88bd-fafb81acc1ec
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc39ca3d-16f5-4b78-88bd-fafb81acc1ec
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0f7e710e-df97-438a-90ec-0506a359c27c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-36a998d1abe44b52819b867d67e2c962
X-Correlation-Id: qa-0f7e710e-df97-438a-90ec-0506a359c27c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f7e710e-df97-438a-90ec-0506a359c27c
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
Location: /v1/credits/purchases/pur_7feadae6-224d-4391-99a3-a0f848af0a8b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_7feadae6-224d-4391-99a3-a0f848af0a8b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.361289141Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e970df66-418b-43fc-ae76-d53942fa1ecd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-36a998d1abe44b52819b867d67e2c962
X-Correlation-Id: qa-e970df66-418b-43fc-ae76-d53942fa1ecd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e970df66-418b-43fc-ae76-d53942fa1ecd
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
Location: /v1/credits/purchases/pur_7feadae6-224d-4391-99a3-a0f848af0a8b
Content-Length: 144

{"id":"pur_7feadae6-224d-4391-99a3-a0f848af0a8b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.361289141Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-97863119-10f8-42c2-be18-702a1207e504

--- request headers ---
Accept: application/json
Idempotency-Key: qa-36a998d1abe44b52819b867d67e2c962
X-Correlation-Id: qa-97863119-10f8-42c2-be18-702a1207e504
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-97863119-10f8-42c2-be18-702a1207e504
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
Location: /v1/credits/purchases/pur_7feadae6-224d-4391-99a3-a0f848af0a8b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_7feadae6-224d-4391-99a3-a0f848af0a8b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.361289141Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4abedd7b-045d-4404-95e3-a9e2906f492e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-36a998d1abe44b52819b867d67e2c962
X-Correlation-Id: qa-4abedd7b-045d-4404-95e3-a9e2906f492e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-4abedd7b-045d-4404-95e3-a9e2906f492e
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
Location: /v1/credits/purchases/pur_7feadae6-224d-4391-99a3-a0f848af0a8b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_7feadae6-224d-4391-99a3-a0f848af0a8b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.361289141Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4729fb9a-a94e-4747-9475-44b8f2a4ab1d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-36a998d1abe44b52819b867d67e2c962
X-Correlation-Id: qa-4729fb9a-a94e-4747-9475-44b8f2a4ab1d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-4729fb9a-a94e-4747-9475-44b8f2a4ab1d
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
Location: /v1/credits/purchases/pur_7feadae6-224d-4391-99a3-a0f848af0a8b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_7feadae6-224d-4391-99a3-a0f848af0a8b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.361289141Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8e89bbf6-2180-4e2e-9621-4a0cade7b8ac

--- request headers ---
Accept: application/json
Idempotency-Key: qa-36a998d1abe44b52819b867d67e2c962
X-Correlation-Id: qa-8e89bbf6-2180-4e2e-9621-4a0cade7b8ac
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e89bbf6-2180-4e2e-9621-4a0cade7b8ac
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
Location: /v1/credits/purchases/pur_7feadae6-224d-4391-99a3-a0f848af0a8b
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_7feadae6-224d-4391-99a3-a0f848af0a8b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.361289141Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-b777c6f2-1ee9-4599-be22-5c4dcd40368e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b777c6f2-1ee9-4599-be22-5c4dcd40368e
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-b777c6f2-1ee9-4599-be22-5c4dcd40368e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-1d19cc44-e791-4db4-bd85-f82fa838a568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d19cc44-e791-4db4-bd85-f82fa838a568
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d19cc44-e791-4db4-bd85-f82fa838a568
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

{"balance":15,"currency":"credits","accountId":"acc_e0dd506b-8f54-4f35-b502-65cd84ba7df7"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-621872d1-3ac3-4b21-8543-03c169e10960

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-621872d1-3ac3-4b21-8543-03c169e10960
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-621872d1-3ac3-4b21-8543-03c169e10960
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
correlation: qa-602419a4-9a2a-46d1-978b-40995ddc1c0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-602419a4-9a2a-46d1-978b-40995ddc1c0f
Content-Type: application/json

--- request body ---
{"handle":"qa-d5a996828a5f","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-602419a4-9a2a-46d1-978b-40995ddc1c0f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-602419a4-9a2a-46d1-978b-40995ddc1c0f"}
```
