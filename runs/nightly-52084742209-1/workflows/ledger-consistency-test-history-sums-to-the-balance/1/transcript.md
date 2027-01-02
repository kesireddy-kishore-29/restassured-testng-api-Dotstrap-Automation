# Transcript: Grants, purchases and spends sum to the balance

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.LedgerConsistencyTest#historySumsToTheBalance` |
| Features | FEAT-LEDGER-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 406 | `qa-0361850a-1194-4443-8520-3feb88d4ebef` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-3432b4f9-64eb-45fb-bbd9-62a1938504d7` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-1b430b66-be04-4661-9abe-f2b0d029db1e` |
| 4 | `POST /v1/credits/purchases` | 201 | 60 | `qa-25cc25c1-3a75-4f45-a7e1-33d483423a7b` |
| 5 | `POST /v1/credits/purchases` | 201 | 29 | `qa-4107e3d8-a7f8-4fee-9fa0-f497ca901bc3` |
| 6 | `POST /v1/conversations` | 201 | 12 | `qa-a3e11011-b08f-497b-ad7d-d67523a43280` |
| 7 | `GET /v1/credits/ledger` | 200 | 10 | `qa-857617b4-f40f-4dfc-9653-5be9e64d6bb4` |
| 8 | `GET /v1/credits/balance` | 200 | 18 | `qa-3ed765ab-9e8a-4e5c-aea2-5abc993149f0` |
| 9 | `POST /v1/auth/token` | 200 | 9 | `qa-b192462c-3613-44b4-98b8-949f9b553b39` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-bfec5abc-3bf8-456b-bdd9-afb33b06242e` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-a1235633-d45e-48a0-9e85-0da0d855e1c3` |
| 12 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-fbae2242-e561-4993-ad0a-380688809772` |
| 13 | `POST /v1/auth/token` | 401 | 5 | `qa-8f1d174b-9f01-4b6d-9e7f-db890cfeff17` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0361850a-1194-4443-8520-3feb88d4ebef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0361850a-1194-4443-8520-3feb88d4ebef
Content-Type: application/json

--- request body ---
{"handle":"qa-d841c5f5a3d1","displayName":"QA d841c5f5a3d1","password":"****","region":"eu"}

--- response: 201 in 406 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-0361850a-1194-4443-8520-3feb88d4ebef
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
Location: /v1/accounts/qa-d841c5f5a3d1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_86576e16-c7a1-423f-aa7f-276316ecddc6","handle":"qa-d841c5f5a3d1","displayName":"QA d841c5f5a3d1","region":"eu","role":"user","createdAt":"2026-12-27T08:59:06.134756470Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3432b4f9-64eb-45fb-bbd9-62a1938504d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3432b4f9-64eb-45fb-bbd9-62a1938504d7
Content-Type: application/json

--- request body ---
{"handle":"qa-52ab07236d9c","displayName":"QA 52ab07236d9c","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-3432b4f9-64eb-45fb-bbd9-62a1938504d7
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
Location: /v1/accounts/qa-52ab07236d9c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ebc64ca9-fc56-4fd7-9440-554f639335f8","handle":"qa-52ab07236d9c","displayName":"QA 52ab07236d9c","region":"eu","role":"user","createdAt":"2026-12-27T08:59:06.530966457Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1b430b66-be04-4661-9abe-f2b0d029db1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b430b66-be04-4661-9abe-f2b0d029db1e
Content-Type: application/json

--- request body ---
{"handle":"qa-d841c5f5a3d1","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b430b66-be04-4661-9abe-f2b0d029db1e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_86576e16-c7a1-423f-aa7f-276316ecddc6"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-25cc25c1-3a75-4f45-a7e1-33d483423a7b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7446335dbc3c4f349bd11e7a1081e544
X-Correlation-Id: qa-25cc25c1-3a75-4f45-a7e1-33d483423a7b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 60 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-25cc25c1-3a75-4f45-a7e1-33d483423a7b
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
Location: /v1/credits/purchases/pur_b9e7b22f-88db-4918-ba46-0e1d781810db
Content-Length: 144

{"id":"pur_b9e7b22f-88db-4918-ba46-0e1d781810db","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:06.690124449Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4107e3d8-a7f8-4fee-9fa0-f497ca901bc3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4a9d5493800a422588a7577803d9a784
X-Correlation-Id: qa-4107e3d8-a7f8-4fee-9fa0-f497ca901bc3
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 29 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-4107e3d8-a7f8-4fee-9fa0-f497ca901bc3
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
Location: /v1/credits/purchases/pur_f7de2cbf-d327-4d9a-879c-5bdf70f83f8d
Content-Length: 144

{"id":"pur_f7de2cbf-d327-4d9a-879c-5bdf70f83f8d","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-27T08:59:06.765627749Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-a3e11011-b08f-497b-ad7d-d67523a43280

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3e11011-b08f-497b-ad7d-d67523a43280
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-52ab07236d9c","subject":"Paid message","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3e11011-b08f-497b-ad7d-d67523a43280
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/conversations/cnv_2588265a-1073-4be7-892f-2b299bcded97
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_2588265a-1073-4be7-892f-2b299bcded97","subject":"Paid message","status":"open","region":"eu","participants":["qa-d841c5f5a3d1","qa-52ab07236d9c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:06.795070768Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-857617b4-f40f-4dfc-9653-5be9e64d6bb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-857617b4-f40f-4dfc-9653-5be9e64d6bb4
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-857617b4-f40f-4dfc-9653-5be9e64d6bb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 791

{"items":[{"id":"led_aaa7547a-4f5f-4b5b-83a3-0ae8bff6cad7","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-27T08:59:06.134769308Z"},{"id":"led_1dda4824-3126-4fc5-ac91-07960990c102","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_b9e7b22f-88db-4918-ba46-0e1d781810db","createdAt":"2026-12-27T08:59:06.690124449Z"},{"id":"led_22cac0b6-3529-4916-b1c2-221c0fd59a17","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_f7de2cbf-d327-4d9a-879c-5bdf70f83f8d","createdAt":"2026-12-27T08:59:06.765627749Z"},{"id":"led_f9c3df26-7ffa-4f24-b3f4-907bab9bcd90","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_2588265a-1073-4be7-892f-2b299bcded97","createdAt":"2026-12-27T08:59:06.795061104Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-3ed765ab-9e8a-4e5c-aea2-5abc993149f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ed765ab-9e8a-4e5c-aea2-5abc993149f0
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ed765ab-9e8a-4e5c-aea2-5abc993149f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 90

{"balance":64,"currency":"credits","accountId":"acc_86576e16-c7a1-423f-aa7f-276316ecddc6"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-b192462c-3613-44b4-98b8-949f9b553b39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b192462c-3613-44b4-98b8-949f9b553b39
Content-Type: application/json

--- request body ---
{"handle":"qa-52ab07236d9c","password":"****"}

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-b192462c-3613-44b4-98b8-949f9b553b39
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebc64ca9-fc56-4fd7-9440-554f639335f8"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bfec5abc-3bf8-456b-bdd9-afb33b06242e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfec5abc-3bf8-456b-bdd9-afb33b06242e
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bfec5abc-3bf8-456b-bdd9-afb33b06242e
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-a1235633-d45e-48a0-9e85-0da0d855e1c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1235633-d45e-48a0-9e85-0da0d855e1c3
Content-Type: application/json

--- request body ---
{"handle":"qa-52ab07236d9c","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1235633-d45e-48a0-9e85-0da0d855e1c3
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1235633-d45e-48a0-9e85-0da0d855e1c3"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fbae2242-e561-4993-ad0a-380688809772

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbae2242-e561-4993-ad0a-380688809772
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fbae2242-e561-4993-ad0a-380688809772
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-8f1d174b-9f01-4b6d-9e7f-db890cfeff17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f1d174b-9f01-4b6d-9e7f-db890cfeff17
Content-Type: application/json

--- request body ---
{"handle":"qa-d841c5f5a3d1","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f1d174b-9f01-4b6d-9e7f-db890cfeff17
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f1d174b-9f01-4b6d-9e7f-db890cfeff17"}
```
