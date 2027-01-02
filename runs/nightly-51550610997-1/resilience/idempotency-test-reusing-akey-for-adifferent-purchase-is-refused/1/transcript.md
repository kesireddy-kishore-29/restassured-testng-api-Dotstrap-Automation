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
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-7e11ce5b-3278-4d3f-af71-0bb05966449e` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-c89c878f-1d73-4270-96e9-15cb6d8707aa` |
| 3 | `POST /v1/credits/purchases` | 201 | 6 | `qa-1c4629bf-78d6-4007-8d5c-14b47e5fb309` |
| 4 | `POST /v1/credits/purchases` | 409 | 6 | `qa-3899c69f-1d25-4edf-b372-5dc654d82fe0` |
| 5 | `GET /v1/credits/balance` | 200 | 9 | `qa-fead7c3e-c63e-48ff-a642-46317c497b5f` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-41c35322-2c71-4c7f-8e4e-2632081d76cd` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-5295e20e-a563-422b-ab51-b45eaa14bea8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7e11ce5b-3278-4d3f-af71-0bb05966449e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e11ce5b-3278-4d3f-af71-0bb05966449e
Content-Type: application/json

--- request body ---
{"handle":"qa-dcb6adeac7b2","displayName":"QA dcb6adeac7b2","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e11ce5b-3278-4d3f-af71-0bb05966449e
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
Location: /v1/accounts/qa-dcb6adeac7b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1d97586-c961-414e-ac0a-30ca1f20cbbd","handle":"qa-dcb6adeac7b2","displayName":"QA dcb6adeac7b2","region":"eu","role":"user","createdAt":"2026-12-24T08:59:10.841143357Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c89c878f-1d73-4270-96e9-15cb6d8707aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c89c878f-1d73-4270-96e9-15cb6d8707aa
Content-Type: application/json

--- request body ---
{"handle":"qa-dcb6adeac7b2","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c89c878f-1d73-4270-96e9-15cb6d8707aa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1d97586-c961-414e-ac0a-30ca1f20cbbd"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1c4629bf-78d6-4007-8d5c-14b47e5fb309

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fce46842b0f445f99a3f20dae098dff5
X-Correlation-Id: qa-1c4629bf-78d6-4007-8d5c-14b47e5fb309
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c4629bf-78d6-4007-8d5c-14b47e5fb309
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
Location: /v1/credits/purchases/pur_a0cb232a-518b-4f25-a702-fb34f67ddfad
Content-Length: 144

{"id":"pur_a0cb232a-518b-4f25-a702-fb34f67ddfad","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.868741142Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3899c69f-1d25-4edf-b372-5dc654d82fe0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fce46842b0f445f99a3f20dae098dff5
X-Correlation-Id: qa-3899c69f-1d25-4edf-b372-5dc654d82fe0
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3899c69f-1d25-4edf-b372-5dc654d82fe0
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-3899c69f-1d25-4edf-b372-5dc654d82fe0"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-fead7c3e-c63e-48ff-a642-46317c497b5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fead7c3e-c63e-48ff-a642-46317c497b5f
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-fead7c3e-c63e-48ff-a642-46317c497b5f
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

{"balance":15,"currency":"credits","accountId":"acc_a1d97586-c961-414e-ac0a-30ca1f20cbbd"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-41c35322-2c71-4c7f-8e4e-2632081d76cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41c35322-2c71-4c7f-8e4e-2632081d76cd
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-41c35322-2c71-4c7f-8e4e-2632081d76cd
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
correlation: qa-5295e20e-a563-422b-ab51-b45eaa14bea8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5295e20e-a563-422b-ab51-b45eaa14bea8
Content-Type: application/json

--- request body ---
{"handle":"qa-dcb6adeac7b2","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5295e20e-a563-422b-ab51-b45eaa14bea8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5295e20e-a563-422b-ab51-b45eaa14bea8"}
```
