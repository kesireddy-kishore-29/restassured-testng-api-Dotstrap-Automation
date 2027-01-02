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
| 1 | `POST /v1/accounts` | 201 | 545 | `qa-e8362dcd-7148-4382-be65-30f78fb64501` |
| 5 | `POST /v1/auth/token` | 200 | 83 | `qa-91b24428-18b2-4165-8dd5-896fedf33aad` |
| 8 | `POST /v1/auth/token` | 200 | 68 | `qa-91b1bea1-77e2-4711-b2fd-291640e9e415` |
| 3 | `POST /v1/auth/token` | 200 | 93 | `qa-c73037ba-d147-4a44-9ffe-db3a3ff64a71` |
| 2 | `POST /v1/auth/token` | 200 | 98 | `qa-53e8a47b-2174-4af7-a0c4-87fb79698e35` |
| 7 | `POST /v1/auth/token` | 200 | 90 | `qa-4e928116-48e0-47ee-a943-10441d280c21` |
| 6 | `POST /v1/auth/token` | 200 | 91 | `qa-c52a495c-f5fb-42fa-921f-d8cc909baf34` |
| 9 | `POST /v1/auth/token` | 200 | 82 | `qa-8960fdf6-3139-41e4-8369-ca5b4d1b5dd6` |
| 4 | `POST /v1/auth/token` | 200 | 106 | `qa-46ed6ebf-1722-49cf-993d-51f38360d1fc` |
| 10 | `POST /v1/auth/token` | 200 | 85 | `qa-f288d25d-c1b0-4c6f-9fb6-ad328d0a8e78` |
| 11 | `POST /v1/auth/token` | 200 | 86 | `qa-c4b70bac-e673-444b-ab13-136fd52c4da4` |
| 18 | `POST /v1/credits/purchases` | 201 | 60 | `qa-22f69647-8e6a-4a02-8075-b87cb7717f41` |
| 15 | `POST /v1/credits/purchases` | 201 | 76 | `qa-22a17103-13b1-459a-b546-a8c9b8d08eb5` |
| 19 | `POST /v1/credits/purchases` | 201 | 61 | `qa-ac1e8245-0b59-4cd7-8f19-2b403a0d3315` |
| 21 | `POST /v1/credits/purchases` | 201 | 57 | `qa-f76855ea-1a8e-4461-9d0a-a449d487de6e` |
| 13 | `POST /v1/credits/purchases` | 201 | 86 | `qa-3d35b0f2-23da-41ac-9b43-8b198c3b4e7f` |
| 14 | `POST /v1/credits/purchases` | 201 | 89 | `qa-9f19b79a-32cd-4487-9830-02cda74a1fef` |
| 17 | `POST /v1/credits/purchases` | 201 | 84 | `qa-6ff9be9e-502d-4add-a210-444b3de4223e` |
| 12 | `POST /v1/credits/purchases` | 201 | 91 | `qa-c7a38cf3-6b34-44fa-88b4-45c3afa1db32` |
| 16 | `POST /v1/credits/purchases` | 201 | 88 | `qa-8e0cc193-061a-4787-acd7-49cc185fe111` |
| 20 | `POST /v1/credits/purchases` | 201 | 67 | `qa-0c3a3b7f-cbc1-4a34-9ec4-376eb04c617e` |
| 22 | `POST /v1/auth/token` | 200 | 47 | `qa-c46f9501-be7c-4fb5-9bca-7642dbb7bdc9` |
| 23 | `GET /v1/credits/ledger` | 200 | 28 | `qa-f45540a2-b38c-48db-b41e-359aa2b6b02b` |
| 24 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-25a8a96e-16f6-4fc4-b10c-7908aed77f87` |
| 25 | `POST /v1/auth/token` | 401 | 18 | `qa-e60d51b9-af12-4bd8-86f2-28448610d9e9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e8362dcd-7148-4382-be65-30f78fb64501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8362dcd-7148-4382-be65-30f78fb64501
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","displayName":"QA a11a8fc26b16","password":"****","region":"us"}

