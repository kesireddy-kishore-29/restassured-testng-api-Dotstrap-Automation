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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-561af49e-47e7-4fb5-9070-72002f251f39` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-11125d8a-56e2-4ead-9a33-0260f269442e` |
| 3 | `POST /v1/credits/purchases` | 400 | 26 | `qa-503d8655-e891-4e63-97fe-301582b7b8f1` |
| 4 | `GET /v1/credits/balance` | 200 | 22 | `qa-626df3da-1bc6-4688-8d9f-6f3aea325f2a` |
| 5 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-8e913adb-c2b3-4cee-bf74-1769928c0381` |
| 6 | `POST /v1/auth/token` | 401 | 14 | `qa-3a519db2-aaa6-4e3d-a1f4-c20e89fa1d03` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-561af49e-47e7-4fb5-9070-72002f251f39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-561af49e-47e7-4fb5-9070-72002f251f39
Content-Type: application/json

--- request body ---
{"handle":"qa-fb1ff92311db","displayName":"QA fb1ff92311db","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-561af49e-47e7-4fb5-9070-72002f251f39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-fb1ff92311db
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46b0eb07-3672-4356-b3ac-025075b45895","handle":"qa-fb1ff92311db","displayName":"QA fb1ff92311db","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.895285891Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-11125d8a-56e2-4ead-9a33-0260f269442e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11125d8a-56e2-4ead-9a33-0260f269442e
Content-Type: application/json

--- request body ---
{"handle":"qa-fb1ff92311db","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-11125d8a-56e2-4ead-9a33-0260f269442e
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46b0eb07-3672-4356-b3ac-025075b45895"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-503d8655-e891-4e63-97fe-301582b7b8f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-503d8655-e891-4e63-97fe-301582b7b8f1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-503d8655-e891-4e63-97fe-301582b7b8f1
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-503d8655-e891-4e63-97fe-301582b7b8f1"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-626df3da-1bc6-4688-8d9f-6f3aea325f2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-626df3da-1bc6-4688-8d9f-6f3aea325f2a
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-626df3da-1bc6-4688-8d9f-6f3aea325f2a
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

{"balance":5,"currency":"credits","accountId":"acc_46b0eb07-3672-4356-b3ac-025075b45895"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e913adb-c2b3-4cee-bf74-1769928c0381

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e913adb-c2b3-4cee-bf74-1769928c0381
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e913adb-c2b3-4cee-bf74-1769928c0381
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
correlation: qa-3a519db2-aaa6-4e3d-a1f4-c20e89fa1d03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a519db2-aaa6-4e3d-a1f4-c20e89fa1d03
Content-Type: application/json

--- request body ---
{"handle":"qa-fb1ff92311db","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a519db2-aaa6-4e3d-a1f4-c20e89fa1d03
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3a519db2-aaa6-4e3d-a1f4-c20e89fa1d03"}
```
