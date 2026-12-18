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
| 1 | `POST /v1/accounts` | 201 | 347 | `qa-1c224dcb-1c59-4cc0-ad25-87679dc5d15f` |
| 3 | `POST /v1/auth/token` | 200 | 64 | `qa-4ed2fa8b-7406-48b2-9228-6e04409ac028` |
| 5 | `POST /v1/auth/token` | 200 | 58 | `qa-73bde879-4a22-4ff1-9ff0-ba7819642625` |
| 4 | `POST /v1/auth/token` | 200 | 65 | `qa-f6f5dcd4-513a-4095-8106-262b26cacbc5` |
| 2 | `POST /v1/auth/token` | 200 | 80 | `qa-df06ee4c-8b39-435e-a3de-5f51975a11b0` |
| 6 | `POST /v1/auth/token` | 200 | 67 | `qa-a08a4667-9294-46d9-a617-6af31cbbed7f` |
| 7 | `POST /v1/auth/token` | 200 | 69 | `qa-c5440045-0682-400f-9e25-6edd54d007a6` |
| 9 | `POST /v1/credits/purchases` | 200 | 37 | `qa-4582aeb2-7ebb-4046-a513-cc97ac574bab` |
| 10 | `POST /v1/credits/purchases` | 200 | 37 | `qa-086fc608-e6f1-4017-a0f6-9af419b9cbe7` |
| 8 | `POST /v1/credits/purchases` | 200 | 52 | `qa-b36932e9-9276-41cd-a5e8-b10f17244173` |
| 11 | `POST /v1/credits/purchases` | 200 | 39 | `qa-8e3ed11b-26cd-4165-afe3-3fcff80a64d2` |
| 13 | `POST /v1/credits/purchases` | 201 | 41 | `qa-fd04bda2-285c-4a8b-9b5c-da4fb8ba1d00` |
| 12 | `POST /v1/credits/purchases` | 200 | 47 | `qa-4442502f-006a-4449-a903-454a926c9696` |
| 14 | `POST /v1/auth/token` | 200 | 24 | `qa-0285bfb7-b5b3-41ae-8f5f-5442046f0559` |
| 15 | `GET /v1/credits/balance` | 200 | 7 | `qa-45be7f10-b25e-48d6-ad67-53668618a149` |
| 16 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-45fe6a6b-dd89-4949-b1b0-b0bcd4919b99` |
| 17 | `POST /v1/auth/token` | 401 | 13 | `qa-b3198516-9084-4bfc-8bff-0d98276c15da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1c224dcb-1c59-4cc0-ad25-87679dc5d15f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c224dcb-1c59-4cc0-ad25-87679dc5d15f
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","displayName":"QA ddb64aaa39ec","password":"****","region":"eu"}

--- response: 201 in 347 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c224dcb-1c59-4cc0-ad25-87679dc5d15f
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
Location: /v1/accounts/qa-ddb64aaa39ec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802","handle":"qa-ddb64aaa39ec","displayName":"QA ddb64aaa39ec","region":"eu","role":"user","createdAt":"2026-12-13T16:11:28.085283149Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4ed2fa8b-7406-48b2-9228-6e04409ac028

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ed2fa8b-7406-48b2-9228-6e04409ac028
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","password":"****"}

--- response: 200 in 64 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ed2fa8b-7406-48b2-9228-6e04409ac028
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-73bde879-4a22-4ff1-9ff0-ba7819642625

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73bde879-4a22-4ff1-9ff0-ba7819642625
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","password":"****"}

--- response: 200 in 58 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-73bde879-4a22-4ff1-9ff0-ba7819642625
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f6f5dcd4-513a-4095-8106-262b26cacbc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6f5dcd4-513a-4095-8106-262b26cacbc5
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","password":"****"}

--- response: 200 in 65 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6f5dcd4-513a-4095-8106-262b26cacbc5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-df06ee4c-8b39-435e-a3de-5f51975a11b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df06ee4c-8b39-435e-a3de-5f51975a11b0
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","password":"****"}

