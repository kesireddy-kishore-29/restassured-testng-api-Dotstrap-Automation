# Transcript: A purchase without an Idempotency-Key is refused with 400

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#purchaseWithoutIdempotencyKeyIsA400` |
| Features | FEAT-IDEMP-03, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-c3c8d3a6-77f4-444e-95ef-7d03086dcdfd` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-4cd779bf-040b-4a72-83f5-471a8aba3432` |
| 3 | `POST /v1/credits/purchases` | 400 | 19 | `qa-604d020e-2555-4df7-943c-55bd0ad3a60f` |
| 4 | `GET /v1/credits/balance` | 200 | 12 | `qa-7d5d77cb-5c6c-4dc3-b073-402820d0f46f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-b3fe1470-9957-41a6-bcbe-cfd8bfa1067d` |
| 6 | `POST /v1/auth/token` | 401 | 9 | `qa-03be6e3c-1ca9-4d98-bec2-58525c024cc8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c3c8d3a6-77f4-444e-95ef-7d03086dcdfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3c8d3a6-77f4-444e-95ef-7d03086dcdfd
Content-Type: application/json

--- request body ---
{"handle":"qa-cf83bf2d66ec","displayName":"QA cf83bf2d66ec","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3c8d3a6-77f4-444e-95ef-7d03086dcdfd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Location: /v1/accounts/qa-cf83bf2d66ec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1318be0-fe85-41a2-8576-a405882bf32f","handle":"qa-cf83bf2d66ec","displayName":"QA cf83bf2d66ec","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.768842699Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4cd779bf-040b-4a72-83f5-471a8aba3432

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cd779bf-040b-4a72-83f5-471a8aba3432
Content-Type: application/json

--- request body ---
{"handle":"qa-cf83bf2d66ec","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cd779bf-040b-4a72-83f5-471a8aba3432
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1318be0-fe85-41a2-8576-a405882bf32f"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-604d020e-2555-4df7-943c-55bd0ad3a60f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-604d020e-2555-4df7-943c-55bd0ad3a60f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 19 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-604d020e-2555-4df7-943c-55bd0ad3a60f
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
Content-Length: 319

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-604d020e-2555-4df7-943c-55bd0ad3a60f"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-7d5d77cb-5c6c-4dc3-b073-402820d0f46f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d5d77cb-5c6c-4dc3-b073-402820d0f46f
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d5d77cb-5c6c-4dc3-b073-402820d0f46f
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
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_a1318be0-fe85-41a2-8576-a405882bf32f"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3fe1470-9957-41a6-bcbe-cfd8bfa1067d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3fe1470-9957-41a6-bcbe-cfd8bfa1067d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3fe1470-9957-41a6-bcbe-cfd8bfa1067d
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-03be6e3c-1ca9-4d98-bec2-58525c024cc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03be6e3c-1ca9-4d98-bec2-58525c024cc8
Content-Type: application/json

--- request body ---
{"handle":"qa-cf83bf2d66ec","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03be6e3c-1ca9-4d98-bec2-58525c024cc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03be6e3c-1ca9-4d98-bec2-58525c024cc8"}
```
