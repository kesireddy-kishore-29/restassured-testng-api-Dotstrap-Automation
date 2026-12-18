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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-aaca8f8d-e158-4f38-822f-3c00c669e1a5` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-07fb676c-f902-4f37-a00a-66b2977bbd5d` |
| 3 | `POST /v1/credits/purchases` | 400 | 13 | `qa-e0052bdf-f38a-4a3f-a2b8-c47ed0e5b6ab` |
| 4 | `GET /v1/credits/balance` | 200 | 7 | `qa-5314d07a-5b6f-421c-8968-4d49b444d17c` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-00ff8b0a-e25e-47ee-bad6-fdcc2c10ea8e` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-aaddc341-0f03-45a7-944d-42f142d35edc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aaca8f8d-e158-4f38-822f-3c00c669e1a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaca8f8d-e158-4f38-822f-3c00c669e1a5
Content-Type: application/json

--- request body ---
{"handle":"qa-372497ca1f7d","displayName":"QA 372497ca1f7d","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaca8f8d-e158-4f38-822f-3c00c669e1a5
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
Location: /v1/accounts/qa-372497ca1f7d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a3dfcfb-2f6c-422e-8eb6-005434a07b6b","handle":"qa-372497ca1f7d","displayName":"QA 372497ca1f7d","region":"eu","role":"user","createdAt":"2026-12-15T21:50:26.856181519Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-07fb676c-f902-4f37-a00a-66b2977bbd5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07fb676c-f902-4f37-a00a-66b2977bbd5d
Content-Type: application/json

--- request body ---
{"handle":"qa-372497ca1f7d","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-07fb676c-f902-4f37-a00a-66b2977bbd5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a3dfcfb-2f6c-422e-8eb6-005434a07b6b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e0052bdf-f38a-4a3f-a2b8-c47ed0e5b6ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0052bdf-f38a-4a3f-a2b8-c47ed0e5b6ab
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0052bdf-f38a-4a3f-a2b8-c47ed0e5b6ab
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-e0052bdf-f38a-4a3f-a2b8-c47ed0e5b6ab"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-5314d07a-5b6f-421c-8968-4d49b444d17c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5314d07a-5b6f-421c-8968-4d49b444d17c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-5314d07a-5b6f-421c-8968-4d49b444d17c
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

{"balance":5,"currency":"credits","accountId":"acc_3a3dfcfb-2f6c-422e-8eb6-005434a07b6b"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00ff8b0a-e25e-47ee-bad6-fdcc2c10ea8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00ff8b0a-e25e-47ee-bad6-fdcc2c10ea8e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00ff8b0a-e25e-47ee-bad6-fdcc2c10ea8e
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
correlation: qa-aaddc341-0f03-45a7-944d-42f142d35edc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaddc341-0f03-45a7-944d-42f142d35edc
Content-Type: application/json

--- request body ---
{"handle":"qa-372497ca1f7d","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aaddc341-0f03-45a7-944d-42f142d35edc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aaddc341-0f03-45a7-944d-42f142d35edc"}
```
