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
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-4604a107-058a-48a0-b5ed-49b85594a167` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-12b1bbe0-4811-4858-8fc8-c6dd0c039911` |
| 3 | `POST /v1/credits/purchases` | 400 | 17 | `qa-65f3ddf5-4e0f-4331-9862-56f2f6486903` |
| 4 | `GET /v1/credits/balance` | 200 | 19 | `qa-5563d781-d18e-44e5-91b9-6af3ee2f1203` |
| 5 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-4c992b51-e632-4178-a23d-1ccad05acc4e` |
| 6 | `POST /v1/auth/token` | 401 | 11 | `qa-fea53ba1-5d62-4234-a1f5-a12693268db9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4604a107-058a-48a0-b5ed-49b85594a167

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4604a107-058a-48a0-b5ed-49b85594a167
Content-Type: application/json

--- request body ---
{"handle":"qa-07c27e4f8025","displayName":"QA 07c27e4f8025","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4604a107-058a-48a0-b5ed-49b85594a167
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
Location: /v1/accounts/qa-07c27e4f8025
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b33e0a80-409e-4084-bc78-4838e9a8dd42","handle":"qa-07c27e4f8025","displayName":"QA 07c27e4f8025","region":"eu","role":"user","createdAt":"2026-12-03T00:40:53.323074810Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-12b1bbe0-4811-4858-8fc8-c6dd0c039911

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12b1bbe0-4811-4858-8fc8-c6dd0c039911
Content-Type: application/json

--- request body ---
{"handle":"qa-07c27e4f8025","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-12b1bbe0-4811-4858-8fc8-c6dd0c039911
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b33e0a80-409e-4084-bc78-4838e9a8dd42"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-65f3ddf5-4e0f-4331-9862-56f2f6486903

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65f3ddf5-4e0f-4331-9862-56f2f6486903
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65f3ddf5-4e0f-4331-9862-56f2f6486903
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-65f3ddf5-4e0f-4331-9862-56f2f6486903"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-5563d781-d18e-44e5-91b9-6af3ee2f1203

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5563d781-d18e-44e5-91b9-6af3ee2f1203
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5563d781-d18e-44e5-91b9-6af3ee2f1203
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

{"balance":5,"currency":"credits","accountId":"acc_b33e0a80-409e-4084-bc78-4838e9a8dd42"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c992b51-e632-4178-a23d-1ccad05acc4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c992b51-e632-4178-a23d-1ccad05acc4e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c992b51-e632-4178-a23d-1ccad05acc4e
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
correlation: qa-fea53ba1-5d62-4234-a1f5-a12693268db9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fea53ba1-5d62-4234-a1f5-a12693268db9
Content-Type: application/json

--- request body ---
{"handle":"qa-07c27e4f8025","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fea53ba1-5d62-4234-a1f5-a12693268db9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fea53ba1-5d62-4234-a1f5-a12693268db9"}
```
