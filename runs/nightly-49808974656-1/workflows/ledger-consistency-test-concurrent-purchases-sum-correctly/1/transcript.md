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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-52807978-4c3f-4439-8e8a-11c96d75b087` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-843dd089-abb0-454c-b211-5619334e785b` |
| 11 | `POST /v1/auth/token` | 200 | 47 | `qa-56888a6c-cbee-4511-b7b9-2afe3c02eeb3` |
| 8 | `POST /v1/auth/token` | 200 | 60 | `qa-3d18beb9-72bc-44c2-a026-1af393f5ee26` |
| 7 | `POST /v1/auth/token` | 200 | 64 | `qa-9fe840e7-bf9c-4092-81d2-0b273b4c53f9` |
| 4 | `POST /v1/auth/token` | 200 | 69 | `qa-c39cc13a-9df7-47c1-9ae3-373e60315f68` |
| 5 | `POST /v1/auth/token` | 200 | 70 | `qa-5eb1e530-0fbe-4d3a-a415-eb75cfa6cca3` |
| 6 | `POST /v1/auth/token` | 200 | 70 | `qa-70f82c24-d948-41ab-981a-9f1423404126` |
| 10 | `POST /v1/auth/token` | 200 | 59 | `qa-4256a894-5490-441d-91e9-db6b74b2e413` |
| 2 | `POST /v1/auth/token` | 200 | 79 | `qa-e4f4da99-cb5c-404e-b338-d12d05f0a93a` |
| 9 | `POST /v1/auth/token` | 200 | 65 | `qa-fa4db4f9-5bab-4c5d-bf0d-a6eda747f4ce` |
| 19 | `POST /v1/credits/purchases` | 201 | 30 | `qa-6e60b0ec-a1bf-4683-b174-02d959035453` |
| 18 | `POST /v1/credits/purchases` | 201 | 31 | `qa-af65ac8a-27cf-4299-a8f8-8b3e6e1206db` |
| 14 | `POST /v1/credits/purchases` | 201 | 41 | `qa-75eb1313-61bf-4fc2-9334-616524e7c7d5` |
| 13 | `POST /v1/credits/purchases` | 201 | 44 | `qa-68d3ee81-666b-4376-ab35-7f72ca2f1ddd` |
| 21 | `POST /v1/credits/purchases` | 201 | 30 | `qa-ca15162d-e167-48d0-ae56-bdf21a6477a6` |
| 12 | `POST /v1/credits/purchases` | 201 | 48 | `qa-e422926a-53c8-49ce-a44a-9c407f57251d` |
| 20 | `POST /v1/credits/purchases` | 201 | 35 | `qa-cf012426-d2cc-4173-9067-2c672e30c64a` |
| 16 | `POST /v1/credits/purchases` | 201 | 41 | `qa-b2e23225-1965-453a-93d5-0da7559b7dec` |
| 17 | `POST /v1/credits/purchases` | 201 | 41 | `qa-42e9c942-e76a-4899-b013-edbf2574060b` |
| 15 | `POST /v1/credits/purchases` | 201 | 50 | `qa-2cb42b27-1ba2-44a5-a9f3-d5dcd3650092` |
| 22 | `POST /v1/auth/token` | 200 | 20 | `qa-004710f1-c9cc-47ec-964c-e45cc2015394` |
| 23 | `GET /v1/credits/ledger` | 200 | 52 | `qa-a1b0c245-9a9d-4534-b21f-4b641b2c8462` |
| 24 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-2c562a69-38a7-48a9-9f1b-75b5db14c60b` |
| 25 | `POST /v1/auth/token` | 401 | 41 | `qa-8ef90db3-b9b5-4db1-99a1-12ef6a8fc640` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-52807978-4c3f-4439-8e8a-11c96d75b087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52807978-4c3f-4439-8e8a-11c96d75b087
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","displayName":"QA 44cb09dd96c4","password":"****","region":"us"}

--- response: 201 in 31 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-52807978-4c3f-4439-8e8a-11c96d75b087
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-44cb09dd96c4
X-Served-Region: us
Content-Length: 181

{"id":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d","handle":"qa-44cb09dd96c4","displayName":"QA 44cb09dd96c4","region":"us","role":"user","createdAt":"2026-12-16T13:34:40.760052884Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-843dd089-abb0-454c-b211-5619334e785b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-843dd089-abb0-454c-b211-5619334e785b
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 32 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-843dd089-abb0-454c-b211-5619334e785b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-56888a6c-cbee-4511-b7b9-2afe3c02eeb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56888a6c-cbee-4511-b7b9-2afe3c02eeb3
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 47 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-56888a6c-cbee-4511-b7b9-2afe3c02eeb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-3d18beb9-72bc-44c2-a026-1af393f5ee26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d18beb9-72bc-44c2-a026-1af393f5ee26
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 60 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d18beb9-72bc-44c2-a026-1af393f5ee26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-9fe840e7-bf9c-4092-81d2-0b273b4c53f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fe840e7-bf9c-4092-81d2-0b273b4c53f9
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 64 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fe840e7-bf9c-4092-81d2-0b273b4c53f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-c39cc13a-9df7-47c1-9ae3-373e60315f68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c39cc13a-9df7-47c1-9ae3-373e60315f68
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 69 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c39cc13a-9df7-47c1-9ae3-373e60315f68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-5eb1e530-0fbe-4d3a-a415-eb75cfa6cca3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eb1e530-0fbe-4d3a-a415-eb75cfa6cca3
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 70 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-5eb1e530-0fbe-4d3a-a415-eb75cfa6cca3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-70f82c24-d948-41ab-981a-9f1423404126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70f82c24-d948-41ab-981a-9f1423404126
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 70 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-70f82c24-d948-41ab-981a-9f1423404126
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-4256a894-5490-441d-91e9-db6b74b2e413

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4256a894-5490-441d-91e9-db6b74b2e413
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 59 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4256a894-5490-441d-91e9-db6b74b2e413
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e4f4da99-cb5c-404e-b338-d12d05f0a93a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4f4da99-cb5c-404e-b338-d12d05f0a93a
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 79 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4f4da99-cb5c-404e-b338-d12d05f0a93a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-fa4db4f9-5bab-4c5d-bf0d-a6eda747f4ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa4db4f9-5bab-4c5d-bf0d-a6eda747f4ce
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 65 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa4db4f9-5bab-4c5d-bf0d-a6eda747f4ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6e60b0ec-a1bf-4683-b174-02d959035453

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1211885ed23149069b4fc01b0cdc82a5
X-Correlation-Id: qa-6e60b0ec-a1bf-4683-b174-02d959035453
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e60b0ec-a1bf-4683-b174-02d959035453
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
Location: /v1/credits/purchases/pur_a0d9c865-fbb2-4e04-8254-c54f71d447ac
Content-Length: 145

{"id":"pur_a0d9c865-fbb2-4e04-8254-c54f71d447ac","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-16T13:34:40.922432899Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-af65ac8a-27cf-4299-a8f8-8b3e6e1206db

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2da5280e8ef4b1b8732af2af356929c
X-Correlation-Id: qa-af65ac8a-27cf-4299-a8f8-8b3e6e1206db
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-af65ac8a-27cf-4299-a8f8-8b3e6e1206db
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
Location: /v1/credits/purchases/pur_d41e8892-7704-402f-b44a-8977e23b3fd1
Content-Length: 144

{"id":"pur_d41e8892-7704-402f-b44a-8977e23b3fd1","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-16T13:34:40.914713107Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-75eb1313-61bf-4fc2-9334-616524e7c7d5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ce4ae2831b32459aab152086a146351c
X-Correlation-Id: qa-75eb1313-61bf-4fc2-9334-616524e7c7d5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-75eb1313-61bf-4fc2-9334-616524e7c7d5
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
Location: /v1/credits/purchases/pur_1bf79bbb-a843-4629-8fa3-d3eb6ba13581
Content-Length: 144

{"id":"pur_1bf79bbb-a843-4629-8fa3-d3eb6ba13581","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.914454227Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-68d3ee81-666b-4376-ab35-7f72ca2f1ddd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d274a1bac70a4d01bc3d3d41d977f522
X-Correlation-Id: qa-68d3ee81-666b-4376-ab35-7f72ca2f1ddd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 44 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-68d3ee81-666b-4376-ab35-7f72ca2f1ddd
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
Location: /v1/credits/purchases/pur_89f105ca-0d6f-48d8-b52c-5b86ef6ec3d8
Content-Length: 144

{"id":"pur_89f105ca-0d6f-48d8-b52c-5b86ef6ec3d8","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-16T13:34:40.914734402Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ca15162d-e167-48d0-ae56-bdf21a6477a6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0cb3ae43983a44ae8e5bb13fdc5b78b6
X-Correlation-Id: qa-ca15162d-e167-48d0-ae56-bdf21a6477a6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca15162d-e167-48d0-ae56-bdf21a6477a6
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
Location: /v1/credits/purchases/pur_b09b4200-9d16-4be6-82e5-cf75f54ac1d3
Content-Length: 144

{"id":"pur_b09b4200-9d16-4be6-82e5-cf75f54ac1d3","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-16T13:34:40.914792091Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e422926a-53c8-49ce-a44a-9c407f57251d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8da5ebb8963c422d8ebc750b8255ef22
X-Correlation-Id: qa-e422926a-53c8-49ce-a44a-9c407f57251d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 48 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-e422926a-53c8-49ce-a44a-9c407f57251d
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
Location: /v1/credits/purchases/pur_aa0ad4de-df42-4018-807f-297dff11512f
Content-Length: 144

{"id":"pur_aa0ad4de-df42-4018-807f-297dff11512f","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-16T13:34:40.914903201Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cf012426-d2cc-4173-9067-2c672e30c64a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-93519badd0244b78a0968850f061cf4b
X-Correlation-Id: qa-cf012426-d2cc-4173-9067-2c672e30c64a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 35 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf012426-d2cc-4173-9067-2c672e30c64a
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
Location: /v1/credits/purchases/pur_e5ea9834-4301-4a3f-8f5d-ea2fd8120417
Content-Length: 144

{"id":"pur_e5ea9834-4301-4a3f-8f5d-ea2fd8120417","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-16T13:34:40.917929503Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b2e23225-1965-453a-93d5-0da7559b7dec

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9c304f614bf643478efae6c775335473
X-Correlation-Id: qa-b2e23225-1965-453a-93d5-0da7559b7dec
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2e23225-1965-453a-93d5-0da7559b7dec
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
Location: /v1/credits/purchases/pur_35474c97-803d-4554-93de-f0ad2866ec1f
Content-Length: 144

{"id":"pur_35474c97-803d-4554-93de-f0ad2866ec1f","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-16T13:34:40.919166368Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-42e9c942-e76a-4899-b013-edbf2574060b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d00adccf36754d30a0f5b0738f39a558
X-Correlation-Id: qa-42e9c942-e76a-4899-b013-edbf2574060b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-42e9c942-e76a-4899-b013-edbf2574060b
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
Location: /v1/credits/purchases/pur_41e1dea0-4e29-4f7b-a10d-0467fa2a03ec
Content-Length: 144

{"id":"pur_41e1dea0-4e29-4f7b-a10d-0467fa2a03ec","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-16T13:34:40.914612032Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2cb42b27-1ba2-44a5-a9f3-d5dcd3650092

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f65e262b8a7541928fde8a9683c3e4f2
X-Correlation-Id: qa-2cb42b27-1ba2-44a5-a9f3-d5dcd3650092
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 50 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cb42b27-1ba2-44a5-a9f3-d5dcd3650092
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
Location: /v1/credits/purchases/pur_4b60c226-a194-4efa-8881-a6214040f5de
Content-Length: 144

{"id":"pur_4b60c226-a194-4efa-8881-a6214040f5de","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-16T13:34:40.919217323Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-004710f1-c9cc-47ec-964c-e45cc2015394

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-004710f1-c9cc-47ec-964c-e45cc2015394
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-004710f1-c9cc-47ec-964c-e45cc2015394
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_315bc580-6805-4836-b3c3-2ec7f4fd8a6d"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a1b0c245-9a9d-4534-b21f-4b641b2c8462

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1b0c245-9a9d-4534-b21f-4b641b2c8462
Content-Type: application/json

--- response: 200 in 52 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1b0c245-9a9d-4534-b21f-4b641b2c8462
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
Content-Length: 756

{"items":[{"id":"led_7d88d467-5bde-4c36-a298-4b7b8323af7a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-16T13:34:40.760064536Z"},{"id":"led_99bc5c35-26b3-4aed-9d43-f0a26c4b5895","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_1bf79bbb-a843-4629-8fa3-d3eb6ba13581","createdAt":"2026-12-16T13:34:40.914454227Z"},{"id":"led_9baa6fcf-6e48-41a1-b553-e156f29dbdf8","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_41e1dea0-4e29-4f7b-a10d-0467fa2a03ec","createdAt":"2026-12-16T13:34:40.914612032Z"},{"id":"led_f97c9098-4877-46c1-83d2-f35216031159","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_d41e8892-7704-402f-b44a-8977e23b3fd1","createdAt":"2026-12-16T13:34:40.914713107Z"},{"id":"led_a8b4c91b-ea77-42f4-acbe-dcc1aaf5c8ee","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_b09b4200-9d16-4be6-82e5-cf75f54ac1d3","createdAt":"2026-12-16T13:34:40.914792091Z"},{"id":"led_5e9eeac5-5c85-44f7-b3fc-102dd2d64e05","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_89f105ca-0d6f-48d8-b52c-5b86ef6ec3d8","createdAt":"2026-12-16T13:34:40.914734402Z"},{"id":"led_a49e6798-db41-4817-bde7-43d52ecb92e3","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_aa0ad4de-df42-4018-807f-297dff11512f","createdAt":"2026-12-16T13:34:40.914903201Z"},{"id":"led_0740efba-273a-4714-98f1-b1f5701d7ce7","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_e5ea9834-4301-4a3f-8f5d-ea2fd8120417","createdAt":"2026-12-16T13:34:40.917929503Z"},{"id":"led_3179a674-53ac-4213-8180-a69682a701ec","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_35474c97-803d-4554-93de-f0ad2866ec1f","createdAt":"2026-12-16T13:34:40.919166368Z"},{"id":"led_e6929b22-01de-42f7-a4c0-b9e074fc6a39","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_4b60c226-a194-4efa-8881-a6214040f5de","createdAt":"2026-12-16T13:34:40.919217323Z"},{"id":"led_e3f076a9-ab28-4e6c-9737-8d23de62b007","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_a0d9c865-fbb2-4e04-8254-c54f71d447ac","createdAt":"2026-12-16T13:34:40.922432899Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2c562a69-38a7-48a9-9f1b-75b5db14c60b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c562a69-38a7-48a9-9f1b-75b5db14c60b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2c562a69-38a7-48a9-9f1b-75b5db14c60b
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
correlation: qa-8ef90db3-b9b5-4db1-99a1-12ef6a8fc640

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ef90db3-b9b5-4db1-99a1-12ef6a8fc640
Content-Type: application/json

--- request body ---
{"handle":"qa-44cb09dd96c4","password":"****"}

--- response: 401 in 41 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ef90db3-b9b5-4db1-99a1-12ef6a8fc640
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ef90db3-b9b5-4db1-99a1-12ef6a8fc640"}
```
