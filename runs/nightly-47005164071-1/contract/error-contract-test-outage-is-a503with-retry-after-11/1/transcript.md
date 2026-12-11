# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-21487d84-6157-4a3b-802d-abb511abc4e3` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-91e9e63d-0fbf-423d-af50-51c97db9b377` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-88d8fac9-de4e-4168-87a3-b6ae530e76ce` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-65cb51e1-cc55-4684-a064-113f7a980b01` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 15 | `qa-8f592559-4b58-4cda-8d86-95048de0d72d` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-a7ddaa26-81bb-4357-9f0a-c500e7ba3e6a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-71aff0f7-480c-43d7-9b49-e13d35f4db33` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-4373b507-e825-46e4-ae7a-b9b47b954208` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-8b8c8565-7a33-438c-9b5d-0892ea36b651` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-4c6d7de2-ce7d-4d78-8cb4-7e477b83aefe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-21487d84-6157-4a3b-802d-abb511abc4e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21487d84-6157-4a3b-802d-abb511abc4e3
Content-Type: application/json

--- request body ---
{"handle":"qa-b0dd2590b5dd","displayName":"QA b0dd2590b5dd","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-21487d84-6157-4a3b-802d-abb511abc4e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Location: /v1/accounts/qa-b0dd2590b5dd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9fafa09c-c900-45cb-887f-a9ec70809f5e","handle":"qa-b0dd2590b5dd","displayName":"QA b0dd2590b5dd","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.584579371Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-91e9e63d-0fbf-423d-af50-51c97db9b377

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91e9e63d-0fbf-423d-af50-51c97db9b377
Content-Type: application/json

--- request body ---
{"handle":"qa-a02469456382","displayName":"QA a02469456382","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-91e9e63d-0fbf-423d-af50-51c97db9b377
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Location: /v1/accounts/qa-a02469456382
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54e67c23-bdc7-40ed-95b4-5ee96cd6578c","handle":"qa-a02469456382","displayName":"QA a02469456382","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.616678283Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-88d8fac9-de4e-4168-87a3-b6ae530e76ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88d8fac9-de4e-4168-87a3-b6ae530e76ce
Content-Type: application/json

--- request body ---
{"handle":"qa-b0dd2590b5dd","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-88d8fac9-de4e-4168-87a3-b6ae530e76ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9fafa09c-c900-45cb-887f-a9ec70809f5e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-65cb51e1-cc55-4684-a064-113f7a980b01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65cb51e1-cc55-4684-a064-113f7a980b01
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a02469456382","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-65cb51e1-cc55-4684-a064-113f7a980b01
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
Location: /v1/conversations/cnv_032442a1-80b7-4bb9-bd58-5f4a0efa4b93
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_032442a1-80b7-4bb9-bd58-5f4a0efa4b93","subject":"Error contract","status":"open","region":"eu","participants":["qa-b0dd2590b5dd","qa-a02469456382"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.659518477Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_032442a1-80b7-4bb9-bd58-5f4a0efa4b93/read
correlation: qa-8f592559-4b58-4cda-8d86-95048de0d72d

--- request headers ---
Accept: application/json
X-Fault-Key: 3778f79d-2645-4566-bc70-7be3af6e85f3
X-Fault: unavailable-once
X-Correlation-Id: qa-8f592559-4b58-4cda-8d86-95048de0d72d
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f592559-4b58-4cda-8d86-95048de0d72d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_032442a1-80b7-4bb9-bd58-5f4a0efa4b93/read","correlationId":"qa-8f592559-4b58-4cda-8d86-95048de0d72d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a7ddaa26-81bb-4357-9f0a-c500e7ba3e6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7ddaa26-81bb-4357-9f0a-c500e7ba3e6a
Content-Type: application/json

--- request body ---
{"handle":"qa-a02469456382","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7ddaa26-81bb-4357-9f0a-c500e7ba3e6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54e67c23-bdc7-40ed-95b4-5ee96cd6578c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-71aff0f7-480c-43d7-9b49-e13d35f4db33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71aff0f7-480c-43d7-9b49-e13d35f4db33
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-71aff0f7-480c-43d7-9b49-e13d35f4db33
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
correlation: qa-4373b507-e825-46e4-ae7a-b9b47b954208

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4373b507-e825-46e4-ae7a-b9b47b954208
Content-Type: application/json

--- request body ---
{"handle":"qa-a02469456382","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4373b507-e825-46e4-ae7a-b9b47b954208
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4373b507-e825-46e4-ae7a-b9b47b954208"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b8c8565-7a33-438c-9b5d-0892ea36b651

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b8c8565-7a33-438c-9b5d-0892ea36b651
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b8c8565-7a33-438c-9b5d-0892ea36b651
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
correlation: qa-4c6d7de2-ce7d-4d78-8cb4-7e477b83aefe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c6d7de2-ce7d-4d78-8cb4-7e477b83aefe
Content-Type: application/json

--- request body ---
{"handle":"qa-b0dd2590b5dd","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c6d7de2-ce7d-4d78-8cb4-7e477b83aefe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c6d7de2-ce7d-4d78-8cb4-7e477b83aefe"}
```
