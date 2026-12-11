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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-3a916bd5-ad99-46f6-ac26-6961d92b1703` |
| 2 | `POST /v1/auth/token` | 200 | 26 | `qa-295c552f-6122-490d-b465-12dfa5f1b8ed` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-2142af66-2e11-4452-a683-447689f09b0d` |
| 9 | `POST /v1/auth/token` | 200 | 20 | `qa-9a104c31-5a37-479d-a5bb-648782c4444d` |
| 4 | `POST /v1/auth/token` | 200 | 37 | `qa-933aa27c-ccb1-4008-bc03-735249ea47a1` |
| 7 | `POST /v1/auth/token` | 200 | 48 | `qa-5a265070-3385-4e7c-84f1-36425495aba2` |
| 10 | `POST /v1/auth/token` | 200 | 44 | `qa-fd96a2b5-4640-43bf-a1ff-8812713c2fe5` |
| 6 | `POST /v1/auth/token` | 200 | 59 | `qa-33e45e79-19df-448b-a328-ccf152c23806` |
| 13 | `POST /v1/credits/purchases` | 201 | 29 | `qa-2bca0972-42a7-44cc-a2a1-b5dea6a15468` |
| 8 | `POST /v1/auth/token` | 200 | 57 | `qa-4411ce2f-f185-4ef3-8a6f-f1318a18a7a6` |
| 14 | `POST /v1/credits/purchases` | 201 | 26 | `qa-cd869311-0fd2-4842-90fe-ac22ddf63922` |
| 15 | `POST /v1/credits/purchases` | 201 | 19 | `qa-4cfb2ead-6ea6-45ff-8082-6950b2747e62` |
| 11 | `POST /v1/auth/token` | 200 | 56 | `qa-8500846f-4dfd-4321-b281-491cb51619e0` |
| 5 | `POST /v1/auth/token` | 200 | 58 | `qa-e0d31d41-8c47-4656-a243-910e1714b07e` |
| 12 | `POST /v1/credits/purchases` | 201 | 38 | `qa-134c7615-8509-4482-bef1-e359417fe194` |
| 17 | `POST /v1/credits/purchases` | 201 | 9 | `qa-21f539dc-846b-46b9-8003-bf3464c8ca35` |
| 16 | `POST /v1/credits/purchases` | 201 | 19 | `qa-ca478064-2898-450f-8e5d-6f02f9401dff` |
| 19 | `POST /v1/credits/purchases` | 201 | 9 | `qa-b62a0b52-b0a2-4cf8-a370-7b43150e4605` |
| 20 | `POST /v1/credits/purchases` | 201 | 17 | `qa-d00112e5-b5bb-48e7-b471-affd1193effd` |
| 18 | `POST /v1/credits/purchases` | 201 | 26 | `qa-79a7c38d-2961-428f-9210-f13f7cc8d3fc` |
| 21 | `POST /v1/credits/purchases` | 201 | 19 | `qa-62d0d3b2-7702-462a-8f82-e7966bb4e50d` |
| 22 | `POST /v1/auth/token` | 200 | 27 | `qa-aebdb1c7-ca5f-4c33-88da-53324871f10c` |
| 23 | `GET /v1/credits/ledger` | 200 | 45 | `qa-b3391a97-42cb-4186-9552-03b43d6e66be` |
| 24 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d5ecf395-b116-4385-925d-068fcff8d11e` |
| 25 | `POST /v1/auth/token` | 401 | 22 | `qa-eea30715-2270-469a-a993-4de11bae45f8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3a916bd5-ad99-46f6-ac26-6961d92b1703

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a916bd5-ad99-46f6-ac26-6961d92b1703
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","displayName":"QA 3322da0fc2c0","password":"****","region":"us"}

--- response: 201 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a916bd5-ad99-46f6-ac26-6961d92b1703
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
Location: /v1/accounts/qa-3322da0fc2c0
X-Served-Region: us
Content-Length: 181

