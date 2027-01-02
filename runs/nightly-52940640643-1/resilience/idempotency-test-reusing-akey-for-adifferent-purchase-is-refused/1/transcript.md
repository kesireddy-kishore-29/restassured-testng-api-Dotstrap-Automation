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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-5e7580da-a0b8-42c1-bf5d-3825e2002ae2` |
| 2 | `POST /v1/auth/token` | 200 | 71 | `qa-a68b323a-ed02-4a8a-bbe7-bc21c140beec` |
| 3 | `POST /v1/credits/purchases` | 201 | 38 | `qa-49524743-7476-4f74-a1fc-22b624485057` |
| 4 | `POST /v1/credits/purchases` | 409 | 51 | `qa-446da62f-d5e1-4b1f-8c44-842f4aed6018` |
| 5 | `GET /v1/credits/balance` | 200 | 7 | `qa-950f5543-b23a-49fa-bff4-1e4527e08413` |
| 6 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-e3c56e97-fc19-4d35-9a58-1754e875d23e` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-21395887-ee15-402c-b397-44547cf3faf6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5e7580da-a0b8-42c1-bf5d-3825e2002ae2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e7580da-a0b8-42c1-bf5d-3825e2002ae2
Content-Type: application/json

--- request body ---
{"handle":"qa-e81a4b00a8eb","displayName":"QA e81a4b00a8eb","password":"****","region":"eu"}

--- response: 201 in 484 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e7580da-a0b8-42c1-bf5d-3825e2002ae2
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
Location: /v1/accounts/qa-e81a4b00a8eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3cc9b221-ed67-4212-9d56-6a81e0e6e655","handle":"qa-e81a4b00a8eb","displayName":"QA e81a4b00a8eb","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.684140646Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a68b323a-ed02-4a8a-bbe7-bc21c140beec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68b323a-ed02-4a8a-bbe7-bc21c140beec
Content-Type: application/json

--- request body ---
{"handle":"qa-e81a4b00a8eb","password":"****"}

--- response: 200 in 71 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-a68b323a-ed02-4a8a-bbe7-bc21c140beec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3cc9b221-ed67-4212-9d56-6a81e0e6e655"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-49524743-7476-4f74-a1fc-22b624485057

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2eaa1bffc5e42d1908cf0fc26639202
X-Correlation-Id: qa-49524743-7476-4f74-a1fc-22b624485057
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 38 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-49524743-7476-4f74-a1fc-22b624485057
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
Location: /v1/credits/purchases/pur_70346e72-2a69-4a84-b3cb-8cb61bce7d17
Content-Length: 144

{"id":"pur_70346e72-2a69-4a84-b3cb-8cb61bce7d17","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.353654745Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-446da62f-d5e1-4b1f-8c44-842f4aed6018

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d2eaa1bffc5e42d1908cf0fc26639202
X-Correlation-Id: qa-446da62f-d5e1-4b1f-8c44-842f4aed6018
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 51 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-446da62f-d5e1-4b1f-8c44-842f4aed6018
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-446da62f-d5e1-4b1f-8c44-842f4aed6018"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-950f5543-b23a-49fa-bff4-1e4527e08413

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-950f5543-b23a-49fa-bff4-1e4527e08413
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-950f5543-b23a-49fa-bff4-1e4527e08413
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

{"balance":15,"currency":"credits","accountId":"acc_3cc9b221-ed67-4212-9d56-6a81e0e6e655"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e3c56e97-fc19-4d35-9a58-1754e875d23e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3c56e97-fc19-4d35-9a58-1754e875d23e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e3c56e97-fc19-4d35-9a58-1754e875d23e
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
correlation: qa-21395887-ee15-402c-b397-44547cf3faf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21395887-ee15-402c-b397-44547cf3faf6
Content-Type: application/json

--- request body ---
{"handle":"qa-e81a4b00a8eb","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21395887-ee15-402c-b397-44547cf3faf6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21395887-ee15-402c-b397-44547cf3faf6"}
```
