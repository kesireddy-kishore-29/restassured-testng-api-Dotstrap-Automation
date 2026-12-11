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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-4d525898-34ef-47c4-b3b3-22155331b0f6` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-b8feef27-dd61-4a2a-8e61-de1944606eb5` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-6d29787c-31ab-41c9-9440-c77cb9d25207` |
| 4 | `POST /v1/credits/purchases` | 201 | 16 | `qa-cbbca536-0ed8-4bb4-bcbd-78db1aaab3af` |
| 5 | `POST /v1/credits/purchases` | 201 | 10 | `qa-4367e73d-1524-40e2-baac-237e97653ad7` |
| 6 | `POST /v1/conversations` | 201 | 15 | `qa-a359d5ab-791e-4033-9100-75008ac8610e` |
| 7 | `GET /v1/credits/ledger` | 200 | 11 | `qa-df9c1fcc-a22a-46c0-bd2f-1e66d8d9924a` |
| 8 | `GET /v1/credits/balance` | 200 | 10 | `qa-cfb098f1-2147-4970-b1a6-8564f633af8d` |
| 9 | `POST /v1/auth/token` | 200 | 16 | `qa-90602e0d-a14f-4d52-a33f-b7547748d1aa` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-219d2fe6-ccfe-4c08-b243-da3070608cec` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-1e6f3f6a-97cd-42cf-b171-61ee09fe5dbc` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-bfff2678-ddb8-4ee1-bad9-25a2bfe28a6c` |
| 13 | `POST /v1/auth/token` | 401 | 9 | `qa-f637288d-80c0-4536-9b28-ed27e7b71160` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4d525898-34ef-47c4-b3b3-22155331b0f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d525898-34ef-47c4-b3b3-22155331b0f6
Content-Type: application/json

