# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-cd9aed83-e6ad-461f-845c-f5e8df4676c0` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-da8b9116-d102-4e47-bd27-5b15fc833535` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-3763ea6b-cbbe-4951-9e37-d99326eba182` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-e4a71578-8aee-4dec-ae80-9faae6a16ab8` |
| 5 | `POST /v1/credits/purchases` | 422 | 10 | `qa-38a5e295-d1e3-43ad-937c-2eee178d391a` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-d9621eb2-ee6c-4454-acdb-50da1fe1539c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-3dd603f9-a918-4351-aa5e-275ccf0f834c` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-f030e990-9ee0-48e5-83c9-829da655fb64` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-b043b73a-6d5c-4afc-9bdc-73fbd8d00fd3` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-586345ec-802a-4ba2-8211-6fa83c193c51` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd9aed83-e6ad-461f-845c-f5e8df4676c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd9aed83-e6ad-461f-845c-f5e8df4676c0
Content-Type: application/json

--- request body ---
{"handle":"qa-e9a1e39ddc60","displayName":"QA e9a1e39ddc60","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd9aed83-e6ad-461f-845c-f5e8df4676c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Location: /v1/accounts/qa-e9a1e39ddc60
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ecf77757-117e-49ad-8d11-08ebf72a8748","handle":"qa-e9a1e39ddc60","displayName":"QA e9a1e39ddc60","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.976966377Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-da8b9116-d102-4e47-bd27-5b15fc833535

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da8b9116-d102-4e47-bd27-5b15fc833535
Content-Type: application/json

--- request body ---
{"handle":"qa-8850e625bb85","displayName":"QA 8850e625bb85","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-da8b9116-d102-4e47-bd27-5b15fc833535
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Location: /v1/accounts/qa-8850e625bb85
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b52a497b-4706-47a6-a641-ab692c072a37","handle":"qa-8850e625bb85","displayName":"QA 8850e625bb85","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.011052755Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3763ea6b-cbbe-4951-9e37-d99326eba182

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3763ea6b-cbbe-4951-9e37-d99326eba182
Content-Type: application/json

--- request body ---
{"handle":"qa-e9a1e39ddc60","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3763ea6b-cbbe-4951-9e37-d99326eba182
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ecf77757-117e-49ad-8d11-08ebf72a8748"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e4a71578-8aee-4dec-ae80-9faae6a16ab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4a71578-8aee-4dec-ae80-9faae6a16ab8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8850e625bb85","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4a71578-8aee-4dec-ae80-9faae6a16ab8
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
Location: /v1/conversations/cnv_4d08e291-29f7-4222-a110-c2c9d4ee1e15
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4d08e291-29f7-4222-a110-c2c9d4ee1e15","subject":"Error contract","status":"open","region":"eu","participants":["qa-e9a1e39ddc60","qa-8850e625bb85"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:42.061184502Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-38a5e295-d1e3-43ad-937c-2eee178d391a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-435f3cd75399437d8b38096c2ea3027d
X-Correlation-Id: qa-38a5e295-d1e3-43ad-937c-2eee178d391a
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38a5e295-d1e3-43ad-937c-2eee178d391a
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-38a5e295-d1e3-43ad-937c-2eee178d391a","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d9621eb2-ee6c-4454-acdb-50da1fe1539c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9621eb2-ee6c-4454-acdb-50da1fe1539c
Content-Type: application/json

--- request body ---
{"handle":"qa-8850e625bb85","password":"****"}

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9621eb2-ee6c-4454-acdb-50da1fe1539c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b52a497b-4706-47a6-a641-ab692c072a37"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3dd603f9-a918-4351-aa5e-275ccf0f834c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dd603f9-a918-4351-aa5e-275ccf0f834c
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3dd603f9-a918-4351-aa5e-275ccf0f834c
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
correlation: qa-f030e990-9ee0-48e5-83c9-829da655fb64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f030e990-9ee0-48e5-83c9-829da655fb64
Content-Type: application/json

--- request body ---
{"handle":"qa-8850e625bb85","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f030e990-9ee0-48e5-83c9-829da655fb64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f030e990-9ee0-48e5-83c9-829da655fb64"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b043b73a-6d5c-4afc-9bdc-73fbd8d00fd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b043b73a-6d5c-4afc-9bdc-73fbd8d00fd3
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b043b73a-6d5c-4afc-9bdc-73fbd8d00fd3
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
correlation: qa-586345ec-802a-4ba2-8211-6fa83c193c51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-586345ec-802a-4ba2-8211-6fa83c193c51
Content-Type: application/json

--- request body ---
{"handle":"qa-e9a1e39ddc60","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-586345ec-802a-4ba2-8211-6fa83c193c51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-586345ec-802a-4ba2-8211-6fa83c193c51"}
```
