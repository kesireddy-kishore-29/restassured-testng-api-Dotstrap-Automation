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
| 1 | `POST /v1/accounts` | 201 | 275 | `qa-cc00d235-009a-4503-bbf4-cac88a333937` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-914ab76c-1b3b-4472-99da-a386b9167eb0` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-16ac2f93-9ad5-4aba-a8f0-9a43bfb6a9bd` |
| 4 | `POST /v1/credits/purchases` | 201 | 33 | `qa-53216952-2143-414d-a894-df458d677183` |
| 5 | `POST /v1/auth/token` | 200 | 16 | `qa-c3cd59d8-194e-4d1f-95bd-a292dbb9d0bb` |
| 6 | `POST /v1/credits/purchases` | 201 | 7 | `qa-af3009be-b289-4e0c-b93c-c7f3edc77836` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-50d81be8-5269-4a0a-9566-ea276dffb960` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-3ab19abb-6c3a-4184-b193-1ad5b3e954eb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-caa3beab-a8f1-4586-9f1b-1f54c6a1a965` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-630e2688-aa36-4512-a47b-36b4d8e970ec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cc00d235-009a-4503-bbf4-cac88a333937

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc00d235-009a-4503-bbf4-cac88a333937
Content-Type: application/json

--- request body ---
{"handle":"qa-7bfab2162008","displayName":"QA 7bfab2162008","password":"****","region":"eu"}

--- response: 201 in 275 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc00d235-009a-4503-bbf4-cac88a333937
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
Location: /v1/accounts/qa-7bfab2162008
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba942fa2-ed92-4211-82b3-df5418f31424","handle":"qa-7bfab2162008","displayName":"QA 7bfab2162008","region":"eu","role":"user","createdAt":"2026-12-01T19:31:27.445931895Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-914ab76c-1b3b-4472-99da-a386b9167eb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-914ab76c-1b3b-4472-99da-a386b9167eb0
Content-Type: application/json

--- request body ---
{"handle":"qa-a3d0ddc2154a","displayName":"QA a3d0ddc2154a","password":"****","region":"us"}

--- response: 201 in 38 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-914ab76c-1b3b-4472-99da-a386b9167eb0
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
Location: /v1/accounts/qa-a3d0ddc2154a
X-Served-Region: us
Content-Length: 181

{"id":"acc_bcb41c73-cfa3-4d31-8c06-538898ed2b5d","handle":"qa-a3d0ddc2154a","displayName":"QA a3d0ddc2154a","region":"us","role":"user","createdAt":"2026-12-01T19:31:27.696671030Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-16ac2f93-9ad5-4aba-a8f0-9a43bfb6a9bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16ac2f93-9ad5-4aba-a8f0-9a43bfb6a9bd
Content-Type: application/json

--- request body ---
{"handle":"qa-7bfab2162008","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-16ac2f93-9ad5-4aba-a8f0-9a43bfb6a9bd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba942fa2-ed92-4211-82b3-df5418f31424"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-53216952-2143-414d-a894-df458d677183

--- request headers ---
Accept: application/json
Idempotency-Key: qa-32fab9fd7b654763a8e5f8affd90065f
X-Correlation-Id: qa-53216952-2143-414d-a894-df458d677183
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-53216952-2143-414d-a894-df458d677183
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
Location: /v1/credits/purchases/pur_3acbfbfb-21b5-466a-ba7f-a9da5188644f
Content-Length: 144

{"id":"pur_3acbfbfb-21b5-466a-ba7f-a9da5188644f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.794896734Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c3cd59d8-194e-4d1f-95bd-a292dbb9d0bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3cd59d8-194e-4d1f-95bd-a292dbb9d0bb
Content-Type: application/json

--- request body ---
{"handle":"qa-a3d0ddc2154a","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3cd59d8-194e-4d1f-95bd-a292dbb9d0bb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bcb41c73-cfa3-4d31-8c06-538898ed2b5d"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-af3009be-b289-4e0c-b93c-c7f3edc77836

--- request headers ---
Accept: application/json
Idempotency-Key: qa-32fab9fd7b654763a8e5f8affd90065f
X-Correlation-Id: qa-af3009be-b289-4e0c-b93c-c7f3edc77836
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-af3009be-b289-4e0c-b93c-c7f3edc77836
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
Location: /v1/credits/purchases/pur_05e44b91-8637-408f-9c07-0aa43ee9546b
Content-Length: 144

{"id":"pur_05e44b91-8637-408f-9c07-0aa43ee9546b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.863859802Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50d81be8-5269-4a0a-9566-ea276dffb960

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50d81be8-5269-4a0a-9566-ea276dffb960
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50d81be8-5269-4a0a-9566-ea276dffb960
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
correlation: qa-3ab19abb-6c3a-4184-b193-1ad5b3e954eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ab19abb-6c3a-4184-b193-1ad5b3e954eb
Content-Type: application/json

--- request body ---
{"handle":"qa-a3d0ddc2154a","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ab19abb-6c3a-4184-b193-1ad5b3e954eb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ab19abb-6c3a-4184-b193-1ad5b3e954eb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-caa3beab-a8f1-4586-9f1b-1f54c6a1a965

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caa3beab-a8f1-4586-9f1b-1f54c6a1a965
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-caa3beab-a8f1-4586-9f1b-1f54c6a1a965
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
correlation: qa-630e2688-aa36-4512-a47b-36b4d8e970ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-630e2688-aa36-4512-a47b-36b4d8e970ec
Content-Type: application/json

--- request body ---
{"handle":"qa-7bfab2162008","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-630e2688-aa36-4512-a47b-36b4d8e970ec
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-630e2688-aa36-4512-a47b-36b4d8e970ec"}
```