--- response: 201 in 545 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8362dcd-7148-4382-be65-30f78fb64501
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
Location: /v1/accounts/qa-a11a8fc26b16
X-Served-Region: us
Content-Length: 181

{"id":"acc_239806e1-96db-476c-ac3c-2af7396660ca","handle":"qa-a11a8fc26b16","displayName":"QA a11a8fc26b16","region":"us","role":"user","createdAt":"2026-12-24T08:59:13.481318098Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-91b24428-18b2-4165-8dd5-896fedf33aad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91b24428-18b2-4165-8dd5-896fedf33aad
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 83 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-91b24428-18b2-4165-8dd5-896fedf33aad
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-91b1bea1-77e2-4711-b2fd-291640e9e415

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91b1bea1-77e2-4711-b2fd-291640e9e415
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 68 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-91b1bea1-77e2-4711-b2fd-291640e9e415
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c73037ba-d147-4a44-9ffe-db3a3ff64a71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c73037ba-d147-4a44-9ffe-db3a3ff64a71
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 93 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c73037ba-d147-4a44-9ffe-db3a3ff64a71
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-53e8a47b-2174-4af7-a0c4-87fb79698e35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53e8a47b-2174-4af7-a0c4-87fb79698e35
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 98 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-53e8a47b-2174-4af7-a0c4-87fb79698e35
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-4e928116-48e0-47ee-a943-10441d280c21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e928116-48e0-47ee-a943-10441d280c21
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 90 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e928116-48e0-47ee-a943-10441d280c21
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c52a495c-f5fb-42fa-921f-d8cc909baf34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c52a495c-f5fb-42fa-921f-d8cc909baf34
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 91 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c52a495c-f5fb-42fa-921f-d8cc909baf34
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-8960fdf6-3139-41e4-8369-ca5b4d1b5dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8960fdf6-3139-41e4-8369-ca5b4d1b5dd6
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 82 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8960fdf6-3139-41e4-8369-ca5b4d1b5dd6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-46ed6ebf-1722-49cf-993d-51f38360d1fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46ed6ebf-1722-49cf-993d-51f38360d1fc
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 106 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-46ed6ebf-1722-49cf-993d-51f38360d1fc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f288d25d-c1b0-4c6f-9fb6-ad328d0a8e78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f288d25d-c1b0-4c6f-9fb6-ad328d0a8e78
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 85 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f288d25d-c1b0-4c6f-9fb6-ad328d0a8e78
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-c4b70bac-e673-444b-ab13-136fd52c4da4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4b70bac-e673-444b-ab13-136fd52c4da4
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 86 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4b70bac-e673-444b-ab13-136fd52c4da4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-22f69647-8e6a-4a02-8075-b87cb7717f41

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a201bebe760c4ec5963bbcb251062e7e
X-Correlation-Id: qa-22f69647-8e6a-4a02-8075-b87cb7717f41
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 60 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-22f69647-8e6a-4a02-8075-b87cb7717f41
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
Location: /v1/credits/purchases/pur_1b841d70-b46d-4385-8d78-8ec08c4f195c
Content-Length: 144

{"id":"pur_1b841d70-b46d-4385-8d78-8ec08c4f195c","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-24T08:59:14.299948077Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-22a17103-13b1-459a-b546-a8c9b8d08eb5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6f7c478a42184ccebbfe777e6603e8b5
X-Correlation-Id: qa-22a17103-13b1-459a-b546-a8c9b8d08eb5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 76 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-22a17103-13b1-459a-b546-a8c9b8d08eb5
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
Location: /v1/credits/purchases/pur_b04df881-3f07-4b48-b1b2-bb0aa60bc8b4
Content-Length: 144

{"id":"pur_b04df881-3f07-4b48-b1b2-bb0aa60bc8b4","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-24T08:59:14.302425162Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ac1e8245-0b59-4cd7-8f19-2b403a0d3315

--- request headers ---
Accept: application/json
Idempotency-Key: qa-47ff5f3a3d134e42b333e779f7f7d599
X-Correlation-Id: qa-ac1e8245-0b59-4cd7-8f19-2b403a0d3315
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac1e8245-0b59-4cd7-8f19-2b403a0d3315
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
Location: /v1/credits/purchases/pur_bde1154b-c616-4c3f-8cb7-a08605465c2e
Content-Length: 144

{"id":"pur_bde1154b-c616-4c3f-8cb7-a08605465c2e","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-24T08:59:14.301182040Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f76855ea-1a8e-4461-9d0a-a449d487de6e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-988357f7704d4c08b58c5ef5691e6f9f
X-Correlation-Id: qa-f76855ea-1a8e-4461-9d0a-a449d487de6e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 57 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f76855ea-1a8e-4461-9d0a-a449d487de6e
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
Location: /v1/credits/purchases/pur_690317a7-2027-4107-a914-1e40975d9e9b
Content-Length: 144

{"id":"pur_690317a7-2027-4107-a914-1e40975d9e9b","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-24T08:59:14.302853045Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3d35b0f2-23da-41ac-9b43-8b198c3b4e7f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cdb43cc6c887420b8715a5fb93a6f9d1
X-Correlation-Id: qa-3d35b0f2-23da-41ac-9b43-8b198c3b4e7f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 86 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d35b0f2-23da-41ac-9b43-8b198c3b4e7f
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
Location: /v1/credits/purchases/pur_14747da4-446f-4710-8164-c532eefbd3b1
Content-Length: 144

{"id":"pur_14747da4-446f-4710-8164-c532eefbd3b1","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-24T08:59:14.302468654Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9f19b79a-32cd-4487-9830-02cda74a1fef

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fc09e73566f044c38b494cd87e077ce0
X-Correlation-Id: qa-9f19b79a-32cd-4487-9830-02cda74a1fef
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 89 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f19b79a-32cd-4487-9830-02cda74a1fef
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
Location: /v1/credits/purchases/pur_8f8899e1-42c2-4d42-ad2c-f7127892e8c9
Content-Length: 144

{"id":"pur_8f8899e1-42c2-4d42-ad2c-f7127892e8c9","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-24T08:59:14.311104126Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6ff9be9e-502d-4add-a210-444b3de4223e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-525c1e80ff9d453693784d698a1d7697
X-Correlation-Id: qa-6ff9be9e-502d-4add-a210-444b3de4223e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 84 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ff9be9e-502d-4add-a210-444b3de4223e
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
Location: /v1/credits/purchases/pur_3e7e0d69-c34e-4da2-82b5-0cda347146ec
Content-Length: 144

{"id":"pur_3e7e0d69-c34e-4da2-82b5-0cda347146ec","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-24T08:59:14.308066228Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c7a38cf3-6b34-44fa-88b4-45c3afa1db32

--- request headers ---
Accept: application/json
Idempotency-Key: qa-25a14d4a58594553a6e4de8293f4e245
X-Correlation-Id: qa-c7a38cf3-6b34-44fa-88b4-45c3afa1db32
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 91 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7a38cf3-6b34-44fa-88b4-45c3afa1db32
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
Location: /v1/credits/purchases/pur_b04400b3-9d14-4d7c-8758-a798bf6ab049
Content-Length: 145

{"id":"pur_b04400b3-9d14-4d7c-8758-a798bf6ab049","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-24T08:59:14.312178354Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8e0cc193-061a-4787-acd7-49cc185fe111

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3404645d9f32439a881f01c44cde9c5e
X-Correlation-Id: qa-8e0cc193-061a-4787-acd7-49cc185fe111
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 88 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e0cc193-061a-4787-acd7-49cc185fe111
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
Location: /v1/credits/purchases/pur_6183b8cf-a9f3-485a-bad3-dc1022bc5a7c
Content-Length: 144

{"id":"pur_6183b8cf-a9f3-485a-bad3-dc1022bc5a7c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:14.299132053Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0c3a3b7f-cbc1-4a34-9ec4-376eb04c617e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6ff6269ac2e8461e86bf5aafe722f634
X-Correlation-Id: qa-0c3a3b7f-cbc1-4a34-9ec4-376eb04c617e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 67 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c3a3b7f-cbc1-4a34-9ec4-376eb04c617e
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
Location: /v1/credits/purchases/pur_090397cc-fd99-4e7e-b8c3-135bb3550d8c
Content-Length: 144

{"id":"pur_090397cc-fd99-4e7e-b8c3-135bb3550d8c","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-24T08:59:14.303096862Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-c46f9501-be7c-4fb5-9bca-7642dbb7bdc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c46f9501-be7c-4fb5-9bca-7642dbb7bdc9
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c46f9501-be7c-4fb5-9bca-7642dbb7bdc9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239806e1-96db-476c-ac3c-2af7396660ca"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-f45540a2-b38c-48db-b41e-359aa2b6b02b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f45540a2-b38c-48db-b41e-359aa2b6b02b
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f45540a2-b38c-48db-b41e-359aa2b6b02b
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

{"items":[{"id":"led_77ed000e-8698-473d-b845-18cb626527b0","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-24T08:59:13.481327956Z"},{"id":"led_06443a0d-2d62-4d27-9d42-17e3a5ece135","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_6183b8cf-a9f3-485a-bad3-dc1022bc5a7c","createdAt":"2026-12-24T08:59:14.299132053Z"},{"id":"led_dc2db0e5-a11e-42c9-a877-7777021d50cf","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_1b841d70-b46d-4385-8d78-8ec08c4f195c","createdAt":"2026-12-24T08:59:14.299948077Z"},{"id":"led_9cf91af5-7b66-4abd-9456-9c6f1bb2dac9","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_bde1154b-c616-4c3f-8cb7-a08605465c2e","createdAt":"2026-12-24T08:59:14.301182040Z"},{"id":"led_9536f608-b0ec-4e6a-9dda-f1ea085863bb","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_b04df881-3f07-4b48-b1b2-bb0aa60bc8b4","createdAt":"2026-12-24T08:59:14.302425162Z"},{"id":"led_98c9c78e-a8a2-4eee-af3b-df40e17d132e","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_14747da4-446f-4710-8164-c532eefbd3b1","createdAt":"2026-12-24T08:59:14.302468654Z"},{"id":"led_2e0811a7-1aae-426f-bffe-9b56ce40ce70","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_690317a7-2027-4107-a914-1e40975d9e9b","createdAt":"2026-12-24T08:59:14.302853045Z"},{"id":"led_ed6147bb-a390-43b2-ba1d-88a60684db3a","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_090397cc-fd99-4e7e-b8c3-135bb3550d8c","createdAt":"2026-12-24T08:59:14.303096862Z"},{"id":"led_5293d07e-3f69-4044-8e61-30677e7b7dd9","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_3e7e0d69-c34e-4da2-82b5-0cda347146ec","createdAt":"2026-12-24T08:59:14.308066228Z"},{"id":"led_c99ecad9-81b8-4ec5-9234-0b33d186f7a0","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_8f8899e1-42c2-4d42-ad2c-f7127892e8c9","createdAt":"2026-12-24T08:59:14.311104126Z"},{"id":"led_9ec9d9aa-6254-4e6b-afe3-6f428a82504b","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_b04400b3-9d14-4d7c-8758-a798bf6ab049","createdAt":"2026-12-24T08:59:14.312178354Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25a8a96e-16f6-4fc4-b10c-7908aed77f87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25a8a96e-16f6-4fc4-b10c-7908aed77f87
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25a8a96e-16f6-4fc4-b10c-7908aed77f87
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
correlation: qa-e60d51b9-af12-4bd8-86f2-28448610d9e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e60d51b9-af12-4bd8-86f2-28448610d9e9
Content-Type: application/json

--- request body ---
{"handle":"qa-a11a8fc26b16","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e60d51b9-af12-4bd8-86f2-28448610d9e9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e60d51b9-af12-4bd8-86f2-28448610d9e9"}
```
