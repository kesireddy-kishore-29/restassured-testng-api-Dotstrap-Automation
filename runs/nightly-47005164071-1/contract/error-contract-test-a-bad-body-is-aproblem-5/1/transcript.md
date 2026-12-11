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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-394a2232-6dab-438a-b457-bb6773cad4ed` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-34176e01-ee6b-4fd5-be42-82940cf5a53f` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-9afcba8c-148f-4fe4-8017-7e8580c46fab` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-0424a824-50b1-42d9-9e51-df1aed6e37a3` |
| 5 | `POST /v1/accounts` | 422 | 16 | `qa-9f3d89d5-d7b7-4437-8673-47c6557709c8` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-d7e9fe97-daf3-4c59-898d-5b08f74861d9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-65b93b75-1792-4dfa-be21-25e05497c9e6` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-3dca3347-b749-4ce5-b8bf-66eb38beefc3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-9677c231-1044-403c-aacc-5da5ff46e4e5` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-3fc70d5d-c0a8-4ce2-ace6-70f6196c429e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-394a2232-6dab-438a-b457-bb6773cad4ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-394a2232-6dab-438a-b457-bb6773cad4ed
Content-Type: application/json

--- request body ---
{"handle":"qa-5ae8d2010f32","displayName":"QA 5ae8d2010f32","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-394a2232-6dab-438a-b457-bb6773cad4ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 9
Location: /v1/accounts/qa-5ae8d2010f32
X-Served-Region: eu
Content-Length: 181

{"id":"acc_efc6e975-d710-4b8a-86e2-766eb3ba770f","handle":"qa-5ae8d2010f32","displayName":"QA 5ae8d2010f32","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.062079546Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-34176e01-ee6b-4fd5-be42-82940cf5a53f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34176e01-ee6b-4fd5-be42-82940cf5a53f
Content-Type: application/json

--- request body ---
{"handle":"qa-66ee81d22b4c","displayName":"QA 66ee81d22b4c","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-34176e01-ee6b-4fd5-be42-82940cf5a53f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Location: /v1/accounts/qa-66ee81d22b4c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_841b177d-7bb8-48d5-8bac-cf54adb3d447","handle":"qa-66ee81d22b4c","displayName":"QA 66ee81d22b4c","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.117781173Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9afcba8c-148f-4fe4-8017-7e8580c46fab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9afcba8c-148f-4fe4-8017-7e8580c46fab
Content-Type: application/json

--- request body ---
{"handle":"qa-5ae8d2010f32","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9afcba8c-148f-4fe4-8017-7e8580c46fab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_efc6e975-d710-4b8a-86e2-766eb3ba770f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0424a824-50b1-42d9-9e51-df1aed6e37a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0424a824-50b1-42d9-9e51-df1aed6e37a3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-66ee81d22b4c","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0424a824-50b1-42d9-9e51-df1aed6e37a3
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
Location: /v1/conversations/cnv_8ccc2323-db0c-4c8f-b17c-cf9d09b47578
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8ccc2323-db0c-4c8f-b17c-cf9d09b47578","subject":"Error contract","status":"open","region":"eu","participants":["qa-5ae8d2010f32","qa-66ee81d22b4c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.197796311Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-9f3d89d5-d7b7-4437-8673-47c6557709c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f3d89d5-d7b7-4437-8673-47c6557709c8
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f3d89d5-d7b7-4437-8673-47c6557709c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-9f3d89d5-d7b7-4437-8673-47c6557709c8","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d7e9fe97-daf3-4c59-898d-5b08f74861d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7e9fe97-daf3-4c59-898d-5b08f74861d9
Content-Type: application/json

--- request body ---
{"handle":"qa-66ee81d22b4c","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7e9fe97-daf3-4c59-898d-5b08f74861d9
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_841b177d-7bb8-48d5-8bac-cf54adb3d447"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65b93b75-1792-4dfa-be21-25e05497c9e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65b93b75-1792-4dfa-be21-25e05497c9e6
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65b93b75-1792-4dfa-be21-25e05497c9e6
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
correlation: qa-3dca3347-b749-4ce5-b8bf-66eb38beefc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dca3347-b749-4ce5-b8bf-66eb38beefc3
Content-Type: application/json

--- request body ---
{"handle":"qa-66ee81d22b4c","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3dca3347-b749-4ce5-b8bf-66eb38beefc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3dca3347-b749-4ce5-b8bf-66eb38beefc3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9677c231-1044-403c-aacc-5da5ff46e4e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9677c231-1044-403c-aacc-5da5ff46e4e5
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9677c231-1044-403c-aacc-5da5ff46e4e5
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
correlation: qa-3fc70d5d-c0a8-4ce2-ace6-70f6196c429e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fc70d5d-c0a8-4ce2-ace6-70f6196c429e
Content-Type: application/json

--- request body ---
{"handle":"qa-5ae8d2010f32","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3fc70d5d-c0a8-4ce2-ace6-70f6196c429e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3fc70d5d-c0a8-4ce2-ace6-70f6196c429e"}
```
