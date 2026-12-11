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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-115ba93e-4f7d-44db-a67f-d975d72b120d` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-c339c233-1083-4b65-909a-bfe2647f5442` |
| 7 | `POST /v1/auth/token` | 200 | 39 | `qa-6ee36899-6b7e-4109-b6d9-9d43e17bee0c` |
| 2 | `POST /v1/auth/token` | 200 | 55 | `qa-db5e6933-a0a5-47a8-82be-db7c48712203` |
| 4 | `POST /v1/auth/token` | 200 | 63 | `qa-0db477db-17a2-4459-9032-3633a3fab4df` |
| 9 | `POST /v1/auth/token` | 200 | 64 | `qa-6a342323-9241-4c81-8aa1-647425218aad` |
| 5 | `POST /v1/auth/token` | 200 | 71 | `qa-4c5b2599-ef14-484f-bb2d-b68fd28ce6d3` |
| 11 | `POST /v1/auth/token` | 200 | 61 | `qa-cd1da225-4a37-4241-ab98-f41ccd974075` |
| 8 | `POST /v1/auth/token` | 200 | 76 | `qa-3d28cf44-c33b-4a6a-af24-4c98d82de30b` |
| 6 | `POST /v1/auth/token` | 200 | 80 | `qa-100c19ee-ec46-4628-890b-9a571b7f1899` |
| 10 | `POST /v1/auth/token` | 200 | 91 | `qa-723bbee3-e6c1-49f9-bdcc-3f0a55175ea0` |
| 13 | `POST /v1/credits/purchases` | 201 | 36 | `qa-eb047e63-bdce-4a97-8311-a5385843cee8` |
| 15 | `POST /v1/credits/purchases` | 201 | 22 | `qa-69cca530-c9ea-41dd-a69e-3a1904f84160` |
| 14 | `POST /v1/credits/purchases` | 201 | 38 | `qa-80c0d630-c85f-4f33-9323-e0b2c6f4f387` |
| 12 | `POST /v1/credits/purchases` | 201 | 71 | `qa-dc768678-dc65-4864-8544-feb4a7a4b7a7` |
| 17 | `POST /v1/credits/purchases` | 201 | 30 | `qa-92769c54-16ed-4e5c-91b7-5ab6075e67e9` |
| 18 | `POST /v1/credits/purchases` | 201 | 31 | `qa-846c2144-945b-40eb-8d86-ecb1157d303a` |
| 20 | `POST /v1/credits/purchases` | 201 | 31 | `qa-29344038-a74a-4470-8849-cd2e14328a89` |
| 19 | `POST /v1/credits/purchases` | 201 | 35 | `qa-44b2e29b-2bda-4fad-a0b0-b4c2cde0fc0d` |
| 16 | `POST /v1/credits/purchases` | 201 | 68 | `qa-f2f252b1-3222-4b72-bf7c-ae6dc6fe59aa` |
| 21 | `POST /v1/credits/purchases` | 201 | 49 | `qa-012411ea-75a4-4087-b1ef-87853ee152e2` |
| 22 | `POST /v1/auth/token` | 200 | 37 | `qa-89d2aaeb-1d39-42b8-9e6a-4b69168f7a58` |
| 23 | `GET /v1/credits/ledger` | 200 | 49 | `qa-6a59caa5-96ab-45ec-adcb-84f4cb0a90ad` |
| 24 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-e7e57e54-19f1-46df-a5db-1d0fc80ac2ac` |
| 25 | `POST /v1/auth/token` | 401 | 14 | `qa-ab131666-2573-477f-a6d8-e8792d7e4ac2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-115ba93e-4f7d-44db-a67f-d975d72b120d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-115ba93e-4f7d-44db-a67f-d975d72b120d
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","displayName":"QA b13fefea5689","password":"****","region":"us"}

--- response: 201 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-115ba93e-4f7d-44db-a67f-d975d72b120d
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
Location: /v1/accounts/qa-b13fefea5689
X-Served-Region: us
Content-Length: 181

