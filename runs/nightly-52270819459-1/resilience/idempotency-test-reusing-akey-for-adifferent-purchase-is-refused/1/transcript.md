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
| 1 | `POST /v1/accounts` | 201 | 6 | `qa-f74a85b1-08c3-4671-a884-ba7b6af5e061` |
| 2 | `POST /v1/auth/token` | 200 | 6 | `qa-3a98fef3-fe3e-40f9-b10d-7f59ac0a4405` |
| 3 | `POST /v1/credits/purchases` | 201 | 4 | `qa-c80be9c2-4b5d-4e40-9cc5-324dde694dd6` |
| 4 | `POST /v1/credits/purchases` | 409 | 6 | `qa-2361a6b4-f0a4-46ae-9abf-77e5ce2e7b01` |
| 5 | `GET /v1/credits/balance` | 200 | 7 | `qa-1192c7fd-cf3b-44ca-a78f-1a2cba08bea3` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ffe22f41-8f88-4336-b02e-e8273e10ad1b` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-7c3aa46f-661d-4588-9018-edcb2327534c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f74a85b1-08c3-4671-a884-ba7b6af5e061

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f74a85b1-08c3-4671-a884-ba7b6af5e061
Content-Type: application/json

--- request body ---
{"handle":"qa-7f64de63fd3d","displayName":"QA 7f64de63fd3d","password":"****","region":"eu"}

--- response: 201 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-f74a85b1-08c3-4671-a884-ba7b6af5e061
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-7f64de63fd3d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df6fa981-1536-4508-8931-9b0563f33057","handle":"qa-7f64de63fd3d","displayName":"QA 7f64de63fd3d","region":"eu","role":"user","createdAt":"2026-12-28T09:57:29.938082548Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3a98fef3-fe3e-40f9-b10d-7f59ac0a4405

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a98fef3-fe3e-40f9-b10d-7f59ac0a4405
Content-Type: application/json

--- request body ---
{"handle":"qa-7f64de63fd3d","password":"****"}

--- response: 200 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a98fef3-fe3e-40f9-b10d-7f59ac0a4405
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df6fa981-1536-4508-8931-9b0563f33057"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c80be9c2-4b5d-4e40-9cc5-324dde694dd6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1eef9fa2fdea4180bacfb3f11bfc2b9b
X-Correlation-Id: qa-c80be9c2-4b5d-4e40-9cc5-324dde694dd6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-c80be9c2-4b5d-4e40-9cc5-324dde694dd6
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
Location: /v1/credits/purchases/pur_7e4c631e-fe09-40ab-8d84-e41c19249562
Content-Length: 144

{"id":"pur_7e4c631e-fe09-40ab-8d84-e41c19249562","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.959046579Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2361a6b4-f0a4-46ae-9abf-77e5ce2e7b01

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1eef9fa2fdea4180bacfb3f11bfc2b9b
X-Correlation-Id: qa-2361a6b4-f0a4-46ae-9abf-77e5ce2e7b01
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2361a6b4-f0a4-46ae-9abf-77e5ce2e7b01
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-2361a6b4-f0a4-46ae-9abf-77e5ce2e7b01"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-1192c7fd-cf3b-44ca-a78f-1a2cba08bea3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1192c7fd-cf3b-44ca-a78f-1a2cba08bea3
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-1192c7fd-cf3b-44ca-a78f-1a2cba08bea3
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

{"balance":15,"currency":"credits","accountId":"acc_df6fa981-1536-4508-8931-9b0563f33057"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ffe22f41-8f88-4336-b02e-e8273e10ad1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffe22f41-8f88-4336-b02e-e8273e10ad1b
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ffe22f41-8f88-4336-b02e-e8273e10ad1b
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
correlation: qa-7c3aa46f-661d-4588-9018-edcb2327534c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c3aa46f-661d-4588-9018-edcb2327534c
Content-Type: application/json

--- request body ---
{"handle":"qa-7f64de63fd3d","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c3aa46f-661d-4588-9018-edcb2327534c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c3aa46f-661d-4588-9018-edcb2327534c"}
```
