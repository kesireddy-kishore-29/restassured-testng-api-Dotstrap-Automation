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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-f0dc4c66-5e9f-4619-933b-329b20e4fd8c` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-2c5ee1f1-32af-42a5-a5f1-802e115337e8` |
| 9 | `POST /v1/auth/token` | 200 | 15 | `qa-f01d28f6-6b71-4ee4-abc3-604b814125db` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-fcebe2d1-9252-4933-97d1-a00eb0ee42c5` |
| 4 | `POST /v1/auth/token` | 200 | 36 | `qa-d8384277-d848-48c3-b294-7779c0aa72d2` |
| 5 | `POST /v1/auth/token` | 200 | 20 | `qa-3c7d77ae-f6e4-49c0-a5f6-9f59cff33786` |
| 7 | `POST /v1/auth/token` | 200 | 43 | `qa-0a0b158f-2609-45ef-a37f-0d332bda9a1c` |
| 8 | `POST /v1/auth/token` | 200 | 41 | `qa-8ceb38ca-b578-4dd6-83d9-422e95a900ef` |
| 11 | `POST /v1/auth/token` | 200 | 33 | `qa-449fc66a-40f7-4a05-8826-fe9c53245814` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-7a28a3da-bfe8-4143-a812-0a0d176073bc` |
| 14 | `POST /v1/credits/purchases` | 201 | 21 | `qa-badd3233-13cf-44e2-99e2-367ac547d9eb` |
| 10 | `POST /v1/auth/token` | 200 | 56 | `qa-23aa3158-7a35-4fbf-95be-77d44b1bebe9` |
| 13 | `POST /v1/credits/purchases` | 201 | 24 | `qa-e9929cf2-09ed-4e45-a643-52c174c52528` |
| 12 | `POST /v1/credits/purchases` | 201 | 27 | `qa-bc875ae4-db29-48f0-be18-98eeb232a98b` |
| 15 | `POST /v1/credits/purchases` | 201 | 25 | `qa-99153938-f57d-491a-aaa9-247176b42272` |
| 17 | `POST /v1/credits/purchases` | 201 | 17 | `qa-6e011bed-87dc-458e-9725-79a5ae99977e` |
| 19 | `POST /v1/credits/purchases` | 201 | 15 | `qa-0c030257-25d5-46c9-a0f7-9ecfbaa733fe` |
| 20 | `POST /v1/credits/purchases` | 201 | 16 | `qa-111546e7-0b23-41b8-8c42-9b2ff9d7062b` |
| 16 | `POST /v1/credits/purchases` | 201 | 29 | `qa-24294df1-7e25-46dd-8582-f375c1718456` |
| 21 | `POST /v1/credits/purchases` | 201 | 18 | `qa-acd4f0a1-9766-4b57-80eb-28844b501d87` |
| 18 | `POST /v1/credits/purchases` | 201 | 25 | `qa-3b923d69-2b54-49a3-ad23-90c78873f5d2` |
| 22 | `POST /v1/auth/token` | 200 | 38 | `qa-7d60606c-fc63-47a4-a9e3-bf5be1b8031f` |
| 23 | `GET /v1/credits/ledger` | 200 | 32 | `qa-aa2b8bf6-3423-4cfb-a48c-d25ada1b4d6c` |
| 24 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ce76e3a9-df65-436a-82f0-f28914ebc425` |
| 25 | `POST /v1/auth/token` | 401 | 9 | `qa-3f213910-422f-49be-8f65-8b331aaf029f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f0dc4c66-5e9f-4619-933b-329b20e4fd8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0dc4c66-5e9f-4619-933b-329b20e4fd8c
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","displayName":"QA 637bab5f224e","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0dc4c66-5e9f-4619-933b-329b20e4fd8c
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
Location: /v1/accounts/qa-637bab5f224e
X-Served-Region: us
Content-Length: 181

