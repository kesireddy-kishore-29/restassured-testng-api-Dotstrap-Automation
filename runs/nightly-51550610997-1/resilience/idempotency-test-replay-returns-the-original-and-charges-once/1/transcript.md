# Transcript: Same key + same body replays the original purchase

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#replayReturnsTheOriginalAndChargesOnce` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-a87faa8b-0407-4322-970f-6d0356fed77a` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-4594ac38-ef99-42b0-b51c-60dce3159d4d` |
| 3 | `POST /v1/credits/purchases` | 201 | 9 | `qa-9dd877aa-155b-497f-820a-0b8b406edd14` |
| 4 | `POST /v1/credits/purchases` | 200 | 6 | `qa-ba49bc55-43d3-46be-89f4-8870f4ff70ec` |
| 5 | `GET /v1/credits/balance` | 200 | 5 | `qa-ca0e4cd1-3410-44e9-9488-9bb73d5fddd2` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-0759c62d-ed38-4845-8fff-329788d7348b` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-34645d8c-56a0-474d-bd14-8040aed19a2d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a87faa8b-0407-4322-970f-6d0356fed77a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a87faa8b-0407-4322-970f-6d0356fed77a
Content-Type: application/json

--- request body ---
{"handle":"qa-bdcf9ca7dcd8","displayName":"QA bdcf9ca7dcd8","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a87faa8b-0407-4322-970f-6d0356fed77a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-bdcf9ca7dcd8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a2b30a8-4bb4-4a09-bc4d-4b3b61725c91","handle":"qa-bdcf9ca7dcd8","displayName":"QA bdcf9ca7dcd8","region":"eu","role":"user","createdAt":"2026-12-24T08:59:10.735428011Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4594ac38-ef99-42b0-b51c-60dce3159d4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4594ac38-ef99-42b0-b51c-60dce3159d4d
Content-Type: application/json

--- request body ---
{"handle":"qa-bdcf9ca7dcd8","password":"****"}

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-4594ac38-ef99-42b0-b51c-60dce3159d4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a2b30a8-4bb4-4a09-bc4d-4b3b61725c91"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9dd877aa-155b-497f-820a-0b8b406edd14

--- request headers ---
Accept: application/json
Idempotency-Key: qa-13f33ac53a0c4922a943374a6a0f7a64
X-Correlation-Id: qa-9dd877aa-155b-497f-820a-0b8b406edd14
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-9dd877aa-155b-497f-820a-0b8b406edd14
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
Location: /v1/credits/purchases/pur_09282917-62a8-4bf7-93ea-d52172983417
Content-Length: 144

{"id":"pur_09282917-62a8-4bf7-93ea-d52172983417","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.763367256Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ba49bc55-43d3-46be-89f4-8870f4ff70ec

--- request headers ---
Accept: application/json
Idempotency-Key: qa-13f33ac53a0c4922a943374a6a0f7a64
X-Correlation-Id: qa-ba49bc55-43d3-46be-89f4-8870f4ff70ec
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba49bc55-43d3-46be-89f4-8870f4ff70ec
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
Location: /v1/credits/purchases/pur_09282917-62a8-4bf7-93ea-d52172983417
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_09282917-62a8-4bf7-93ea-d52172983417","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.763367256Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-ca0e4cd1-3410-44e9-9488-9bb73d5fddd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca0e4cd1-3410-44e9-9488-9bb73d5fddd2
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca0e4cd1-3410-44e9-9488-9bb73d5fddd2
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

{"balance":15,"currency":"credits","accountId":"acc_5a2b30a8-4bb4-4a09-bc4d-4b3b61725c91"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0759c62d-ed38-4845-8fff-329788d7348b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0759c62d-ed38-4845-8fff-329788d7348b
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0759c62d-ed38-4845-8fff-329788d7348b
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
correlation: qa-34645d8c-56a0-474d-bd14-8040aed19a2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34645d8c-56a0-474d-bd14-8040aed19a2d
Content-Type: application/json

--- request body ---
{"handle":"qa-bdcf9ca7dcd8","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34645d8c-56a0-474d-bd14-8040aed19a2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34645d8c-56a0-474d-bd14-8040aed19a2d"}
```
