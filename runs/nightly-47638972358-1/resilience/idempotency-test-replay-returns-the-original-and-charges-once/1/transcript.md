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
| 1 | `POST /v1/accounts` | 201 | 376 | `qa-09bfc735-d909-409f-856f-6d181792bc75` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-da9c331c-7e2e-4636-bea2-f5d2af0e4e54` |
| 3 | `POST /v1/credits/purchases` | 201 | 47 | `qa-3cded94d-1c74-4ca2-a487-8013af6d0017` |
| 4 | `POST /v1/credits/purchases` | 200 | 11 | `qa-1eca7b68-96a5-47b3-8844-babf33afb6f6` |
| 5 | `GET /v1/credits/balance` | 200 | 33 | `qa-1f41dc34-1f1f-4032-978b-907f30647fb0` |
| 6 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-2ddab890-12a4-4de8-9570-491c2618bf3b` |
| 7 | `POST /v1/auth/token` | 401 | 13 | `qa-3cae2368-bd1c-4799-bee9-cc5dfa822cb4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-09bfc735-d909-409f-856f-6d181792bc75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09bfc735-d909-409f-856f-6d181792bc75
Content-Type: application/json

--- request body ---
{"handle":"qa-b143f31c5c72","displayName":"QA b143f31c5c72","password":"****","region":"eu"}

--- response: 201 in 376 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-09bfc735-d909-409f-856f-6d181792bc75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-b143f31c5c72
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f84fe82-b520-448f-8f5e-8d48d8c31a22","handle":"qa-b143f31c5c72","displayName":"QA b143f31c5c72","region":"eu","role":"user","createdAt":"2026-12-06T10:32:53.805277518Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-da9c331c-7e2e-4636-bea2-f5d2af0e4e54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da9c331c-7e2e-4636-bea2-f5d2af0e4e54
Content-Type: application/json

--- request body ---
{"handle":"qa-b143f31c5c72","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-da9c331c-7e2e-4636-bea2-f5d2af0e4e54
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f84fe82-b520-448f-8f5e-8d48d8c31a22"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3cded94d-1c74-4ca2-a487-8013af6d0017

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ea937010515d4ac1b998ea1602bb6fcf
X-Correlation-Id: qa-3cded94d-1c74-4ca2-a487-8013af6d0017
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 47 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cded94d-1c74-4ca2-a487-8013af6d0017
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
Location: /v1/credits/purchases/pur_65f151c2-3d6c-4590-acd2-6a8a384fa7ab
Content-Length: 144

{"id":"pur_65f151c2-3d6c-4590-acd2-6a8a384fa7ab","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.253524972Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1eca7b68-96a5-47b3-8844-babf33afb6f6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ea937010515d4ac1b998ea1602bb6fcf
X-Correlation-Id: qa-1eca7b68-96a5-47b3-8844-babf33afb6f6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-1eca7b68-96a5-47b3-8844-babf33afb6f6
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
Location: /v1/credits/purchases/pur_65f151c2-3d6c-4590-acd2-6a8a384fa7ab
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_65f151c2-3d6c-4590-acd2-6a8a384fa7ab","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.253524972Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-1f41dc34-1f1f-4032-978b-907f30647fb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f41dc34-1f1f-4032-978b-907f30647fb0
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f41dc34-1f1f-4032-978b-907f30647fb0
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

{"balance":15,"currency":"credits","accountId":"acc_6f84fe82-b520-448f-8f5e-8d48d8c31a22"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2ddab890-12a4-4de8-9570-491c2618bf3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ddab890-12a4-4de8-9570-491c2618bf3b
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2ddab890-12a4-4de8-9570-491c2618bf3b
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
correlation: qa-3cae2368-bd1c-4799-bee9-cc5dfa822cb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cae2368-bd1c-4799-bee9-cc5dfa822cb4
Content-Type: application/json

--- request body ---
{"handle":"qa-b143f31c5c72","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3cae2368-bd1c-4799-bee9-cc5dfa822cb4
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3cae2368-bd1c-4799-bee9-cc5dfa822cb4"}
```
