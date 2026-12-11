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
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-415eb704-1a5d-4265-ba4f-caf7b90ee786` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-5f3b1ae9-be8d-426a-8ab8-90f285d6f133` |
| 3 | `POST /v1/credits/purchases` | 400 | 6 | `qa-e538c0e3-c20d-437c-96ed-9a9afe03b340` |
| 4 | `GET /v1/credits/balance` | 200 | 9 | `qa-26eff348-18bf-40fd-ad31-09e9fedb0546` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-318b0384-a5dd-4920-bfdf-f3d3d5517413` |
| 6 | `POST /v1/auth/token` | 401 | 10 | `qa-40a3288f-8f99-4e6b-ad33-e8e59706a047` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-415eb704-1a5d-4265-ba4f-caf7b90ee786

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-415eb704-1a5d-4265-ba4f-caf7b90ee786
Content-Type: application/json

--- request body ---
{"handle":"qa-011e9ca5aa7b","displayName":"QA 011e9ca5aa7b","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-415eb704-1a5d-4265-ba4f-caf7b90ee786
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-011e9ca5aa7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01db64b4-f809-4eed-9dc9-6f21b9d92935","handle":"qa-011e9ca5aa7b","displayName":"QA 011e9ca5aa7b","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.207932672Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5f3b1ae9-be8d-426a-8ab8-90f285d6f133

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f3b1ae9-be8d-426a-8ab8-90f285d6f133
Content-Type: application/json

--- request body ---
{"handle":"qa-011e9ca5aa7b","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f3b1ae9-be8d-426a-8ab8-90f285d6f133
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01db64b4-f809-4eed-9dc9-6f21b9d92935"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e538c0e3-c20d-437c-96ed-9a9afe03b340

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e538c0e3-c20d-437c-96ed-9a9afe03b340
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e538c0e3-c20d-437c-96ed-9a9afe03b340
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-e538c0e3-c20d-437c-96ed-9a9afe03b340"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-26eff348-18bf-40fd-ad31-09e9fedb0546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26eff348-18bf-40fd-ad31-09e9fedb0546
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-26eff348-18bf-40fd-ad31-09e9fedb0546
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

{"balance":5,"currency":"credits","accountId":"acc_01db64b4-f809-4eed-9dc9-6f21b9d92935"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-318b0384-a5dd-4920-bfdf-f3d3d5517413

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-318b0384-a5dd-4920-bfdf-f3d3d5517413
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-318b0384-a5dd-4920-bfdf-f3d3d5517413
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
correlation: qa-40a3288f-8f99-4e6b-ad33-e8e59706a047

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40a3288f-8f99-4e6b-ad33-e8e59706a047
Content-Type: application/json

--- request body ---
{"handle":"qa-011e9ca5aa7b","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40a3288f-8f99-4e6b-ad33-e8e59706a047
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40a3288f-8f99-4e6b-ad33-e8e59706a047"}
```