--- request body ---
{"handle":"qa-bbdd08ad2953","displayName":"QA bbdd08ad2953","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d525898-34ef-47c4-b3b3-22155331b0f6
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
Location: /v1/accounts/qa-bbdd08ad2953
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73656d43-343f-4355-8b8f-7779108b806c","handle":"qa-bbdd08ad2953","displayName":"QA bbdd08ad2953","region":"eu","role":"user","createdAt":"2026-12-01T19:31:33.530446292Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b8feef27-dd61-4a2a-8e61-de1944606eb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8feef27-dd61-4a2a-8e61-de1944606eb5
Content-Type: application/json

--- request body ---
{"handle":"qa-fe74286bb8e7","displayName":"QA fe74286bb8e7","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8feef27-dd61-4a2a-8e61-de1944606eb5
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
Location: /v1/accounts/qa-fe74286bb8e7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c465809c-ae68-46df-929f-b2e82126573d","handle":"qa-fe74286bb8e7","displayName":"QA fe74286bb8e7","region":"eu","role":"user","createdAt":"2026-12-01T19:31:33.554806431Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6d29787c-31ab-41c9-9440-c77cb9d25207

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d29787c-31ab-41c9-9440-c77cb9d25207
Content-Type: application/json

--- request body ---
{"handle":"qa-bbdd08ad2953","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d29787c-31ab-41c9-9440-c77cb9d25207
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73656d43-343f-4355-8b8f-7779108b806c"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cbbca536-0ed8-4bb4-bcbd-78db1aaab3af

--- request headers ---
Accept: application/json
Idempotency-Key: qa-68f07370ac9b42c8b7bd8239307b6de1
X-Correlation-Id: qa-cbbca536-0ed8-4bb4-bcbd-78db1aaab3af
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbbca536-0ed8-4bb4-bcbd-78db1aaab3af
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
Location: /v1/credits/purchases/pur_bba98d1c-c3e0-4733-8474-b4a63cb61f5c
Content-Length: 144

{"id":"pur_bba98d1c-c3e0-4733-8474-b4a63cb61f5c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:33.647231472Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4367e73d-1524-40e2-baac-237e97653ad7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4b52f704d27040f59deddf3575a9c521
X-Correlation-Id: qa-4367e73d-1524-40e2-baac-237e97653ad7
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4367e73d-1524-40e2-baac-237e97653ad7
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
Location: /v1/credits/purchases/pur_a80e1cd0-ec73-41f2-b8b2-e55e355537ff
Content-Length: 144

{"id":"pur_a80e1cd0-ec73-41f2-b8b2-e55e355537ff","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-01T19:31:33.677320004Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-a359d5ab-791e-4033-9100-75008ac8610e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a359d5ab-791e-4033-9100-75008ac8610e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fe74286bb8e7","subject":"Paid message","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-a359d5ab-791e-4033-9100-75008ac8610e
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
Location: /v1/conversations/cnv_84101be9-e526-4d8f-ab7a-dbe2def84103
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_84101be9-e526-4d8f-ab7a-dbe2def84103","subject":"Paid message","status":"open","region":"eu","participants":["qa-bbdd08ad2953","qa-fe74286bb8e7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:33.695096981Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-df9c1fcc-a22a-46c0-bd2f-1e66d8d9924a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df9c1fcc-a22a-46c0-bd2f-1e66d8d9924a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-df9c1fcc-a22a-46c0-bd2f-1e66d8d9924a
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

{"items":[{"id":"led_bb159b86-9647-4324-a40e-127a69680e53","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-01T19:31:33.530455575Z"},{"id":"led_297b2023-c261-48e8-95f4-49562aaff767","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_bba98d1c-c3e0-4733-8474-b4a63cb61f5c","createdAt":"2026-12-01T19:31:33.647231472Z"},{"id":"led_8ed834e0-5ba0-4dcc-8685-a076279a388b","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_a80e1cd0-ec73-41f2-b8b2-e55e355537ff","createdAt":"2026-12-01T19:31:33.677320004Z"},{"id":"led_80702785-ef51-4d49-a75d-42ca3a1c23a7","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_84101be9-e526-4d8f-ab7a-dbe2def84103","createdAt":"2026-12-01T19:31:33.695065545Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-cfb098f1-2147-4970-b1a6-8564f633af8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb098f1-2147-4970-b1a6-8564f633af8d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfb098f1-2147-4970-b1a6-8564f633af8d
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

{"balance":64,"currency":"credits","accountId":"acc_73656d43-343f-4355-8b8f-7779108b806c"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-90602e0d-a14f-4d52-a33f-b7547748d1aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90602e0d-a14f-4d52-a33f-b7547748d1aa
Content-Type: application/json

--- request body ---
{"handle":"qa-fe74286bb8e7","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-90602e0d-a14f-4d52-a33f-b7547748d1aa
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c465809c-ae68-46df-929f-b2e82126573d"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-219d2fe6-ccfe-4c08-b243-da3070608cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-219d2fe6-ccfe-4c08-b243-da3070608cec
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-219d2fe6-ccfe-4c08-b243-da3070608cec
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
correlation: qa-1e6f3f6a-97cd-42cf-b171-61ee09fe5dbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e6f3f6a-97cd-42cf-b171-61ee09fe5dbc
Content-Type: application/json

--- request body ---
{"handle":"qa-fe74286bb8e7","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e6f3f6a-97cd-42cf-b171-61ee09fe5dbc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e6f3f6a-97cd-42cf-b171-61ee09fe5dbc"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bfff2678-ddb8-4ee1-bad9-25a2bfe28a6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfff2678-ddb8-4ee1-bad9-25a2bfe28a6c
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bfff2678-ddb8-4ee1-bad9-25a2bfe28a6c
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
correlation: qa-f637288d-80c0-4536-9b28-ed27e7b71160

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f637288d-80c0-4536-9b28-ed27e7b71160
Content-Type: application/json

--- request body ---
{"handle":"qa-bbdd08ad2953","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f637288d-80c0-4536-9b28-ed27e7b71160
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f637288d-80c0-4536-9b28-ed27e7b71160"}
```
