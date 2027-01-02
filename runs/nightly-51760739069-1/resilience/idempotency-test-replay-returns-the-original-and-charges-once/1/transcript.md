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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-d17e2aa3-4992-414f-90a9-bd3cfa40e9dc` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-0aa9676b-77f4-4693-ae3e-ffe45f533d67` |
| 3 | `POST /v1/credits/purchases` | 201 | 7 | `qa-88fdce55-65ce-49c4-8a37-f06bf3fd1836` |
| 4 | `POST /v1/credits/purchases` | 200 | 5 | `qa-ffd69055-6209-4ebb-b53a-2303e5c7029e` |
| 5 | `GET /v1/credits/balance` | 200 | 4 | `qa-aac65f02-fd4d-40b7-b4ee-5cc10779b438` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b0fb0179-7f80-4da6-97de-d931f267234a` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-c43c4b9d-8269-4b63-830e-dea1c5b6c5ba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d17e2aa3-4992-414f-90a9-bd3cfa40e9dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d17e2aa3-4992-414f-90a9-bd3cfa40e9dc
Content-Type: application/json

--- request body ---
{"handle":"qa-7f8bbdcbdb61","displayName":"QA 7f8bbdcbdb61","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d17e2aa3-4992-414f-90a9-bd3cfa40e9dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-7f8bbdcbdb61
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6c6abaf9-9555-41b4-a0c8-a1dfc7e10725","handle":"qa-7f8bbdcbdb61","displayName":"QA 7f8bbdcbdb61","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.752511297Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0aa9676b-77f4-4693-ae3e-ffe45f533d67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0aa9676b-77f4-4693-ae3e-ffe45f533d67
Content-Type: application/json

--- request body ---
{"handle":"qa-7f8bbdcbdb61","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0aa9676b-77f4-4693-ae3e-ffe45f533d67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c6abaf9-9555-41b4-a0c8-a1dfc7e10725"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-88fdce55-65ce-49c4-8a37-f06bf3fd1836

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f8b12bdf5acd4bc685c0fd11d64b0af0
X-Correlation-Id: qa-88fdce55-65ce-49c4-8a37-f06bf3fd1836
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-88fdce55-65ce-49c4-8a37-f06bf3fd1836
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
Location: /v1/credits/purchases/pur_bdf892dd-7a81-43a4-90ba-21632b5a0988
Content-Length: 144

{"id":"pur_bdf892dd-7a81-43a4-90ba-21632b5a0988","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.793556296Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ffd69055-6209-4ebb-b53a-2303e5c7029e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f8b12bdf5acd4bc685c0fd11d64b0af0
X-Correlation-Id: qa-ffd69055-6209-4ebb-b53a-2303e5c7029e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffd69055-6209-4ebb-b53a-2303e5c7029e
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
Location: /v1/credits/purchases/pur_bdf892dd-7a81-43a4-90ba-21632b5a0988
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_bdf892dd-7a81-43a4-90ba-21632b5a0988","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.793556296Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-aac65f02-fd4d-40b7-b4ee-5cc10779b438

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aac65f02-fd4d-40b7-b4ee-5cc10779b438
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-aac65f02-fd4d-40b7-b4ee-5cc10779b438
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

{"balance":15,"currency":"credits","accountId":"acc_6c6abaf9-9555-41b4-a0c8-a1dfc7e10725"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0fb0179-7f80-4da6-97de-d931f267234a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0fb0179-7f80-4da6-97de-d931f267234a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0fb0179-7f80-4da6-97de-d931f267234a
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
correlation: qa-c43c4b9d-8269-4b63-830e-dea1c5b6c5ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c43c4b9d-8269-4b63-830e-dea1c5b6c5ba
Content-Type: application/json

--- request body ---
{"handle":"qa-7f8bbdcbdb61","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c43c4b9d-8269-4b63-830e-dea1c5b6c5ba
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c43c4b9d-8269-4b63-830e-dea1c5b6c5ba"}
```
