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
| 1 | `POST /v1/accounts` | 201 | 6 | `qa-05b28d6f-b5d6-4f9c-85ba-f58c01b29d9d` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-8313f413-03c1-416f-8668-16627c5b8317` |
| 3 | `POST /v1/credits/purchases` | 201 | 7 | `qa-59887108-8ac3-4720-99c4-cb7cb644b0c0` |
| 4 | `POST /v1/credits/purchases` | 409 | 5 | `qa-26517854-f288-490c-ae54-8c4528512379` |
| 5 | `GET /v1/credits/balance` | 200 | 9 | `qa-e15599e4-6a21-4530-9143-7155c0b621b1` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6c1548b8-6768-417d-b7f6-d7a26cc70a26` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-11d6f70f-bb75-43b2-8d90-8203a0ac9800` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-05b28d6f-b5d6-4f9c-85ba-f58c01b29d9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05b28d6f-b5d6-4f9c-85ba-f58c01b29d9d
Content-Type: application/json

--- request body ---
{"handle":"qa-0da5cf6e1f6f","displayName":"QA 0da5cf6e1f6f","password":"****","region":"eu"}

--- response: 201 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-05b28d6f-b5d6-4f9c-85ba-f58c01b29d9d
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
Location: /v1/accounts/qa-0da5cf6e1f6f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5f3135f9-20c4-4754-90ad-823610040d1b","handle":"qa-0da5cf6e1f6f","displayName":"QA 0da5cf6e1f6f","region":"eu","role":"user","createdAt":"2027-01-02T09:19:47.128841706Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8313f413-03c1-416f-8668-16627c5b8317

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8313f413-03c1-416f-8668-16627c5b8317
Content-Type: application/json

--- request body ---
{"handle":"qa-0da5cf6e1f6f","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-8313f413-03c1-416f-8668-16627c5b8317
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f3135f9-20c4-4754-90ad-823610040d1b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-59887108-8ac3-4720-99c4-cb7cb644b0c0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d7fd2c76f4fd423cb44518ad96e36538
X-Correlation-Id: qa-59887108-8ac3-4720-99c4-cb7cb644b0c0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-59887108-8ac3-4720-99c4-cb7cb644b0c0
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
Location: /v1/credits/purchases/pur_fa50ef2c-9dea-4c04-bba8-e99e7314a212
Content-Length: 144

{"id":"pur_fa50ef2c-9dea-4c04-bba8-e99e7314a212","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:47.153643211Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-26517854-f288-490c-ae54-8c4528512379

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d7fd2c76f4fd423cb44518ad96e36538
X-Correlation-Id: qa-26517854-f288-490c-ae54-8c4528512379
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26517854-f288-490c-ae54-8c4528512379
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-26517854-f288-490c-ae54-8c4528512379"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-e15599e4-6a21-4530-9143-7155c0b621b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e15599e4-6a21-4530-9143-7155c0b621b1
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e15599e4-6a21-4530-9143-7155c0b621b1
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

{"balance":15,"currency":"credits","accountId":"acc_5f3135f9-20c4-4754-90ad-823610040d1b"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c1548b8-6768-417d-b7f6-d7a26cc70a26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c1548b8-6768-417d-b7f6-d7a26cc70a26
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c1548b8-6768-417d-b7f6-d7a26cc70a26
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
correlation: qa-11d6f70f-bb75-43b2-8d90-8203a0ac9800

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11d6f70f-bb75-43b2-8d90-8203a0ac9800
Content-Type: application/json

--- request body ---
{"handle":"qa-0da5cf6e1f6f","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11d6f70f-bb75-43b2-8d90-8203a0ac9800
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-11d6f70f-bb75-43b2-8d90-8203a0ac9800"}
```
