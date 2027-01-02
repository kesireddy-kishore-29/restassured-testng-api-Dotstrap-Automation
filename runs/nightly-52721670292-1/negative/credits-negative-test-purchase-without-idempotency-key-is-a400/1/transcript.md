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
| 1 | `POST /v1/accounts` | 201 | 456 | `qa-ddd62067-02e5-4450-bf8d-d4253084ee2a` |
| 2 | `POST /v1/auth/token` | 200 | 65 | `qa-b2bf9bf1-df6c-499d-be13-784e822d1872` |
| 3 | `POST /v1/credits/purchases` | 400 | 54 | `qa-060be0a4-bbf8-4184-9822-e864ef021596` |
| 4 | `GET /v1/credits/balance` | 200 | 15 | `qa-171ee364-09ab-4f06-8f6d-624f8de443ec` |
| 5 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-9873a015-0585-4dce-af76-7f39bcbf7e76` |
| 6 | `POST /v1/auth/token` | 401 | 12 | `qa-33b3947e-6c5e-4556-897e-bac4b8b94d87` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ddd62067-02e5-4450-bf8d-d4253084ee2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddd62067-02e5-4450-bf8d-d4253084ee2a
Content-Type: application/json

--- request body ---
{"handle":"qa-6fb03b8fd84f","displayName":"QA 6fb03b8fd84f","password":"****","region":"eu"}

--- response: 201 in 456 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddd62067-02e5-4450-bf8d-d4253084ee2a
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
Location: /v1/accounts/qa-6fb03b8fd84f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae800060-8d07-4c17-977f-fdfe053ae00b","handle":"qa-6fb03b8fd84f","displayName":"QA 6fb03b8fd84f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.979118059Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b2bf9bf1-df6c-499d-be13-784e822d1872

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2bf9bf1-df6c-499d-be13-784e822d1872
Content-Type: application/json

--- request body ---
{"handle":"qa-6fb03b8fd84f","password":"****"}

--- response: 200 in 65 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2bf9bf1-df6c-499d-be13-784e822d1872
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae800060-8d07-4c17-977f-fdfe053ae00b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-060be0a4-bbf8-4184-9822-e864ef021596

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-060be0a4-bbf8-4184-9822-e864ef021596
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 54 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-060be0a4-bbf8-4184-9822-e864ef021596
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-060be0a4-bbf8-4184-9822-e864ef021596"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-171ee364-09ab-4f06-8f6d-624f8de443ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-171ee364-09ab-4f06-8f6d-624f8de443ec
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-171ee364-09ab-4f06-8f6d-624f8de443ec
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

{"balance":5,"currency":"credits","accountId":"acc_ae800060-8d07-4c17-977f-fdfe053ae00b"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9873a015-0585-4dce-af76-7f39bcbf7e76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9873a015-0585-4dce-af76-7f39bcbf7e76
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9873a015-0585-4dce-af76-7f39bcbf7e76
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
correlation: qa-33b3947e-6c5e-4556-897e-bac4b8b94d87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33b3947e-6c5e-4556-897e-bac4b8b94d87
Content-Type: application/json

--- request body ---
{"handle":"qa-6fb03b8fd84f","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33b3947e-6c5e-4556-897e-bac4b8b94d87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-33b3947e-6c5e-4556-897e-bac4b8b94d87"}
```
