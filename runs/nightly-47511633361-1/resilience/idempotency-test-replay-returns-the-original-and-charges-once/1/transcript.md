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
| 1 | `POST /v1/accounts` | 201 | 345 | `qa-602cfa69-c4ff-442b-9903-e32d813690e9` |
| 2 | `POST /v1/auth/token` | 200 | 54 | `qa-8d5db4b6-b8d0-4e06-ab46-4c844c3d3849` |
| 3 | `POST /v1/credits/purchases` | 201 | 39 | `qa-ab43490a-9ffb-4ee1-889c-fde570d8119e` |
| 4 | `POST /v1/credits/purchases` | 200 | 19 | `qa-cce47633-9736-405c-8979-b3abee8bbcff` |
| 5 | `GET /v1/credits/balance` | 200 | 30 | `qa-cbf3c812-9882-4fb6-b7f1-839652d1efac` |
| 6 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-27267a7e-9000-463d-96c2-d7b2486e0230` |
| 7 | `POST /v1/auth/token` | 401 | 12 | `qa-05145678-b6b7-417d-8fea-39840a36a3a3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-602cfa69-c4ff-442b-9903-e32d813690e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-602cfa69-c4ff-442b-9903-e32d813690e9
Content-Type: application/json

--- request body ---
{"handle":"qa-3005480ae541","displayName":"QA 3005480ae541","password":"****","region":"eu"}

--- response: 201 in 345 ms ---
Date: Sat, 05 Dec 2026 10:53:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-602cfa69-c4ff-442b-9903-e32d813690e9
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
Location: /v1/accounts/qa-3005480ae541
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b926ce6-d419-44d6-b259-96501ea98798","handle":"qa-3005480ae541","displayName":"QA 3005480ae541","region":"eu","role":"user","createdAt":"2026-12-05T10:53:41.757028992Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8d5db4b6-b8d0-4e06-ab46-4c844c3d3849

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d5db4b6-b8d0-4e06-ab46-4c844c3d3849
Content-Type: application/json

--- request body ---
{"handle":"qa-3005480ae541","password":"****"}

--- response: 200 in 54 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d5db4b6-b8d0-4e06-ab46-4c844c3d3849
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b926ce6-d419-44d6-b259-96501ea98798"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ab43490a-9ffb-4ee1-889c-fde570d8119e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9770fa0cb39548eea0c185bcba4c3440
X-Correlation-Id: qa-ab43490a-9ffb-4ee1-889c-fde570d8119e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab43490a-9ffb-4ee1-889c-fde570d8119e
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
Location: /v1/credits/purchases/pur_c434d6ad-b8d9-4463-8883-c3876f6a796a
Content-Length: 144

{"id":"pur_c434d6ad-b8d9-4463-8883-c3876f6a796a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.193223124Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cce47633-9736-405c-8979-b3abee8bbcff

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9770fa0cb39548eea0c185bcba4c3440
X-Correlation-Id: qa-cce47633-9736-405c-8979-b3abee8bbcff
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-cce47633-9736-405c-8979-b3abee8bbcff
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
Location: /v1/credits/purchases/pur_c434d6ad-b8d9-4463-8883-c3876f6a796a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c434d6ad-b8d9-4463-8883-c3876f6a796a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.193223124Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-cbf3c812-9882-4fb6-b7f1-839652d1efac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbf3c812-9882-4fb6-b7f1-839652d1efac
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbf3c812-9882-4fb6-b7f1-839652d1efac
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

{"balance":15,"currency":"credits","accountId":"acc_6b926ce6-d419-44d6-b259-96501ea98798"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27267a7e-9000-463d-96c2-d7b2486e0230

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27267a7e-9000-463d-96c2-d7b2486e0230
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27267a7e-9000-463d-96c2-d7b2486e0230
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
correlation: qa-05145678-b6b7-417d-8fea-39840a36a3a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05145678-b6b7-417d-8fea-39840a36a3a3
Content-Type: application/json

--- request body ---
{"handle":"qa-3005480ae541","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05145678-b6b7-417d-8fea-39840a36a3a3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-05145678-b6b7-417d-8fea-39840a36a3a3"}
```
