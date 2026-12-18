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
| 1 | `POST /v1/accounts` | 201 | 452 | `qa-cce6ebfc-2357-49ed-be82-fb9e2589cc8d` |
| 2 | `POST /v1/auth/token` | 200 | 51 | `qa-8192a3b1-e5a3-43d5-8559-4371380aec00` |
| 3 | `POST /v1/credits/purchases` | 201 | 76 | `qa-d228b0a7-4bfb-43e1-98ca-29c14ba15ee4` |
| 4 | `POST /v1/credits/purchases` | 409 | 45 | `qa-82b2395b-1b2f-4ddb-999f-1cdaf9af2b64` |
| 5 | `GET /v1/credits/balance` | 200 | 9 | `qa-03068138-5bf5-4fa7-a5cd-05d7376920b5` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-26f4a7ce-a619-4ee7-afc1-3ff56268ff57` |
| 7 | `POST /v1/auth/token` | 401 | 8 | `qa-da30d49f-be05-4d48-8bfb-dd101bb081ba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cce6ebfc-2357-49ed-be82-fb9e2589cc8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cce6ebfc-2357-49ed-be82-fb9e2589cc8d
Content-Type: application/json

--- request body ---
{"handle":"qa-dd0d45fdd2c1","displayName":"QA dd0d45fdd2c1","password":"****","region":"eu"}

--- response: 201 in 452 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-cce6ebfc-2357-49ed-be82-fb9e2589cc8d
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
Location: /v1/accounts/qa-dd0d45fdd2c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ffcc2360-e8f1-4764-a635-931213ed5f6e","handle":"qa-dd0d45fdd2c1","displayName":"QA dd0d45fdd2c1","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.231963411Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8192a3b1-e5a3-43d5-8559-4371380aec00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8192a3b1-e5a3-43d5-8559-4371380aec00
Content-Type: application/json

--- request body ---
{"handle":"qa-dd0d45fdd2c1","password":"****"}

--- response: 200 in 51 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-8192a3b1-e5a3-43d5-8559-4371380aec00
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ffcc2360-e8f1-4764-a635-931213ed5f6e"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d228b0a7-4bfb-43e1-98ca-29c14ba15ee4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5c147c3692bf4e4b951f032e43aac191
X-Correlation-Id: qa-d228b0a7-4bfb-43e1-98ca-29c14ba15ee4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 76 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d228b0a7-4bfb-43e1-98ca-29c14ba15ee4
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
Location: /v1/credits/purchases/pur_d21cbf6b-7969-4336-a9b8-257e67eef0d2
Content-Length: 144

{"id":"pur_d21cbf6b-7969-4336-a9b8-257e67eef0d2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.878864186Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-82b2395b-1b2f-4ddb-999f-1cdaf9af2b64

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5c147c3692bf4e4b951f032e43aac191
X-Correlation-Id: qa-82b2395b-1b2f-4ddb-999f-1cdaf9af2b64
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 45 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82b2395b-1b2f-4ddb-999f-1cdaf9af2b64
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-82b2395b-1b2f-4ddb-999f-1cdaf9af2b64"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-03068138-5bf5-4fa7-a5cd-05d7376920b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03068138-5bf5-4fa7-a5cd-05d7376920b5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-03068138-5bf5-4fa7-a5cd-05d7376920b5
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

{"balance":15,"currency":"credits","accountId":"acc_ffcc2360-e8f1-4764-a635-931213ed5f6e"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26f4a7ce-a619-4ee7-afc1-3ff56268ff57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26f4a7ce-a619-4ee7-afc1-3ff56268ff57
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26f4a7ce-a619-4ee7-afc1-3ff56268ff57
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
correlation: qa-da30d49f-be05-4d48-8bfb-dd101bb081ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da30d49f-be05-4d48-8bfb-dd101bb081ba
Content-Type: application/json

--- request body ---
{"handle":"qa-dd0d45fdd2c1","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da30d49f-be05-4d48-8bfb-dd101bb081ba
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-da30d49f-be05-4d48-8bfb-dd101bb081ba"}
```
