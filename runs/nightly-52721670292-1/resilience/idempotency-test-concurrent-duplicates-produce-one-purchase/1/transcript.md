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
| 1 | `POST /v1/accounts` | 201 | 370 | `qa-c700a43d-0216-4a52-80d6-f494cd3030ac` |
| 2 | `POST /v1/auth/token` | 200 | 66 | `qa-0ab5fccc-6f9c-467d-b8c0-23d08fa2cfa3` |
| 4 | `POST /v1/auth/token` | 200 | 66 | `qa-9e2e9e6f-fe28-47df-b43f-50ba6296a862` |
| 6 | `POST /v1/auth/token` | 200 | 68 | `qa-44edc91e-1337-4c44-b0c1-83d253edcc59` |
| 7 | `POST /v1/auth/token` | 200 | 64 | `qa-ebb04668-b10b-4a43-9168-ed26c9aa81dc` |
| 3 | `POST /v1/auth/token` | 200 | 77 | `qa-006c0722-695d-4875-a547-9e42ad3d34e9` |
| 5 | `POST /v1/auth/token` | 200 | 74 | `qa-ecc1e6cd-9a2a-49ff-af34-885f19502e8d` |
| 11 | `POST /v1/credits/purchases` | 200 | 48 | `qa-87877425-2d42-4ef0-a2f7-0c91ccff3882` |
| 8 | `POST /v1/credits/purchases` | 200 | 57 | `qa-80ba8a57-5d74-4a37-a4c1-9c3d15746bc6` |
| 13 | `POST /v1/credits/purchases` | 200 | 50 | `qa-c52bdd08-4f5b-45c4-877a-4f3de305440a` |
| 10 | `POST /v1/credits/purchases` | 201 | 57 | `qa-a282ed6f-4995-4d10-af12-a1aa45f5a9aa` |
| 9 | `POST /v1/credits/purchases` | 200 | 63 | `qa-a3115e1f-699a-4f49-9dcf-27aac74090dd` |
| 12 | `POST /v1/credits/purchases` | 200 | 67 | `qa-fd03c14a-5760-41a6-ba7f-4796837b8fc7` |
| 14 | `POST /v1/auth/token` | 200 | 13 | `qa-37ea60d3-a6bc-453a-8dfc-a14fdc4d189a` |
| 15 | `GET /v1/credits/balance` | 200 | 14 | `qa-a839bf7b-426f-48fa-aea0-3b0135cd38f1` |
| 16 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-a01d1847-f269-4a91-832e-dfc7cac5289e` |
| 17 | `POST /v1/auth/token` | 401 | 7 | `qa-87f633c4-29e1-4750-a289-271440f505da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c700a43d-0216-4a52-80d6-f494cd3030ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c700a43d-0216-4a52-80d6-f494cd3030ac
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","displayName":"QA 39a07fbc3ad6","password":"****","region":"eu"}

--- response: 201 in 370 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c700a43d-0216-4a52-80d6-f494cd3030ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-39a07fbc3ad6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba","handle":"qa-39a07fbc3ad6","displayName":"QA 39a07fbc3ad6","region":"eu","role":"user","createdAt":"2026-12-30T09:31:20.727589870Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0ab5fccc-6f9c-467d-b8c0-23d08fa2cfa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ab5fccc-6f9c-467d-b8c0-23d08fa2cfa3
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","password":"****"}

--- response: 200 in 66 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ab5fccc-6f9c-467d-b8c0-23d08fa2cfa3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9e2e9e6f-fe28-47df-b43f-50ba6296a862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e2e9e6f-fe28-47df-b43f-50ba6296a862
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","password":"****"}

--- response: 200 in 66 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e2e9e6f-fe28-47df-b43f-50ba6296a862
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-44edc91e-1337-4c44-b0c1-83d253edcc59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44edc91e-1337-4c44-b0c1-83d253edcc59
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","password":"****"}

--- response: 200 in 68 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-44edc91e-1337-4c44-b0c1-83d253edcc59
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-ebb04668-b10b-4a43-9168-ed26c9aa81dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebb04668-b10b-4a43-9168-ed26c9aa81dc
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","password":"****"}

