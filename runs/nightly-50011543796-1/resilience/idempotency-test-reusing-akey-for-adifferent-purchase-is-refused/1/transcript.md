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
| 1 | `POST /v1/accounts` | 201 | 476 | `qa-0a9338eb-aa3e-4516-8452-e855f43a927b` |
| 2 | `POST /v1/auth/token` | 200 | 65 | `qa-6da8decf-d13a-457a-a81d-8b01a36be72d` |
| 3 | `POST /v1/credits/purchases` | 201 | 49 | `qa-324c60bf-ef41-4d2d-a7c3-d5da1396d8a1` |
| 4 | `POST /v1/credits/purchases` | 409 | 38 | `qa-73d62513-bda2-4f96-96cc-9cbba9ea4253` |
| 5 | `GET /v1/credits/balance` | 200 | 7 | `qa-6ec25187-5bb0-4b7c-b68c-a7b4a97b9935` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0194a3ab-5c0b-4e3e-80f9-ff402bbe5632` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-539ce62b-84d8-41ca-a59f-2dcd77157e17` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0a9338eb-aa3e-4516-8452-e855f43a927b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a9338eb-aa3e-4516-8452-e855f43a927b
Content-Type: application/json

--- request body ---
{"handle":"qa-cafd216b4dd7","displayName":"QA cafd216b4dd7","password":"****","region":"eu"}

--- response: 201 in 476 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a9338eb-aa3e-4516-8452-e855f43a927b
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
Location: /v1/accounts/qa-cafd216b4dd7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_07ec19bb-f682-421b-9b96-af5e51d86ebe","handle":"qa-cafd216b4dd7","displayName":"QA cafd216b4dd7","region":"eu","role":"user","createdAt":"2026-12-17T08:35:44.770529346Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6da8decf-d13a-457a-a81d-8b01a36be72d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6da8decf-d13a-457a-a81d-8b01a36be72d
Content-Type: application/json

--- request body ---
{"handle":"qa-cafd216b4dd7","password":"****"}

--- response: 200 in 65 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-6da8decf-d13a-457a-a81d-8b01a36be72d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_07ec19bb-f682-421b-9b96-af5e51d86ebe"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-324c60bf-ef41-4d2d-a7c3-d5da1396d8a1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2e4a1c37ca54889afb303e2adf3ea57
X-Correlation-Id: qa-324c60bf-ef41-4d2d-a7c3-d5da1396d8a1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-324c60bf-ef41-4d2d-a7c3-d5da1396d8a1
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
Location: /v1/credits/purchases/pur_5340e667-c4b0-4d35-8565-a9ddcbcb3f00
Content-Length: 144

{"id":"pur_5340e667-c4b0-4d35-8565-a9ddcbcb3f00","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319213111Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-73d62513-bda2-4f96-96cc-9cbba9ea4253

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2e4a1c37ca54889afb303e2adf3ea57
X-Correlation-Id: qa-73d62513-bda2-4f96-96cc-9cbba9ea4253
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73d62513-bda2-4f96-96cc-9cbba9ea4253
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-73d62513-bda2-4f96-96cc-9cbba9ea4253"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-6ec25187-5bb0-4b7c-b68c-a7b4a97b9935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ec25187-5bb0-4b7c-b68c-a7b4a97b9935
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ec25187-5bb0-4b7c-b68c-a7b4a97b9935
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

{"balance":15,"currency":"credits","accountId":"acc_07ec19bb-f682-421b-9b96-af5e51d86ebe"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0194a3ab-5c0b-4e3e-80f9-ff402bbe5632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0194a3ab-5c0b-4e3e-80f9-ff402bbe5632
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0194a3ab-5c0b-4e3e-80f9-ff402bbe5632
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
correlation: qa-539ce62b-84d8-41ca-a59f-2dcd77157e17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-539ce62b-84d8-41ca-a59f-2dcd77157e17
Content-Type: application/json

--- request body ---
{"handle":"qa-cafd216b4dd7","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-539ce62b-84d8-41ca-a59f-2dcd77157e17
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-539ce62b-84d8-41ca-a59f-2dcd77157e17"}
```
