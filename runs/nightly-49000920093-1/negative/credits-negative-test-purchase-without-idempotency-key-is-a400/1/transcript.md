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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-0ef98582-6bac-4890-833b-a09359704d03` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-0c746bf5-e66b-4eba-8563-84c082ec81b6` |
| 3 | `POST /v1/credits/purchases` | 400 | 15 | `qa-3bcb750f-8199-4768-a2fd-5fe8cf3b7e10` |
| 4 | `GET /v1/credits/balance` | 200 | 16 | `qa-dcd6712c-1df0-44f7-aab6-2b2bae3c9c13` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-2cfb1461-0915-46bf-b709-f45c95caace6` |
| 6 | `POST /v1/auth/token` | 401 | 12 | `qa-2de6ee03-40a1-456d-bef5-a9facc15da51` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0ef98582-6bac-4890-833b-a09359704d03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ef98582-6bac-4890-833b-a09359704d03
Content-Type: application/json

--- request body ---
{"handle":"qa-1cf417b7e8ad","displayName":"QA 1cf417b7e8ad","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ef98582-6bac-4890-833b-a09359704d03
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
Location: /v1/accounts/qa-1cf417b7e8ad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_658b916f-1fab-402c-9b49-74c3d323c333","handle":"qa-1cf417b7e8ad","displayName":"QA 1cf417b7e8ad","region":"eu","role":"user","createdAt":"2026-12-12T17:00:13.301025773Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0c746bf5-e66b-4eba-8563-84c082ec81b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c746bf5-e66b-4eba-8563-84c082ec81b6
Content-Type: application/json

--- request body ---
{"handle":"qa-1cf417b7e8ad","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c746bf5-e66b-4eba-8563-84c082ec81b6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_658b916f-1fab-402c-9b49-74c3d323c333"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3bcb750f-8199-4768-a2fd-5fe8cf3b7e10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bcb750f-8199-4768-a2fd-5fe8cf3b7e10
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3bcb750f-8199-4768-a2fd-5fe8cf3b7e10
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-3bcb750f-8199-4768-a2fd-5fe8cf3b7e10"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-dcd6712c-1df0-44f7-aab6-2b2bae3c9c13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcd6712c-1df0-44f7-aab6-2b2bae3c9c13
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcd6712c-1df0-44f7-aab6-2b2bae3c9c13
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

{"balance":5,"currency":"credits","accountId":"acc_658b916f-1fab-402c-9b49-74c3d323c333"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cfb1461-0915-46bf-b709-f45c95caace6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cfb1461-0915-46bf-b709-f45c95caace6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cfb1461-0915-46bf-b709-f45c95caace6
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
correlation: qa-2de6ee03-40a1-456d-bef5-a9facc15da51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2de6ee03-40a1-456d-bef5-a9facc15da51
Content-Type: application/json

--- request body ---
{"handle":"qa-1cf417b7e8ad","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2de6ee03-40a1-456d-bef5-a9facc15da51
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2de6ee03-40a1-456d-bef5-a9facc15da51"}
```
