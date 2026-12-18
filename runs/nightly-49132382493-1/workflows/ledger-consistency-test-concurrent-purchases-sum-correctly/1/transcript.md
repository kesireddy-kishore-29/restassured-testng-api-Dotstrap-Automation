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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-b648e990-d286-44c3-9a3b-c85d0c7f8bb3` |
| 11 | `POST /v1/auth/token` | 200 | 17 | `qa-f798f94f-355b-4745-abf0-bd40dff12ad4` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-a577cb70-b255-49c8-a865-315797423149` |
| 4 | `POST /v1/auth/token` | 200 | 33 | `qa-22852ca3-14a8-4f8e-95d6-c403d82dff09` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-83b7a37b-ea17-4f12-9856-661173124c40` |
| 7 | `POST /v1/auth/token` | 200 | 33 | `qa-2c0f359f-c7e1-4ef4-be4b-7cb20d884809` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-5b4a1ed2-24ec-418f-bc45-2d5780b3b7f9` |
| 8 | `POST /v1/auth/token` | 200 | 44 | `qa-694d6f2a-d194-49d9-9070-0883f283c2be` |
| 9 | `POST /v1/auth/token` | 200 | 48 | `qa-9c5e440a-4c91-4d8e-88eb-a4e608f98a54` |
| 10 | `POST /v1/auth/token` | 200 | 50 | `qa-d2a24ab0-cb8b-497a-a894-47d937f0d490` |
| 5 | `POST /v1/auth/token` | 200 | 65 | `qa-d6648939-8c21-4034-a110-1da03df8f5bd` |
| 15 | `POST /v1/credits/purchases` | 201 | 22 | `qa-0edeb50f-0061-41d1-95ac-e7dfba834fe5` |
| 17 | `POST /v1/credits/purchases` | 201 | 11 | `qa-42db3b03-c46e-41a2-889d-577e41602ce9` |
| 12 | `POST /v1/credits/purchases` | 201 | 37 | `qa-744a6ecd-3c9a-440d-bec1-0fd4c2e1c5de` |
| 16 | `POST /v1/credits/purchases` | 201 | 46 | `qa-6214cfd7-7dc4-485f-86cd-8ade694723de` |
| 18 | `POST /v1/credits/purchases` | 201 | 39 | `qa-1f0101ca-7052-40d7-a2cc-14791b04a2e8` |
| 14 | `POST /v1/credits/purchases` | 201 | 31 | `qa-a105afe1-57a1-4972-8fa5-568d390b6054` |
| 13 | `POST /v1/credits/purchases` | 201 | 30 | `qa-4a3c88b4-2490-4275-8c34-9b256469eac0` |
| 19 | `POST /v1/credits/purchases` | 201 | 41 | `qa-02bbccf0-e00e-4380-b3b5-61da4bc5d8b8` |
| 20 | `POST /v1/credits/purchases` | 201 | 49 | `qa-ebc14db9-4c46-4e7d-89e8-e7fba8203159` |
| 21 | `POST /v1/credits/purchases` | 201 | 31 | `qa-e7199cc5-5daf-4aa6-8a7d-26a77402551b` |
| 22 | `POST /v1/auth/token` | 200 | 13 | `qa-8cea2a5b-4c63-4a40-9404-a0bce0f797be` |
| 23 | `GET /v1/credits/ledger` | 200 | 24 | `qa-94afe30e-3200-47f1-aa08-644be1269939` |
| 24 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-01a136ff-dab3-4727-a043-4dbbd6da7fd3` |
| 25 | `POST /v1/auth/token` | 401 | 22 | `qa-1db181dc-f01d-43dc-802d-0f8552a2f8ad` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b648e990-d286-44c3-9a3b-c85d0c7f8bb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b648e990-d286-44c3-9a3b-c85d0c7f8bb3
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","displayName":"QA fefd152dc55d","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-b648e990-d286-44c3-9a3b-c85d0c7f8bb3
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
Location: /v1/accounts/qa-fefd152dc55d
X-Served-Region: us
Content-Length: 181

{"id":"acc_623c3d16-3515-4929-ae56-a37073b68b06","handle":"qa-fefd152dc55d","displayName":"QA fefd152dc55d","region":"us","role":"user","createdAt":"2026-12-13T16:11:30.773986928Z"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-f798f94f-355b-4745-abf0-bd40dff12ad4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f798f94f-355b-4745-abf0-bd40dff12ad4
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-f798f94f-355b-4745-abf0-bd40dff12ad4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a577cb70-b255-49c8-a865-315797423149

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a577cb70-b255-49c8-a865-315797423149
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-a577cb70-b255-49c8-a865-315797423149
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-22852ca3-14a8-4f8e-95d6-c403d82dff09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22852ca3-14a8-4f8e-95d6-c403d82dff09
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-22852ca3-14a8-4f8e-95d6-c403d82dff09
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-83b7a37b-ea17-4f12-9856-661173124c40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83b7a37b-ea17-4f12-9856-661173124c40
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-83b7a37b-ea17-4f12-9856-661173124c40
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-2c0f359f-c7e1-4ef4-be4b-7cb20d884809

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c0f359f-c7e1-4ef4-be4b-7cb20d884809
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c0f359f-c7e1-4ef4-be4b-7cb20d884809
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5b4a1ed2-24ec-418f-bc45-2d5780b3b7f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b4a1ed2-24ec-418f-bc45-2d5780b3b7f9
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b4a1ed2-24ec-418f-bc45-2d5780b3b7f9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-694d6f2a-d194-49d9-9070-0883f283c2be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-694d6f2a-d194-49d9-9070-0883f283c2be
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-694d6f2a-d194-49d9-9070-0883f283c2be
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-9c5e440a-4c91-4d8e-88eb-a4e608f98a54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c5e440a-4c91-4d8e-88eb-a4e608f98a54
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c5e440a-4c91-4d8e-88eb-a4e608f98a54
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d2a24ab0-cb8b-497a-a894-47d937f0d490

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2a24ab0-cb8b-497a-a894-47d937f0d490
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 50 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2a24ab0-cb8b-497a-a894-47d937f0d490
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d6648939-8c21-4034-a110-1da03df8f5bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6648939-8c21-4034-a110-1da03df8f5bd
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 65 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6648939-8c21-4034-a110-1da03df8f5bd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0edeb50f-0061-41d1-95ac-e7dfba834fe5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2723f11d72334d6f9e2db5f3d9bce857
X-Correlation-Id: qa-0edeb50f-0061-41d1-95ac-e7dfba834fe5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-0edeb50f-0061-41d1-95ac-e7dfba834fe5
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
Location: /v1/credits/purchases/pur_f33a30b2-77f4-4cd3-8a08-b8ca801d4fe2
Content-Length: 144

{"id":"pur_f33a30b2-77f4-4cd3-8a08-b8ca801d4fe2","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-13T16:11:30.868234528Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-42db3b03-c46e-41a2-889d-577e41602ce9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d4143a0130a24e03a8bb1e5693fca8e3
X-Correlation-Id: qa-42db3b03-c46e-41a2-889d-577e41602ce9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-42db3b03-c46e-41a2-889d-577e41602ce9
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
Location: /v1/credits/purchases/pur_d9892f8b-353b-445f-8a91-e21733127b79
Content-Length: 144

{"id":"pur_d9892f8b-353b-445f-8a91-e21733127b79","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-13T16:11:30.872742351Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-744a6ecd-3c9a-440d-bec1-0fd4c2e1c5de

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3e402c3c259249118d14fcbac9a8b1c5
X-Correlation-Id: qa-744a6ecd-3c9a-440d-bec1-0fd4c2e1c5de
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-744a6ecd-3c9a-440d-bec1-0fd4c2e1c5de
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
Location: /v1/credits/purchases/pur_11140fcd-ed58-4390-9117-253750d47d8b
Content-Length: 144

{"id":"pur_11140fcd-ed58-4390-9117-253750d47d8b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:30.866376462Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6214cfd7-7dc4-485f-86cd-8ade694723de

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8cc820feba0b48b88485a9cb1b0d31b7
X-Correlation-Id: qa-6214cfd7-7dc4-485f-86cd-8ade694723de
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 46 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-6214cfd7-7dc4-485f-86cd-8ade694723de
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
Location: /v1/credits/purchases/pur_0d64ee5d-435e-44dc-aa7c-b2d9f2a05c95
Content-Length: 144

{"id":"pur_0d64ee5d-435e-44dc-aa7c-b2d9f2a05c95","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-13T16:11:30.897863764Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1f0101ca-7052-40d7-a2cc-14791b04a2e8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4bf82014f85c467999c2b51973f1a532
X-Correlation-Id: qa-1f0101ca-7052-40d7-a2cc-14791b04a2e8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f0101ca-7052-40d7-a2cc-14791b04a2e8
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
Location: /v1/credits/purchases/pur_322c51e8-5300-4a9f-9708-68094ea5b83a
Content-Length: 144

{"id":"pur_322c51e8-5300-4a9f-9708-68094ea5b83a","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-13T16:11:30.881074841Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a105afe1-57a1-4972-8fa5-568d390b6054

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e15aae61b74f41d8881cad459b6883d3
X-Correlation-Id: qa-a105afe1-57a1-4972-8fa5-568d390b6054
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-a105afe1-57a1-4972-8fa5-568d390b6054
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
Location: /v1/credits/purchases/pur_aed1a086-a1a7-42b6-90fa-ad74878e14c5
Content-Length: 144

{"id":"pur_aed1a086-a1a7-42b6-90fa-ad74878e14c5","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-13T16:11:30.877733137Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4a3c88b4-2490-4275-8c34-9b256469eac0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2201bfc49a73409083d9b1899142cce5
X-Correlation-Id: qa-4a3c88b4-2490-4275-8c34-9b256469eac0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a3c88b4-2490-4275-8c34-9b256469eac0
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
Location: /v1/credits/purchases/pur_6d0ea25c-730d-4589-91b6-2b5053fcab61
Content-Length: 144

{"id":"pur_6d0ea25c-730d-4589-91b6-2b5053fcab61","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-13T16:11:30.866387392Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-02bbccf0-e00e-4380-b3b5-61da4bc5d8b8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-427089d99f6f41a1973b72221a062cd3
X-Correlation-Id: qa-02bbccf0-e00e-4380-b3b5-61da4bc5d8b8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-02bbccf0-e00e-4380-b3b5-61da4bc5d8b8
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
Location: /v1/credits/purchases/pur_79e0c5f4-a776-43fc-8bf5-e31653201ccf
Content-Length: 144

{"id":"pur_79e0c5f4-a776-43fc-8bf5-e31653201ccf","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-13T16:11:30.906879691Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ebc14db9-4c46-4e7d-89e8-e7fba8203159

--- request headers ---
Accept: application/json
Idempotency-Key: qa-770a1a26c60442a9add35f401a0465eb
X-Correlation-Id: qa-ebc14db9-4c46-4e7d-89e8-e7fba8203159
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 49 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebc14db9-4c46-4e7d-89e8-e7fba8203159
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
Location: /v1/credits/purchases/pur_f915d555-e793-495d-b61b-7fe80c1d21e4
Content-Length: 144

{"id":"pur_f915d555-e793-495d-b61b-7fe80c1d21e4","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-13T16:11:30.926785586Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e7199cc5-5daf-4aa6-8a7d-26a77402551b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d7aadbacc32c48ed962592d2867141ea
X-Correlation-Id: qa-e7199cc5-5daf-4aa6-8a7d-26a77402551b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7199cc5-5daf-4aa6-8a7d-26a77402551b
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
Location: /v1/credits/purchases/pur_7160990f-0085-4bd8-b85c-7550a4589450
Content-Length: 145

{"id":"pur_7160990f-0085-4bd8-b85c-7550a4589450","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-13T16:11:30.927270030Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-8cea2a5b-4c63-4a40-9404-a0bce0f797be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cea2a5b-4c63-4a40-9404-a0bce0f797be
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cea2a5b-4c63-4a40-9404-a0bce0f797be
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_623c3d16-3515-4929-ae56-a37073b68b06"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-94afe30e-3200-47f1-aa08-644be1269939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94afe30e-3200-47f1-aa08-644be1269939
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-94afe30e-3200-47f1-aa08-644be1269939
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
Content-Length: 763

{"items":[{"id":"led_ea8c2e4d-460e-45cc-b94d-76876fe1243c","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-13T16:11:30.773997027Z"},{"id":"led_9e88bd5f-0ebe-42f1-a591-8610ef9bd109","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_11140fcd-ed58-4390-9117-253750d47d8b","createdAt":"2026-12-13T16:11:30.866376462Z"},{"id":"led_605242b7-2ae7-4a19-9ac6-eb517ed5058b","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_6d0ea25c-730d-4589-91b6-2b5053fcab61","createdAt":"2026-12-13T16:11:30.866387392Z"},{"id":"led_95c28bee-b8dc-489c-b578-b3541e41476f","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_f33a30b2-77f4-4cd3-8a08-b8ca801d4fe2","createdAt":"2026-12-13T16:11:30.868234528Z"},{"id":"led_51acf217-f624-466b-a44f-61b231792b70","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_d9892f8b-353b-445f-8a91-e21733127b79","createdAt":"2026-12-13T16:11:30.872742351Z"},{"id":"led_bc9034cb-9855-4f85-8d85-22416b3a4a96","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_aed1a086-a1a7-42b6-90fa-ad74878e14c5","createdAt":"2026-12-13T16:11:30.877733137Z"},{"id":"led_10675e75-4c75-4b85-bea5-e89b77e4e264","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_322c51e8-5300-4a9f-9708-68094ea5b83a","createdAt":"2026-12-13T16:11:30.881074841Z"},{"id":"led_ba68bfbf-13a2-4ae0-88f4-184d896e4aea","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_0d64ee5d-435e-44dc-aa7c-b2d9f2a05c95","createdAt":"2026-12-13T16:11:30.897863764Z"},{"id":"led_a20e63f8-789d-421f-a536-ae641570cbeb","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_79e0c5f4-a776-43fc-8bf5-e31653201ccf","createdAt":"2026-12-13T16:11:30.906879691Z"},{"id":"led_4792d53d-d6aa-4a67-824e-d7e6354eedef","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_f915d555-e793-495d-b61b-7fe80c1d21e4","createdAt":"2026-12-13T16:11:30.926785586Z"},{"id":"led_d64edd0e-9dd7-4190-a4c8-f1b9654038d5","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_7160990f-0085-4bd8-b85c-7550a4589450","createdAt":"2026-12-13T16:11:30.927270030Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01a136ff-dab3-4727-a043-4dbbd6da7fd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01a136ff-dab3-4727-a043-4dbbd6da7fd3
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01a136ff-dab3-4727-a043-4dbbd6da7fd3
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
correlation: qa-1db181dc-f01d-43dc-802d-0f8552a2f8ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1db181dc-f01d-43dc-802d-0f8552a2f8ad
Content-Type: application/json

--- request body ---
{"handle":"qa-fefd152dc55d","password":"****"}

--- response: 401 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1db181dc-f01d-43dc-802d-0f8552a2f8ad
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1db181dc-f01d-43dc-802d-0f8552a2f8ad"}
```
