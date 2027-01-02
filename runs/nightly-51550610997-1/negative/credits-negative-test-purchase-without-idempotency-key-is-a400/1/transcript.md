# Transcript: A purchase without an Idempotency-Key is refused with 400

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#purchaseWithoutIdempotencyKeyIsA400` |
| Features | FEAT-IDEMP-03, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 357 | `qa-8bbaf828-0781-4b5d-8ca8-26d213b1e886` |
| 2 | `POST /v1/auth/token` | 200 | 43 | `qa-dcbf12e4-c4fb-40f9-88ae-7b0e6052ffaa` |
| 3 | `POST /v1/credits/purchases` | 400 | 43 | `qa-7ac66ca3-4a0d-4cb9-b854-2e053bec7f7c` |
| 4 | `GET /v1/credits/balance` | 200 | 21 | `qa-0f919503-52f5-438f-aecc-a506710acedd` |
| 5 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-d2239a40-c8cc-4efa-9cf5-06976a2e0075` |
| 6 | `POST /v1/auth/token` | 401 | 17 | `qa-fb52a737-22a7-42a2-bb2b-7beba0b7df40` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8bbaf828-0781-4b5d-8ca8-26d213b1e886

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bbaf828-0781-4b5d-8ca8-26d213b1e886
Content-Type: application/json

--- request body ---
{"handle":"qa-b9a8d1420483","displayName":"QA b9a8d1420483","password":"****","region":"eu"}

--- response: 201 in 357 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bbaf828-0781-4b5d-8ca8-26d213b1e886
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
Location: /v1/accounts/qa-b9a8d1420483
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e94ed93d-bb65-4ac2-a701-6be6ef0a3d7a","handle":"qa-b9a8d1420483","displayName":"QA b9a8d1420483","region":"eu","role":"user","createdAt":"2026-12-24T08:59:12.129652037Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dcbf12e4-c4fb-40f9-88ae-7b0e6052ffaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcbf12e4-c4fb-40f9-88ae-7b0e6052ffaa
Content-Type: application/json

--- request body ---
{"handle":"qa-b9a8d1420483","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcbf12e4-c4fb-40f9-88ae-7b0e6052ffaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e94ed93d-bb65-4ac2-a701-6be6ef0a3d7a"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7ac66ca3-4a0d-4cb9-b854-2e053bec7f7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ac66ca3-4a0d-4cb9-b854-2e053bec7f7c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ac66ca3-4a0d-4cb9-b854-2e053bec7f7c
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
Content-Length: 319

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-7ac66ca3-4a0d-4cb9-b854-2e053bec7f7c"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-0f919503-52f5-438f-aecc-a506710acedd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f919503-52f5-438f-aecc-a506710acedd
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f919503-52f5-438f-aecc-a506710acedd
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
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_e94ed93d-bb65-4ac2-a701-6be6ef0a3d7a"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d2239a40-c8cc-4efa-9cf5-06976a2e0075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2239a40-c8cc-4efa-9cf5-06976a2e0075
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d2239a40-c8cc-4efa-9cf5-06976a2e0075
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fb52a737-22a7-42a2-bb2b-7beba0b7df40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb52a737-22a7-42a2-bb2b-7beba0b7df40
Content-Type: application/json

--- request body ---
{"handle":"qa-b9a8d1420483","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb52a737-22a7-42a2-bb2b-7beba0b7df40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb52a737-22a7-42a2-bb2b-7beba0b7df40"}
```