--- response: 200 in 64 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebb04668-b10b-4a43-9168-ed26c9aa81dc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-006c0722-695d-4875-a547-9e42ad3d34e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-006c0722-695d-4875-a547-9e42ad3d34e9
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","password":"****"}

--- response: 200 in 77 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-006c0722-695d-4875-a547-9e42ad3d34e9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-ecc1e6cd-9a2a-49ff-af34-885f19502e8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecc1e6cd-9a2a-49ff-af34-885f19502e8d
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","password":"****"}

--- response: 200 in 74 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecc1e6cd-9a2a-49ff-af34-885f19502e8d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-87877425-2d42-4ef0-a2f7-0c91ccff3882

--- request headers ---
Accept: application/json
Idempotency-Key: qa-47b79ab7a7794cc9a216523b31dc4aae
X-Correlation-Id: qa-87877425-2d42-4ef0-a2f7-0c91ccff3882
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 48 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-87877425-2d42-4ef0-a2f7-0c91ccff3882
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
Location: /v1/credits/purchases/pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.332112082Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-80ba8a57-5d74-4a37-a4c1-9c3d15746bc6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-47b79ab7a7794cc9a216523b31dc4aae
X-Correlation-Id: qa-80ba8a57-5d74-4a37-a4c1-9c3d15746bc6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 57 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-80ba8a57-5d74-4a37-a4c1-9c3d15746bc6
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
Location: /v1/credits/purchases/pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.332112082Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c52bdd08-4f5b-45c4-877a-4f3de305440a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-47b79ab7a7794cc9a216523b31dc4aae
X-Correlation-Id: qa-c52bdd08-4f5b-45c4-877a-4f3de305440a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 50 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c52bdd08-4f5b-45c4-877a-4f3de305440a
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
Location: /v1/credits/purchases/pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.332112082Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a282ed6f-4995-4d10-af12-a1aa45f5a9aa

--- request headers ---
Accept: application/json
Idempotency-Key: qa-47b79ab7a7794cc9a216523b31dc4aae
X-Correlation-Id: qa-a282ed6f-4995-4d10-af12-a1aa45f5a9aa
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 57 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a282ed6f-4995-4d10-af12-a1aa45f5a9aa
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
Location: /v1/credits/purchases/pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0
Content-Length: 144

{"id":"pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.332112082Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a3115e1f-699a-4f49-9dcf-27aac74090dd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-47b79ab7a7794cc9a216523b31dc4aae
X-Correlation-Id: qa-a3115e1f-699a-4f49-9dcf-27aac74090dd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 63 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3115e1f-699a-4f49-9dcf-27aac74090dd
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
Location: /v1/credits/purchases/pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.332112082Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fd03c14a-5760-41a6-ba7f-4796837b8fc7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-47b79ab7a7794cc9a216523b31dc4aae
X-Correlation-Id: qa-fd03c14a-5760-41a6-ba7f-4796837b8fc7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 67 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd03c14a-5760-41a6-ba7f-4796837b8fc7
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
Location: /v1/credits/purchases/pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b6d2f91d-7866-4e0b-867f-5b48a0a9dec0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.332112082Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-37ea60d3-a6bc-453a-8dfc-a14fdc4d189a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37ea60d3-a6bc-453a-8dfc-a14fdc4d189a
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-37ea60d3-a6bc-453a-8dfc-a14fdc4d189a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-a839bf7b-426f-48fa-aea0-3b0135cd38f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a839bf7b-426f-48fa-aea0-3b0135cd38f1
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a839bf7b-426f-48fa-aea0-3b0135cd38f1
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

{"balance":15,"currency":"credits","accountId":"acc_ed25eadc-b8f1-4eaa-95b6-2ee8b02e73ba"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a01d1847-f269-4a91-832e-dfc7cac5289e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a01d1847-f269-4a91-832e-dfc7cac5289e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a01d1847-f269-4a91-832e-dfc7cac5289e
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
correlation: qa-87f633c4-29e1-4750-a289-271440f505da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87f633c4-29e1-4750-a289-271440f505da
Content-Type: application/json

--- request body ---
{"handle":"qa-39a07fbc3ad6","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87f633c4-29e1-4750-a289-271440f505da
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87f633c4-29e1-4750-a289-271440f505da"}
```