{"id":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f","handle":"qa-b13fefea5689","displayName":"QA b13fefea5689","region":"us","role":"user","createdAt":"2026-12-11T18:22:16.594064560Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c339c233-1083-4b65-909a-bfe2647f5442

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c339c233-1083-4b65-909a-bfe2647f5442
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c339c233-1083-4b65-909a-bfe2647f5442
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-6ee36899-6b7e-4109-b6d9-9d43e17bee0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ee36899-6b7e-4109-b6d9-9d43e17bee0c
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ee36899-6b7e-4109-b6d9-9d43e17bee0c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-db5e6933-a0a5-47a8-82be-db7c48712203

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db5e6933-a0a5-47a8-82be-db7c48712203
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-db5e6933-a0a5-47a8-82be-db7c48712203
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-0db477db-17a2-4459-9032-3633a3fab4df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0db477db-17a2-4459-9032-3633a3fab4df
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 63 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0db477db-17a2-4459-9032-3633a3fab4df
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-6a342323-9241-4c81-8aa1-647425218aad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a342323-9241-4c81-8aa1-647425218aad
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 64 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a342323-9241-4c81-8aa1-647425218aad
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4c5b2599-ef14-484f-bb2d-b68fd28ce6d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c5b2599-ef14-484f-bb2d-b68fd28ce6d3
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 71 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c5b2599-ef14-484f-bb2d-b68fd28ce6d3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-cd1da225-4a37-4241-ab98-f41ccd974075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd1da225-4a37-4241-ab98-f41ccd974075
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 61 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd1da225-4a37-4241-ab98-f41ccd974075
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-3d28cf44-c33b-4a6a-af24-4c98d82de30b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d28cf44-c33b-4a6a-af24-4c98d82de30b
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 76 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d28cf44-c33b-4a6a-af24-4c98d82de30b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-100c19ee-ec46-4628-890b-9a571b7f1899

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-100c19ee-ec46-4628-890b-9a571b7f1899
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 80 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-100c19ee-ec46-4628-890b-9a571b7f1899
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-723bbee3-e6c1-49f9-bdcc-3f0a55175ea0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-723bbee3-e6c1-49f9-bdcc-3f0a55175ea0
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 91 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-723bbee3-e6c1-49f9-bdcc-3f0a55175ea0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-eb047e63-bdce-4a97-8311-a5385843cee8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-aadead51fe8f4bad9f5c3f4128d5d009
X-Correlation-Id: qa-eb047e63-bdce-4a97-8311-a5385843cee8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb047e63-bdce-4a97-8311-a5385843cee8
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
Location: /v1/credits/purchases/pur_fe4fa418-21e3-45bd-a40c-e3c7a03509bb
Content-Length: 144

{"id":"pur_fe4fa418-21e3-45bd-a40c-e3c7a03509bb","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-11T18:22:16.721028297Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-69cca530-c9ea-41dd-a69e-3a1904f84160

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8f48876fbf534339aaef4f8d45441f54
X-Correlation-Id: qa-69cca530-c9ea-41dd-a69e-3a1904f84160
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-69cca530-c9ea-41dd-a69e-3a1904f84160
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
Location: /v1/credits/purchases/pur_56fee5e9-bd33-4f32-91a1-407ef2c5e1cb
Content-Length: 144

{"id":"pur_56fee5e9-bd33-4f32-91a1-407ef2c5e1cb","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-11T18:22:16.724677732Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-80c0d630-c85f-4f33-9323-e0b2c6f4f387

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f7369049bac7491fa7f222ef8df90560
X-Correlation-Id: qa-80c0d630-c85f-4f33-9323-e0b2c6f4f387
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-80c0d630-c85f-4f33-9323-e0b2c6f4f387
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
Location: /v1/credits/purchases/pur_314fbebf-a2e7-4bff-9f80-3c081313d546
Content-Length: 144

{"id":"pur_314fbebf-a2e7-4bff-9f80-3c081313d546","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-11T18:22:16.720959677Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dc768678-dc65-4864-8544-feb4a7a4b7a7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a3eafbeac26c4befae933258c34ec7b9
X-Correlation-Id: qa-dc768678-dc65-4864-8544-feb4a7a4b7a7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 71 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc768678-dc65-4864-8544-feb4a7a4b7a7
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
Location: /v1/credits/purchases/pur_0488e1d8-defb-4951-ad34-161954528a97
Content-Length: 144

{"id":"pur_0488e1d8-defb-4951-ad34-161954528a97","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:16.720633681Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-92769c54-16ed-4e5c-91b7-5ab6075e67e9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-faa428c0ff78474ca246e34a29a43d0f
X-Correlation-Id: qa-92769c54-16ed-4e5c-91b7-5ab6075e67e9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-92769c54-16ed-4e5c-91b7-5ab6075e67e9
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
Location: /v1/credits/purchases/pur_498c4d1f-65cf-45ed-b53f-375beb352c8f
Content-Length: 144

{"id":"pur_498c4d1f-65cf-45ed-b53f-375beb352c8f","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-11T18:22:16.745658613Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-846c2144-945b-40eb-8d86-ecb1157d303a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-edb1c19ea4e54db9bf210e4cd37080ce
X-Correlation-Id: qa-846c2144-945b-40eb-8d86-ecb1157d303a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-846c2144-945b-40eb-8d86-ecb1157d303a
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
Location: /v1/credits/purchases/pur_60cd87a1-5752-489f-b9e2-37055372fcb4
Content-Length: 144

{"id":"pur_60cd87a1-5752-489f-b9e2-37055372fcb4","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-11T18:22:16.753893999Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-29344038-a74a-4470-8849-cd2e14328a89

--- request headers ---
Accept: application/json
Idempotency-Key: qa-272bef9da47f4ee782cf98708cc561fc
X-Correlation-Id: qa-29344038-a74a-4470-8849-cd2e14328a89
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-29344038-a74a-4470-8849-cd2e14328a89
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
Location: /v1/credits/purchases/pur_a6c4e46b-6bfd-4aa9-ad75-fe0f973e9fb8
Content-Length: 144

{"id":"pur_a6c4e46b-6bfd-4aa9-ad75-fe0f973e9fb8","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-11T18:22:16.750914658Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-44b2e29b-2bda-4fad-a0b0-b4c2cde0fc0d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d10a41cd573c4f028249aaa1c847e51b
X-Correlation-Id: qa-44b2e29b-2bda-4fad-a0b0-b4c2cde0fc0d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-44b2e29b-2bda-4fad-a0b0-b4c2cde0fc0d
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
Location: /v1/credits/purchases/pur_e9f8df39-c51c-42c4-b0b7-4fb1e4c06513
Content-Length: 144

{"id":"pur_e9f8df39-c51c-42c4-b0b7-4fb1e4c06513","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-11T18:22:16.760727189Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f2f252b1-3222-4b72-bf7c-ae6dc6fe59aa

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ae2741bcde854d2b89b6e5802364773e
X-Correlation-Id: qa-f2f252b1-3222-4b72-bf7c-ae6dc6fe59aa
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 68 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2f252b1-3222-4b72-bf7c-ae6dc6fe59aa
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
Location: /v1/credits/purchases/pur_d2a4f6aa-ad9b-4d90-b754-2ac9e4d896e8
Content-Length: 144

{"id":"pur_d2a4f6aa-ad9b-4d90-b754-2ac9e4d896e8","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-11T18:22:16.752437871Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-012411ea-75a4-4087-b1ef-87853ee152e2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-46f60f2da8504010873f7833677f2a7e
X-Correlation-Id: qa-012411ea-75a4-4087-b1ef-87853ee152e2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-012411ea-75a4-4087-b1ef-87853ee152e2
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
Location: /v1/credits/purchases/pur_ff1f4960-9e4c-40af-ade8-b73ae1c8d127
Content-Length: 145

{"id":"pur_ff1f4960-9e4c-40af-ade8-b73ae1c8d127","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-11T18:22:16.799418410Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-89d2aaeb-1d39-42b8-9e6a-4b69168f7a58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89d2aaeb-1d39-42b8-9e6a-4b69168f7a58
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-89d2aaeb-1d39-42b8-9e6a-4b69168f7a58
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba6f1ee8-08d1-458c-8982-ab9548b8b41f"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-6a59caa5-96ab-45ec-adcb-84f4cb0a90ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a59caa5-96ab-45ec-adcb-84f4cb0a90ad
Content-Type: application/json

--- response: 200 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a59caa5-96ab-45ec-adcb-84f4cb0a90ad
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
Content-Length: 762

{"items":[{"id":"led_fb77e7e2-57e1-448d-ab34-67a9436ae90e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-11T18:22:16.594080693Z"},{"id":"led_5f99e442-8f9c-4e33-a3fc-660081ef1137","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_0488e1d8-defb-4951-ad34-161954528a97","createdAt":"2026-12-11T18:22:16.720633681Z"},{"id":"led_2571c989-bd5e-4d47-b9e4-4b34f33be2bc","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_314fbebf-a2e7-4bff-9f80-3c081313d546","createdAt":"2026-12-11T18:22:16.720959677Z"},{"id":"led_95e923e8-64f3-47bb-9697-d8e10fc944f4","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_fe4fa418-21e3-45bd-a40c-e3c7a03509bb","createdAt":"2026-12-11T18:22:16.721028297Z"},{"id":"led_6ad85e78-631b-46fc-a97a-ac4b981a3a55","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_56fee5e9-bd33-4f32-91a1-407ef2c5e1cb","createdAt":"2026-12-11T18:22:16.724677732Z"},{"id":"led_ecfeaf2b-f1f9-475f-9906-b8d9606baf4f","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_498c4d1f-65cf-45ed-b53f-375beb352c8f","createdAt":"2026-12-11T18:22:16.745658613Z"},{"id":"led_a72b8132-f1ab-4cae-9cec-0dc015dfce5f","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_a6c4e46b-6bfd-4aa9-ad75-fe0f973e9fb8","createdAt":"2026-12-11T18:22:16.750914658Z"},{"id":"led_fee8dfc8-3158-42b7-8798-7eeb09e87a19","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_d2a4f6aa-ad9b-4d90-b754-2ac9e4d896e8","createdAt":"2026-12-11T18:22:16.752437871Z"},{"id":"led_9a0d1c46-da4c-4853-b7af-ec14216f2adc","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_60cd87a1-5752-489f-b9e2-37055372fcb4","createdAt":"2026-12-11T18:22:16.753893999Z"},{"id":"led_6bb4726f-f587-4884-97e6-ad8f456daacd","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_e9f8df39-c51c-42c4-b0b7-4fb1e4c06513","createdAt":"2026-12-11T18:22:16.760727189Z"},{"id":"led_0f7040a9-002e-44c3-892f-47733918f971","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_ff1f4960-9e4c-40af-ade8-b73ae1c8d127","createdAt":"2026-12-11T18:22:16.799418410Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7e57e54-19f1-46df-a5db-1d0fc80ac2ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7e57e54-19f1-46df-a5db-1d0fc80ac2ac
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7e57e54-19f1-46df-a5db-1d0fc80ac2ac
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
correlation: qa-ab131666-2573-477f-a6d8-e8792d7e4ac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab131666-2573-477f-a6d8-e8792d7e4ac2
Content-Type: application/json

--- request body ---
{"handle":"qa-b13fefea5689","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab131666-2573-477f-a6d8-e8792d7e4ac2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ab131666-2573-477f-a6d8-e8792d7e4ac2"}
```
