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
| 1 | `POST /v1/accounts` | 201 | 450 | `qa-003056fb-8ae5-4177-9700-a1b2c20b1e01` |
| 2 | `POST /v1/auth/token` | 200 | 77 | `qa-7c6db27f-f659-429d-90dc-229a30438ed2` |
| 3 | `POST /v1/credits/purchases` | 201 | 58 | `qa-fc290a8e-c86a-4753-9dab-55f9f80f4e78` |
| 4 | `POST /v1/credits/purchases` | 409 | 46 | `qa-8f4da72d-12d2-438b-b0be-305e5999c62f` |
| 5 | `GET /v1/credits/balance` | 200 | 8 | `qa-664862fb-5b44-4f62-a73e-e0d29941ce3a` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-b85ec1c3-bf49-4e06-9e3e-a8faf51d06ea` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-89fbe419-15e5-4f8d-b71f-00e38052b816` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-003056fb-8ae5-4177-9700-a1b2c20b1e01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-003056fb-8ae5-4177-9700-a1b2c20b1e01
Content-Type: application/json

--- request body ---
{"handle":"qa-5ddf7b44f2f5","displayName":"QA 5ddf7b44f2f5","password":"****","region":"eu"}

--- response: 201 in 450 ms ---
Date: Fri, 11 Dec 2026 18:22:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-003056fb-8ae5-4177-9700-a1b2c20b1e01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-5ddf7b44f2f5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_268e56a1-625b-4ddf-8775-6b4c32cc8d5d","handle":"qa-5ddf7b44f2f5","displayName":"QA 5ddf7b44f2f5","region":"eu","role":"user","createdAt":"2026-12-11T18:22:14.822513140Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7c6db27f-f659-429d-90dc-229a30438ed2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c6db27f-f659-429d-90dc-229a30438ed2
Content-Type: application/json

--- request body ---
{"handle":"qa-5ddf7b44f2f5","password":"****"}

--- response: 200 in 77 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c6db27f-f659-429d-90dc-229a30438ed2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_268e56a1-625b-4ddf-8775-6b4c32cc8d5d"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fc290a8e-c86a-4753-9dab-55f9f80f4e78

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4551fa2d7ee74a3b900be9fe6bd1ed88
X-Correlation-Id: qa-fc290a8e-c86a-4753-9dab-55f9f80f4e78
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 58 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc290a8e-c86a-4753-9dab-55f9f80f4e78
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
Location: /v1/credits/purchases/pur_26dc6883-6696-4289-a075-177e7d684691
Content-Length: 144

{"id":"pur_26dc6883-6696-4289-a075-177e7d684691","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.436847130Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8f4da72d-12d2-438b-b0be-305e5999c62f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4551fa2d7ee74a3b900be9fe6bd1ed88
X-Correlation-Id: qa-8f4da72d-12d2-438b-b0be-305e5999c62f
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f4da72d-12d2-438b-b0be-305e5999c62f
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-8f4da72d-12d2-438b-b0be-305e5999c62f"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-664862fb-5b44-4f62-a73e-e0d29941ce3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-664862fb-5b44-4f62-a73e-e0d29941ce3a
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-664862fb-5b44-4f62-a73e-e0d29941ce3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_268e56a1-625b-4ddf-8775-6b4c32cc8d5d"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b85ec1c3-bf49-4e06-9e3e-a8faf51d06ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b85ec1c3-bf49-4e06-9e3e-a8faf51d06ea
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b85ec1c3-bf49-4e06-9e3e-a8faf51d06ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 9
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-89fbe419-15e5-4f8d-b71f-00e38052b816

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89fbe419-15e5-4f8d-b71f-00e38052b816
Content-Type: application/json

--- request body ---
{"handle":"qa-5ddf7b44f2f5","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89fbe419-15e5-4f8d-b71f-00e38052b816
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89fbe419-15e5-4f8d-b71f-00e38052b816"}
```
