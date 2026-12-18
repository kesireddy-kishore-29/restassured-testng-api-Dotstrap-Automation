# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-309ed159-21be-4840-bb85-99e8a30e8072` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-9fc8ede4-bf0a-4c7e-8dea-2672057095d8` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-b6ea1bd8-be45-4c64-ab88-52313f6b7635` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-07fcdfb4-5457-43f8-8f33-842dd9607c47` |
| 5 | `POST /v1/accounts` | 422 | 7 | `qa-caa0eb59-3732-469b-a22d-b98fb3c62be5` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-6ebbc007-9086-4225-a030-cecc26f16634` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-fe2c7e65-411f-4593-9911-6cec2afe500c` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-f231fdd9-4592-4ed4-80ec-7882440c7104` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-be1791f2-6f22-4d84-9f6b-7be231d09394` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-d4177ee3-5db0-464f-a019-5c155f2360fc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-309ed159-21be-4840-bb85-99e8a30e8072

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-309ed159-21be-4840-bb85-99e8a30e8072
Content-Type: application/json

--- request body ---
{"handle":"qa-f9965eff4842","displayName":"QA f9965eff4842","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-309ed159-21be-4840-bb85-99e8a30e8072
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 9
Location: /v1/accounts/qa-f9965eff4842
X-Served-Region: eu
Content-Length: 181

{"id":"acc_957076bf-fe70-46c2-9b79-2d2fbad965c0","handle":"qa-f9965eff4842","displayName":"QA f9965eff4842","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.948766723Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9fc8ede4-bf0a-4c7e-8dea-2672057095d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fc8ede4-bf0a-4c7e-8dea-2672057095d8
Content-Type: application/json

--- request body ---
{"handle":"qa-d839b4b10c10","displayName":"QA d839b4b10c10","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fc8ede4-bf0a-4c7e-8dea-2672057095d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 9
Location: /v1/accounts/qa-d839b4b10c10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d02a6247-227e-4895-a6e7-59b5c00b3203","handle":"qa-d839b4b10c10","displayName":"QA d839b4b10c10","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.982569838Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b6ea1bd8-be45-4c64-ab88-52313f6b7635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6ea1bd8-be45-4c64-ab88-52313f6b7635
Content-Type: application/json

--- request body ---
{"handle":"qa-f9965eff4842","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6ea1bd8-be45-4c64-ab88-52313f6b7635
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_957076bf-fe70-46c2-9b79-2d2fbad965c0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-07fcdfb4-5457-43f8-8f33-842dd9607c47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07fcdfb4-5457-43f8-8f33-842dd9607c47
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d839b4b10c10","subject":"Error contract","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-07fcdfb4-5457-43f8-8f33-842dd9607c47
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
Location: /v1/conversations/cnv_413ff041-68c7-4ce2-8efd-8265248cf61d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_413ff041-68c7-4ce2-8efd-8265248cf61d","subject":"Error contract","status":"open","region":"eu","participants":["qa-f9965eff4842","qa-d839b4b10c10"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.055086047Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-caa0eb59-3732-469b-a22d-b98fb3c62be5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caa0eb59-3732-469b-a22d-b98fb3c62be5
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-caa0eb59-3732-469b-a22d-b98fb3c62be5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 9
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-caa0eb59-3732-469b-a22d-b98fb3c62be5","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6ebbc007-9086-4225-a030-cecc26f16634

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ebbc007-9086-4225-a030-cecc26f16634
Content-Type: application/json

--- request body ---
{"handle":"qa-d839b4b10c10","password":"****"}

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ebbc007-9086-4225-a030-cecc26f16634
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d02a6247-227e-4895-a6e7-59b5c00b3203"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fe2c7e65-411f-4593-9911-6cec2afe500c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe2c7e65-411f-4593-9911-6cec2afe500c
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fe2c7e65-411f-4593-9911-6cec2afe500c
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
correlation: qa-f231fdd9-4592-4ed4-80ec-7882440c7104

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f231fdd9-4592-4ed4-80ec-7882440c7104
Content-Type: application/json

--- request body ---
{"handle":"qa-d839b4b10c10","password":"****"}

--- response: 401 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f231fdd9-4592-4ed4-80ec-7882440c7104
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f231fdd9-4592-4ed4-80ec-7882440c7104"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be1791f2-6f22-4d84-9f6b-7be231d09394

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be1791f2-6f22-4d84-9f6b-7be231d09394
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be1791f2-6f22-4d84-9f6b-7be231d09394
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
correlation: qa-d4177ee3-5db0-464f-a019-5c155f2360fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4177ee3-5db0-464f-a019-5c155f2360fc
Content-Type: application/json

--- request body ---
{"handle":"qa-f9965eff4842","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4177ee3-5db0-464f-a019-5c155f2360fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4177ee3-5db0-464f-a019-5c155f2360fc"}
```