{"id":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e","handle":"qa-637bab5f224e","displayName":"QA 637bab5f224e","region":"us","role":"user","createdAt":"2026-12-03T00:40:39.897459649Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2c5ee1f1-32af-42a5-a5f1-802e115337e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c5ee1f1-32af-42a5-a5f1-802e115337e8
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c5ee1f1-32af-42a5-a5f1-802e115337e8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-f01d28f6-6b71-4ee4-abc3-604b814125db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f01d28f6-6b71-4ee4-abc3-604b814125db
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f01d28f6-6b71-4ee4-abc3-604b814125db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fcebe2d1-9252-4933-97d1-a00eb0ee42c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcebe2d1-9252-4933-97d1-a00eb0ee42c5
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcebe2d1-9252-4933-97d1-a00eb0ee42c5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d8384277-d848-48c3-b294-7779c0aa72d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8384277-d848-48c3-b294-7779c0aa72d2
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8384277-d848-48c3-b294-7779c0aa72d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-3c7d77ae-f6e4-49c0-a5f6-9f59cff33786

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c7d77ae-f6e4-49c0-a5f6-9f59cff33786
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c7d77ae-f6e4-49c0-a5f6-9f59cff33786
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-0a0b158f-2609-45ef-a37f-0d332bda9a1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a0b158f-2609-45ef-a37f-0d332bda9a1c
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a0b158f-2609-45ef-a37f-0d332bda9a1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-8ceb38ca-b578-4dd6-83d9-422e95a900ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ceb38ca-b578-4dd6-83d9-422e95a900ef
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ceb38ca-b578-4dd6-83d9-422e95a900ef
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-449fc66a-40f7-4a05-8826-fe9c53245814

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-449fc66a-40f7-4a05-8826-fe9c53245814
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-449fc66a-40f7-4a05-8826-fe9c53245814
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7a28a3da-bfe8-4143-a812-0a0d176073bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a28a3da-bfe8-4143-a812-0a0d176073bc
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 65 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a28a3da-bfe8-4143-a812-0a0d176073bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-badd3233-13cf-44e2-99e2-367ac547d9eb

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7c6e1556c8f34d5797d0883c94be122a
X-Correlation-Id: qa-badd3233-13cf-44e2-99e2-367ac547d9eb
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-badd3233-13cf-44e2-99e2-367ac547d9eb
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
Location: /v1/credits/purchases/pur_e3030e40-fdc2-4aaa-aca6-e6bd65303969
Content-Length: 144

{"id":"pur_e3030e40-fdc2-4aaa-aca6-e6bd65303969","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:39.993409160Z"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-23aa3158-7a35-4fbf-95be-77d44b1bebe9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23aa3158-7a35-4fbf-95be-77d44b1bebe9
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 56 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-23aa3158-7a35-4fbf-95be-77d44b1bebe9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e9929cf2-09ed-4e45-a643-52c174c52528

--- request headers ---
Accept: application/json
Idempotency-Key: qa-eb15c05bda644bdaab71efed36e3439b
X-Correlation-Id: qa-e9929cf2-09ed-4e45-a643-52c174c52528
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9929cf2-09ed-4e45-a643-52c174c52528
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
Location: /v1/credits/purchases/pur_b619932b-562a-4849-b2ed-81a8ea434145
Content-Length: 144

{"id":"pur_b619932b-562a-4849-b2ed-81a8ea434145","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-03T00:40:39.995832242Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-bc875ae4-db29-48f0-be18-98eeb232a98b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-607c9fe0c09246428a054474e520d7ab
X-Correlation-Id: qa-bc875ae4-db29-48f0-be18-98eeb232a98b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc875ae4-db29-48f0-be18-98eeb232a98b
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
Location: /v1/credits/purchases/pur_14a394e1-3989-4275-a8cf-23b4d138c749
Content-Length: 144

{"id":"pur_14a394e1-3989-4275-a8cf-23b4d138c749","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-03T00:40:39.999889928Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-99153938-f57d-491a-aaa9-247176b42272

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a371620c708d4541b33951d863e9a4f0
X-Correlation-Id: qa-99153938-f57d-491a-aaa9-247176b42272
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-99153938-f57d-491a-aaa9-247176b42272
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
Location: /v1/credits/purchases/pur_cb9ebea4-0a1b-45c1-b12c-53e47b666a7c
Content-Length: 144

{"id":"pur_cb9ebea4-0a1b-45c1-b12c-53e47b666a7c","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-03T00:40:39.995767697Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6e011bed-87dc-458e-9725-79a5ae99977e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-adb742ac6df046e7950da0784dad8c6f
X-Correlation-Id: qa-6e011bed-87dc-458e-9725-79a5ae99977e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e011bed-87dc-458e-9725-79a5ae99977e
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
Location: /v1/credits/purchases/pur_30068adf-a264-4865-9855-257e32ff8097
Content-Length: 144

{"id":"pur_30068adf-a264-4865-9855-257e32ff8097","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-03T00:40:40.022452038Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0c030257-25d5-46c9-a0f7-9ecfbaa733fe

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1fd9a4ecc1244570b070dde360e9adef
X-Correlation-Id: qa-0c030257-25d5-46c9-a0f7-9ecfbaa733fe
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c030257-25d5-46c9-a0f7-9ecfbaa733fe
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
Location: /v1/credits/purchases/pur_05445e9f-879e-4151-98b2-a6faa59754fc
Content-Length: 144

{"id":"pur_05445e9f-879e-4151-98b2-a6faa59754fc","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-03T00:40:40.021155622Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-111546e7-0b23-41b8-8c42-9b2ff9d7062b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6dcede5bf1df4b40b345fcc58ad2bc99
X-Correlation-Id: qa-111546e7-0b23-41b8-8c42-9b2ff9d7062b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-111546e7-0b23-41b8-8c42-9b2ff9d7062b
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
Location: /v1/credits/purchases/pur_5c324111-b89f-4ca4-b2a7-ea86ad878f89
Content-Length: 144

{"id":"pur_5c324111-b89f-4ca4-b2a7-ea86ad878f89","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-03T00:40:40.019535500Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-24294df1-7e25-46dd-8582-f375c1718456

--- request headers ---
Accept: application/json
Idempotency-Key: qa-42fd9851f07345a69921a2080a4a40cc
X-Correlation-Id: qa-24294df1-7e25-46dd-8582-f375c1718456
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-24294df1-7e25-46dd-8582-f375c1718456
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
Location: /v1/credits/purchases/pur_5542dd0f-dc9c-4830-b9d8-67f8eea84e5b
Content-Length: 144

{"id":"pur_5542dd0f-dc9c-4830-b9d8-67f8eea84e5b","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-03T00:40:40.032931004Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-acd4f0a1-9766-4b57-80eb-28844b501d87

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b27c45768bdb45f782edfbafb06477a3
X-Correlation-Id: qa-acd4f0a1-9766-4b57-80eb-28844b501d87
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-acd4f0a1-9766-4b57-80eb-28844b501d87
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
Location: /v1/credits/purchases/pur_0e79ea97-4013-407e-9fcc-9d18f2effa59
Content-Length: 144

{"id":"pur_0e79ea97-4013-407e-9fcc-9d18f2effa59","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-03T00:40:40.034217215Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3b923d69-2b54-49a3-ad23-90c78873f5d2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-489ba95123b84b60a5b3801f663b8cc5
X-Correlation-Id: qa-3b923d69-2b54-49a3-ad23-90c78873f5d2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b923d69-2b54-49a3-ad23-90c78873f5d2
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
Location: /v1/credits/purchases/pur_5933991f-67fc-4054-bcd5-a6fae0ad25e4
Content-Length: 145

{"id":"pur_5933991f-67fc-4054-bcd5-a6fae0ad25e4","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-03T00:40:40.036427935Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-7d60606c-fc63-47a4-a9e3-bf5be1b8031f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d60606c-fc63-47a4-a9e3-bf5be1b8031f
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d60606c-fc63-47a4-a9e3-bf5be1b8031f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abe8cd45-6a2c-435c-8075-b8b777764e0e"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-aa2b8bf6-3423-4cfb-a48c-d25ada1b4d6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa2b8bf6-3423-4cfb-a48c-d25ada1b4d6c
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa2b8bf6-3423-4cfb-a48c-d25ada1b4d6c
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
Content-Length: 760

{"items":[{"id":"led_0cca8711-5dc8-4d76-835d-fcec8b2d23af","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-03T00:40:39.897473259Z"},{"id":"led_49b642b1-3070-4857-8447-6126b4b41627","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_e3030e40-fdc2-4aaa-aca6-e6bd65303969","createdAt":"2026-12-03T00:40:39.993409160Z"},{"id":"led_12d5751b-e694-4188-b9ee-94fde3c54fa0","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_cb9ebea4-0a1b-45c1-b12c-53e47b666a7c","createdAt":"2026-12-03T00:40:39.995767697Z"},{"id":"led_3ad60a8e-9bad-4471-a720-2e7d0da72187","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_b619932b-562a-4849-b2ed-81a8ea434145","createdAt":"2026-12-03T00:40:39.995832242Z"},{"id":"led_9b0a716b-e10c-46c7-a487-a19685017968","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_14a394e1-3989-4275-a8cf-23b4d138c749","createdAt":"2026-12-03T00:40:39.999889928Z"},{"id":"led_0de938d6-44d1-4494-8296-273e8dce1a18","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_5c324111-b89f-4ca4-b2a7-ea86ad878f89","createdAt":"2026-12-03T00:40:40.019535500Z"},{"id":"led_25234e16-7301-4042-98b8-d4b51497dd18","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_05445e9f-879e-4151-98b2-a6faa59754fc","createdAt":"2026-12-03T00:40:40.021155622Z"},{"id":"led_50685569-ddfd-48c1-b86c-08d30d567085","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_30068adf-a264-4865-9855-257e32ff8097","createdAt":"2026-12-03T00:40:40.022452038Z"},{"id":"led_c555eeb4-ed8c-420c-965b-8de74ddfb146","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_5542dd0f-dc9c-4830-b9d8-67f8eea84e5b","createdAt":"2026-12-03T00:40:40.032931004Z"},{"id":"led_fbe1a2fe-6357-4b95-a409-cf7918816968","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_0e79ea97-4013-407e-9fcc-9d18f2effa59","createdAt":"2026-12-03T00:40:40.034217215Z"},{"id":"led_8db6cfee-2065-4f43-bdc3-72c90557f1d6","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_5933991f-67fc-4054-bcd5-a6fae0ad25e4","createdAt":"2026-12-03T00:40:40.036427935Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce76e3a9-df65-436a-82f0-f28914ebc425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce76e3a9-df65-436a-82f0-f28914ebc425
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce76e3a9-df65-436a-82f0-f28914ebc425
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
correlation: qa-3f213910-422f-49be-8f65-8b331aaf029f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f213910-422f-49be-8f65-8b331aaf029f
Content-Type: application/json

--- request body ---
{"handle":"qa-637bab5f224e","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f213910-422f-49be-8f65-8b331aaf029f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3f213910-422f-49be-8f65-8b331aaf029f"}
```
