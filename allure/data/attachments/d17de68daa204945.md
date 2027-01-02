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
| 1 | `POST /v1/accounts` | 201 | 343 | `qa-8ec6a035-aacb-4012-9172-7f1ce8f575df` |
| 5 | `POST /v1/auth/token` | 200 | 45 | `qa-0651bc17-2ddb-428e-87c6-b55b8788c65c` |
| 2 | `POST /v1/auth/token` | 200 | 64 | `qa-5305fb12-4b75-4710-bcfc-eb222b69e3cb` |
| 4 | `POST /v1/auth/token` | 200 | 61 | `qa-50b27fa4-ec7b-4fc9-9770-60f6f3de9c57` |
| 3 | `POST /v1/auth/token` | 200 | 69 | `qa-9949ba17-7cc0-416a-9183-0916c1c4c7cd` |
| 6 | `POST /v1/auth/token` | 200 | 62 | `qa-52d435a3-d9a2-4a6b-8293-549dd51bb1ec` |
| 7 | `POST /v1/auth/token` | 200 | 65 | `qa-ff36c6c9-6244-4087-9757-7b6d8f773b49` |
| 8 | `POST /v1/credits/purchases` | 200 | 86 | `qa-1781415b-331e-4148-b4d5-19d75d0cc383` |
| 9 | `POST /v1/credits/purchases` | 200 | 84 | `qa-7158e375-b721-47ba-9507-ac9bf51bf5eb` |
| 12 | `POST /v1/credits/purchases` | 200 | 68 | `qa-e02493eb-b5ea-4098-b376-417b9fffad7c` |
| 10 | `POST /v1/credits/purchases` | 201 | 87 | `qa-38f13d61-f081-42fa-9fed-874554279475` |
| 11 | `POST /v1/credits/purchases` | 200 | 83 | `qa-b2ea8543-fddd-4e70-a02e-3565a9f766e2` |
| 13 | `POST /v1/credits/purchases` | 200 | 74 | `qa-aaf196ce-229c-47a8-8402-de6a61be4592` |
| 14 | `POST /v1/auth/token` | 200 | 10 | `qa-0d8c1805-303d-480a-af34-22756070cc6a` |
| 15 | `GET /v1/credits/balance` | 200 | 21 | `qa-37b47ac2-e32f-4666-b7a3-bcc5fbefedcd` |
| 16 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-01ff8770-9517-4635-81f3-c9431b1444de` |
| 17 | `POST /v1/auth/token` | 401 | 11 | `qa-34dc68d4-256b-41ee-b4b4-7aca0fae7f42` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8ec6a035-aacb-4012-9172-7f1ce8f575df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ec6a035-aacb-4012-9172-7f1ce8f575df
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","displayName":"QA e3f5c52d2223","password":"****","region":"eu"}

--- response: 201 in 343 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ec6a035-aacb-4012-9172-7f1ce8f575df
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
Location: /v1/accounts/qa-e3f5c52d2223
X-Served-Region: eu
Content-Length: 181

{"id":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28","handle":"qa-e3f5c52d2223","displayName":"QA e3f5c52d2223","region":"eu","role":"user","createdAt":"2027-01-02T09:19:46.290146584Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0651bc17-2ddb-428e-87c6-b55b8788c65c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0651bc17-2ddb-428e-87c6-b55b8788c65c
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-0651bc17-2ddb-428e-87c6-b55b8788c65c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5305fb12-4b75-4710-bcfc-eb222b69e3cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5305fb12-4b75-4710-bcfc-eb222b69e3cb
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","password":"****"}

--- response: 200 in 64 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-5305fb12-4b75-4710-bcfc-eb222b69e3cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-50b27fa4-ec7b-4fc9-9770-60f6f3de9c57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50b27fa4-ec7b-4fc9-9770-60f6f3de9c57
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","password":"****"}

--- response: 200 in 61 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-50b27fa4-ec7b-4fc9-9770-60f6f3de9c57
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9949ba17-7cc0-416a-9183-0916c1c4c7cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9949ba17-7cc0-416a-9183-0916c1c4c7cd
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","password":"****"}

--- response: 200 in 69 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-9949ba17-7cc0-416a-9183-0916c1c4c7cd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-52d435a3-d9a2-4a6b-8293-549dd51bb1ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52d435a3-d9a2-4a6b-8293-549dd51bb1ec
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","password":"****"}

--- response: 200 in 62 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-52d435a3-d9a2-4a6b-8293-549dd51bb1ec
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-ff36c6c9-6244-4087-9757-7b6d8f773b49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff36c6c9-6244-4087-9757-7b6d8f773b49
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","password":"****"}

--- response: 200 in 65 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff36c6c9-6244-4087-9757-7b6d8f773b49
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1781415b-331e-4148-b4d5-19d75d0cc383

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b7a4a6a79c3474b93072f2e31b97933
X-Correlation-Id: qa-1781415b-331e-4148-b4d5-19d75d0cc383
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 86 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-1781415b-331e-4148-b4d5-19d75d0cc383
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
Location: /v1/credits/purchases/pur_33b50053-9344-43f7-ba34-015b882ef2ac
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_33b50053-9344-43f7-ba34-015b882ef2ac","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:46.824753031Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7158e375-b721-47ba-9507-ac9bf51bf5eb

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b7a4a6a79c3474b93072f2e31b97933
X-Correlation-Id: qa-7158e375-b721-47ba-9507-ac9bf51bf5eb
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 84 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-7158e375-b721-47ba-9507-ac9bf51bf5eb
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
Location: /v1/credits/purchases/pur_33b50053-9344-43f7-ba34-015b882ef2ac
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_33b50053-9344-43f7-ba34-015b882ef2ac","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:46.824753031Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e02493eb-b5ea-4098-b376-417b9fffad7c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b7a4a6a79c3474b93072f2e31b97933
X-Correlation-Id: qa-e02493eb-b5ea-4098-b376-417b9fffad7c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 68 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-e02493eb-b5ea-4098-b376-417b9fffad7c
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
Location: /v1/credits/purchases/pur_33b50053-9344-43f7-ba34-015b882ef2ac
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_33b50053-9344-43f7-ba34-015b882ef2ac","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:46.824753031Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-38f13d61-f081-42fa-9fed-874554279475

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b7a4a6a79c3474b93072f2e31b97933
X-Correlation-Id: qa-38f13d61-f081-42fa-9fed-874554279475
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 87 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-38f13d61-f081-42fa-9fed-874554279475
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
Location: /v1/credits/purchases/pur_33b50053-9344-43f7-ba34-015b882ef2ac
Content-Length: 144

{"id":"pur_33b50053-9344-43f7-ba34-015b882ef2ac","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:46.824753031Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b2ea8543-fddd-4e70-a02e-3565a9f766e2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b7a4a6a79c3474b93072f2e31b97933
X-Correlation-Id: qa-b2ea8543-fddd-4e70-a02e-3565a9f766e2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 83 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2ea8543-fddd-4e70-a02e-3565a9f766e2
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
Location: /v1/credits/purchases/pur_33b50053-9344-43f7-ba34-015b882ef2ac
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_33b50053-9344-43f7-ba34-015b882ef2ac","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:46.824753031Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-aaf196ce-229c-47a8-8402-de6a61be4592

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b7a4a6a79c3474b93072f2e31b97933
X-Correlation-Id: qa-aaf196ce-229c-47a8-8402-de6a61be4592
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 74 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaf196ce-229c-47a8-8402-de6a61be4592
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
Location: /v1/credits/purchases/pur_33b50053-9344-43f7-ba34-015b882ef2ac
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_33b50053-9344-43f7-ba34-015b882ef2ac","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:46.824753031Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-0d8c1805-303d-480a-af34-22756070cc6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d8c1805-303d-480a-af34-22756070cc6a
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d8c1805-303d-480a-af34-22756070cc6a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-37b47ac2-e32f-4666-b7a3-bcc5fbefedcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37b47ac2-e32f-4666-b7a3-bcc5fbefedcd
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-37b47ac2-e32f-4666-b7a3-bcc5fbefedcd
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

{"balance":15,"currency":"credits","accountId":"acc_687c6ec3-dad2-4f6f-b4cd-f3827d43af28"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01ff8770-9517-4635-81f3-c9431b1444de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01ff8770-9517-4635-81f3-c9431b1444de
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01ff8770-9517-4635-81f3-c9431b1444de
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
correlation: qa-34dc68d4-256b-41ee-b4b4-7aca0fae7f42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34dc68d4-256b-41ee-b4b4-7aca0fae7f42
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f5c52d2223","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34dc68d4-256b-41ee-b4b4-7aca0fae7f42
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34dc68d4-256b-41ee-b4b4-7aca0fae7f42"}
```
