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
| 1 | `POST /v1/accounts` | 201 | 416 | `qa-0759272c-5b4a-4162-a813-c6df8e50ba02` |
| 2 | `POST /v1/auth/token` | 200 | 102 | `qa-5063588e-04de-4440-8848-f6dfef19f7b9` |
| 3 | `POST /v1/credits/purchases` | 201 | 63 | `qa-1dcca969-84e9-4b15-92d0-bf1bc466d3fe` |
| 4 | `POST /v1/credits/purchases` | 409 | 45 | `qa-0f43c2fb-1975-42b8-8e8b-31428fdeca38` |
| 5 | `GET /v1/credits/balance` | 200 | 7 | `qa-f92cde35-e451-4b90-b474-3578f4be13c2` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-04b29849-a33e-48f2-802c-9ea46925eb63` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-b35f75dd-4e6f-4b8d-a2af-568db41f3672` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0759272c-5b4a-4162-a813-c6df8e50ba02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0759272c-5b4a-4162-a813-c6df8e50ba02
Content-Type: application/json

--- request body ---
{"handle":"qa-ae00826a2eec","displayName":"QA ae00826a2eec","password":"****","region":"eu"}

--- response: 201 in 416 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-0759272c-5b4a-4162-a813-c6df8e50ba02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 11
Location: /v1/accounts/qa-ae00826a2eec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cea46f28-fb0c-4324-b6e4-67ed0677bd89","handle":"qa-ae00826a2eec","displayName":"QA ae00826a2eec","region":"eu","role":"user","createdAt":"2026-12-16T13:34:40.311938672Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5063588e-04de-4440-8848-f6dfef19f7b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5063588e-04de-4440-8848-f6dfef19f7b9
Content-Type: application/json

--- request body ---
{"handle":"qa-ae00826a2eec","password":"****"}

--- response: 200 in 102 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-5063588e-04de-4440-8848-f6dfef19f7b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cea46f28-fb0c-4324-b6e4-67ed0677bd89"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1dcca969-84e9-4b15-92d0-bf1bc466d3fe

--- request headers ---
Accept: application/json
Idempotency-Key: qa-aa926a2568ed49bf9343990157286765
X-Correlation-Id: qa-1dcca969-84e9-4b15-92d0-bf1bc466d3fe
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 63 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dcca969-84e9-4b15-92d0-bf1bc466d3fe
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
Location: /v1/credits/purchases/pur_fdc46730-61c5-4bfc-9412-4eb18608e45a
Content-Length: 144

{"id":"pur_fdc46730-61c5-4bfc-9412-4eb18608e45a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:40.954455185Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0f43c2fb-1975-42b8-8e8b-31428fdeca38

--- request headers ---
Accept: application/json
Idempotency-Key: qa-aa926a2568ed49bf9343990157286765
X-Correlation-Id: qa-0f43c2fb-1975-42b8-8e8b-31428fdeca38
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 45 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f43c2fb-1975-42b8-8e8b-31428fdeca38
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-0f43c2fb-1975-42b8-8e8b-31428fdeca38"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f92cde35-e451-4b90-b474-3578f4be13c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f92cde35-e451-4b90-b474-3578f4be13c2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f92cde35-e451-4b90-b474-3578f4be13c2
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

{"balance":15,"currency":"credits","accountId":"acc_cea46f28-fb0c-4324-b6e4-67ed0677bd89"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-04b29849-a33e-48f2-802c-9ea46925eb63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04b29849-a33e-48f2-802c-9ea46925eb63
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-04b29849-a33e-48f2-802c-9ea46925eb63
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
correlation: qa-b35f75dd-4e6f-4b8d-a2af-568db41f3672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b35f75dd-4e6f-4b8d-a2af-568db41f3672
Content-Type: application/json

--- request body ---
{"handle":"qa-ae00826a2eec","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b35f75dd-4e6f-4b8d-a2af-568db41f3672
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b35f75dd-4e6f-4b8d-a2af-568db41f3672"}
```
