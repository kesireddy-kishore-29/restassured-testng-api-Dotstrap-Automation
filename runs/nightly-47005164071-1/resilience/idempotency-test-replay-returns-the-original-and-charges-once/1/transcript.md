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
| 1 | `POST /v1/accounts` | 201 | 323 | `qa-950ba51c-b68d-43b1-a273-5b79bb5b6e7e` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-ddf0f472-2f17-4341-9fa0-b449e2250200` |
| 3 | `POST /v1/credits/purchases` | 201 | 10 | `qa-4ff9752d-c406-4997-8d1b-101b7ecb91d7` |
| 4 | `POST /v1/credits/purchases` | 200 | 18 | `qa-5a077143-2f7d-4119-a36c-a3d6419de70a` |
| 5 | `GET /v1/credits/balance` | 200 | 31 | `qa-41d2a36b-3069-4955-82b2-adfacad2ef35` |
| 6 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-1a6706c1-3279-40c3-9a39-cf50b73cf287` |
| 7 | `POST /v1/auth/token` | 401 | 9 | `qa-f9a5caa8-8a2f-4b67-8b4c-7b2aa07104e6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-950ba51c-b68d-43b1-a273-5b79bb5b6e7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-950ba51c-b68d-43b1-a273-5b79bb5b6e7e
Content-Type: application/json

--- request body ---
{"handle":"qa-8f9ee45ae41c","displayName":"QA 8f9ee45ae41c","password":"****","region":"eu"}

--- response: 201 in 323 ms ---
Date: Thu, 03 Dec 2026 00:40:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-950ba51c-b68d-43b1-a273-5b79bb5b6e7e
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
Location: /v1/accounts/qa-8f9ee45ae41c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8da075b3-1ec4-41cd-bdfc-fc2f0c49cdb5","handle":"qa-8f9ee45ae41c","displayName":"QA 8f9ee45ae41c","region":"eu","role":"user","createdAt":"2026-12-03T00:40:46.941791070Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ddf0f472-2f17-4341-9fa0-b449e2250200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddf0f472-2f17-4341-9fa0-b449e2250200
Content-Type: application/json

--- request body ---
{"handle":"qa-8f9ee45ae41c","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddf0f472-2f17-4341-9fa0-b449e2250200
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8da075b3-1ec4-41cd-bdfc-fc2f0c49cdb5"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4ff9752d-c406-4997-8d1b-101b7ecb91d7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8fa0823fa40d497f8515ed2517bc616b
X-Correlation-Id: qa-4ff9752d-c406-4997-8d1b-101b7ecb91d7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ff9752d-c406-4997-8d1b-101b7ecb91d7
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
Location: /v1/credits/purchases/pur_0208cd04-4d6f-4a5d-80a6-e100c30f0c3c
Content-Length: 144

{"id":"pur_0208cd04-4d6f-4a5d-80a6-e100c30f0c3c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.381372917Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5a077143-2f7d-4119-a36c-a3d6419de70a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8fa0823fa40d497f8515ed2517bc616b
X-Correlation-Id: qa-5a077143-2f7d-4119-a36c-a3d6419de70a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a077143-2f7d-4119-a36c-a3d6419de70a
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
Location: /v1/credits/purchases/pur_0208cd04-4d6f-4a5d-80a6-e100c30f0c3c
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_0208cd04-4d6f-4a5d-80a6-e100c30f0c3c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.381372917Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-41d2a36b-3069-4955-82b2-adfacad2ef35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41d2a36b-3069-4955-82b2-adfacad2ef35
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-41d2a36b-3069-4955-82b2-adfacad2ef35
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

{"balance":15,"currency":"credits","accountId":"acc_8da075b3-1ec4-41cd-bdfc-fc2f0c49cdb5"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a6706c1-3279-40c3-9a39-cf50b73cf287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a6706c1-3279-40c3-9a39-cf50b73cf287
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a6706c1-3279-40c3-9a39-cf50b73cf287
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
correlation: qa-f9a5caa8-8a2f-4b67-8b4c-7b2aa07104e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9a5caa8-8a2f-4b67-8b4c-7b2aa07104e6
Content-Type: application/json

--- request body ---
{"handle":"qa-8f9ee45ae41c","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9a5caa8-8a2f-4b67-8b4c-7b2aa07104e6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f9a5caa8-8a2f-4b67-8b4c-7b2aa07104e6"}
```
