# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 575 | `qa-0b8c89ae-821b-4b95-bae7-ee9378146043` |
| 2 | `POST /v1/accounts` | 201 | 71 | `qa-5e6d053c-4f31-4bd1-83a6-f373665212bb` |
| 3 | `POST /v1/auth/token` | 200 | 83 | `qa-9e876f0f-b205-410d-ae57-967323bded54` |
| 4 | `POST /v1/conversations` | 201 | 89 | `qa-7d1b2c4e-9d7e-4b98-95a3-d9c37f3ff4ec` |
| 5 | `POST /v1/auth/token` | 422 | 85 | `qa-f8a7be5e-f7ea-48d4-97b1-81e52891f354` |
| 6 | `POST /v1/auth/token` | 200 | 51 | `qa-cf3de833-3074-451d-b676-d49e5d240847` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-8e73129c-622f-46e8-b998-73f6d75e262b` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-544b2661-c0ea-4e29-af43-f4c451c418ab` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-24d39d7a-cd0b-4d2a-8892-e06fa0bb2590` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-ddddb194-d7ad-4740-acf7-66a347b7414f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0b8c89ae-821b-4b95-bae7-ee9378146043

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b8c89ae-821b-4b95-bae7-ee9378146043
Content-Type: application/json

--- request body ---
{"handle":"qa-9300cc7100b0","displayName":"QA 9300cc7100b0","password":"****","region":"eu"}

--- response: 201 in 575 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b8c89ae-821b-4b95-bae7-ee9378146043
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
Location: /v1/accounts/qa-9300cc7100b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c2514a1a-66a9-4946-8909-4c920bbafcc7","handle":"qa-9300cc7100b0","displayName":"QA 9300cc7100b0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.577953541Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e6d053c-4f31-4bd1-83a6-f373665212bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e6d053c-4f31-4bd1-83a6-f373665212bb
Content-Type: application/json

--- request body ---
{"handle":"qa-cdadb181d21c","displayName":"QA cdadb181d21c","password":"****","region":"eu"}

--- response: 201 in 71 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e6d053c-4f31-4bd1-83a6-f373665212bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-cdadb181d21c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f060d6a9-479a-495d-ac7e-a61073d9b321","handle":"qa-cdadb181d21c","displayName":"QA cdadb181d21c","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.043449573Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9e876f0f-b205-410d-ae57-967323bded54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e876f0f-b205-410d-ae57-967323bded54
Content-Type: application/json

--- request body ---
{"handle":"qa-9300cc7100b0","password":"****"}

--- response: 200 in 83 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e876f0f-b205-410d-ae57-967323bded54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c2514a1a-66a9-4946-8909-4c920bbafcc7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7d1b2c4e-9d7e-4b98-95a3-d9c37f3ff4ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d1b2c4e-9d7e-4b98-95a3-d9c37f3ff4ec
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cdadb181d21c","subject":"Error contract","message":"Hi"}

--- response: 201 in 89 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d1b2c4e-9d7e-4b98-95a3-d9c37f3ff4ec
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
Location: /v1/conversations/cnv_1551fca9-4ecb-4dc3-bd38-2bc7f91299b9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1551fca9-4ecb-4dc3-bd38-2bc7f91299b9","subject":"Error contract","status":"open","region":"eu","participants":["qa-9300cc7100b0","qa-cdadb181d21c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.314292086Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f8a7be5e-f7ea-48d4-97b1-81e52891f354

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8a7be5e-f7ea-48d4-97b1-81e52891f354
Content-Type: application/json

--- request body ---
{"handle":"qa-9300cc7100b0","password":"****","ttlSeconds":0}

--- response: 422 in 85 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8a7be5e-f7ea-48d4-97b1-81e52891f354
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-f8a7be5e-f7ea-48d4-97b1-81e52891f354","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cf3de833-3074-451d-b676-d49e5d240847

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf3de833-3074-451d-b676-d49e5d240847
Content-Type: application/json

--- request body ---
{"handle":"qa-cdadb181d21c","password":"****"}

--- response: 200 in 51 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf3de833-3074-451d-b676-d49e5d240847
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f060d6a9-479a-495d-ac7e-a61073d9b321"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e73129c-622f-46e8-b998-73f6d75e262b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e73129c-622f-46e8-b998-73f6d75e262b
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e73129c-622f-46e8-b998-73f6d75e262b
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
correlation: qa-544b2661-c0ea-4e29-af43-f4c451c418ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-544b2661-c0ea-4e29-af43-f4c451c418ab
Content-Type: application/json

--- request body ---
{"handle":"qa-cdadb181d21c","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-544b2661-c0ea-4e29-af43-f4c451c418ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-544b2661-c0ea-4e29-af43-f4c451c418ab"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24d39d7a-cd0b-4d2a-8892-e06fa0bb2590

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24d39d7a-cd0b-4d2a-8892-e06fa0bb2590
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24d39d7a-cd0b-4d2a-8892-e06fa0bb2590
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ddddb194-d7ad-4740-acf7-66a347b7414f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddddb194-d7ad-4740-acf7-66a347b7414f
Content-Type: application/json

--- request body ---
{"handle":"qa-9300cc7100b0","password":"****"}

--- response: 401 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ddddb194-d7ad-4740-acf7-66a347b7414f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ddddb194-d7ad-4740-acf7-66a347b7414f"}
```
