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
| 1 | `POST /v1/accounts` | 201 | 277 | `qa-e0f1ebba-470f-4ee9-8bd5-6fe7f5ce1d13` |
| 2 | `POST /v1/auth/token` | 200 | 47 | `qa-fa6cb41a-59a1-471b-9d25-0d6f0178112f` |
| 3 | `POST /v1/credits/purchases` | 201 | 45 | `qa-adfc0aeb-7083-4dc3-8871-ab58b834f087` |
| 4 | `POST /v1/credits/purchases` | 409 | 18 | `qa-896d9470-1170-42e5-88f5-38700439b444` |
| 5 | `GET /v1/credits/balance` | 200 | 5 | `qa-47246c6b-eb5d-4c4f-9144-66093154e950` |
| 6 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-8f00bb6e-c2fd-463a-8505-a4c5bf949ee1` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-981bcad0-7017-46aa-b1c1-fafbdb6969ae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0f1ebba-470f-4ee9-8bd5-6fe7f5ce1d13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0f1ebba-470f-4ee9-8bd5-6fe7f5ce1d13
Content-Type: application/json

--- request body ---
{"handle":"qa-3373c293ffdf","displayName":"QA 3373c293ffdf","password":"****","region":"eu"}

--- response: 201 in 277 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0f1ebba-470f-4ee9-8bd5-6fe7f5ce1d13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-3373c293ffdf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0dc8cc54-acca-4720-80d4-e7bc0e940001","handle":"qa-3373c293ffdf","displayName":"QA 3373c293ffdf","region":"eu","role":"user","createdAt":"2026-12-01T19:31:27.443207842Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fa6cb41a-59a1-471b-9d25-0d6f0178112f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa6cb41a-59a1-471b-9d25-0d6f0178112f
Content-Type: application/json

--- request body ---
{"handle":"qa-3373c293ffdf","password":"****"}

--- response: 200 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa6cb41a-59a1-471b-9d25-0d6f0178112f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0dc8cc54-acca-4720-80d4-e7bc0e940001"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-adfc0aeb-7083-4dc3-8871-ab58b834f087

--- request headers ---
Accept: application/json
Idempotency-Key: qa-383fce781d3d40cbb1ca0f6274a566bb
X-Correlation-Id: qa-adfc0aeb-7083-4dc3-8871-ab58b834f087
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 45 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-adfc0aeb-7083-4dc3-8871-ab58b834f087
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
Location: /v1/credits/purchases/pur_27f68460-f882-412c-83c2-ae3a357c8639
Content-Length: 144

{"id":"pur_27f68460-f882-412c-83c2-ae3a357c8639","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.794981837Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-896d9470-1170-42e5-88f5-38700439b444

--- request headers ---
Accept: application/json
Idempotency-Key: qa-383fce781d3d40cbb1ca0f6274a566bb
X-Correlation-Id: qa-896d9470-1170-42e5-88f5-38700439b444
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-896d9470-1170-42e5-88f5-38700439b444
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-896d9470-1170-42e5-88f5-38700439b444"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-47246c6b-eb5d-4c4f-9144-66093154e950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47246c6b-eb5d-4c4f-9144-66093154e950
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-47246c6b-eb5d-4c4f-9144-66093154e950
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

{"balance":15,"currency":"credits","accountId":"acc_0dc8cc54-acca-4720-80d4-e7bc0e940001"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8f00bb6e-c2fd-463a-8505-a4c5bf949ee1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f00bb6e-c2fd-463a-8505-a4c5bf949ee1
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8f00bb6e-c2fd-463a-8505-a4c5bf949ee1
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
correlation: qa-981bcad0-7017-46aa-b1c1-fafbdb6969ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-981bcad0-7017-46aa-b1c1-fafbdb6969ae
Content-Type: application/json

--- request body ---
{"handle":"qa-3373c293ffdf","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-981bcad0-7017-46aa-b1c1-fafbdb6969ae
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-981bcad0-7017-46aa-b1c1-fafbdb6969ae"}
```
