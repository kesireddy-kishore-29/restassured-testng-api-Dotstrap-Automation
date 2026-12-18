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
| 1 | `POST /v1/accounts` | 201 | 423 | `qa-b9bb09a3-8164-4fc8-acca-11d8d2ca1ce1` |
| 2 | `POST /v1/auth/token` | 200 | 61 | `qa-a7ae6711-17ec-48e2-a2a6-2979b838a285` |
| 3 | `POST /v1/credits/purchases` | 201 | 66 | `qa-b6dbebb5-e700-4c5e-99d3-8cf4b4a0746b` |
| 4 | `POST /v1/credits/purchases` | 200 | 24 | `qa-53952bf0-1ea9-4bc4-adb7-d069f4bfd0c8` |
| 5 | `GET /v1/credits/balance` | 200 | 54 | `qa-a5ccfe85-6fbf-4f83-a752-7a6e2e7909c3` |
| 6 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-5670f4ce-56fe-417d-8789-bc5c00f9b5b9` |
| 7 | `POST /v1/auth/token` | 401 | 12 | `qa-e4ef2694-2c5a-4c42-a2d6-0ee0480b2d71` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b9bb09a3-8164-4fc8-acca-11d8d2ca1ce1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9bb09a3-8164-4fc8-acca-11d8d2ca1ce1
Content-Type: application/json

--- request body ---
{"handle":"qa-abcc40bd7631","displayName":"QA abcc40bd7631","password":"****","region":"eu"}

--- response: 201 in 423 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9bb09a3-8164-4fc8-acca-11d8d2ca1ce1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-abcc40bd7631
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe787b40-01b7-4176-833d-484da94e5900","handle":"qa-abcc40bd7631","displayName":"QA abcc40bd7631","region":"eu","role":"user","createdAt":"2026-12-16T13:34:40.321050761Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a7ae6711-17ec-48e2-a2a6-2979b838a285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7ae6711-17ec-48e2-a2a6-2979b838a285
Content-Type: application/json

--- request body ---
{"handle":"qa-abcc40bd7631","password":"****"}

--- response: 200 in 61 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7ae6711-17ec-48e2-a2a6-2979b838a285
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe787b40-01b7-4176-833d-484da94e5900"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b6dbebb5-e700-4c5e-99d3-8cf4b4a0746b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-37e87547d8304b94b7f64703c890ab83
X-Correlation-Id: qa-b6dbebb5-e700-4c5e-99d3-8cf4b4a0746b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 66 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6dbebb5-e700-4c5e-99d3-8cf4b4a0746b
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
Location: /v1/credits/purchases/pur_777d85bf-3bd5-47e3-aebd-1d9bd9930d15
Content-Length: 144

{"id":"pur_777d85bf-3bd5-47e3-aebd-1d9bd9930d15","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.954649740Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-53952bf0-1ea9-4bc4-adb7-d069f4bfd0c8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-37e87547d8304b94b7f64703c890ab83
X-Correlation-Id: qa-53952bf0-1ea9-4bc4-adb7-d069f4bfd0c8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-53952bf0-1ea9-4bc4-adb7-d069f4bfd0c8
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
Location: /v1/credits/purchases/pur_777d85bf-3bd5-47e3-aebd-1d9bd9930d15
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_777d85bf-3bd5-47e3-aebd-1d9bd9930d15","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.954649740Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-a5ccfe85-6fbf-4f83-a752-7a6e2e7909c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5ccfe85-6fbf-4f83-a752-7a6e2e7909c3
Content-Type: application/json

--- response: 200 in 54 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5ccfe85-6fbf-4f83-a752-7a6e2e7909c3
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

{"balance":15,"currency":"credits","accountId":"acc_fe787b40-01b7-4176-833d-484da94e5900"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5670f4ce-56fe-417d-8789-bc5c00f9b5b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5670f4ce-56fe-417d-8789-bc5c00f9b5b9
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5670f4ce-56fe-417d-8789-bc5c00f9b5b9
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
correlation: qa-e4ef2694-2c5a-4c42-a2d6-0ee0480b2d71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4ef2694-2c5a-4c42-a2d6-0ee0480b2d71
Content-Type: application/json

--- request body ---
{"handle":"qa-abcc40bd7631","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4ef2694-2c5a-4c42-a2d6-0ee0480b2d71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4ef2694-2c5a-4c42-a2d6-0ee0480b2d71"}
```
