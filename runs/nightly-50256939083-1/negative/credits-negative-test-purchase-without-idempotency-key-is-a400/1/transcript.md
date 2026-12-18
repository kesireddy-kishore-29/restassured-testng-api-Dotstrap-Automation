# Transcript: A purchase without an Idempotency-Key is refused with 400

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#purchaseWithoutIdempotencyKeyIsA400` |
| Features | FEAT-IDEMP-03, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 347 | `qa-041357b8-edcd-4c31-9abc-74ec61a2aba9` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-f2433797-f2b0-43f9-b2d3-b3151bfd3737` |
| 3 | `POST /v1/credits/purchases` | 400 | 40 | `qa-ecd353af-4bf0-4a6b-a888-60f15a846f5b` |
| 4 | `GET /v1/credits/balance` | 200 | 9 | `qa-4f45f468-458d-4551-a713-f42864431397` |
| 5 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-f3e695ac-0fe5-4482-adf7-ed54b5887323` |
| 6 | `POST /v1/auth/token` | 401 | 14 | `qa-525d2723-7a1d-46ef-8b27-bca5764f6d68` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-041357b8-edcd-4c31-9abc-74ec61a2aba9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-041357b8-edcd-4c31-9abc-74ec61a2aba9
Content-Type: application/json

--- request body ---
{"handle":"qa-8aad4923f158","displayName":"QA 8aad4923f158","password":"****","region":"eu"}

--- response: 201 in 347 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-041357b8-edcd-4c31-9abc-74ec61a2aba9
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
Location: /v1/accounts/qa-8aad4923f158
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95b35aab-b7a0-44ad-86f9-dd9aafc843c5","handle":"qa-8aad4923f158","displayName":"QA 8aad4923f158","region":"eu","role":"user","createdAt":"2026-12-18T08:27:59.311269898Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f2433797-f2b0-43f9-b2d3-b3151bfd3737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2433797-f2b0-43f9-b2d3-b3151bfd3737
Content-Type: application/json

--- request body ---
{"handle":"qa-8aad4923f158","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2433797-f2b0-43f9-b2d3-b3151bfd3737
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95b35aab-b7a0-44ad-86f9-dd9aafc843c5"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ecd353af-4bf0-4a6b-a888-60f15a846f5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecd353af-4bf0-4a6b-a888-60f15a846f5b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 40 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ecd353af-4bf0-4a6b-a888-60f15a846f5b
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
Content-Length: 319

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-ecd353af-4bf0-4a6b-a888-60f15a846f5b"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-4f45f468-458d-4551-a713-f42864431397

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f45f468-458d-4551-a713-f42864431397
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f45f468-458d-4551-a713-f42864431397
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
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_95b35aab-b7a0-44ad-86f9-dd9aafc843c5"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3e695ac-0fe5-4482-adf7-ed54b5887323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3e695ac-0fe5-4482-adf7-ed54b5887323
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3e695ac-0fe5-4482-adf7-ed54b5887323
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-525d2723-7a1d-46ef-8b27-bca5764f6d68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-525d2723-7a1d-46ef-8b27-bca5764f6d68
Content-Type: application/json

--- request body ---
{"handle":"qa-8aad4923f158","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-525d2723-7a1d-46ef-8b27-bca5764f6d68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-525d2723-7a1d-46ef-8b27-bca5764f6d68"}
```
