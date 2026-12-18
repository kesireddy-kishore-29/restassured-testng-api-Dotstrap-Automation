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
| 1 | `POST /v1/accounts` | 201 | 478 | `qa-b9e2c704-b572-4933-9e6e-ce80f998dabf` |
| 4 | `POST /v1/auth/token` | 200 | 100 | `qa-9c547416-774c-4ba0-ab54-821c873498cc` |
| 2 | `POST /v1/auth/token` | 200 | 108 | `qa-ab62afa4-f976-4c3c-b8f1-b696c4b611b1` |
| 10 | `POST /v1/auth/token` | 200 | 73 | `qa-bbf0a09e-0dad-41d6-aaa9-f4a76a8688d2` |
| 6 | `POST /v1/auth/token` | 200 | 102 | `qa-5da2b4e4-e7b6-4e5e-a9fb-719ac5b23986` |
| 7 | `POST /v1/auth/token` | 200 | 79 | `qa-e97bc96c-5b81-4c4c-ac36-190598570a82` |
| 5 | `POST /v1/auth/token` | 200 | 113 | `qa-7d846bc9-5361-4991-8d9c-a3ea0a7a3f76` |
| 3 | `POST /v1/auth/token` | 200 | 121 | `qa-e2ffc20b-c93e-4082-a748-e4ea31b31fee` |
| 9 | `POST /v1/auth/token` | 200 | 88 | `qa-2b8f959b-3138-4c72-9960-4b0cadbc600c` |
| 11 | `POST /v1/auth/token` | 200 | 80 | `qa-a19ee899-5e60-4e84-ad90-6e0a277f22d0` |
| 8 | `POST /v1/auth/token` | 200 | 91 | `qa-07098ef1-918b-4ef8-9115-9a03e09b752a` |
| 17 | `POST /v1/credits/purchases` | 201 | 80 | `qa-a1f39df4-81c2-4ef5-9657-124011a77917` |
| 19 | `POST /v1/credits/purchases` | 201 | 81 | `qa-a28942e8-963b-45ea-b490-c4cadd9d7d96` |
| 12 | `POST /v1/credits/purchases` | 201 | 103 | `qa-06fd9054-0f2a-46e2-bbb1-b87e4226fa34` |
| 18 | `POST /v1/credits/purchases` | 201 | 88 | `qa-cf83d32b-662e-4eb2-8fbf-4c0d8b8770e1` |
| 21 | `POST /v1/credits/purchases` | 201 | 86 | `qa-5455173b-ef81-45b1-8611-aba0f04557e9` |
| 13 | `POST /v1/credits/purchases` | 201 | 94 | `qa-9d212a5b-6f19-4344-87a1-c3a15b94469c` |
| 16 | `POST /v1/credits/purchases` | 201 | 96 | `qa-398a0996-5b43-4514-989d-3485818b3ad5` |
| 15 | `POST /v1/credits/purchases` | 201 | 89 | `qa-3d43252f-ed7f-4a8b-868a-1e26dc28034f` |
| 14 | `POST /v1/credits/purchases` | 201 | 91 | `qa-a1195b9d-006f-4d61-a877-00730a05d8b9` |
| 20 | `POST /v1/credits/purchases` | 201 | 91 | `qa-537fbe3a-d843-4f98-b4f3-9b3f3ee3c2cb` |
| 22 | `POST /v1/auth/token` | 200 | 40 | `qa-d7c74a3a-ce68-4599-8470-d03f76e97f6e` |
| 23 | `GET /v1/credits/ledger` | 200 | 45 | `qa-cb24b3e4-babf-4cde-9f69-d02fcb0671b7` |
| 24 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-5306a082-693a-4af1-98d5-bd084577567d` |
| 25 | `POST /v1/auth/token` | 401 | 11 | `qa-fdb7bef3-c8b9-43e3-b948-6a518392f96e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b9e2c704-b572-4933-9e6e-ce80f998dabf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9e2c704-b572-4933-9e6e-ce80f998dabf
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","displayName":"QA 1f0fd2078331","password":"****","region":"us"}

