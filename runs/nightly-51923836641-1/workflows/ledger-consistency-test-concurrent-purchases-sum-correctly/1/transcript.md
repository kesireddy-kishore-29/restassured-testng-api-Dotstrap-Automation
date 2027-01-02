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
| 1 | `POST /v1/accounts` | 201 | 485 | `qa-8b428551-644b-404f-a5dc-430bb1fff4b6` |
| 7 | `POST /v1/auth/token` | 200 | 83 | `qa-f8c29bef-03db-4d88-87c6-a224ee51f589` |
| 4 | `POST /v1/auth/token` | 200 | 81 | `qa-88918b73-5ff3-4aa6-ad82-aceba8e34d05` |
| 2 | `POST /v1/auth/token` | 200 | 121 | `qa-31f5b371-dfc4-4324-80df-1d4b11f284fa` |
| 6 | `POST /v1/auth/token` | 200 | 96 | `qa-0b5d1e2c-bc5f-4051-9aa2-7e09818aa3d9` |
| 3 | `POST /v1/auth/token` | 200 | 108 | `qa-7401ad3a-7854-4204-9c3d-a9ab9be53209` |
| 8 | `POST /v1/auth/token` | 200 | 96 | `qa-6513b6b8-4e86-484b-b2d2-c80336c6faae` |
| 9 | `POST /v1/auth/token` | 200 | 98 | `qa-4d445f38-7a9a-4c09-ba3b-2430a59c891d` |
| 11 | `POST /v1/auth/token` | 200 | 82 | `qa-39c2269e-2209-4e14-ae71-b84c10735b56` |
| 5 | `POST /v1/auth/token` | 200 | 114 | `qa-ae0bcede-8d4f-4543-8e8a-0fbd1d9d59a8` |
| 10 | `POST /v1/auth/token` | 200 | 102 | `qa-7528e7d5-3d73-4376-a213-8e8371cd2491` |
| 12 | `POST /v1/credits/purchases` | 201 | 66 | `qa-6d7a7d6a-587b-44d1-8ace-ee4ff68f8aef` |
| 20 | `POST /v1/credits/purchases` | 201 | 51 | `qa-bcdbf7b7-07ca-419b-bcd5-323e5e6645c7` |
| 16 | `POST /v1/credits/purchases` | 201 | 55 | `qa-78770dd2-d1d9-454c-941f-5d5fa860a4ef` |
| 14 | `POST /v1/credits/purchases` | 201 | 65 | `qa-ea533c3c-b54d-405a-ad8f-55bff0542ec0` |
| 18 | `POST /v1/credits/purchases` | 201 | 61 | `qa-4aecb979-86f4-414d-b41e-2f8650831db4` |
| 21 | `POST /v1/credits/purchases` | 201 | 58 | `qa-8b93b8d2-5852-469c-abd3-68d12523d4aa` |
| 15 | `POST /v1/credits/purchases` | 201 | 70 | `qa-f07163ec-5944-4cd8-b638-9f3d2b4fb459` |
| 19 | `POST /v1/credits/purchases` | 201 | 67 | `qa-cd5124d5-9495-4f21-8f18-8088569b62e0` |
| 13 | `POST /v1/credits/purchases` | 201 | 83 | `qa-c7e7318e-595e-4894-a571-73a142b50111` |
| 17 | `POST /v1/credits/purchases` | 201 | 86 | `qa-8ce459f2-5e18-4e83-bf1d-7ef6e764f5b1` |
| 22 | `POST /v1/auth/token` | 200 | 40 | `qa-3c8c00b7-d4dd-4505-b06f-4f3b6fef66e1` |
| 23 | `GET /v1/credits/ledger` | 200 | 40 | `qa-ffef47e6-be35-4fdb-934a-c746476014e2` |
| 24 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-51805de4-309b-4458-a0e2-96b645ba175f` |
| 25 | `POST /v1/auth/token` | 401 | 13 | `qa-3111d88c-dc13-477e-a64b-ac69c6cb93b5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b428551-644b-404f-a5dc-430bb1fff4b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b428551-644b-404f-a5dc-430bb1fff4b6
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","displayName":"QA 946157eddbcb","password":"****","region":"us"}

