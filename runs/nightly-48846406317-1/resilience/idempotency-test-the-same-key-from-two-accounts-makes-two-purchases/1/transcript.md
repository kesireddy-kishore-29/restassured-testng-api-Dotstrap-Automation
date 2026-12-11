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
| 1 | `POST /v1/accounts` | 201 | 446 | `qa-c94d8378-adff-4e69-a346-8d90ad253604` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-3e0d7a5f-eee2-4e02-af15-eaa61b07cc11` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-de78daa4-f146-43ae-8e71-cb57c4d95a99` |
| 4 | `POST /v1/credits/purchases` | 201 | 32 | `qa-55ac5633-d4a6-4f67-816c-77190e2fd5e2` |
| 5 | `POST /v1/auth/token` | 200 | 23 | `qa-4bb1088c-a580-4619-a2cf-ceb4c0969a5c` |
| 6 | `POST /v1/credits/purchases` | 201 | 23 | `qa-a68f01f7-4704-4a96-b982-6b0bbb387e26` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-d069cc85-a4e4-426e-b152-ec9aa58c1b8a` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-5cb4be32-6ae4-462b-adff-214ee7964a33` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-4e7c72cc-e86d-4edb-bac8-7bc9aa898845` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-6a5d772f-ddf2-4c5b-8c79-e96446ce4d55` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c94d8378-adff-4e69-a346-8d90ad253604

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c94d8378-adff-4e69-a346-8d90ad253604
Content-Type: application/json

--- request body ---
{"handle":"qa-9434c2709ffb","displayName":"QA 9434c2709ffb","password":"****","region":"eu"}

--- response: 201 in 446 ms ---
Date: Fri, 11 Dec 2026 18:22:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c94d8378-adff-4e69-a346-8d90ad253604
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
Location: /v1/accounts/qa-9434c2709ffb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76787092-4d18-430d-9031-9c042a1ec09c","handle":"qa-9434c2709ffb","displayName":"QA 9434c2709ffb","region":"eu","role":"user","createdAt":"2026-12-11T18:22:14.826894457Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3e0d7a5f-eee2-4e02-af15-eaa61b07cc11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e0d7a5f-eee2-4e02-af15-eaa61b07cc11
Content-Type: application/json

--- request body ---
{"handle":"qa-640545a08a9d","displayName":"QA 640545a08a9d","password":"****","region":"us"}

--- response: 201 in 52 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e0d7a5f-eee2-4e02-af15-eaa61b07cc11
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
Location: /v1/accounts/qa-640545a08a9d
X-Served-Region: us
Content-Length: 181

{"id":"acc_eae9d931-5b96-488a-84a4-1607271649d5","handle":"qa-640545a08a9d","displayName":"QA 640545a08a9d","region":"us","role":"user","createdAt":"2026-12-11T18:22:15.253680352Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-de78daa4-f146-43ae-8e71-cb57c4d95a99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de78daa4-f146-43ae-8e71-cb57c4d95a99
Content-Type: application/json

--- request body ---
{"handle":"qa-9434c2709ffb","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-de78daa4-f146-43ae-8e71-cb57c4d95a99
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76787092-4d18-430d-9031-9c042a1ec09c"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-55ac5633-d4a6-4f67-816c-77190e2fd5e2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ec07ad01daa040dd9078e21ab16e4ea8
X-Correlation-Id: qa-55ac5633-d4a6-4f67-816c-77190e2fd5e2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-55ac5633-d4a6-4f67-816c-77190e2fd5e2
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
Location: /v1/credits/purchases/pur_8a820ff2-6cc9-4243-b608-69f6921a8ad0
Content-Length: 144

{"id":"pur_8a820ff2-6cc9-4243-b608-69f6921a8ad0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.428046620Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4bb1088c-a580-4619-a2cf-ceb4c0969a5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bb1088c-a580-4619-a2cf-ceb4c0969a5c
Content-Type: application/json

--- request body ---
{"handle":"qa-640545a08a9d","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bb1088c-a580-4619-a2cf-ceb4c0969a5c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eae9d931-5b96-488a-84a4-1607271649d5"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a68f01f7-4704-4a96-b982-6b0bbb387e26

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ec07ad01daa040dd9078e21ab16e4ea8
X-Correlation-Id: qa-a68f01f7-4704-4a96-b982-6b0bbb387e26
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a68f01f7-4704-4a96-b982-6b0bbb387e26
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
Location: /v1/credits/purchases/pur_96fa12f5-45c9-42e8-96d1-30b30c89469c
Content-Length: 144

{"id":"pur_96fa12f5-45c9-42e8-96d1-30b30c89469c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.538560808Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d069cc85-a4e4-426e-b152-ec9aa58c1b8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d069cc85-a4e4-426e-b152-ec9aa58c1b8a
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d069cc85-a4e4-426e-b152-ec9aa58c1b8a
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
correlation: qa-5cb4be32-6ae4-462b-adff-214ee7964a33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cb4be32-6ae4-462b-adff-214ee7964a33
Content-Type: application/json

--- request body ---
{"handle":"qa-640545a08a9d","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5cb4be32-6ae4-462b-adff-214ee7964a33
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5cb4be32-6ae4-462b-adff-214ee7964a33"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4e7c72cc-e86d-4edb-bac8-7bc9aa898845

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e7c72cc-e86d-4edb-bac8-7bc9aa898845
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4e7c72cc-e86d-4edb-bac8-7bc9aa898845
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
correlation: qa-6a5d772f-ddf2-4c5b-8c79-e96446ce4d55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a5d772f-ddf2-4c5b-8c79-e96446ce4d55
Content-Type: application/json

--- request body ---
{"handle":"qa-9434c2709ffb","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a5d772f-ddf2-4c5b-8c79-e96446ce4d55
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a5d772f-ddf2-4c5b-8c79-e96446ce4d55"}
```
