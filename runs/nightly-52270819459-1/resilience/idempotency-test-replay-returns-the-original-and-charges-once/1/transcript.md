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
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-5cca327b-069b-48e1-9a8c-798bf9667de9` |
| 2 | `POST /v1/auth/token` | 200 | 8 | `qa-282e9e64-52e2-4413-a6a3-ef31fe8a13ed` |
| 3 | `POST /v1/credits/purchases` | 201 | 5 | `qa-b334f36b-99ec-41db-9839-c89e3ff58d68` |
| 4 | `POST /v1/credits/purchases` | 200 | 7 | `qa-55144ae8-c884-493a-bc6e-1db8413ff3df` |
| 5 | `GET /v1/credits/balance` | 200 | 4 | `qa-f36991e9-efa7-41ed-a6aa-024c035c6e26` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-70c3b367-51b5-4655-832e-00a1c7b06633` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-33c5c3ca-6485-4a34-96ad-92aa5432a323` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5cca327b-069b-48e1-9a8c-798bf9667de9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cca327b-069b-48e1-9a8c-798bf9667de9
Content-Type: application/json

--- request body ---
{"handle":"qa-bbb133c2be26","displayName":"QA bbb133c2be26","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cca327b-069b-48e1-9a8c-798bf9667de9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-bbb133c2be26
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d7b58abd-1284-4beb-9d76-7bd114dd5dfc","handle":"qa-bbb133c2be26","displayName":"QA bbb133c2be26","region":"eu","role":"user","createdAt":"2026-12-28T09:57:29.854709240Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-282e9e64-52e2-4413-a6a3-ef31fe8a13ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-282e9e64-52e2-4413-a6a3-ef31fe8a13ed
Content-Type: application/json

--- request body ---
{"handle":"qa-bbb133c2be26","password":"****"}

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-282e9e64-52e2-4413-a6a3-ef31fe8a13ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d7b58abd-1284-4beb-9d76-7bd114dd5dfc"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b334f36b-99ec-41db-9839-c89e3ff58d68

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c4368c663a1740619b037538ab9338ea
X-Correlation-Id: qa-b334f36b-99ec-41db-9839-c89e3ff58d68
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-b334f36b-99ec-41db-9839-c89e3ff58d68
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
Location: /v1/credits/purchases/pur_c0be7b88-4a7b-41e9-9ac2-fccfdc6b0d39
Content-Length: 144

{"id":"pur_c0be7b88-4a7b-41e9-9ac2-fccfdc6b0d39","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.879737528Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-55144ae8-c884-493a-bc6e-1db8413ff3df

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c4368c663a1740619b037538ab9338ea
X-Correlation-Id: qa-55144ae8-c884-493a-bc6e-1db8413ff3df
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-55144ae8-c884-493a-bc6e-1db8413ff3df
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
Location: /v1/credits/purchases/pur_c0be7b88-4a7b-41e9-9ac2-fccfdc6b0d39
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c0be7b88-4a7b-41e9-9ac2-fccfdc6b0d39","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.879737528Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f36991e9-efa7-41ed-a6aa-024c035c6e26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f36991e9-efa7-41ed-a6aa-024c035c6e26
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-f36991e9-efa7-41ed-a6aa-024c035c6e26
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

{"balance":15,"currency":"credits","accountId":"acc_d7b58abd-1284-4beb-9d76-7bd114dd5dfc"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70c3b367-51b5-4655-832e-00a1c7b06633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70c3b367-51b5-4655-832e-00a1c7b06633
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70c3b367-51b5-4655-832e-00a1c7b06633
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
correlation: qa-33c5c3ca-6485-4a34-96ad-92aa5432a323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33c5c3ca-6485-4a34-96ad-92aa5432a323
Content-Type: application/json

--- request body ---
{"handle":"qa-bbb133c2be26","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33c5c3ca-6485-4a34-96ad-92aa5432a323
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-33c5c3ca-6485-4a34-96ad-92aa5432a323"}
```
