# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-13b09cf8-db3a-424a-a912-c01e682f113b` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-5f942a3e-e2cd-4049-95b6-befdf7a8b683` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-2883caf4-cc5c-46d5-8626-19f25ca49a46` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-8bb9e2ab-2482-4b2b-80b8-cc71009dafc6` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 19 | `qa-1197f976-ed97-434e-8e3d-a5748a6fbcef` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-d1ffbf2a-bb18-42b4-9941-82878c570bf7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-c5f8f15c-16a6-47a8-9887-1f09f0932cb3` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-b0f2d8ed-b78e-415d-92b2-79656ef4cb83` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-fca84870-5167-477c-9010-d4ee6a9ad7ad` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-e8d6a577-efdf-48f3-a76a-8e22c1fce1c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-13b09cf8-db3a-424a-a912-c01e682f113b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13b09cf8-db3a-424a-a912-c01e682f113b
Content-Type: application/json

--- request body ---
{"handle":"qa-f87e143d2948","displayName":"QA f87e143d2948","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-13b09cf8-db3a-424a-a912-c01e682f113b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Location: /v1/accounts/qa-f87e143d2948
X-Served-Region: eu
Content-Length: 181

{"id":"acc_190d2f2c-0b4c-4efc-8d4e-73f38fb6020e","handle":"qa-f87e143d2948","displayName":"QA f87e143d2948","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.898481702Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5f942a3e-e2cd-4049-95b6-befdf7a8b683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f942a3e-e2cd-4049-95b6-befdf7a8b683
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b3f2b1c545","displayName":"QA a0b3f2b1c545","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f942a3e-e2cd-4049-95b6-befdf7a8b683
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Location: /v1/accounts/qa-a0b3f2b1c545
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a5cd32b3-ddb0-413c-835a-a6c7de3c6e49","handle":"qa-a0b3f2b1c545","displayName":"QA a0b3f2b1c545","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.932086025Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2883caf4-cc5c-46d5-8626-19f25ca49a46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2883caf4-cc5c-46d5-8626-19f25ca49a46
Content-Type: application/json

--- request body ---
{"handle":"qa-f87e143d2948","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-2883caf4-cc5c-46d5-8626-19f25ca49a46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_190d2f2c-0b4c-4efc-8d4e-73f38fb6020e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8bb9e2ab-2482-4b2b-80b8-cc71009dafc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bb9e2ab-2482-4b2b-80b8-cc71009dafc6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a0b3f2b1c545","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bb9e2ab-2482-4b2b-80b8-cc71009dafc6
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
Location: /v1/conversations/cnv_dc50681a-bff9-401a-8a42-dda279d59557
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dc50681a-bff9-401a-8a42-dda279d59557","subject":"Error contract","status":"open","region":"eu","participants":["qa-f87e143d2948","qa-a0b3f2b1c545"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.005563506Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-f87e143d2948
correlation: qa-1197f976-ed97-434e-8e3d-a5748a6fbcef

--- request headers ---
Accept: application/json
X-Fault-Key: 6c313e98-3f8f-44ec-94f2-dd511d719490
X-Fault: unavailable-once
X-Correlation-Id: qa-1197f976-ed97-434e-8e3d-a5748a6fbcef
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1197f976-ed97-434e-8e3d-a5748a6fbcef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-f87e143d2948","correlationId":"qa-1197f976-ed97-434e-8e3d-a5748a6fbcef"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d1ffbf2a-bb18-42b4-9941-82878c570bf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1ffbf2a-bb18-42b4-9941-82878c570bf7
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b3f2b1c545","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1ffbf2a-bb18-42b4-9941-82878c570bf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5cd32b3-ddb0-413c-835a-a6c7de3c6e49"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c5f8f15c-16a6-47a8-9887-1f09f0932cb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5f8f15c-16a6-47a8-9887-1f09f0932cb3
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c5f8f15c-16a6-47a8-9887-1f09f0932cb3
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-b0f2d8ed-b78e-415d-92b2-79656ef4cb83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0f2d8ed-b78e-415d-92b2-79656ef4cb83
Content-Type: application/json

--- request body ---
{"handle":"qa-a0b3f2b1c545","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0f2d8ed-b78e-415d-92b2-79656ef4cb83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0f2d8ed-b78e-415d-92b2-79656ef4cb83"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fca84870-5167-477c-9010-d4ee6a9ad7ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fca84870-5167-477c-9010-d4ee6a9ad7ad
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fca84870-5167-477c-9010-d4ee6a9ad7ad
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
correlation: qa-e8d6a577-efdf-48f3-a76a-8e22c1fce1c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8d6a577-efdf-48f3-a76a-8e22c1fce1c0
Content-Type: application/json

--- request body ---
{"handle":"qa-f87e143d2948","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8d6a577-efdf-48f3-a76a-8e22c1fce1c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e8d6a577-efdf-48f3-a76a-8e22c1fce1c0"}
```
