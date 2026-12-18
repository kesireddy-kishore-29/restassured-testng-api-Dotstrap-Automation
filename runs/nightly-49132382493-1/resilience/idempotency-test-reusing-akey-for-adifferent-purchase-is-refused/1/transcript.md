# Transcript: Same key + different body is a 409 and charges nothing

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#reusingAKeyForADifferentPurchaseIsRefused` |
| Features | FEAT-IDEMP-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 348 | `qa-d89f3c6c-0654-40a2-aac4-2b60b436e4a2` |
| 2 | `POST /v1/auth/token` | 200 | 74 | `qa-6c95fae7-5747-4800-8574-5ada1118fc80` |
| 3 | `POST /v1/credits/purchases` | 201 | 50 | `qa-2a945f6b-7253-4b11-a2fc-7e1ed776241a` |
| 4 | `POST /v1/credits/purchases` | 409 | 17 | `qa-d2e42742-fcbc-4ef4-874e-19e8728ff4a8` |
| 5 | `GET /v1/credits/balance` | 200 | 9 | `qa-c2328393-5c30-4cf8-8bcd-7ba122af6f37` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f4cafa12-5018-4695-bd74-16683d521001` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-c4b11bcb-b119-4cd9-81f6-a56d7ce83546` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d89f3c6c-0654-40a2-aac4-2b60b436e4a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d89f3c6c-0654-40a2-aac4-2b60b436e4a2
Content-Type: application/json

--- request body ---
{"handle":"qa-9f42a6f4d514","displayName":"QA 9f42a6f4d514","password":"****","region":"eu"}

--- response: 201 in 348 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-d89f3c6c-0654-40a2-aac4-2b60b436e4a2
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
Location: /v1/accounts/qa-9f42a6f4d514
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb01e823-ddaa-442d-838a-f739e41618f0","handle":"qa-9f42a6f4d514","displayName":"QA 9f42a6f4d514","region":"eu","role":"user","createdAt":"2026-12-13T16:11:28.111010264Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6c95fae7-5747-4800-8574-5ada1118fc80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c95fae7-5747-4800-8574-5ada1118fc80
Content-Type: application/json

--- request body ---
{"handle":"qa-9f42a6f4d514","password":"****"}

--- response: 200 in 74 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c95fae7-5747-4800-8574-5ada1118fc80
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb01e823-ddaa-442d-838a-f739e41618f0"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2a945f6b-7253-4b11-a2fc-7e1ed776241a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c0f36cf23ef34b139088b2e0e9e0ea94
X-Correlation-Id: qa-2a945f6b-7253-4b11-a2fc-7e1ed776241a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 50 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a945f6b-7253-4b11-a2fc-7e1ed776241a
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
Location: /v1/credits/purchases/pur_e126be87-ec64-4d3c-951f-c40958c5f574
Content-Length: 144

{"id":"pur_e126be87-ec64-4d3c-951f-c40958c5f574","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.501988529Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d2e42742-fcbc-4ef4-874e-19e8728ff4a8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c0f36cf23ef34b139088b2e0e9e0ea94
X-Correlation-Id: qa-d2e42742-fcbc-4ef4-874e-19e8728ff4a8
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2e42742-fcbc-4ef4-874e-19e8728ff4a8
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
Content-Length: 334

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-d2e42742-fcbc-4ef4-874e-19e8728ff4a8"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-c2328393-5c30-4cf8-8bcd-7ba122af6f37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2328393-5c30-4cf8-8bcd-7ba122af6f37
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2328393-5c30-4cf8-8bcd-7ba122af6f37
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
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_eb01e823-ddaa-442d-838a-f739e41618f0"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4cafa12-5018-4695-bd74-16683d521001

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4cafa12-5018-4695-bd74-16683d521001
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4cafa12-5018-4695-bd74-16683d521001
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
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-c4b11bcb-b119-4cd9-81f6-a56d7ce83546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4b11bcb-b119-4cd9-81f6-a56d7ce83546
Content-Type: application/json

--- request body ---
{"handle":"qa-9f42a6f4d514","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4b11bcb-b119-4cd9-81f6-a56d7ce83546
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c4b11bcb-b119-4cd9-81f6-a56d7ce83546"}
```
