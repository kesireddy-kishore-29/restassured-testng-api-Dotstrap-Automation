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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-75a38041-3591-4036-b264-fd1a41914cae` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-00db7585-f08c-4cd6-97b1-a5b68276f930` |
| 3 | `POST /v1/auth/token` | 200 | 6 | `qa-eece9134-023f-4e62-b541-95888209619a` |
| 4 | `POST /v1/credits/purchases` | 201 | 7 | `qa-4b8b777b-aede-4ab1-9653-831ff6726df6` |
| 5 | `POST /v1/auth/token` | 200 | 8 | `qa-6b74fff9-b0a1-43ad-9b87-2f27ea15dc98` |
| 6 | `POST /v1/credits/purchases` | 201 | 4 | `qa-61c43bed-909b-45f7-9ae2-6da0e549316c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-5f434527-af58-4c6b-87aa-9efc8cfedc60` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-cd70dded-e52c-4087-93a7-a671f6ec1eeb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-7c9e4a28-fd9f-44a2-86a2-6f536e59e5ad` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-53a25ed9-1147-461a-9d83-7d962688085a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-75a38041-3591-4036-b264-fd1a41914cae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75a38041-3591-4036-b264-fd1a41914cae
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd575f04d0c","displayName":"QA 2fd575f04d0c","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-75a38041-3591-4036-b264-fd1a41914cae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-2fd575f04d0c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f105f9fd-c828-410c-9a40-a0c45930ff42","handle":"qa-2fd575f04d0c","displayName":"QA 2fd575f04d0c","region":"eu","role":"user","createdAt":"2026-12-24T08:59:11.605934658Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-00db7585-f08c-4cd6-97b1-a5b68276f930

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00db7585-f08c-4cd6-97b1-a5b68276f930
Content-Type: application/json

--- request body ---
{"handle":"qa-e58920ae2a5c","displayName":"QA e58920ae2a5c","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-00db7585-f08c-4cd6-97b1-a5b68276f930
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-e58920ae2a5c
X-Served-Region: us
Content-Length: 181

{"id":"acc_d1ce4fa8-6043-4260-b7a9-85f0413ceea8","handle":"qa-e58920ae2a5c","displayName":"QA e58920ae2a5c","region":"us","role":"user","createdAt":"2026-12-24T08:59:11.622861571Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eece9134-023f-4e62-b541-95888209619a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eece9134-023f-4e62-b541-95888209619a
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd575f04d0c","password":"****"}

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-eece9134-023f-4e62-b541-95888209619a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f105f9fd-c828-410c-9a40-a0c45930ff42"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4b8b777b-aede-4ab1-9653-831ff6726df6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-390ae2f6b7474b588e41a1239398363c
X-Correlation-Id: qa-4b8b777b-aede-4ab1-9653-831ff6726df6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b8b777b-aede-4ab1-9653-831ff6726df6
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
Location: /v1/credits/purchases/pur_78c49001-3040-413f-ab85-62f6c50d980e
Content-Length: 144

{"id":"pur_78c49001-3040-413f-ab85-62f6c50d980e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:11.645420809Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6b74fff9-b0a1-43ad-9b87-2f27ea15dc98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b74fff9-b0a1-43ad-9b87-2f27ea15dc98
Content-Type: application/json

--- request body ---
{"handle":"qa-e58920ae2a5c","password":"****"}

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b74fff9-b0a1-43ad-9b87-2f27ea15dc98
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1ce4fa8-6043-4260-b7a9-85f0413ceea8"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-61c43bed-909b-45f7-9ae2-6da0e549316c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-390ae2f6b7474b588e41a1239398363c
X-Correlation-Id: qa-61c43bed-909b-45f7-9ae2-6da0e549316c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-61c43bed-909b-45f7-9ae2-6da0e549316c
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
Location: /v1/credits/purchases/pur_1aed0b9c-fba3-45ee-99bd-2aef3b125f80
Content-Length: 144

{"id":"pur_1aed0b9c-fba3-45ee-99bd-2aef3b125f80","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:11.667586548Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f434527-af58-4c6b-87aa-9efc8cfedc60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f434527-af58-4c6b-87aa-9efc8cfedc60
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f434527-af58-4c6b-87aa-9efc8cfedc60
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
correlation: qa-cd70dded-e52c-4087-93a7-a671f6ec1eeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd70dded-e52c-4087-93a7-a671f6ec1eeb
Content-Type: application/json

--- request body ---
{"handle":"qa-e58920ae2a5c","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd70dded-e52c-4087-93a7-a671f6ec1eeb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cd70dded-e52c-4087-93a7-a671f6ec1eeb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7c9e4a28-fd9f-44a2-86a2-6f536e59e5ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c9e4a28-fd9f-44a2-86a2-6f536e59e5ad
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7c9e4a28-fd9f-44a2-86a2-6f536e59e5ad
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
correlation: qa-53a25ed9-1147-461a-9d83-7d962688085a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53a25ed9-1147-461a-9d83-7d962688085a
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd575f04d0c","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53a25ed9-1147-461a-9d83-7d962688085a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53a25ed9-1147-461a-9d83-7d962688085a"}
```