--- response: 201 in 478 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9e2c704-b572-4933-9e6e-ce80f998dabf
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
Location: /v1/accounts/qa-1f0fd2078331
X-Served-Region: us
Content-Length: 181

{"id":"acc_b525533c-04ac-4eb4-8757-e33f011a3759","handle":"qa-1f0fd2078331","displayName":"QA 1f0fd2078331","region":"us","role":"user","createdAt":"2026-12-10T16:58:16.554230411Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9c547416-774c-4ba0-ab54-821c873498cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c547416-774c-4ba0-ab54-821c873498cc
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 100 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c547416-774c-4ba0-ab54-821c873498cc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ab62afa4-f976-4c3c-b8f1-b696c4b611b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab62afa4-f976-4c3c-b8f1-b696c4b611b1
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 108 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab62afa4-f976-4c3c-b8f1-b696c4b611b1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-bbf0a09e-0dad-41d6-aaa9-f4a76a8688d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbf0a09e-0dad-41d6-aaa9-f4a76a8688d2
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 73 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbf0a09e-0dad-41d6-aaa9-f4a76a8688d2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5da2b4e4-e7b6-4e5e-a9fb-719ac5b23986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5da2b4e4-e7b6-4e5e-a9fb-719ac5b23986
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 102 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5da2b4e4-e7b6-4e5e-a9fb-719ac5b23986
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-e97bc96c-5b81-4c4c-ac36-190598570a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e97bc96c-5b81-4c4c-ac36-190598570a82
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 79 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e97bc96c-5b81-4c4c-ac36-190598570a82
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-7d846bc9-5361-4991-8d9c-a3ea0a7a3f76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d846bc9-5361-4991-8d9c-a3ea0a7a3f76
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 113 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d846bc9-5361-4991-8d9c-a3ea0a7a3f76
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e2ffc20b-c93e-4082-a748-e4ea31b31fee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2ffc20b-c93e-4082-a748-e4ea31b31fee
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 121 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2ffc20b-c93e-4082-a748-e4ea31b31fee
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-2b8f959b-3138-4c72-9960-4b0cadbc600c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b8f959b-3138-4c72-9960-4b0cadbc600c
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 88 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b8f959b-3138-4c72-9960-4b0cadbc600c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-a19ee899-5e60-4e84-ad90-6e0a277f22d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a19ee899-5e60-4e84-ad90-6e0a277f22d0
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 80 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a19ee899-5e60-4e84-ad90-6e0a277f22d0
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-07098ef1-918b-4ef8-9115-9a03e09b752a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07098ef1-918b-4ef8-9115-9a03e09b752a
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 91 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-07098ef1-918b-4ef8-9115-9a03e09b752a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a1f39df4-81c2-4ef5-9657-124011a77917

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0040041755f342f897f57d9118080ea1
X-Correlation-Id: qa-a1f39df4-81c2-4ef5-9657-124011a77917
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 80 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1f39df4-81c2-4ef5-9657-124011a77917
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
Location: /v1/credits/purchases/pur_3bea0a64-7c9d-4e3c-b208-d10a3219015a
Content-Length: 144

{"id":"pur_3bea0a64-7c9d-4e3c-b208-d10a3219015a","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-10T16:58:17.184396141Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a28942e8-963b-45ea-b490-c4cadd9d7d96

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6e15b4d8fe9e43309e332c4859c11bcc
X-Correlation-Id: qa-a28942e8-963b-45ea-b490-c4cadd9d7d96
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 81 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a28942e8-963b-45ea-b490-c4cadd9d7d96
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
Location: /v1/credits/purchases/pur_01a5ad26-cda4-478b-8691-7ca559179338
Content-Length: 144

{"id":"pur_01a5ad26-cda4-478b-8691-7ca559179338","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:17.183222254Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-06fd9054-0f2a-46e2-bbb1-b87e4226fa34

--- request headers ---
Accept: application/json
Idempotency-Key: qa-067b611ea7f64be89473eafb235b7536
X-Correlation-Id: qa-06fd9054-0f2a-46e2-bbb1-b87e4226fa34
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 103 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-06fd9054-0f2a-46e2-bbb1-b87e4226fa34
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
Location: /v1/credits/purchases/pur_2a84da60-9db1-4157-952d-d67487d6933e
Content-Length: 145

{"id":"pur_2a84da60-9db1-4157-952d-d67487d6933e","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-10T16:58:17.197413166Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cf83d32b-662e-4eb2-8fbf-4c0d8b8770e1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-805b4e22b502426ca79aff34bd399cd3
X-Correlation-Id: qa-cf83d32b-662e-4eb2-8fbf-4c0d8b8770e1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 88 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf83d32b-662e-4eb2-8fbf-4c0d8b8770e1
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
Location: /v1/credits/purchases/pur_803f91d2-2ec0-432b-9651-ffcd3878a161
Content-Length: 144

{"id":"pur_803f91d2-2ec0-432b-9651-ffcd3878a161","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-10T16:58:17.196237496Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5455173b-ef81-45b1-8611-aba0f04557e9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-96d8da291f614cbb9b2c0eb54716ac82
X-Correlation-Id: qa-5455173b-ef81-45b1-8611-aba0f04557e9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 86 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5455173b-ef81-45b1-8611-aba0f04557e9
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
Location: /v1/credits/purchases/pur_fa7c2ea9-1bfe-4dc3-a817-18075ff7b40e
Content-Length: 144

{"id":"pur_fa7c2ea9-1bfe-4dc3-a817-18075ff7b40e","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-10T16:58:17.194781331Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9d212a5b-6f19-4344-87a1-c3a15b94469c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b3f79c81f6bd490c93dc068c81aea406
X-Correlation-Id: qa-9d212a5b-6f19-4344-87a1-c3a15b94469c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 94 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d212a5b-6f19-4344-87a1-c3a15b94469c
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
Location: /v1/credits/purchases/pur_923a8b01-33a4-4df2-8b68-402da2fb8cd2
Content-Length: 144

{"id":"pur_923a8b01-33a4-4df2-8b68-402da2fb8cd2","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-10T16:58:17.183870013Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-398a0996-5b43-4514-989d-3485818b3ad5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-51aef59b31a74297b665e0522fb8ac3f
X-Correlation-Id: qa-398a0996-5b43-4514-989d-3485818b3ad5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 96 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-398a0996-5b43-4514-989d-3485818b3ad5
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
Location: /v1/credits/purchases/pur_2a5b9127-ec5c-4f72-8a64-285dc3aa3a72
Content-Length: 144

{"id":"pur_2a5b9127-ec5c-4f72-8a64-285dc3aa3a72","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-10T16:58:17.195555149Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3d43252f-ed7f-4a8b-868a-1e26dc28034f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-553fde9c0f9f4bc19aa85457ab85eb8b
X-Correlation-Id: qa-3d43252f-ed7f-4a8b-868a-1e26dc28034f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 89 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d43252f-ed7f-4a8b-868a-1e26dc28034f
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
Location: /v1/credits/purchases/pur_129d211c-eff5-4d5d-bb72-e5331c5e9468
Content-Length: 144

{"id":"pur_129d211c-eff5-4d5d-bb72-e5331c5e9468","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-10T16:58:17.187775043Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a1195b9d-006f-4d61-a877-00730a05d8b9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6c9f852b2b1e440aa5fac12755e35302
X-Correlation-Id: qa-a1195b9d-006f-4d61-a877-00730a05d8b9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 91 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1195b9d-006f-4d61-a877-00730a05d8b9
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
Location: /v1/credits/purchases/pur_a594f985-7205-42b2-a3ff-9696001eb820
Content-Length: 144

{"id":"pur_a594f985-7205-42b2-a3ff-9696001eb820","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-10T16:58:17.193551109Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-537fbe3a-d843-4f98-b4f3-9b3f3ee3c2cb

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8512dc3d253b4b97b27d65f60e73dd4f
X-Correlation-Id: qa-537fbe3a-d843-4f98-b4f3-9b3f3ee3c2cb
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 91 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-537fbe3a-d843-4f98-b4f3-9b3f3ee3c2cb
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
Location: /v1/credits/purchases/pur_c5f3d243-8c55-44f4-9e6a-9be312859aec
Content-Length: 144

{"id":"pur_c5f3d243-8c55-44f4-9e6a-9be312859aec","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-10T16:58:17.196820237Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-d7c74a3a-ce68-4599-8470-d03f76e97f6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7c74a3a-ce68-4599-8470-d03f76e97f6e
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7c74a3a-ce68-4599-8470-d03f76e97f6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b525533c-04ac-4eb4-8757-e33f011a3759"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-cb24b3e4-babf-4cde-9f69-d02fcb0671b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb24b3e4-babf-4cde-9f69-d02fcb0671b7
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb24b3e4-babf-4cde-9f69-d02fcb0671b7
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
Content-Length: 766

{"items":[{"id":"led_6b75ff68-73cc-49f9-952c-7484e7aa26c3","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-10T16:58:16.554256650Z"},{"id":"led_f90e43ad-ed70-4a5e-8b78-f125ae235626","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_01a5ad26-cda4-478b-8691-7ca559179338","createdAt":"2026-12-10T16:58:17.183222254Z"},{"id":"led_ee3cf115-d8d1-4bec-9c54-d3e9b9579800","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_923a8b01-33a4-4df2-8b68-402da2fb8cd2","createdAt":"2026-12-10T16:58:17.183870013Z"},{"id":"led_9fa061fb-4cfe-4252-b82f-50737c18876e","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_3bea0a64-7c9d-4e3c-b208-d10a3219015a","createdAt":"2026-12-10T16:58:17.184396141Z"},{"id":"led_67d7b6c4-c063-494c-ba08-17193e5853d3","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_129d211c-eff5-4d5d-bb72-e5331c5e9468","createdAt":"2026-12-10T16:58:17.187775043Z"},{"id":"led_bf48f6eb-d50c-4873-acb9-43662b56a424","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_a594f985-7205-42b2-a3ff-9696001eb820","createdAt":"2026-12-10T16:58:17.193551109Z"},{"id":"led_0c95cead-436d-4f6c-87d5-d4b56f856b59","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_fa7c2ea9-1bfe-4dc3-a817-18075ff7b40e","createdAt":"2026-12-10T16:58:17.194781331Z"},{"id":"led_bfe2f9e2-6d00-4db1-a650-cad14110d477","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_2a5b9127-ec5c-4f72-8a64-285dc3aa3a72","createdAt":"2026-12-10T16:58:17.195555149Z"},{"id":"led_84ea15f3-6908-4973-b982-9a9ac7e2ae7a","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_803f91d2-2ec0-432b-9651-ffcd3878a161","createdAt":"2026-12-10T16:58:17.196237496Z"},{"id":"led_ff7cb736-5c21-4ad9-8a76-8d8ad1f34a91","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_c5f3d243-8c55-44f4-9e6a-9be312859aec","createdAt":"2026-12-10T16:58:17.196820237Z"},{"id":"led_50ca6e9f-9b75-4e33-9308-401341abda34","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_2a84da60-9db1-4157-952d-d67487d6933e","createdAt":"2026-12-10T16:58:17.197413166Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5306a082-693a-4af1-98d5-bd084577567d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5306a082-693a-4af1-98d5-bd084577567d
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5306a082-693a-4af1-98d5-bd084577567d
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
correlation: qa-fdb7bef3-c8b9-43e3-b948-6a518392f96e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdb7bef3-c8b9-43e3-b948-6a518392f96e
Content-Type: application/json

--- request body ---
{"handle":"qa-1f0fd2078331","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fdb7bef3-c8b9-43e3-b948-6a518392f96e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fdb7bef3-c8b9-43e3-b948-6a518392f96e"}
```
