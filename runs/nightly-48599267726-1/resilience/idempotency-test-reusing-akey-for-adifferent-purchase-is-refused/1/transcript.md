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
| 1 | `POST /v1/accounts` | 201 | 472 | `qa-085ac760-63cc-41f0-b2a3-c8db15926142` |
| 2 | `POST /v1/auth/token` | 200 | 86 | `qa-ed64c852-adee-4a7a-8a31-4c1171d34628` |
| 3 | `POST /v1/credits/purchases` | 201 | 61 | `qa-778d247a-0abb-41dc-a875-14589e2edaed` |
| 4 | `POST /v1/credits/purchases` | 409 | 54 | `qa-959b304a-bc6e-4ec8-9872-92d5fcbae5ae` |
| 5 | `GET /v1/credits/balance` | 200 | 9 | `qa-70969dff-6764-4649-9214-e24ed59ae92c` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-3a75f061-2cfe-4615-9134-97ea35625f21` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-284419bf-b647-4ec6-a31d-906ed01ca506` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-085ac760-63cc-41f0-b2a3-c8db15926142

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-085ac760-63cc-41f0-b2a3-c8db15926142
Content-Type: application/json

--- request body ---
{"handle":"qa-aecb4ba49ecf","displayName":"QA aecb4ba49ecf","password":"****","region":"eu"}

--- response: 201 in 472 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-085ac760-63cc-41f0-b2a3-c8db15926142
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
Location: /v1/accounts/qa-aecb4ba49ecf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e4fde1f-c1c2-4c62-901b-08882e02a4b4","handle":"qa-aecb4ba49ecf","displayName":"QA aecb4ba49ecf","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.528625623Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ed64c852-adee-4a7a-8a31-4c1171d34628

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed64c852-adee-4a7a-8a31-4c1171d34628
Content-Type: application/json

--- request body ---
{"handle":"qa-aecb4ba49ecf","password":"****"}

--- response: 200 in 86 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed64c852-adee-4a7a-8a31-4c1171d34628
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e4fde1f-c1c2-4c62-901b-08882e02a4b4"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-778d247a-0abb-41dc-a875-14589e2edaed

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d821414867594e2ea7c09d4bbd280336
X-Correlation-Id: qa-778d247a-0abb-41dc-a875-14589e2edaed
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-778d247a-0abb-41dc-a875-14589e2edaed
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
Location: /v1/credits/purchases/pur_99f944ea-f8ed-41a1-ad39-b1fb89cc0932
Content-Length: 144

{"id":"pur_99f944ea-f8ed-41a1-ad39-b1fb89cc0932","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.093929776Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-959b304a-bc6e-4ec8-9872-92d5fcbae5ae

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d821414867594e2ea7c09d4bbd280336
X-Correlation-Id: qa-959b304a-bc6e-4ec8-9872-92d5fcbae5ae
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 54 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-959b304a-bc6e-4ec8-9872-92d5fcbae5ae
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-959b304a-bc6e-4ec8-9872-92d5fcbae5ae"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-70969dff-6764-4649-9214-e24ed59ae92c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70969dff-6764-4649-9214-e24ed59ae92c
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-70969dff-6764-4649-9214-e24ed59ae92c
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

{"balance":15,"currency":"credits","accountId":"acc_2e4fde1f-c1c2-4c62-901b-08882e02a4b4"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a75f061-2cfe-4615-9134-97ea35625f21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a75f061-2cfe-4615-9134-97ea35625f21
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a75f061-2cfe-4615-9134-97ea35625f21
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
correlation: qa-284419bf-b647-4ec6-a31d-906ed01ca506

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-284419bf-b647-4ec6-a31d-906ed01ca506
Content-Type: application/json

--- request body ---
{"handle":"qa-aecb4ba49ecf","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-284419bf-b647-4ec6-a31d-906ed01ca506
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-284419bf-b647-4ec6-a31d-906ed01ca506"}
```