--- response: 200 in 80 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-df06ee4c-8b39-435e-a3de-5f51975a11b0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a08a4667-9294-46d9-a617-6af31cbbed7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a08a4667-9294-46d9-a617-6af31cbbed7f
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","password":"****"}

--- response: 200 in 67 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-a08a4667-9294-46d9-a617-6af31cbbed7f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-c5440045-0682-400f-9e25-6edd54d007a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5440045-0682-400f-9e25-6edd54d007a6
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","password":"****"}

--- response: 200 in 69 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5440045-0682-400f-9e25-6edd54d007a6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4582aeb2-7ebb-4046-a513-cc97ac574bab

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2947f24978c4a55bea09c4fefec0f2e
X-Correlation-Id: qa-4582aeb2-7ebb-4046-a513-cc97ac574bab
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-4582aeb2-7ebb-4046-a513-cc97ac574bab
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
Location: /v1/credits/purchases/pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.501928932Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-086fc608-e6f1-4017-a0f6-9af419b9cbe7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2947f24978c4a55bea09c4fefec0f2e
X-Correlation-Id: qa-086fc608-e6f1-4017-a0f6-9af419b9cbe7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-086fc608-e6f1-4017-a0f6-9af419b9cbe7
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
Location: /v1/credits/purchases/pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.501928932Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b36932e9-9276-41cd-a5e8-b10f17244173

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2947f24978c4a55bea09c4fefec0f2e
X-Correlation-Id: qa-b36932e9-9276-41cd-a5e8-b10f17244173
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 52 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-b36932e9-9276-41cd-a5e8-b10f17244173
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
Location: /v1/credits/purchases/pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.501928932Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8e3ed11b-26cd-4165-afe3-3fcff80a64d2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2947f24978c4a55bea09c4fefec0f2e
X-Correlation-Id: qa-8e3ed11b-26cd-4165-afe3-3fcff80a64d2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e3ed11b-26cd-4165-afe3-3fcff80a64d2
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
Location: /v1/credits/purchases/pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.501928932Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fd04bda2-285c-4a8b-9b5c-da4fb8ba1d00

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2947f24978c4a55bea09c4fefec0f2e
X-Correlation-Id: qa-fd04bda2-285c-4a8b-9b5c-da4fb8ba1d00
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd04bda2-285c-4a8b-9b5c-da4fb8ba1d00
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
Location: /v1/credits/purchases/pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a
Content-Length: 144

{"id":"pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.501928932Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4442502f-006a-4449-a903-454a926c9696

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2947f24978c4a55bea09c4fefec0f2e
X-Correlation-Id: qa-4442502f-006a-4449-a903-454a926c9696
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 47 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-4442502f-006a-4449-a903-454a926c9696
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
Location: /v1/credits/purchases/pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d70e5dc8-ea2e-4465-aa4d-7023a848358a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.501928932Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-0285bfb7-b5b3-41ae-8f5f-5442046f0559

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0285bfb7-b5b3-41ae-8f5f-5442046f0559
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-0285bfb7-b5b3-41ae-8f5f-5442046f0559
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-45be7f10-b25e-48d6-ad67-53668618a149

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45be7f10-b25e-48d6-ad67-53668618a149
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-45be7f10-b25e-48d6-ad67-53668618a149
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

{"balance":15,"currency":"credits","accountId":"acc_3ce19439-5a7a-4c4b-8e65-15a68e60d802"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45fe6a6b-dd89-4949-b1b0-b0bcd4919b99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45fe6a6b-dd89-4949-b1b0-b0bcd4919b99
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45fe6a6b-dd89-4949-b1b0-b0bcd4919b99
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
correlation: qa-b3198516-9084-4bfc-8bff-0d98276c15da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3198516-9084-4bfc-8bff-0d98276c15da
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb64aaa39ec","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3198516-9084-4bfc-8bff-0d98276c15da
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3198516-9084-4bfc-8bff-0d98276c15da"}
```
