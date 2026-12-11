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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-6c6585c2-fab4-4962-86a7-6d1f462606e3` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-9b4d7ece-0493-495c-b06f-0d6af517029d` |
| 4 | `POST /v1/auth/token` | 200 | 41 | `qa-458f0b3b-fe58-464d-8495-a8aea9cba50e` |
| 5 | `POST /v1/auth/token` | 200 | 57 | `qa-773f4fe0-3353-4b1b-afbb-13b8343d1e1d` |
| 3 | `POST /v1/auth/token` | 200 | 60 | `qa-5d890c00-eca6-449e-b33e-6f8f12292fab` |
| 7 | `POST /v1/auth/token` | 200 | 50 | `qa-cde31348-38af-490b-9b43-78ce95af70e5` |
| 9 | `POST /v1/auth/token` | 200 | 51 | `qa-1b375002-ff50-4e4b-87f5-3eef0907f962` |
| 6 | `POST /v1/auth/token` | 200 | 58 | `qa-11e1ebec-2231-4694-8b69-90a76b42e789` |
| 10 | `POST /v1/auth/token` | 200 | 50 | `qa-60daff8e-8f07-4642-966f-b0cb78d9dfe2` |
| 8 | `POST /v1/auth/token` | 200 | 54 | `qa-c6da7956-a5b1-4f8b-bd65-828397addd91` |
| 11 | `POST /v1/auth/token` | 200 | 53 | `qa-7caef765-c741-491f-930c-abbe3ac849b9` |
| 12 | `POST /v1/credits/purchases` | 201 | 46 | `qa-e52e985d-ef20-471e-80d0-cd0b928bb1a8` |
| 13 | `POST /v1/credits/purchases` | 201 | 26 | `qa-84b8f585-eb41-4993-b3c9-283a33c8424f` |
| 14 | `POST /v1/credits/purchases` | 201 | 19 | `qa-6b7e40ad-f8e3-434f-8b48-c344b8d6ed53` |
| 15 | `POST /v1/credits/purchases` | 201 | 27 | `qa-70860f3d-1142-4c2d-8fb1-3097fba1d006` |
| 17 | `POST /v1/credits/purchases` | 201 | 24 | `qa-9a7f1922-9a79-4be2-8910-a5344d843e87` |
| 16 | `POST /v1/credits/purchases` | 201 | 30 | `qa-53f4a156-c52f-45ee-8854-c02e574d2709` |
| 18 | `POST /v1/credits/purchases` | 201 | 23 | `qa-c8098eee-77c3-4e13-b707-948a45333fc0` |
| 21 | `POST /v1/credits/purchases` | 201 | 20 | `qa-022d9cbb-c72b-48c9-a9e8-c05572cff437` |
| 20 | `POST /v1/credits/purchases` | 201 | 24 | `qa-a18fd5b9-cf48-4b86-bdf1-5bee3dd71cd2` |
| 19 | `POST /v1/credits/purchases` | 201 | 37 | `qa-9a81f403-d5d9-4474-aa63-56a245d145dd` |
| 22 | `POST /v1/auth/token` | 200 | 26 | `qa-9cc0d9d3-74d2-49e5-b822-420dd49b33c9` |
| 23 | `GET /v1/credits/ledger` | 200 | 33 | `qa-3c67ca21-3c92-4c60-b0e2-c5bd1234e336` |
| 24 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f233a6db-0032-43ca-86be-95226546ad58` |
| 25 | `POST /v1/auth/token` | 401 | 6 | `qa-f8871a88-49a8-48ca-874e-8221937c01f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6c6585c2-fab4-4962-86a7-6d1f462606e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c6585c2-fab4-4962-86a7-6d1f462606e3
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","displayName":"QA a4e04f86cb00","password":"****","region":"us"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c6585c2-fab4-4962-86a7-6d1f462606e3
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
Location: /v1/accounts/qa-a4e04f86cb00
X-Served-Region: us
Content-Length: 181

