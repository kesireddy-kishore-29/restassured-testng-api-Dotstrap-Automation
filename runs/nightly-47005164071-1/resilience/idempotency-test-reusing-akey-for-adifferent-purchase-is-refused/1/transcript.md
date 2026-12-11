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
| 1 | `POST /v1/accounts` | 201 | 326 | `qa-ecd7af2a-3ad1-4553-93ed-5884323e6a37` |
| 2 | `POST /v1/auth/token` | 200 | 40 | `qa-6c01e869-9889-4bb4-8643-4008f379b3f3` |
| 3 | `POST /v1/credits/purchases` | 201 | 21 | `qa-ff58be4a-3c6b-4565-803a-b2c51ea53b5e` |
| 4 | `POST /v1/credits/purchases` | 409 | 42 | `qa-548f5518-0ba1-4a75-bc0d-f04e16a3e17d` |
| 5 | `GET /v1/credits/balance` | 200 | 7 | `qa-d86c482f-4398-4010-977f-84b43844984a` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-c1f4bb78-5002-41e0-b366-1f7da3d11a06` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-9078d315-e369-4875-bb74-12e062fd3fd0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ecd7af2a-3ad1-4553-93ed-5884323e6a37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecd7af2a-3ad1-4553-93ed-5884323e6a37
Content-Type: application/json

--- request body ---
{"handle":"qa-2502117fc7b2","displayName":"QA 2502117fc7b2","password":"****","region":"eu"}

--- response: 201 in 326 ms ---
Date: Thu, 03 Dec 2026 00:40:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecd7af2a-3ad1-4553-93ed-5884323e6a37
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
Location: /v1/accounts/qa-2502117fc7b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_511e4d22-056d-48e2-ab13-bf14671480ad","handle":"qa-2502117fc7b2","displayName":"QA 2502117fc7b2","region":"eu","role":"user","createdAt":"2026-12-03T00:40:46.944380116Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6c01e869-9889-4bb4-8643-4008f379b3f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c01e869-9889-4bb4-8643-4008f379b3f3
Content-Type: application/json

--- request body ---
{"handle":"qa-2502117fc7b2","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c01e869-9889-4bb4-8643-4008f379b3f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_511e4d22-056d-48e2-ab13-bf14671480ad"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ff58be4a-3c6b-4565-803a-b2c51ea53b5e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-876a57bc89a949458ab5e918ae35ba62
X-Correlation-Id: qa-ff58be4a-3c6b-4565-803a-b2c51ea53b5e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff58be4a-3c6b-4565-803a-b2c51ea53b5e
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
Location: /v1/credits/purchases/pur_bc1a3c63-c595-4f9f-a575-ce4fbac25e84
Content-Length: 144

{"id":"pur_bc1a3c63-c595-4f9f-a575-ce4fbac25e84","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.395032841Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-548f5518-0ba1-4a75-bc0d-f04e16a3e17d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-876a57bc89a949458ab5e918ae35ba62
X-Correlation-Id: qa-548f5518-0ba1-4a75-bc0d-f04e16a3e17d
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 42 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-548f5518-0ba1-4a75-bc0d-f04e16a3e17d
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-548f5518-0ba1-4a75-bc0d-f04e16a3e17d"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-d86c482f-4398-4010-977f-84b43844984a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d86c482f-4398-4010-977f-84b43844984a
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d86c482f-4398-4010-977f-84b43844984a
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

{"balance":15,"currency":"credits","accountId":"acc_511e4d22-056d-48e2-ab13-bf14671480ad"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1f4bb78-5002-41e0-b366-1f7da3d11a06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1f4bb78-5002-41e0-b366-1f7da3d11a06
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1f4bb78-5002-41e0-b366-1f7da3d11a06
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
correlation: qa-9078d315-e369-4875-bb74-12e062fd3fd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9078d315-e369-4875-bb74-12e062fd3fd0
Content-Type: application/json

--- request body ---
{"handle":"qa-2502117fc7b2","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9078d315-e369-4875-bb74-12e062fd3fd0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9078d315-e369-4875-bb74-12e062fd3fd0"}
```
