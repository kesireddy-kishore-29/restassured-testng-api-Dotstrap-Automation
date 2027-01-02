# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-1f048e38-4114-4b9d-a433-e18a8a628876` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-97c920c4-47d1-4304-a8fe-98671e5ba300` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-d4631054-c014-4395-bd48-54e0c3f185f3` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-2151958f-3d8a-4d5e-b6d4-6a5a0409aca7` |
| 5 | `POST /v1/credits/purchases` | 415 | 23 | `qa-55267762-1815-43f3-a6d5-629848818fd8` |
| 6 | `POST /v1/auth/token` | 200 | 76 | `qa-3af89827-da38-43b3-908a-db7f51dbd77b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-97f87b8a-d186-4b1b-8746-5bfe502e98c0` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-5d76d6f3-bc17-4310-981f-859223f3d863` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-b1154151-1f1c-4bd1-9faa-52bda48f039b` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-16941214-d5f4-483f-9267-0ae9565cc5d4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1f048e38-4114-4b9d-a433-e18a8a628876

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f048e38-4114-4b9d-a433-e18a8a628876
Content-Type: application/json

--- request body ---
{"handle":"qa-77761b4f18a7","displayName":"QA 77761b4f18a7","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f048e38-4114-4b9d-a433-e18a8a628876
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Location: /v1/accounts/qa-77761b4f18a7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c916cc3a-fa7b-489b-aad0-63b0fddfdb17","handle":"qa-77761b4f18a7","displayName":"QA 77761b4f18a7","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.025565771Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-97c920c4-47d1-4304-a8fe-98671e5ba300

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c920c4-47d1-4304-a8fe-98671e5ba300
Content-Type: application/json

--- request body ---
{"handle":"qa-51e7a3902ff2","displayName":"QA 51e7a3902ff2","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-97c920c4-47d1-4304-a8fe-98671e5ba300
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Location: /v1/accounts/qa-51e7a3902ff2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_932a550d-cd51-437b-9562-8e2446d13863","handle":"qa-51e7a3902ff2","displayName":"QA 51e7a3902ff2","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.073694824Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d4631054-c014-4395-bd48-54e0c3f185f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4631054-c014-4395-bd48-54e0c3f185f3
Content-Type: application/json

--- request body ---
{"handle":"qa-77761b4f18a7","password":"****"}

--- response: 200 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4631054-c014-4395-bd48-54e0c3f185f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c916cc3a-fa7b-489b-aad0-63b0fddfdb17"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2151958f-3d8a-4d5e-b6d4-6a5a0409aca7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2151958f-3d8a-4d5e-b6d4-6a5a0409aca7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-51e7a3902ff2","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-2151958f-3d8a-4d5e-b6d4-6a5a0409aca7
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
Location: /v1/conversations/cnv_db6a3a9f-de15-40ab-aac9-be23d2398ac1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_db6a3a9f-de15-40ab-aac9-be23d2398ac1","subject":"Error contract","status":"open","region":"eu","participants":["qa-77761b4f18a7","qa-51e7a3902ff2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.168378298Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-55267762-1815-43f3-a6d5-629848818fd8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-884a7bb78671475cafb36ffdc013dce0
X-Correlation-Id: qa-55267762-1815-43f3-a6d5-629848818fd8
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55267762-1815-43f3-a6d5-629848818fd8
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-55267762-1815-43f3-a6d5-629848818fd8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3af89827-da38-43b3-908a-db7f51dbd77b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3af89827-da38-43b3-908a-db7f51dbd77b
Content-Type: application/json

--- request body ---
{"handle":"qa-51e7a3902ff2","password":"****"}

--- response: 200 in 76 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-3af89827-da38-43b3-908a-db7f51dbd77b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_932a550d-cd51-437b-9562-8e2446d13863"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97f87b8a-d186-4b1b-8746-5bfe502e98c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97f87b8a-d186-4b1b-8746-5bfe502e98c0
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97f87b8a-d186-4b1b-8746-5bfe502e98c0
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
correlation: qa-5d76d6f3-bc17-4310-981f-859223f3d863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d76d6f3-bc17-4310-981f-859223f3d863
Content-Type: application/json

--- request body ---
{"handle":"qa-51e7a3902ff2","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d76d6f3-bc17-4310-981f-859223f3d863
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5d76d6f3-bc17-4310-981f-859223f3d863"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b1154151-1f1c-4bd1-9faa-52bda48f039b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1154151-1f1c-4bd1-9faa-52bda48f039b
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b1154151-1f1c-4bd1-9faa-52bda48f039b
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-16941214-d5f4-483f-9267-0ae9565cc5d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16941214-d5f4-483f-9267-0ae9565cc5d4
Content-Type: application/json

--- request body ---
{"handle":"qa-77761b4f18a7","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16941214-d5f4-483f-9267-0ae9565cc5d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16941214-d5f4-483f-9267-0ae9565cc5d4"}
```