{"id":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0","handle":"qa-a4e04f86cb00","displayName":"QA a4e04f86cb00","region":"us","role":"user","createdAt":"2026-12-06T10:32:56.546097252Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9b4d7ece-0493-495c-b06f-0d6af517029d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b4d7ece-0493-495c-b06f-0d6af517029d
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b4d7ece-0493-495c-b06f-0d6af517029d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-458f0b3b-fe58-464d-8495-a8aea9cba50e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-458f0b3b-fe58-464d-8495-a8aea9cba50e
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 41 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-458f0b3b-fe58-464d-8495-a8aea9cba50e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-773f4fe0-3353-4b1b-afbb-13b8343d1e1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-773f4fe0-3353-4b1b-afbb-13b8343d1e1d
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 57 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-773f4fe0-3353-4b1b-afbb-13b8343d1e1d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5d890c00-eca6-449e-b33e-6f8f12292fab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d890c00-eca6-449e-b33e-6f8f12292fab
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 60 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d890c00-eca6-449e-b33e-6f8f12292fab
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-cde31348-38af-490b-9b43-78ce95af70e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cde31348-38af-490b-9b43-78ce95af70e5
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 50 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-cde31348-38af-490b-9b43-78ce95af70e5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-1b375002-ff50-4e4b-87f5-3eef0907f962

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b375002-ff50-4e4b-87f5-3eef0907f962
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 51 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b375002-ff50-4e4b-87f5-3eef0907f962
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-11e1ebec-2231-4694-8b69-90a76b42e789

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11e1ebec-2231-4694-8b69-90a76b42e789
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 58 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-11e1ebec-2231-4694-8b69-90a76b42e789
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-60daff8e-8f07-4642-966f-b0cb78d9dfe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60daff8e-8f07-4642-966f-b0cb78d9dfe2
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 50 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-60daff8e-8f07-4642-966f-b0cb78d9dfe2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-c6da7956-a5b1-4f8b-bd65-828397addd91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6da7956-a5b1-4f8b-bd65-828397addd91
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 54 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6da7956-a5b1-4f8b-bd65-828397addd91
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-7caef765-c741-491f-930c-abbe3ac849b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7caef765-c741-491f-930c-abbe3ac849b9
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 53 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7caef765-c741-491f-930c-abbe3ac849b9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e52e985d-ef20-471e-80d0-cd0b928bb1a8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b3ce3febb7dc4374843da203938fc24e
X-Correlation-Id: qa-e52e985d-ef20-471e-80d0-cd0b928bb1a8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 46 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e52e985d-ef20-471e-80d0-cd0b928bb1a8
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
Location: /v1/credits/purchases/pur_76d6d72f-d0b8-4e14-8ee9-10de63e9ad7a
Content-Length: 144

{"id":"pur_76d6d72f-d0b8-4e14-8ee9-10de63e9ad7a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:56.644935677Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-84b8f585-eb41-4993-b3c9-283a33c8424f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0e08f940ab7a41b5a476dec3f97f9a3b
X-Correlation-Id: qa-84b8f585-eb41-4993-b3c9-283a33c8424f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 26 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-84b8f585-eb41-4993-b3c9-283a33c8424f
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
Location: /v1/credits/purchases/pur_fa6ae6f8-a2a3-4e98-a9d0-dacedb710458
Content-Length: 144

{"id":"pur_fa6ae6f8-a2a3-4e98-a9d0-dacedb710458","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-06T10:32:56.655924092Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6b7e40ad-f8e3-434f-8b48-c344b8d6ed53

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e761721a5f74f9698dc7b1931c5a74a
X-Correlation-Id: qa-6b7e40ad-f8e3-434f-8b48-c344b8d6ed53
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 19 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b7e40ad-f8e3-434f-8b48-c344b8d6ed53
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
Location: /v1/credits/purchases/pur_81cab25d-e087-4b9b-8ad6-5095a07c0fc4
Content-Length: 144

{"id":"pur_81cab25d-e087-4b9b-8ad6-5095a07c0fc4","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-06T10:32:56.663200839Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-70860f3d-1142-4c2d-8fb1-3097fba1d006

--- request headers ---
Accept: application/json
Idempotency-Key: qa-20da06cc16b64113bcc1cdf2b65751d8
X-Correlation-Id: qa-70860f3d-1142-4c2d-8fb1-3097fba1d006
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 27 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-70860f3d-1142-4c2d-8fb1-3097fba1d006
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
Location: /v1/credits/purchases/pur_b3661617-5470-4c6e-b14e-50a4de68981f
Content-Length: 144

{"id":"pur_b3661617-5470-4c6e-b14e-50a4de68981f","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-06T10:32:56.672613626Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9a7f1922-9a79-4be2-8910-a5344d843e87

--- request headers ---
Accept: application/json
Idempotency-Key: qa-217c563da771499fbccc34f3c6feee94
X-Correlation-Id: qa-9a7f1922-9a79-4be2-8910-a5344d843e87
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a7f1922-9a79-4be2-8910-a5344d843e87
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
Location: /v1/credits/purchases/pur_ec05f876-7d95-4cb0-8f59-182a53381831
Content-Length: 144

{"id":"pur_ec05f876-7d95-4cb0-8f59-182a53381831","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-06T10:32:56.674735215Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-53f4a156-c52f-45ee-8854-c02e574d2709

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a4bf0a62057e481d90b8ed40b998a7c1
X-Correlation-Id: qa-53f4a156-c52f-45ee-8854-c02e574d2709
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-53f4a156-c52f-45ee-8854-c02e574d2709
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
Location: /v1/credits/purchases/pur_61373d5c-693b-41b3-a022-b7969c40b766
Content-Length: 144

{"id":"pur_61373d5c-693b-41b3-a022-b7969c40b766","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-06T10:32:56.669495700Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c8098eee-77c3-4e13-b707-948a45333fc0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-649ad6f18e06481198ae8b6d80cd7acf
X-Correlation-Id: qa-c8098eee-77c3-4e13-b707-948a45333fc0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 23 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8098eee-77c3-4e13-b707-948a45333fc0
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
Location: /v1/credits/purchases/pur_1a1adcc8-c185-4f1f-ab9f-ac89df931481
Content-Length: 144

{"id":"pur_1a1adcc8-c185-4f1f-ab9f-ac89df931481","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-06T10:32:56.681597348Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-022d9cbb-c72b-48c9-a9e8-c05572cff437

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fd286c48f7e140c088d38dbdc5c46ebb
X-Correlation-Id: qa-022d9cbb-c72b-48c9-a9e8-c05572cff437
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-022d9cbb-c72b-48c9-a9e8-c05572cff437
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
Location: /v1/credits/purchases/pur_1778a0fb-f8a2-466c-88ad-73c764f1d172
Content-Length: 144

{"id":"pur_1778a0fb-f8a2-466c-88ad-73c764f1d172","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-06T10:32:56.686800518Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a18fd5b9-cf48-4b86-bdf1-5bee3dd71cd2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6d17cfe2934842b28676206e9023b841
X-Correlation-Id: qa-a18fd5b9-cf48-4b86-bdf1-5bee3dd71cd2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a18fd5b9-cf48-4b86-bdf1-5bee3dd71cd2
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
Location: /v1/credits/purchases/pur_bf8c9fb8-3899-43bc-bb34-2eaac7deb462
Content-Length: 144

{"id":"pur_bf8c9fb8-3899-43bc-bb34-2eaac7deb462","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-06T10:32:56.687067735Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9a81f403-d5d9-4474-aa63-56a245d145dd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2bdd1285a8484edfa8d98962fda1b181
X-Correlation-Id: qa-9a81f403-d5d9-4474-aa63-56a245d145dd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 37 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a81f403-d5d9-4474-aa63-56a245d145dd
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
Location: /v1/credits/purchases/pur_a07e2f63-a760-4cdf-ae57-289ded63467c
Content-Length: 145

{"id":"pur_a07e2f63-a760-4cdf-ae57-289ded63467c","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-06T10:32:56.691944965Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-9cc0d9d3-74d2-49e5-b822-420dd49b33c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cc0d9d3-74d2-49e5-b822-420dd49b33c9
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 200 in 26 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cc0d9d3-74d2-49e5-b822-420dd49b33c9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0caedbb3-3c57-421a-8477-97676bbf0fe0"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3c67ca21-3c92-4c60-b0e2-c5bd1234e336

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c67ca21-3c92-4c60-b0e2-c5bd1234e336
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c67ca21-3c92-4c60-b0e2-c5bd1234e336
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

{"items":[{"id":"led_576eafcf-86dd-4542-851f-70727801bc0a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-06T10:32:56.546114418Z"},{"id":"led_e55affcb-907b-444e-9ea7-b98103cef423","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_76d6d72f-d0b8-4e14-8ee9-10de63e9ad7a","createdAt":"2026-12-06T10:32:56.644935677Z"},{"id":"led_358250ec-cd70-4f05-b146-87b5e3004dec","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_fa6ae6f8-a2a3-4e98-a9d0-dacedb710458","createdAt":"2026-12-06T10:32:56.655924092Z"},{"id":"led_211aaabc-a17a-4d09-94c5-342d83befdc9","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_81cab25d-e087-4b9b-8ad6-5095a07c0fc4","createdAt":"2026-12-06T10:32:56.663200839Z"},{"id":"led_33ec3e4f-dcbb-4a8f-83db-316805ad65d8","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_61373d5c-693b-41b3-a022-b7969c40b766","createdAt":"2026-12-06T10:32:56.669495700Z"},{"id":"led_e5105de0-b977-419b-9b7c-96fa36081421","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_b3661617-5470-4c6e-b14e-50a4de68981f","createdAt":"2026-12-06T10:32:56.672613626Z"},{"id":"led_d2cb5e4f-3308-48b7-b511-986226bbdfa7","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_ec05f876-7d95-4cb0-8f59-182a53381831","createdAt":"2026-12-06T10:32:56.674735215Z"},{"id":"led_55ae2429-fccc-49aa-a51e-84487d78db03","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_1a1adcc8-c185-4f1f-ab9f-ac89df931481","createdAt":"2026-12-06T10:32:56.681597348Z"},{"id":"led_6df6211d-f432-4059-b678-6290a4303196","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_1778a0fb-f8a2-466c-88ad-73c764f1d172","createdAt":"2026-12-06T10:32:56.686800518Z"},{"id":"led_ef959b21-5f0e-4e66-8e89-93cae4f7d3a9","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_bf8c9fb8-3899-43bc-bb34-2eaac7deb462","createdAt":"2026-12-06T10:32:56.687067735Z"},{"id":"led_879d2e82-0b01-4e8b-bf58-dfa464b785da","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_a07e2f63-a760-4cdf-ae57-289ded63467c","createdAt":"2026-12-06T10:32:56.691944965Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f233a6db-0032-43ca-86be-95226546ad58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f233a6db-0032-43ca-86be-95226546ad58
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f233a6db-0032-43ca-86be-95226546ad58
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
correlation: qa-f8871a88-49a8-48ca-874e-8221937c01f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8871a88-49a8-48ca-874e-8221937c01f6
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e04f86cb00","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8871a88-49a8-48ca-874e-8221937c01f6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8871a88-49a8-48ca-874e-8221937c01f6"}
```
