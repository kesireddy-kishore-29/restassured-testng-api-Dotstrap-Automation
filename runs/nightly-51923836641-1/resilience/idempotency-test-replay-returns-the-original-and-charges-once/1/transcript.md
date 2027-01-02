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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-74f22b28-f48a-47be-a264-e152478a7196` |
| 2 | `POST /v1/auth/token` | 200 | 7 | `qa-8b63976a-712f-4d12-a2c0-823165e56cdc` |
| 3 | `POST /v1/credits/purchases` | 201 | 8 | `qa-d746a65f-519f-4326-9990-ae88a5bc4616` |
| 4 | `POST /v1/credits/purchases` | 200 | 5 | `qa-4f0bce3b-bd70-45b1-ab3a-ef7700f4d9cd` |
| 5 | `GET /v1/credits/balance` | 200 | 4 | `qa-0c63478b-8171-4eb7-bc5f-ee14e256291a` |
| 6 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-4db88fe2-7d94-4b27-bcfb-eacd73566621` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-96e21a66-cf8f-464b-9603-f1830ee00c7c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-74f22b28-f48a-47be-a264-e152478a7196

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74f22b28-f48a-47be-a264-e152478a7196
Content-Type: application/json

--- request body ---
{"handle":"qa-b5ae349dbcf5","displayName":"QA b5ae349dbcf5","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-74f22b28-f48a-47be-a264-e152478a7196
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
Location: /v1/accounts/qa-b5ae349dbcf5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01157ecd-e82c-4bd2-9cb2-e8796f1481a1","handle":"qa-b5ae349dbcf5","displayName":"QA b5ae349dbcf5","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.820637850Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8b63976a-712f-4d12-a2c0-823165e56cdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b63976a-712f-4d12-a2c0-823165e56cdc
Content-Type: application/json

--- request body ---
{"handle":"qa-b5ae349dbcf5","password":"****"}

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b63976a-712f-4d12-a2c0-823165e56cdc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01157ecd-e82c-4bd2-9cb2-e8796f1481a1"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d746a65f-519f-4326-9990-ae88a5bc4616

--- request headers ---
Accept: application/json
Idempotency-Key: qa-17b682f3f0a7411fa972545cd615012b
X-Correlation-Id: qa-d746a65f-519f-4326-9990-ae88a5bc4616
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d746a65f-519f-4326-9990-ae88a5bc4616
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
Location: /v1/credits/purchases/pur_ca54cff0-dab5-4e5e-840f-741dea3c1805
Content-Length: 144

{"id":"pur_ca54cff0-dab5-4e5e-840f-741dea3c1805","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.845705777Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4f0bce3b-bd70-45b1-ab3a-ef7700f4d9cd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-17b682f3f0a7411fa972545cd615012b
X-Correlation-Id: qa-4f0bce3b-bd70-45b1-ab3a-ef7700f4d9cd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f0bce3b-bd70-45b1-ab3a-ef7700f4d9cd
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
Location: /v1/credits/purchases/pur_ca54cff0-dab5-4e5e-840f-741dea3c1805
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ca54cff0-dab5-4e5e-840f-741dea3c1805","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.845705777Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-0c63478b-8171-4eb7-bc5f-ee14e256291a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c63478b-8171-4eb7-bc5f-ee14e256291a
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c63478b-8171-4eb7-bc5f-ee14e256291a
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

{"balance":15,"currency":"credits","accountId":"acc_01157ecd-e82c-4bd2-9cb2-e8796f1481a1"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4db88fe2-7d94-4b27-bcfb-eacd73566621

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4db88fe2-7d94-4b27-bcfb-eacd73566621
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4db88fe2-7d94-4b27-bcfb-eacd73566621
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
correlation: qa-96e21a66-cf8f-464b-9603-f1830ee00c7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96e21a66-cf8f-464b-9603-f1830ee00c7c
Content-Type: application/json

--- request body ---
{"handle":"qa-b5ae349dbcf5","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96e21a66-cf8f-464b-9603-f1830ee00c7c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96e21a66-cf8f-464b-9603-f1830ee00c7c"}
```
