# Transcript: Same key + different body is a 409 and charges nothing

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#reusingAKeyForADifferentPurchaseIsRefused` |
| Features | FEAT-IDEMP-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 465 | `qa-5ea5025d-72a4-4570-8e0d-a2491f85282f` |
| 2 | `POST /v1/auth/token` | 200 | 55 | `qa-73b843c1-b37b-4bc3-87e8-cf00105d1114` |
| 3 | `POST /v1/credits/purchases` | 201 | 61 | `qa-cc9fda04-a035-45b7-98ea-443798d64dc2` |
| 4 | `POST /v1/credits/purchases` | 409 | 49 | `qa-ba56e51c-2064-47c9-afe5-084d006231ce` |
| 5 | `GET /v1/credits/balance` | 200 | 8 | `qa-54782269-9e75-46db-9919-f24f3804c201` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e56d0d00-5038-41d5-b25e-1a969c72eb93` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-a18960c7-b345-435f-8300-eae7f6130036` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ea5025d-72a4-4570-8e0d-a2491f85282f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ea5025d-72a4-4570-8e0d-a2491f85282f
Content-Type: application/json

--- request body ---
{"handle":"qa-8ba9c40fa6e3","displayName":"QA 8ba9c40fa6e3","password":"****","region":"eu"}

--- response: 201 in 465 ms ---
Date: Tue, 15 Dec 2026 21:50:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ea5025d-72a4-4570-8e0d-a2491f85282f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-8ba9c40fa6e3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_15010ea3-6908-4257-87c5-56ce3ddaff34","handle":"qa-8ba9c40fa6e3","displayName":"QA 8ba9c40fa6e3","region":"eu","role":"user","createdAt":"2026-12-15T21:50:23.840365946Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-73b843c1-b37b-4bc3-87e8-cf00105d1114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73b843c1-b37b-4bc3-87e8-cf00105d1114
Content-Type: application/json

--- request body ---
{"handle":"qa-8ba9c40fa6e3","password":"****"}

--- response: 200 in 55 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-73b843c1-b37b-4bc3-87e8-cf00105d1114
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_15010ea3-6908-4257-87c5-56ce3ddaff34"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cc9fda04-a035-45b7-98ea-443798d64dc2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c07f366e42ce4e33a1dfb72c77673c60
X-Correlation-Id: qa-cc9fda04-a035-45b7-98ea-443798d64dc2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc9fda04-a035-45b7-98ea-443798d64dc2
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
Location: /v1/credits/purchases/pur_9ec6cd78-070e-4283-a284-b4131403d346
Content-Length: 144

{"id":"pur_9ec6cd78-070e-4283-a284-b4131403d346","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.419053910Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ba56e51c-2064-47c9-afe5-084d006231ce

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c07f366e42ce4e33a1dfb72c77673c60
X-Correlation-Id: qa-ba56e51c-2064-47c9-afe5-084d006231ce
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 49 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba56e51c-2064-47c9-afe5-084d006231ce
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
Content-Length: 334

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-ba56e51c-2064-47c9-afe5-084d006231ce"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-54782269-9e75-46db-9919-f24f3804c201

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54782269-9e75-46db-9919-f24f3804c201
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-54782269-9e75-46db-9919-f24f3804c201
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
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_15010ea3-6908-4257-87c5-56ce3ddaff34"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e56d0d00-5038-41d5-b25e-1a969c72eb93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e56d0d00-5038-41d5-b25e-1a969c72eb93
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e56d0d00-5038-41d5-b25e-1a969c72eb93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 9
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-a18960c7-b345-435f-8300-eae7f6130036

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a18960c7-b345-435f-8300-eae7f6130036
Content-Type: application/json

--- request body ---
{"handle":"qa-8ba9c40fa6e3","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a18960c7-b345-435f-8300-eae7f6130036
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a18960c7-b345-435f-8300-eae7f6130036"}
```
