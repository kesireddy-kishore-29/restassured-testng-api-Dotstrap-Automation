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
| 1 | `POST /v1/accounts` | 201 | 455 | `qa-0c073ad4-9f71-42b1-aeb4-9c1b437ac695` |
| 2 | `POST /v1/auth/token` | 200 | 67 | `qa-bbd2fc50-30c5-493e-8ca8-9799d89449a0` |
| 3 | `POST /v1/credits/purchases` | 201 | 53 | `qa-e6390bee-418f-4dbd-8206-dd08b0000c83` |
| 4 | `POST /v1/credits/purchases` | 409 | 35 | `qa-909de20a-af18-4bb4-9dcb-86eba891a1e8` |
| 5 | `GET /v1/credits/balance` | 200 | 8 | `qa-8d2bbbe6-fc0d-471c-9f9f-8802e95cd275` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-eb55ee43-c8a5-4bfd-8096-d8e1b1b66ecb` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-2243110b-3faf-4277-80d1-4aafa58c1083` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c073ad4-9f71-42b1-aeb4-9c1b437ac695

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c073ad4-9f71-42b1-aeb4-9c1b437ac695
Content-Type: application/json

--- request body ---
{"handle":"qa-8171ceaca4cc","displayName":"QA 8171ceaca4cc","password":"****","region":"eu"}

--- response: 201 in 455 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c073ad4-9f71-42b1-aeb4-9c1b437ac695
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
Location: /v1/accounts/qa-8171ceaca4cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4bbb2ae-e5e3-42e7-a76d-f3d730107665","handle":"qa-8171ceaca4cc","displayName":"QA 8171ceaca4cc","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.436228730Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bbd2fc50-30c5-493e-8ca8-9799d89449a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbd2fc50-30c5-493e-8ca8-9799d89449a0
Content-Type: application/json

--- request body ---
{"handle":"qa-8171ceaca4cc","password":"****"}

--- response: 200 in 67 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbd2fc50-30c5-493e-8ca8-9799d89449a0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4bbb2ae-e5e3-42e7-a76d-f3d730107665"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e6390bee-418f-4dbd-8206-dd08b0000c83

--- request headers ---
Accept: application/json
Idempotency-Key: qa-02b3a9fe71a34feead2445fef0489603
X-Correlation-Id: qa-e6390bee-418f-4dbd-8206-dd08b0000c83
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6390bee-418f-4dbd-8206-dd08b0000c83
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
Location: /v1/credits/purchases/pur_8d0a2542-4722-49bc-92b3-aaa5703f31ff
Content-Length: 144

{"id":"pur_8d0a2542-4722-49bc-92b3-aaa5703f31ff","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.077423462Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-909de20a-af18-4bb4-9dcb-86eba891a1e8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-02b3a9fe71a34feead2445fef0489603
X-Correlation-Id: qa-909de20a-af18-4bb4-9dcb-86eba891a1e8
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-909de20a-af18-4bb4-9dcb-86eba891a1e8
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-909de20a-af18-4bb4-9dcb-86eba891a1e8"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-8d2bbbe6-fc0d-471c-9f9f-8802e95cd275

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d2bbbe6-fc0d-471c-9f9f-8802e95cd275
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d2bbbe6-fc0d-471c-9f9f-8802e95cd275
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

{"balance":15,"currency":"credits","accountId":"acc_c4bbb2ae-e5e3-42e7-a76d-f3d730107665"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb55ee43-c8a5-4bfd-8096-d8e1b1b66ecb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb55ee43-c8a5-4bfd-8096-d8e1b1b66ecb
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb55ee43-c8a5-4bfd-8096-d8e1b1b66ecb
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
correlation: qa-2243110b-3faf-4277-80d1-4aafa58c1083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2243110b-3faf-4277-80d1-4aafa58c1083
Content-Type: application/json

--- request body ---
{"handle":"qa-8171ceaca4cc","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2243110b-3faf-4277-80d1-4aafa58c1083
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2243110b-3faf-4277-80d1-4aafa58c1083"}
```
