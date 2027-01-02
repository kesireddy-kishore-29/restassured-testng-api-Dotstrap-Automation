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
| 1 | `POST /v1/accounts` | 201 | 444 | `qa-8434644b-8440-486f-b85e-0a65624a7c99` |
| 2 | `POST /v1/auth/token` | 200 | 50 | `qa-393d900e-6d03-44c3-84bc-09af3d6234e5` |
| 3 | `POST /v1/credits/purchases` | 201 | 43 | `qa-35382c9d-670d-4b34-968d-e9d68f80ad6f` |
| 4 | `POST /v1/credits/purchases` | 409 | 33 | `qa-7541130e-241e-486d-bf6c-b10d30329313` |
| 5 | `GET /v1/credits/balance` | 200 | 8 | `qa-3c3d85d1-bdec-41a3-b8e4-46802d074a44` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-64a9c291-b564-474d-950a-e114d94d4e7d` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-477bca1e-0e34-4369-9a5c-9631a0f49f47` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8434644b-8440-486f-b85e-0a65624a7c99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8434644b-8440-486f-b85e-0a65624a7c99
Content-Type: application/json

--- request body ---
{"handle":"qa-0190d842875a","displayName":"QA 0190d842875a","password":"****","region":"eu"}

--- response: 201 in 444 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8434644b-8440-486f-b85e-0a65624a7c99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-0190d842875a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4b296260-aeff-45e3-ab1b-3582c1aa26d4","handle":"qa-0190d842875a","displayName":"QA 0190d842875a","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.104216485Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-393d900e-6d03-44c3-84bc-09af3d6234e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-393d900e-6d03-44c3-84bc-09af3d6234e5
Content-Type: application/json

--- request body ---
{"handle":"qa-0190d842875a","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-393d900e-6d03-44c3-84bc-09af3d6234e5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b296260-aeff-45e3-ab1b-3582c1aa26d4"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-35382c9d-670d-4b34-968d-e9d68f80ad6f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-20ff315a0cc045e6ac03958ff311c738
X-Correlation-Id: qa-35382c9d-670d-4b34-968d-e9d68f80ad6f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 43 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-35382c9d-670d-4b34-968d-e9d68f80ad6f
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
Location: /v1/credits/purchases/pur_670ef9f8-5676-4252-9a5b-f43964115f5a
Content-Length: 144

{"id":"pur_670ef9f8-5676-4252-9a5b-f43964115f5a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.609215956Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7541130e-241e-486d-bf6c-b10d30329313

--- request headers ---
Accept: application/json
Idempotency-Key: qa-20ff315a0cc045e6ac03958ff311c738
X-Correlation-Id: qa-7541130e-241e-486d-bf6c-b10d30329313
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7541130e-241e-486d-bf6c-b10d30329313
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-7541130e-241e-486d-bf6c-b10d30329313"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-3c3d85d1-bdec-41a3-b8e4-46802d074a44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c3d85d1-bdec-41a3-b8e4-46802d074a44
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c3d85d1-bdec-41a3-b8e4-46802d074a44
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

{"balance":15,"currency":"credits","accountId":"acc_4b296260-aeff-45e3-ab1b-3582c1aa26d4"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-64a9c291-b564-474d-950a-e114d94d4e7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64a9c291-b564-474d-950a-e114d94d4e7d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-64a9c291-b564-474d-950a-e114d94d4e7d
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
correlation: qa-477bca1e-0e34-4369-9a5c-9631a0f49f47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-477bca1e-0e34-4369-9a5c-9631a0f49f47
Content-Type: application/json

--- request body ---
{"handle":"qa-0190d842875a","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-477bca1e-0e34-4369-9a5c-9631a0f49f47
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-477bca1e-0e34-4369-9a5c-9631a0f49f47"}
```
