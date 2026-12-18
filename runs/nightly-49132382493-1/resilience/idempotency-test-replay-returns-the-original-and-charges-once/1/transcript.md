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
| 1 | `POST /v1/accounts` | 201 | 347 | `qa-7019367b-be2a-4fb7-aa6b-6cbdaf01663a` |
| 2 | `POST /v1/auth/token` | 200 | 85 | `qa-46e3155a-05bf-4084-a1cf-59e2936e4423` |
| 3 | `POST /v1/credits/purchases` | 201 | 55 | `qa-58dba1ec-722a-4724-a692-ef8e82f71dde` |
| 4 | `POST /v1/credits/purchases` | 200 | 8 | `qa-767db46d-b97a-435c-9ad3-1619c6f72b0a` |
| 5 | `GET /v1/credits/balance` | 200 | 28 | `qa-a54c55bc-7e70-4dbd-b936-ab81d2be077a` |
| 6 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-e63f6a5e-2c1c-498d-809b-a98cf1e74be7` |
| 7 | `POST /v1/auth/token` | 401 | 10 | `qa-8643d47c-5ef9-42e0-b9d8-e2125c9ad37f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7019367b-be2a-4fb7-aa6b-6cbdaf01663a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7019367b-be2a-4fb7-aa6b-6cbdaf01663a
Content-Type: application/json

--- request body ---
{"handle":"qa-0da94e93c2e8","displayName":"QA 0da94e93c2e8","password":"****","region":"eu"}

--- response: 201 in 347 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-7019367b-be2a-4fb7-aa6b-6cbdaf01663a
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
Location: /v1/accounts/qa-0da94e93c2e8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_08699893-3d41-40ff-9eea-94ac8ff3cbff","handle":"qa-0da94e93c2e8","displayName":"QA 0da94e93c2e8","region":"eu","role":"user","createdAt":"2026-12-13T16:11:28.126628453Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-46e3155a-05bf-4084-a1cf-59e2936e4423

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46e3155a-05bf-4084-a1cf-59e2936e4423
Content-Type: application/json

--- request body ---
{"handle":"qa-0da94e93c2e8","password":"****"}

--- response: 200 in 85 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-46e3155a-05bf-4084-a1cf-59e2936e4423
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_08699893-3d41-40ff-9eea-94ac8ff3cbff"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-58dba1ec-722a-4724-a692-ef8e82f71dde

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b2df96ecf909409aa70e5f1bea2f1859
X-Correlation-Id: qa-58dba1ec-722a-4724-a692-ef8e82f71dde
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 55 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-58dba1ec-722a-4724-a692-ef8e82f71dde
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
Location: /v1/credits/purchases/pur_54407ec2-4aa3-4c26-a62c-cc18180c2434
Content-Length: 144

{"id":"pur_54407ec2-4aa3-4c26-a62c-cc18180c2434","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.502076040Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-767db46d-b97a-435c-9ad3-1619c6f72b0a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b2df96ecf909409aa70e5f1bea2f1859
X-Correlation-Id: qa-767db46d-b97a-435c-9ad3-1619c6f72b0a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-767db46d-b97a-435c-9ad3-1619c6f72b0a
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
Location: /v1/credits/purchases/pur_54407ec2-4aa3-4c26-a62c-cc18180c2434
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_54407ec2-4aa3-4c26-a62c-cc18180c2434","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:28.502076040Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-a54c55bc-7e70-4dbd-b936-ab81d2be077a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a54c55bc-7e70-4dbd-b936-ab81d2be077a
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-a54c55bc-7e70-4dbd-b936-ab81d2be077a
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

{"balance":15,"currency":"credits","accountId":"acc_08699893-3d41-40ff-9eea-94ac8ff3cbff"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e63f6a5e-2c1c-498d-809b-a98cf1e74be7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e63f6a5e-2c1c-498d-809b-a98cf1e74be7
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e63f6a5e-2c1c-498d-809b-a98cf1e74be7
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
correlation: qa-8643d47c-5ef9-42e0-b9d8-e2125c9ad37f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8643d47c-5ef9-42e0-b9d8-e2125c9ad37f
Content-Type: application/json

--- request body ---
{"handle":"qa-0da94e93c2e8","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8643d47c-5ef9-42e0-b9d8-e2125c9ad37f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8643d47c-5ef9-42e0-b9d8-e2125c9ad37f"}
```
