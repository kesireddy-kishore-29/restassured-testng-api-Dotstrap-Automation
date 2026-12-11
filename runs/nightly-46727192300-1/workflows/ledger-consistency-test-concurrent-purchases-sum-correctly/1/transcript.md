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
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-569e9e59-00e8-4ec4-ae69-5a6804374ee8` |
| 5 | `POST /v1/auth/token` | 200 | 27 | `qa-9287c0c9-57f4-4ba5-8644-c587e4a025e3` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-43100bc2-1d6e-4689-812a-a009e2ed2517` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-c28553b3-7308-46f7-8206-7d913d661769` |
| 4 | `POST /v1/auth/token` | 200 | 39 | `qa-24b31367-7c01-434c-8119-5b3495af18d3` |
| 9 | `POST /v1/auth/token` | 200 | 31 | `qa-7ede9625-a46f-4e21-9b16-b484ef8022af` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-784a3145-c51a-46a3-ad8c-389f6fe9a2e8` |
| 7 | `POST /v1/auth/token` | 200 | 44 | `qa-69c1d159-c395-4381-8de8-375f35bf1205` |
| 8 | `POST /v1/auth/token` | 200 | 42 | `qa-bc0f250e-afc1-46bd-ba15-28508082e45f` |
| 10 | `POST /v1/auth/token` | 200 | 30 | `qa-906d2e93-7582-4558-9921-35211924e0d5` |
| 11 | `POST /v1/auth/token` | 200 | 48 | `qa-d73cbd4a-e2f0-464b-b811-a7ba86f02f98` |
| 17 | `POST /v1/credits/purchases` | 201 | 17 | `qa-ddf3a48a-82d2-4c10-ba2a-103b60143635` |
| 15 | `POST /v1/credits/purchases` | 201 | 21 | `qa-dd7dcb06-cb6e-45d1-8d2b-002e325a5fe7` |
| 12 | `POST /v1/credits/purchases` | 201 | 31 | `qa-321c97af-52e9-4711-9007-ff255dfcb359` |
| 16 | `POST /v1/credits/purchases` | 201 | 27 | `qa-5ac98a23-ae14-4613-90ff-e6aab554c504` |
| 14 | `POST /v1/credits/purchases` | 201 | 30 | `qa-14297722-765b-4541-9047-66396315630b` |
| 13 | `POST /v1/credits/purchases` | 201 | 33 | `qa-7814baa2-4a8d-4a77-bcc6-12985c8bd3f7` |
| 21 | `POST /v1/credits/purchases` | 201 | 23 | `qa-bb8152a4-d343-4184-8a29-1079629af0c1` |
| 19 | `POST /v1/credits/purchases` | 201 | 34 | `qa-b9a871ed-e1ed-4f01-87bd-7e6805233df8` |
| 18 | `POST /v1/credits/purchases` | 201 | 37 | `qa-9bedc7e5-4162-4d32-8cbb-c59f48e62dd4` |
| 20 | `POST /v1/credits/purchases` | 201 | 38 | `qa-59af52f0-cd74-4750-9d6e-d90f1558653a` |
| 22 | `POST /v1/auth/token` | 200 | 24 | `qa-4e5d8e56-0601-4c2e-b4f3-373d27aa9eee` |
| 23 | `GET /v1/credits/ledger` | 200 | 26 | `qa-00157aff-6fa4-4f38-a22e-e02302f17644` |
| 24 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f0ca37d3-1110-45fb-9d42-161b9aa9f2d0` |
| 25 | `POST /v1/auth/token` | 401 | 15 | `qa-95f65899-2513-40fc-b90f-aa95bedf9a53` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-569e9e59-00e8-4ec4-ae69-5a6804374ee8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-569e9e59-00e8-4ec4-ae69-5a6804374ee8
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","displayName":"QA b5dc9d759a5f","password":"****","region":"us"}

--- response: 201 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-569e9e59-00e8-4ec4-ae69-5a6804374ee8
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
Location: /v1/accounts/qa-b5dc9d759a5f
X-Served-Region: us
Content-Length: 181

{"id":"acc_29820471-638c-4acf-a50e-017f78f6faa8","handle":"qa-b5dc9d759a5f","displayName":"QA b5dc9d759a5f","region":"us","role":"user","createdAt":"2026-12-01T19:31:33.527743418Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9287c0c9-57f4-4ba5-8644-c587e4a025e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9287c0c9-57f4-4ba5-8644-c587e4a025e3
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-9287c0c9-57f4-4ba5-8644-c587e4a025e3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-43100bc2-1d6e-4689-812a-a009e2ed2517

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43100bc2-1d6e-4689-812a-a009e2ed2517
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-43100bc2-1d6e-4689-812a-a009e2ed2517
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c28553b3-7308-46f7-8206-7d913d661769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c28553b3-7308-46f7-8206-7d913d661769
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c28553b3-7308-46f7-8206-7d913d661769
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-24b31367-7c01-434c-8119-5b3495af18d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24b31367-7c01-434c-8119-5b3495af18d3
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-24b31367-7c01-434c-8119-5b3495af18d3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-7ede9625-a46f-4e21-9b16-b484ef8022af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ede9625-a46f-4e21-9b16-b484ef8022af
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ede9625-a46f-4e21-9b16-b484ef8022af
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-784a3145-c51a-46a3-ad8c-389f6fe9a2e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-784a3145-c51a-46a3-ad8c-389f6fe9a2e8
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-784a3145-c51a-46a3-ad8c-389f6fe9a2e8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-69c1d159-c395-4381-8de8-375f35bf1205

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69c1d159-c395-4381-8de8-375f35bf1205
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-69c1d159-c395-4381-8de8-375f35bf1205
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-bc0f250e-afc1-46bd-ba15-28508082e45f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc0f250e-afc1-46bd-ba15-28508082e45f
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc0f250e-afc1-46bd-ba15-28508082e45f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-906d2e93-7582-4558-9921-35211924e0d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-906d2e93-7582-4558-9921-35211924e0d5
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-906d2e93-7582-4558-9921-35211924e0d5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-d73cbd4a-e2f0-464b-b811-a7ba86f02f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d73cbd4a-e2f0-464b-b811-a7ba86f02f98
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d73cbd4a-e2f0-464b-b811-a7ba86f02f98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ddf3a48a-82d2-4c10-ba2a-103b60143635

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9744176017a5482a8d4d73ff6f76ea6c
X-Correlation-Id: qa-ddf3a48a-82d2-4c10-ba2a-103b60143635
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddf3a48a-82d2-4c10-ba2a-103b60143635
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
Location: /v1/credits/purchases/pur_3b6ad63a-0f6c-4b7f-a75d-bd7315874a42
Content-Length: 144

{"id":"pur_3b6ad63a-0f6c-4b7f-a75d-bd7315874a42","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-01T19:31:33.631301237Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dd7dcb06-cb6e-45d1-8d2b-002e325a5fe7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-465a1f90c5e546ca80b7e92c6bc348de
X-Correlation-Id: qa-dd7dcb06-cb6e-45d1-8d2b-002e325a5fe7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd7dcb06-cb6e-45d1-8d2b-002e325a5fe7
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
Location: /v1/credits/purchases/pur_c0bb153d-8aa0-4065-9e90-eee229767aef
Content-Length: 144

{"id":"pur_c0bb153d-8aa0-4065-9e90-eee229767aef","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-01T19:31:33.633058291Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-321c97af-52e9-4711-9007-ff255dfcb359

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d6560436fba740ae820c2f8308b039d1
X-Correlation-Id: qa-321c97af-52e9-4711-9007-ff255dfcb359
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-321c97af-52e9-4711-9007-ff255dfcb359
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
Location: /v1/credits/purchases/pur_91c3799f-da08-492f-8268-0bef2e0e2fef
Content-Length: 144

{"id":"pur_91c3799f-da08-492f-8268-0bef2e0e2fef","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-01T19:31:33.634604047Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5ac98a23-ae14-4613-90ff-e6aab554c504

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f1856b4a0c6743f8b6fa6f45d24f59fb
X-Correlation-Id: qa-5ac98a23-ae14-4613-90ff-e6aab554c504
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ac98a23-ae14-4613-90ff-e6aab554c504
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
Location: /v1/credits/purchases/pur_e1957c17-e591-4947-bf24-ab16251b87be
Content-Length: 144

{"id":"pur_e1957c17-e591-4947-bf24-ab16251b87be","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-01T19:31:33.633928724Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-14297722-765b-4541-9047-66396315630b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e2b3fdfb31394f93bb1faf979b61e57d
X-Correlation-Id: qa-14297722-765b-4541-9047-66396315630b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-14297722-765b-4541-9047-66396315630b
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
Location: /v1/credits/purchases/pur_35dcbd2d-5e1c-42fd-a43e-b61263412f20
Content-Length: 144

{"id":"pur_35dcbd2d-5e1c-42fd-a43e-b61263412f20","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:33.630238043Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7814baa2-4a8d-4a77-bcc6-12985c8bd3f7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4cab3f4d4f0341e68e89134de9ec53f3
X-Correlation-Id: qa-7814baa2-4a8d-4a77-bcc6-12985c8bd3f7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-7814baa2-4a8d-4a77-bcc6-12985c8bd3f7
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
Location: /v1/credits/purchases/pur_64f3f36d-e27a-4d5b-92d2-c06e33ecd84d
Content-Length: 141

{"id":"pur_64f3f36d-e27a-4d5b-92d2-c06e33ecd84d","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-01T19:31:33.643157Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-bb8152a4-d343-4184-8a29-1079629af0c1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-08f7c8ea8e04477c97eac3471a3697e8
X-Correlation-Id: qa-bb8152a4-d343-4184-8a29-1079629af0c1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb8152a4-d343-4184-8a29-1079629af0c1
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
Location: /v1/credits/purchases/pur_469fafd8-7201-49e5-b178-ba03d485dc20
Content-Length: 144

{"id":"pur_469fafd8-7201-49e5-b178-ba03d485dc20","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-01T19:31:33.653261728Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b9a871ed-e1ed-4f01-87bd-7e6805233df8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ab6c797561874d87bec70210a07e60b9
X-Correlation-Id: qa-b9a871ed-e1ed-4f01-87bd-7e6805233df8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9a871ed-e1ed-4f01-87bd-7e6805233df8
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
Location: /v1/credits/purchases/pur_01a3d2e6-3d18-4a03-861b-0d7dbe703479
Content-Length: 144

{"id":"pur_01a3d2e6-3d18-4a03-861b-0d7dbe703479","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-01T19:31:33.653437479Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9bedc7e5-4162-4d32-8cbb-c59f48e62dd4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-910368c243c1486fa79409df83a851f3
X-Correlation-Id: qa-9bedc7e5-4162-4d32-8cbb-c59f48e62dd4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bedc7e5-4162-4d32-8cbb-c59f48e62dd4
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
Location: /v1/credits/purchases/pur_e67d59e2-084c-4c40-90c4-c365c1748b03
Content-Length: 144

{"id":"pur_e67d59e2-084c-4c40-90c4-c365c1748b03","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-01T19:31:33.661700121Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-59af52f0-cd74-4750-9d6e-d90f1558653a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7c500994744540c9925750a79ace1615
X-Correlation-Id: qa-59af52f0-cd74-4750-9d6e-d90f1558653a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 38 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-59af52f0-cd74-4750-9d6e-d90f1558653a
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
Location: /v1/credits/purchases/pur_0a4fb33f-4adc-4984-8996-fad673131923
Content-Length: 145

{"id":"pur_0a4fb33f-4adc-4984-8996-fad673131923","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-01T19:31:33.661993025Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-4e5d8e56-0601-4c2e-b4f3-373d27aa9eee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e5d8e56-0601-4c2e-b4f3-373d27aa9eee
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e5d8e56-0601-4c2e-b4f3-373d27aa9eee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29820471-638c-4acf-a50e-017f78f6faa8"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-00157aff-6fa4-4f38-a22e-e02302f17644

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00157aff-6fa4-4f38-a22e-e02302f17644
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-00157aff-6fa4-4f38-a22e-e02302f17644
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

{"items":[{"id":"led_7499f677-681a-4c92-80e6-8198ac7358b3","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-01T19:31:33.527755926Z"},{"id":"led_71f661f2-37fd-4a25-a03b-40f303f7fea9","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_35dcbd2d-5e1c-42fd-a43e-b61263412f20","createdAt":"2026-12-01T19:31:33.630238043Z"},{"id":"led_532c25e3-05b5-46f4-898d-fc4c8a223361","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_3b6ad63a-0f6c-4b7f-a75d-bd7315874a42","createdAt":"2026-12-01T19:31:33.631301237Z"},{"id":"led_1bf8d5bc-3a72-4332-af3c-1a8fd4c78a69","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_c0bb153d-8aa0-4065-9e90-eee229767aef","createdAt":"2026-12-01T19:31:33.633058291Z"},{"id":"led_f721a583-0388-4362-9dd7-172c95ada258","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_e1957c17-e591-4947-bf24-ab16251b87be","createdAt":"2026-12-01T19:31:33.633928724Z"},{"id":"led_6a4913f2-e2b9-43ee-bbed-240b7b86cda5","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_91c3799f-da08-492f-8268-0bef2e0e2fef","createdAt":"2026-12-01T19:31:33.634604047Z"},{"id":"led_83cfd58e-427e-4779-a654-cd70bed7e527","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_64f3f36d-e27a-4d5b-92d2-c06e33ecd84d","createdAt":"2026-12-01T19:31:33.643157Z"},{"id":"led_e283d846-0ac1-4613-a6a4-c017433a91d8","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_469fafd8-7201-49e5-b178-ba03d485dc20","createdAt":"2026-12-01T19:31:33.653261728Z"},{"id":"led_443987dd-8902-4fc9-bccd-55ed8ffdf195","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_01a3d2e6-3d18-4a03-861b-0d7dbe703479","createdAt":"2026-12-01T19:31:33.653437479Z"},{"id":"led_4310fc9b-ffe1-4179-bc0c-73be3c475e47","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_e67d59e2-084c-4c40-90c4-c365c1748b03","createdAt":"2026-12-01T19:31:33.661700121Z"},{"id":"led_32a4f8eb-997a-42a9-9174-4fcb7095d566","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_0a4fb33f-4adc-4984-8996-fad673131923","createdAt":"2026-12-01T19:31:33.661993025Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f0ca37d3-1110-45fb-9d42-161b9aa9f2d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0ca37d3-1110-45fb-9d42-161b9aa9f2d0
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f0ca37d3-1110-45fb-9d42-161b9aa9f2d0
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
correlation: qa-95f65899-2513-40fc-b90f-aa95bedf9a53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95f65899-2513-40fc-b90f-aa95bedf9a53
Content-Type: application/json

--- request body ---
{"handle":"qa-b5dc9d759a5f","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95f65899-2513-40fc-b90f-aa95bedf9a53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-95f65899-2513-40fc-b90f-aa95bedf9a53"}
```
