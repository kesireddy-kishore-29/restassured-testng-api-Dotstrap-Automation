# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 347 | `qa-b3945f84-4b68-4591-a422-10fde3275c15` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-2f713d29-99c2-4902-9bf5-8f0d047ffef5` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-f9e0a49c-22cf-4d08-abb9-79a9e8d614f3` |
| 4 | `POST /v1/credits/purchases` | 201 | 35 | `qa-743c9860-40d0-4bbd-96e9-7e995a3670a0` |
| 5 | `POST /v1/auth/token` | 200 | 18 | `qa-031400f1-de6f-4f05-a8be-4dda006860e3` |
| 6 | `POST /v1/credits/purchases` | 201 | 22 | `qa-8cda807a-d8a3-41fc-b5f0-20487294cae0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-f04d14d6-1478-4a80-898f-f607cf2b90c0` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-bc3bbeb6-1d71-49bf-a973-8bfd72aff119` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-baa93d70-209d-49f1-966a-4fdcab846d37` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-41b54a2c-5e78-45f2-8267-c26a33ee17e6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b3945f84-4b68-4591-a422-10fde3275c15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3945f84-4b68-4591-a422-10fde3275c15
Content-Type: application/json

--- request body ---
{"handle":"qa-2ace1c39befc","displayName":"QA 2ace1c39befc","password":"****","region":"eu"}

--- response: 201 in 347 ms ---
Date: Sat, 05 Dec 2026 10:53:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3945f84-4b68-4591-a422-10fde3275c15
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
Location: /v1/accounts/qa-2ace1c39befc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d57d042f-6d3e-41f1-bc21-626237e1860e","handle":"qa-2ace1c39befc","displayName":"QA 2ace1c39befc","region":"eu","role":"user","createdAt":"2026-12-05T10:53:41.755867993Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2f713d29-99c2-4902-9bf5-8f0d047ffef5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f713d29-99c2-4902-9bf5-8f0d047ffef5
Content-Type: application/json

--- request body ---
{"handle":"qa-0815d5bedc2e","displayName":"QA 0815d5bedc2e","password":"****","region":"us"}

--- response: 201 in 54 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f713d29-99c2-4902-9bf5-8f0d047ffef5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-0815d5bedc2e
X-Served-Region: us
Content-Length: 181

{"id":"acc_732c09b2-361f-454c-9937-312af0d3866f","handle":"qa-0815d5bedc2e","displayName":"QA 0815d5bedc2e","region":"us","role":"user","createdAt":"2026-12-05T10:53:42.092692322Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f9e0a49c-22cf-4d08-abb9-79a9e8d614f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9e0a49c-22cf-4d08-abb9-79a9e8d614f3
Content-Type: application/json

--- request body ---
{"handle":"qa-2ace1c39befc","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9e0a49c-22cf-4d08-abb9-79a9e8d614f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d57d042f-6d3e-41f1-bc21-626237e1860e"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-743c9860-40d0-4bbd-96e9-7e995a3670a0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c2f08adedd8944b5a0e0f647291f5cf1
X-Correlation-Id: qa-743c9860-40d0-4bbd-96e9-7e995a3670a0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-743c9860-40d0-4bbd-96e9-7e995a3670a0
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
Location: /v1/credits/purchases/pur_387a1228-7d36-43d1-8e72-8f32844c4d50
Content-Length: 144

{"id":"pur_387a1228-7d36-43d1-8e72-8f32844c4d50","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.202189793Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-031400f1-de6f-4f05-a8be-4dda006860e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-031400f1-de6f-4f05-a8be-4dda006860e3
Content-Type: application/json

--- request body ---
{"handle":"qa-0815d5bedc2e","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-031400f1-de6f-4f05-a8be-4dda006860e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_732c09b2-361f-454c-9937-312af0d3866f"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8cda807a-d8a3-41fc-b5f0-20487294cae0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c2f08adedd8944b5a0e0f647291f5cf1
X-Correlation-Id: qa-8cda807a-d8a3-41fc-b5f0-20487294cae0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cda807a-d8a3-41fc-b5f0-20487294cae0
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_6b01e435-1a5c-434a-9056-00b41b00c421
Content-Length: 144

{"id":"pur_6b01e435-1a5c-434a-9056-00b41b00c421","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.296618804Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f04d14d6-1478-4a80-898f-f607cf2b90c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f04d14d6-1478-4a80-898f-f607cf2b90c0
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f04d14d6-1478-4a80-898f-f607cf2b90c0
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-bc3bbeb6-1d71-49bf-a973-8bfd72aff119

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc3bbeb6-1d71-49bf-a973-8bfd72aff119
Content-Type: application/json

--- request body ---
{"handle":"qa-0815d5bedc2e","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc3bbeb6-1d71-49bf-a973-8bfd72aff119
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc3bbeb6-1d71-49bf-a973-8bfd72aff119"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-baa93d70-209d-49f1-966a-4fdcab846d37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baa93d70-209d-49f1-966a-4fdcab846d37
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-baa93d70-209d-49f1-966a-4fdcab846d37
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-41b54a2c-5e78-45f2-8267-c26a33ee17e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41b54a2c-5e78-45f2-8267-c26a33ee17e6
Content-Type: application/json

--- request body ---
{"handle":"qa-2ace1c39befc","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41b54a2c-5e78-45f2-8267-c26a33ee17e6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-41b54a2c-5e78-45f2-8267-c26a33ee17e6"}
```
