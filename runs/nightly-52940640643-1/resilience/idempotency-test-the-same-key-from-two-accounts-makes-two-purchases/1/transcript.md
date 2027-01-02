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
| 1 | `POST /v1/accounts` | 201 | 483 | `qa-5eede23d-a5d7-44f7-83c1-62de8cf36cf0` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-3cd0eba6-802c-442c-9688-098cddf348b6` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-34696404-0f5d-4640-b219-024779fc8ebb` |
| 4 | `POST /v1/credits/purchases` | 201 | 57 | `qa-998bf9b3-6972-4a33-a8dd-0f6e0b61300e` |
| 5 | `POST /v1/auth/token` | 200 | 12 | `qa-916b3e4b-c146-47b0-a555-6ad01a812586` |
| 6 | `POST /v1/credits/purchases` | 201 | 6 | `qa-20f39199-0935-4f76-935c-0512f9ad661a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-6865ce9e-f07e-44ca-bfd6-4507283db723` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-bfa95bd4-3238-47a5-99c3-811fb613a55f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-7e0dace9-5bf7-455b-b8e4-2b6b26a27b59` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-c5ef7bde-b31a-4250-a21a-f8233be9ac5b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5eede23d-a5d7-44f7-83c1-62de8cf36cf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eede23d-a5d7-44f7-83c1-62de8cf36cf0
Content-Type: application/json

--- request body ---
{"handle":"qa-1e568e011a38","displayName":"QA 1e568e011a38","password":"****","region":"eu"}

--- response: 201 in 483 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-5eede23d-a5d7-44f7-83c1-62de8cf36cf0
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
Location: /v1/accounts/qa-1e568e011a38
X-Served-Region: eu
Content-Length: 181

{"id":"acc_11a511c0-e20c-4785-a507-a572784ddadc","handle":"qa-1e568e011a38","displayName":"QA 1e568e011a38","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.686768236Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3cd0eba6-802c-442c-9688-098cddf348b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cd0eba6-802c-442c-9688-098cddf348b6
Content-Type: application/json

--- request body ---
{"handle":"qa-e8fa5151a50d","displayName":"QA e8fa5151a50d","password":"****","region":"us"}

--- response: 201 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cd0eba6-802c-442c-9688-098cddf348b6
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
Location: /v1/accounts/qa-e8fa5151a50d
X-Served-Region: us
Content-Length: 181

{"id":"acc_acbf4d00-363a-4421-af35-63bda3c59683","handle":"qa-e8fa5151a50d","displayName":"QA e8fa5151a50d","region":"us","role":"user","createdAt":"2026-12-31T09:35:28.188851516Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-34696404-0f5d-4640-b219-024779fc8ebb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34696404-0f5d-4640-b219-024779fc8ebb
Content-Type: application/json

--- request body ---
{"handle":"qa-1e568e011a38","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-34696404-0f5d-4640-b219-024779fc8ebb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11a511c0-e20c-4785-a507-a572784ddadc"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-998bf9b3-6972-4a33-a8dd-0f6e0b61300e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2791527fc354462abf070da87cdb24cc
X-Correlation-Id: qa-998bf9b3-6972-4a33-a8dd-0f6e0b61300e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 57 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-998bf9b3-6972-4a33-a8dd-0f6e0b61300e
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
Location: /v1/credits/purchases/pur_b3daece6-2d48-42cb-bc4e-7ae3368cf6fb
Content-Length: 144

{"id":"pur_b3daece6-2d48-42cb-bc4e-7ae3368cf6fb","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.356821741Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-916b3e4b-c146-47b0-a555-6ad01a812586

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-916b3e4b-c146-47b0-a555-6ad01a812586
Content-Type: application/json

--- request body ---
{"handle":"qa-e8fa5151a50d","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-916b3e4b-c146-47b0-a555-6ad01a812586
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_acbf4d00-363a-4421-af35-63bda3c59683"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-20f39199-0935-4f76-935c-0512f9ad661a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2791527fc354462abf070da87cdb24cc
X-Correlation-Id: qa-20f39199-0935-4f76-935c-0512f9ad661a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-20f39199-0935-4f76-935c-0512f9ad661a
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
Location: /v1/credits/purchases/pur_67453fd2-a2bb-4601-8023-2d40d5bba159
Content-Length: 144

{"id":"pur_67453fd2-a2bb-4601-8023-2d40d5bba159","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.417144299Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6865ce9e-f07e-44ca-bfd6-4507283db723

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6865ce9e-f07e-44ca-bfd6-4507283db723
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6865ce9e-f07e-44ca-bfd6-4507283db723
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
correlation: qa-bfa95bd4-3238-47a5-99c3-811fb613a55f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfa95bd4-3238-47a5-99c3-811fb613a55f
Content-Type: application/json

--- request body ---
{"handle":"qa-e8fa5151a50d","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfa95bd4-3238-47a5-99c3-811fb613a55f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bfa95bd4-3238-47a5-99c3-811fb613a55f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7e0dace9-5bf7-455b-b8e4-2b6b26a27b59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e0dace9-5bf7-455b-b8e4-2b6b26a27b59
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7e0dace9-5bf7-455b-b8e4-2b6b26a27b59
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
correlation: qa-c5ef7bde-b31a-4250-a21a-f8233be9ac5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5ef7bde-b31a-4250-a21a-f8233be9ac5b
Content-Type: application/json

--- request body ---
{"handle":"qa-1e568e011a38","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5ef7bde-b31a-4250-a21a-f8233be9ac5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c5ef7bde-b31a-4250-a21a-f8233be9ac5b"}
```
