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
| 1 | `POST /v1/accounts` | 201 | 467 | `qa-0f3f8d69-9a8d-4fd5-be9b-963ea1431a4e` |
| 2 | `POST /v1/auth/token` | 200 | 86 | `qa-7dfc2d99-06ae-4d75-ae69-b651eb1b4d3f` |
| 3 | `POST /v1/credits/purchases` | 201 | 64 | `qa-55fda7d9-ded9-45d0-97d6-21d8edebbb0f` |
| 4 | `POST /v1/credits/purchases` | 200 | 19 | `qa-afb3cb7b-00b7-4786-9152-f69b915b256e` |
| 5 | `GET /v1/credits/balance` | 200 | 46 | `qa-f28793f1-acea-4395-bec5-0588d602609b` |
| 6 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-bc60f597-8e6c-43f4-b5ab-f236a5b439a3` |
| 7 | `POST /v1/auth/token` | 401 | 15 | `qa-90be4e13-5b7d-433b-b339-b81b15c7d828` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0f3f8d69-9a8d-4fd5-be9b-963ea1431a4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f3f8d69-9a8d-4fd5-be9b-963ea1431a4e
Content-Type: application/json

--- request body ---
{"handle":"qa-a4ba05032d63","displayName":"QA a4ba05032d63","password":"****","region":"eu"}

--- response: 201 in 467 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f3f8d69-9a8d-4fd5-be9b-963ea1431a4e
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
Location: /v1/accounts/qa-a4ba05032d63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e92fa6b-957e-4c1b-95ed-16087255aec7","handle":"qa-a4ba05032d63","displayName":"QA a4ba05032d63","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.474822744Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7dfc2d99-06ae-4d75-ae69-b651eb1b4d3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dfc2d99-06ae-4d75-ae69-b651eb1b4d3f
Content-Type: application/json

--- request body ---
{"handle":"qa-a4ba05032d63","password":"****"}

--- response: 200 in 86 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dfc2d99-06ae-4d75-ae69-b651eb1b4d3f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e92fa6b-957e-4c1b-95ed-16087255aec7"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-55fda7d9-ded9-45d0-97d6-21d8edebbb0f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c6212f76c8ef491aabe4b9605cb7402a
X-Correlation-Id: qa-55fda7d9-ded9-45d0-97d6-21d8edebbb0f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 64 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-55fda7d9-ded9-45d0-97d6-21d8edebbb0f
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
Location: /v1/credits/purchases/pur_6e220533-e288-47f1-8580-25d73b40e40f
Content-Length: 144

{"id":"pur_6e220533-e288-47f1-8580-25d73b40e40f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.090955134Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-afb3cb7b-00b7-4786-9152-f69b915b256e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c6212f76c8ef491aabe4b9605cb7402a
X-Correlation-Id: qa-afb3cb7b-00b7-4786-9152-f69b915b256e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-afb3cb7b-00b7-4786-9152-f69b915b256e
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
Location: /v1/credits/purchases/pur_6e220533-e288-47f1-8580-25d73b40e40f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_6e220533-e288-47f1-8580-25d73b40e40f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.090955134Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f28793f1-acea-4395-bec5-0588d602609b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f28793f1-acea-4395-bec5-0588d602609b
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f28793f1-acea-4395-bec5-0588d602609b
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

{"balance":15,"currency":"credits","accountId":"acc_4e92fa6b-957e-4c1b-95ed-16087255aec7"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc60f597-8e6c-43f4-b5ab-f236a5b439a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc60f597-8e6c-43f4-b5ab-f236a5b439a3
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc60f597-8e6c-43f4-b5ab-f236a5b439a3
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
correlation: qa-90be4e13-5b7d-433b-b339-b81b15c7d828

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90be4e13-5b7d-433b-b339-b81b15c7d828
Content-Type: application/json

--- request body ---
{"handle":"qa-a4ba05032d63","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90be4e13-5b7d-433b-b339-b81b15c7d828
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-90be4e13-5b7d-433b-b339-b81b15c7d828"}
```
