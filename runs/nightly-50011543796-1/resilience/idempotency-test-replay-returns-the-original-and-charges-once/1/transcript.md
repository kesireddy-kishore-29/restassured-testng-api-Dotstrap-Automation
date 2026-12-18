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
| 1 | `POST /v1/accounts` | 201 | 507 | `qa-7ff77677-49ae-44da-b466-eebeb650ed44` |
| 2 | `POST /v1/auth/token` | 200 | 73 | `qa-e5888050-7b2f-4e28-aa2c-c2f4be7476aa` |
| 3 | `POST /v1/credits/purchases` | 201 | 70 | `qa-3b3f18e0-4385-4b94-9a1b-ec07fa0edcda` |
| 4 | `POST /v1/credits/purchases` | 200 | 26 | `qa-9f121486-c43f-481f-808b-00132e210710` |
| 5 | `GET /v1/credits/balance` | 200 | 35 | `qa-f7712d78-ac3b-4480-81d4-b5f64af0db03` |
| 6 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-e93da9a0-d4ff-41ac-a5dd-9af78c4511dc` |
| 7 | `POST /v1/auth/token` | 401 | 14 | `qa-840545cb-14df-411b-8863-b70bcb6c057c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7ff77677-49ae-44da-b466-eebeb650ed44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ff77677-49ae-44da-b466-eebeb650ed44
Content-Type: application/json

--- request body ---
{"handle":"qa-8220514a9f56","displayName":"QA 8220514a9f56","password":"****","region":"eu"}

--- response: 201 in 507 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ff77677-49ae-44da-b466-eebeb650ed44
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
Location: /v1/accounts/qa-8220514a9f56
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1a051722-37dc-4904-9094-645cabb79b1a","handle":"qa-8220514a9f56","displayName":"QA 8220514a9f56","region":"eu","role":"user","createdAt":"2026-12-17T08:35:44.792606379Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e5888050-7b2f-4e28-aa2c-c2f4be7476aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5888050-7b2f-4e28-aa2c-c2f4be7476aa
Content-Type: application/json

--- request body ---
{"handle":"qa-8220514a9f56","password":"****"}

--- response: 200 in 73 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5888050-7b2f-4e28-aa2c-c2f4be7476aa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a051722-37dc-4904-9094-645cabb79b1a"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3b3f18e0-4385-4b94-9a1b-ec07fa0edcda

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c81f5d49ed5749aea55823fedebe466a
X-Correlation-Id: qa-3b3f18e0-4385-4b94-9a1b-ec07fa0edcda
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 70 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b3f18e0-4385-4b94-9a1b-ec07fa0edcda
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
Location: /v1/credits/purchases/pur_806b5379-e600-4881-a4c8-5274cb386df8
Content-Length: 144

{"id":"pur_806b5379-e600-4881-a4c8-5274cb386df8","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319517918Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9f121486-c43f-481f-808b-00132e210710

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c81f5d49ed5749aea55823fedebe466a
X-Correlation-Id: qa-9f121486-c43f-481f-808b-00132e210710
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f121486-c43f-481f-808b-00132e210710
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
Location: /v1/credits/purchases/pur_806b5379-e600-4881-a4c8-5274cb386df8
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_806b5379-e600-4881-a4c8-5274cb386df8","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319517918Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f7712d78-ac3b-4480-81d4-b5f64af0db03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7712d78-ac3b-4480-81d4-b5f64af0db03
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7712d78-ac3b-4480-81d4-b5f64af0db03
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

{"balance":15,"currency":"credits","accountId":"acc_1a051722-37dc-4904-9094-645cabb79b1a"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e93da9a0-d4ff-41ac-a5dd-9af78c4511dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e93da9a0-d4ff-41ac-a5dd-9af78c4511dc
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e93da9a0-d4ff-41ac-a5dd-9af78c4511dc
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
correlation: qa-840545cb-14df-411b-8863-b70bcb6c057c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-840545cb-14df-411b-8863-b70bcb6c057c
Content-Type: application/json

--- request body ---
{"handle":"qa-8220514a9f56","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-840545cb-14df-411b-8863-b70bcb6c057c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-840545cb-14df-411b-8863-b70bcb6c057c"}
```