{"id":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9","handle":"qa-3322da0fc2c0","displayName":"QA 3322da0fc2c0","region":"us","role":"user","createdAt":"2026-12-04T03:19:43.858988423Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-295c552f-6122-490d-b465-12dfa5f1b8ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-295c552f-6122-490d-b465-12dfa5f1b8ed
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-295c552f-6122-490d-b465-12dfa5f1b8ed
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2142af66-2e11-4452-a683-447689f09b0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2142af66-2e11-4452-a683-447689f09b0d
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2142af66-2e11-4452-a683-447689f09b0d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-9a104c31-5a37-479d-a5bb-648782c4444d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a104c31-5a37-479d-a5bb-648782c4444d
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a104c31-5a37-479d-a5bb-648782c4444d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-933aa27c-ccb1-4008-bc03-735249ea47a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-933aa27c-ccb1-4008-bc03-735249ea47a1
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-933aa27c-ccb1-4008-bc03-735249ea47a1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-5a265070-3385-4e7c-84f1-36425495aba2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a265070-3385-4e7c-84f1-36425495aba2
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 48 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a265070-3385-4e7c-84f1-36425495aba2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fd96a2b5-4640-43bf-a1ff-8812713c2fe5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd96a2b5-4640-43bf-a1ff-8812713c2fe5
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd96a2b5-4640-43bf-a1ff-8812713c2fe5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-33e45e79-19df-448b-a328-ccf152c23806

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33e45e79-19df-448b-a328-ccf152c23806
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 59 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-33e45e79-19df-448b-a328-ccf152c23806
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2bca0972-42a7-44cc-a2a1-b5dea6a15468

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a5c921f56a1c46f7ab4d31f6cfe1f998
X-Correlation-Id: qa-2bca0972-42a7-44cc-a2a1-b5dea6a15468
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bca0972-42a7-44cc-a2a1-b5dea6a15468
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
Location: /v1/credits/purchases/pur_41b6a723-46dc-4caa-887c-7b8794debee5
Content-Length: 144

{"id":"pur_41b6a723-46dc-4caa-887c-7b8794debee5","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-04T03:19:43.952073044Z"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-4411ce2f-f185-4ef3-8a6f-f1318a18a7a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4411ce2f-f185-4ef3-8a6f-f1318a18a7a6
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 57 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4411ce2f-f185-4ef3-8a6f-f1318a18a7a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cd869311-0fd2-4842-90fe-ac22ddf63922

--- request headers ---
Accept: application/json
Idempotency-Key: qa-53b9c8e757254a9d9d0a07dd92bb88fc
X-Correlation-Id: qa-cd869311-0fd2-4842-90fe-ac22ddf63922
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd869311-0fd2-4842-90fe-ac22ddf63922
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
Location: /v1/credits/purchases/pur_4075547e-4acf-400a-8a6b-315a575779b4
Content-Length: 144

{"id":"pur_4075547e-4acf-400a-8a6b-315a575779b4","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-04T03:19:43.949442848Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4cfb2ead-6ea6-45ff-8082-6950b2747e62

--- request headers ---
Accept: application/json
Idempotency-Key: qa-58e7317b9db64021986e325a28afaf6f
X-Correlation-Id: qa-4cfb2ead-6ea6-45ff-8082-6950b2747e62
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cfb2ead-6ea6-45ff-8082-6950b2747e62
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
Location: /v1/credits/purchases/pur_f0536935-ad5f-44b0-96f8-6709b7d9f393
Content-Length: 144

{"id":"pur_f0536935-ad5f-44b0-96f8-6709b7d9f393","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-04T03:19:43.955027335Z"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-8500846f-4dfd-4321-b281-491cb51619e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8500846f-4dfd-4321-b281-491cb51619e0
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 56 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8500846f-4dfd-4321-b281-491cb51619e0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e0d31d41-8c47-4656-a243-910e1714b07e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0d31d41-8c47-4656-a243-910e1714b07e
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 58 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0d31d41-8c47-4656-a243-910e1714b07e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-134c7615-8509-4482-bef1-e359417fe194

--- request headers ---
Accept: application/json
Idempotency-Key: qa-49a354e0eaf4432aa25cc95e863fc6d1
X-Correlation-Id: qa-134c7615-8509-4482-bef1-e359417fe194
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-134c7615-8509-4482-bef1-e359417fe194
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
Location: /v1/credits/purchases/pur_fc278318-7a78-4ffb-ba44-8d57471c8cad
Content-Length: 144

{"id":"pur_fc278318-7a78-4ffb-ba44-8d57471c8cad","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:43.943849162Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-21f539dc-846b-46b9-8003-bf3464c8ca35

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a0abbe2d583e4e169bf71eb64a143628
X-Correlation-Id: qa-21f539dc-846b-46b9-8003-bf3464c8ca35
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-21f539dc-846b-46b9-8003-bf3464c8ca35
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
Location: /v1/credits/purchases/pur_aa72bb79-a188-4069-81f4-29b96cb7e2dc
Content-Length: 144

{"id":"pur_aa72bb79-a188-4069-81f4-29b96cb7e2dc","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-04T03:19:43.961381448Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ca478064-2898-450f-8e5d-6f02f9401dff

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c0008166ca5747779fb9a9e60f740aa4
X-Correlation-Id: qa-ca478064-2898-450f-8e5d-6f02f9401dff
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca478064-2898-450f-8e5d-6f02f9401dff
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
Location: /v1/credits/purchases/pur_3acc85db-245f-4e03-ab62-d782bc56beda
Content-Length: 144

{"id":"pur_3acc85db-245f-4e03-ab62-d782bc56beda","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-04T03:19:43.967442520Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b62a0b52-b0a2-4cf8-a370-7b43150e4605

--- request headers ---
Accept: application/json
Idempotency-Key: qa-381aded97ea8460bb2085f23a353acb4
X-Correlation-Id: qa-b62a0b52-b0a2-4cf8-a370-7b43150e4605
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b62a0b52-b0a2-4cf8-a370-7b43150e4605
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
Location: /v1/credits/purchases/pur_269aafc2-4a65-43e4-9f2b-63f0cccfef33
Content-Length: 144

{"id":"pur_269aafc2-4a65-43e4-9f2b-63f0cccfef33","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-04T03:19:43.974074439Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d00112e5-b5bb-48e7-b471-affd1193effd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ebdca72b2d9e416899bf5a1e5d1d85da
X-Correlation-Id: qa-d00112e5-b5bb-48e7-b471-affd1193effd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d00112e5-b5bb-48e7-b471-affd1193effd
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
Location: /v1/credits/purchases/pur_9ce6c9d7-9767-4aae-832b-561139ae8f8b
Content-Length: 144

{"id":"pur_9ce6c9d7-9767-4aae-832b-561139ae8f8b","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-04T03:19:43.976327572Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-79a7c38d-2961-428f-9210-f13f7cc8d3fc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d97aa7ab9af64c019ee43936cb3269e9
X-Correlation-Id: qa-79a7c38d-2961-428f-9210-f13f7cc8d3fc
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-79a7c38d-2961-428f-9210-f13f7cc8d3fc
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
Location: /v1/credits/purchases/pur_1ba0d99d-7dc2-41a4-878a-b3a0f3318af4
Content-Length: 144

{"id":"pur_1ba0d99d-7dc2-41a4-878a-b3a0f3318af4","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-04T03:19:43.988701442Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-62d0d3b2-7702-462a-8f82-e7966bb4e50d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-534cb7ea34524db887241f0303201b87
X-Correlation-Id: qa-62d0d3b2-7702-462a-8f82-e7966bb4e50d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-62d0d3b2-7702-462a-8f82-e7966bb4e50d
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
Location: /v1/credits/purchases/pur_1a71c188-6fe4-4d50-9b0c-00ccb5fb9b41
Content-Length: 145

{"id":"pur_1a71c188-6fe4-4d50-9b0c-00ccb5fb9b41","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-04T03:19:43.996775006Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-aebdb1c7-ca5f-4c33-88da-53324871f10c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aebdb1c7-ca5f-4c33-88da-53324871f10c
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-aebdb1c7-ca5f-4c33-88da-53324871f10c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463bf3eb-3dca-45db-b6a2-eae61887a5f9"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b3391a97-42cb-4186-9552-03b43d6e66be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3391a97-42cb-4186-9552-03b43d6e66be
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3391a97-42cb-4186-9552-03b43d6e66be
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
Content-Length: 767

{"items":[{"id":"led_b8751dad-f36f-412d-9918-d5ced9649e84","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-04T03:19:43.858997747Z"},{"id":"led_8c64f180-8820-4454-a300-6db96f40d7ad","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_fc278318-7a78-4ffb-ba44-8d57471c8cad","createdAt":"2026-12-04T03:19:43.943849162Z"},{"id":"led_960f3bcb-903e-487a-81e2-ac4867b45015","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_4075547e-4acf-400a-8a6b-315a575779b4","createdAt":"2026-12-04T03:19:43.949442848Z"},{"id":"led_34b4a747-0d98-4b38-8e16-cd45788c8c13","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_41b6a723-46dc-4caa-887c-7b8794debee5","createdAt":"2026-12-04T03:19:43.952073044Z"},{"id":"led_cd3d2c9b-4bf2-4014-84ad-17e1601e4171","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_f0536935-ad5f-44b0-96f8-6709b7d9f393","createdAt":"2026-12-04T03:19:43.955027335Z"},{"id":"led_eca635a0-05b3-4442-9234-0392a30d767f","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_aa72bb79-a188-4069-81f4-29b96cb7e2dc","createdAt":"2026-12-04T03:19:43.961381448Z"},{"id":"led_058d0191-9b96-426f-a577-c93d22f6702d","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_3acc85db-245f-4e03-ab62-d782bc56beda","createdAt":"2026-12-04T03:19:43.967442520Z"},{"id":"led_7cf12055-0f9c-464a-8157-087bd0294f22","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_269aafc2-4a65-43e4-9f2b-63f0cccfef33","createdAt":"2026-12-04T03:19:43.974074439Z"},{"id":"led_a841f34f-9b8a-4d94-9a87-c551dbb85389","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_9ce6c9d7-9767-4aae-832b-561139ae8f8b","createdAt":"2026-12-04T03:19:43.976327572Z"},{"id":"led_6f83d69d-59c0-4d1c-bd77-695766a9c05a","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_1ba0d99d-7dc2-41a4-878a-b3a0f3318af4","createdAt":"2026-12-04T03:19:43.988701442Z"},{"id":"led_09145baf-8116-4a8a-93fe-8ed5bccdd7bf","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_1a71c188-6fe4-4d50-9b0c-00ccb5fb9b41","createdAt":"2026-12-04T03:19:43.996775006Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5ecf395-b116-4385-925d-068fcff8d11e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5ecf395-b116-4385-925d-068fcff8d11e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5ecf395-b116-4385-925d-068fcff8d11e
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
correlation: qa-eea30715-2270-469a-a993-4de11bae45f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eea30715-2270-469a-a993-4de11bae45f8
Content-Type: application/json

--- request body ---
{"handle":"qa-3322da0fc2c0","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eea30715-2270-469a-a993-4de11bae45f8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eea30715-2270-469a-a993-4de11bae45f8"}
```