--- response: 201 in 485 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b428551-644b-404f-a5dc-430bb1fff4b6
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
Location: /v1/accounts/qa-946157eddbcb
X-Served-Region: us
Content-Length: 181

{"id":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0","handle":"qa-946157eddbcb","displayName":"QA 946157eddbcb","region":"us","role":"user","createdAt":"2026-12-26T08:47:52.935262630Z"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f8c29bef-03db-4d88-87c6-a224ee51f589

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8c29bef-03db-4d88-87c6-a224ee51f589
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 83 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8c29bef-03db-4d88-87c6-a224ee51f589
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-88918b73-5ff3-4aa6-ad82-aceba8e34d05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88918b73-5ff3-4aa6-ad82-aceba8e34d05
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 81 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-88918b73-5ff3-4aa6-ad82-aceba8e34d05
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-31f5b371-dfc4-4324-80df-1d4b11f284fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31f5b371-dfc4-4324-80df-1d4b11f284fa
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 121 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-31f5b371-dfc4-4324-80df-1d4b11f284fa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0b5d1e2c-bc5f-4051-9aa2-7e09818aa3d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b5d1e2c-bc5f-4051-9aa2-7e09818aa3d9
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 96 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b5d1e2c-bc5f-4051-9aa2-7e09818aa3d9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7401ad3a-7854-4204-9c3d-a9ab9be53209

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7401ad3a-7854-4204-9c3d-a9ab9be53209
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 108 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7401ad3a-7854-4204-9c3d-a9ab9be53209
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-6513b6b8-4e86-484b-b2d2-c80336c6faae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6513b6b8-4e86-484b-b2d2-c80336c6faae
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 96 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6513b6b8-4e86-484b-b2d2-c80336c6faae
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-4d445f38-7a9a-4c09-ba3b-2430a59c891d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d445f38-7a9a-4c09-ba3b-2430a59c891d
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 98 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d445f38-7a9a-4c09-ba3b-2430a59c891d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-39c2269e-2209-4e14-ae71-b84c10735b56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39c2269e-2209-4e14-ae71-b84c10735b56
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 82 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-39c2269e-2209-4e14-ae71-b84c10735b56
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-ae0bcede-8d4f-4543-8e8a-0fbd1d9d59a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae0bcede-8d4f-4543-8e8a-0fbd1d9d59a8
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 114 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae0bcede-8d4f-4543-8e8a-0fbd1d9d59a8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7528e7d5-3d73-4376-a213-8e8371cd2491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7528e7d5-3d73-4376-a213-8e8371cd2491
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 102 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7528e7d5-3d73-4376-a213-8e8371cd2491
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6d7a7d6a-587b-44d1-8ace-ee4ff68f8aef

--- request headers ---
Accept: application/json
Idempotency-Key: qa-896d8ded83924a6fa8f474268544f0bc
X-Correlation-Id: qa-6d7a7d6a-587b-44d1-8ace-ee4ff68f8aef
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 66 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d7a7d6a-587b-44d1-8ace-ee4ff68f8aef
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
Location: /v1/credits/purchases/pur_bb03a9dc-9f4c-41bd-8522-b375e3c4fe9f
Content-Length: 144

{"id":"pur_bb03a9dc-9f4c-41bd-8522-b375e3c4fe9f","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-26T08:47:53.576700303Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-bcdbf7b7-07ca-419b-bcd5-323e5e6645c7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4d2d080b5aa2470caace10dda96214f1
X-Correlation-Id: qa-bcdbf7b7-07ca-419b-bcd5-323e5e6645c7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 51 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcdbf7b7-07ca-419b-bcd5-323e5e6645c7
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
Location: /v1/credits/purchases/pur_6559711d-6ce7-4aab-94b4-9cf0c1fa387e
Content-Length: 144

{"id":"pur_6559711d-6ce7-4aab-94b4-9cf0c1fa387e","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-26T08:47:53.579134487Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-78770dd2-d1d9-454c-941f-5d5fa860a4ef

--- request headers ---
Accept: application/json
Idempotency-Key: qa-dff7566d3f3b4b3196fa6638e172c295
X-Correlation-Id: qa-78770dd2-d1d9-454c-941f-5d5fa860a4ef
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 55 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-78770dd2-d1d9-454c-941f-5d5fa860a4ef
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
Location: /v1/credits/purchases/pur_26c5f4ef-184e-49bd-9729-e88b8f9978ca
Content-Length: 144

{"id":"pur_26c5f4ef-184e-49bd-9729-e88b8f9978ca","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-26T08:47:53.578292743Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ea533c3c-b54d-405a-ad8f-55bff0542ec0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a9769d1040bc441fa698411cbfe53bc1
X-Correlation-Id: qa-ea533c3c-b54d-405a-ad8f-55bff0542ec0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 65 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea533c3c-b54d-405a-ad8f-55bff0542ec0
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
Location: /v1/credits/purchases/pur_84c53494-26cd-40b9-836e-2a4e48bb65c0
Content-Length: 144

{"id":"pur_84c53494-26cd-40b9-836e-2a4e48bb65c0","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-26T08:47:53.580174408Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4aecb979-86f4-414d-b41e-2f8650831db4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b73e3260c28c4a5b84c8d1a14dd1439e
X-Correlation-Id: qa-4aecb979-86f4-414d-b41e-2f8650831db4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4aecb979-86f4-414d-b41e-2f8650831db4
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
Location: /v1/credits/purchases/pur_76392d38-949f-42f7-acb3-003ab84b12f9
Content-Length: 144

{"id":"pur_76392d38-949f-42f7-acb3-003ab84b12f9","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-26T08:47:53.584386199Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8b93b8d2-5852-469c-abd3-68d12523d4aa

--- request headers ---
Accept: application/json
Idempotency-Key: qa-14b5136273b2402d90bb4bc696923d96
X-Correlation-Id: qa-8b93b8d2-5852-469c-abd3-68d12523d4aa
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 58 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b93b8d2-5852-469c-abd3-68d12523d4aa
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
Location: /v1/credits/purchases/pur_c738045a-6497-4b73-904e-b45c739653c0
Content-Length: 144

{"id":"pur_c738045a-6497-4b73-904e-b45c739653c0","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-26T08:47:53.587343038Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f07163ec-5944-4cd8-b638-9f3d2b4fb459

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3fd341de1a7b4cfb8a820552fd117854
X-Correlation-Id: qa-f07163ec-5944-4cd8-b638-9f3d2b4fb459
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 70 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f07163ec-5944-4cd8-b638-9f3d2b4fb459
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
Location: /v1/credits/purchases/pur_ad20429a-e18e-4f6e-ad02-35288ef9fa20
Content-Length: 144

{"id":"pur_ad20429a-e18e-4f6e-ad02-35288ef9fa20","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:53.576270312Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cd5124d5-9495-4f21-8f18-8088569b62e0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-186c6e6ba0e243a6b0dcb4275bfa5470
X-Correlation-Id: qa-cd5124d5-9495-4f21-8f18-8088569b62e0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 67 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd5124d5-9495-4f21-8f18-8088569b62e0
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
Location: /v1/credits/purchases/pur_4a787cf5-2552-4dcf-bedd-a3cf6aee15f1
Content-Length: 144

{"id":"pur_4a787cf5-2552-4dcf-bedd-a3cf6aee15f1","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-26T08:47:53.591108828Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c7e7318e-595e-4894-a571-73a142b50111

--- request headers ---
Accept: application/json
Idempotency-Key: qa-475f71c07287473cb2dd3af166cdd1ba
X-Correlation-Id: qa-c7e7318e-595e-4894-a571-73a142b50111
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 83 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7e7318e-595e-4894-a571-73a142b50111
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
Location: /v1/credits/purchases/pur_cc26aacc-2d73-4f58-815d-f4bddf917115
Content-Length: 144

{"id":"pur_cc26aacc-2d73-4f58-815d-f4bddf917115","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-26T08:47:53.591330537Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8ce459f2-5e18-4e83-bf1d-7ef6e764f5b1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-caed441cb36b4f9e9337b165dbc511e9
X-Correlation-Id: qa-8ce459f2-5e18-4e83-bf1d-7ef6e764f5b1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 86 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ce459f2-5e18-4e83-bf1d-7ef6e764f5b1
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
Location: /v1/credits/purchases/pur_2fb35d99-87ae-477b-abf2-62da8f7ca235
Content-Length: 145

{"id":"pur_2fb35d99-87ae-477b-abf2-62da8f7ca235","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-26T08:47:53.595927291Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-3c8c00b7-d4dd-4505-b06f-4f3b6fef66e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c8c00b7-d4dd-4505-b06f-4f3b6fef66e1
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c8c00b7-d4dd-4505-b06f-4f3b6fef66e1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_befe82d1-2f25-40e6-a66f-b7bdf36a0df0"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ffef47e6-be35-4fdb-934a-c746476014e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffef47e6-be35-4fdb-934a-c746476014e2
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffef47e6-be35-4fdb-934a-c746476014e2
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
Content-Length: 761

{"items":[{"id":"led_dcc4b82b-3b5e-4516-a35f-7906cc5784c7","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-26T08:47:52.935286305Z"},{"id":"led_db92f639-376f-4aa1-a03c-1ebca5f028e9","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_ad20429a-e18e-4f6e-ad02-35288ef9fa20","createdAt":"2026-12-26T08:47:53.576270312Z"},{"id":"led_5e719359-b2b8-4962-84f2-84866277c2f1","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_bb03a9dc-9f4c-41bd-8522-b375e3c4fe9f","createdAt":"2026-12-26T08:47:53.576700303Z"},{"id":"led_82a70534-cc39-4bc7-8dff-a013b1183709","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_26c5f4ef-184e-49bd-9729-e88b8f9978ca","createdAt":"2026-12-26T08:47:53.578292743Z"},{"id":"led_11cf4abb-3994-4c0c-a727-97a5381b3d7d","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_6559711d-6ce7-4aab-94b4-9cf0c1fa387e","createdAt":"2026-12-26T08:47:53.579134487Z"},{"id":"led_99fc720c-c2fa-41a8-9f0b-1c7ac62f542b","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_84c53494-26cd-40b9-836e-2a4e48bb65c0","createdAt":"2026-12-26T08:47:53.580174408Z"},{"id":"led_a54e8b93-e943-43c2-a6a9-1ae582b502c3","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_76392d38-949f-42f7-acb3-003ab84b12f9","createdAt":"2026-12-26T08:47:53.584386199Z"},{"id":"led_939cfd82-9df8-431b-8c72-51ce17ff0e11","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_c738045a-6497-4b73-904e-b45c739653c0","createdAt":"2026-12-26T08:47:53.587343038Z"},{"id":"led_444937ab-ca35-4cf7-b1d0-824d6280e366","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_4a787cf5-2552-4dcf-bedd-a3cf6aee15f1","createdAt":"2026-12-26T08:47:53.591108828Z"},{"id":"led_5ce98164-dc5c-4d28-992a-c77948a7f954","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_cc26aacc-2d73-4f58-815d-f4bddf917115","createdAt":"2026-12-26T08:47:53.591330537Z"},{"id":"led_3491a1fd-d6bd-4efb-b41b-d49cc0601abd","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_2fb35d99-87ae-477b-abf2-62da8f7ca235","createdAt":"2026-12-26T08:47:53.595927291Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-51805de4-309b-4458-a0e2-96b645ba175f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51805de4-309b-4458-a0e2-96b645ba175f
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-51805de4-309b-4458-a0e2-96b645ba175f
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
correlation: qa-3111d88c-dc13-477e-a64b-ac69c6cb93b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3111d88c-dc13-477e-a64b-ac69c6cb93b5
Content-Type: application/json

--- request body ---
{"handle":"qa-946157eddbcb","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3111d88c-dc13-477e-a64b-ac69c6cb93b5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3111d88c-dc13-477e-a64b-ac69c6cb93b5"}
```
