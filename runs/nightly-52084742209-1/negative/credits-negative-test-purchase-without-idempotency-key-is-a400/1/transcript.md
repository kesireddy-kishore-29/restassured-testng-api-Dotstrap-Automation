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
| 1 | `POST /v1/accounts` | 201 | 469 | `qa-56971412-5ee1-49da-84c2-72c323c815cd` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-bc810858-d27c-4116-8395-8a58a556203d` |
| 3 | `POST /v1/credits/purchases` | 400 | 51 | `qa-73e59092-6cb8-4267-b7bb-81337827033b` |
| 4 | `GET /v1/credits/balance` | 200 | 31 | `qa-24458986-7664-4d11-9c37-01d2ee29def1` |
| 5 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-b3b4f614-1271-46aa-be44-b7cffb177b11` |
| 6 | `POST /v1/auth/token` | 401 | 29 | `qa-30a9f766-1c3f-40ba-a3e1-849ec40af44e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-56971412-5ee1-49da-84c2-72c323c815cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56971412-5ee1-49da-84c2-72c323c815cd
Content-Type: application/json

--- request body ---
{"handle":"qa-23676d56e400","displayName":"QA 23676d56e400","password":"****","region":"eu"}

--- response: 201 in 469 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-56971412-5ee1-49da-84c2-72c323c815cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-23676d56e400
X-Served-Region: eu
Content-Length: 181

{"id":"acc_892b1b57-55bd-41b6-b4ff-d5b61fa12897","handle":"qa-23676d56e400","displayName":"QA 23676d56e400","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.176772303Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bc810858-d27c-4116-8395-8a58a556203d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc810858-d27c-4116-8395-8a58a556203d
Content-Type: application/json

--- request body ---
{"handle":"qa-23676d56e400","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc810858-d27c-4116-8395-8a58a556203d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_892b1b57-55bd-41b6-b4ff-d5b61fa12897"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-73e59092-6cb8-4267-b7bb-81337827033b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73e59092-6cb8-4267-b7bb-81337827033b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 51 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73e59092-6cb8-4267-b7bb-81337827033b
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-73e59092-6cb8-4267-b7bb-81337827033b"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-24458986-7664-4d11-9c37-01d2ee29def1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24458986-7664-4d11-9c37-01d2ee29def1
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-24458986-7664-4d11-9c37-01d2ee29def1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_892b1b57-55bd-41b6-b4ff-d5b61fa12897"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3b4f614-1271-46aa-be44-b7cffb177b11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3b4f614-1271-46aa-be44-b7cffb177b11
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3b4f614-1271-46aa-be44-b7cffb177b11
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-30a9f766-1c3f-40ba-a3e1-849ec40af44e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30a9f766-1c3f-40ba-a3e1-849ec40af44e
Content-Type: application/json

--- request body ---
{"handle":"qa-23676d56e400","password":"****"}

--- response: 401 in 29 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30a9f766-1c3f-40ba-a3e1-849ec40af44e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-30a9f766-1c3f-40ba-a3e1-849ec40af44e"}
```
