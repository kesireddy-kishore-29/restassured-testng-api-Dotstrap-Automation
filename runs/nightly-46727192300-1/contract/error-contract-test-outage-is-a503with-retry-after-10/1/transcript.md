# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-e6e3b159-9fb8-4a75-aa9a-8edc6c02590d` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-db8cf098-5fe0-4f07-8c40-563c35176946` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-3ba7a9c9-3f79-4fd0-ad0f-382c5ae61a8a` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-5e0b02d5-e154-475e-936e-11efe0851600` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 33 | `qa-119b73f2-3d82-44a8-ab81-4b7fce1b0baa` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-a994b0d5-2747-4ae9-8317-bad795b048ae` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-05ea4ec8-3272-4669-8e7e-4c0d638c8001` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-76c72654-2fa9-4fc1-9ac0-939e4e4ba573` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-c6763826-a4e5-426b-ba3a-cdcfdd66e529` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-74b47ede-921c-452b-8b36-694848589a4f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6e3b159-9fb8-4a75-aa9a-8edc6c02590d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6e3b159-9fb8-4a75-aa9a-8edc6c02590d
Content-Type: application/json

--- request body ---
{"handle":"qa-720e37be6c5c","displayName":"QA 720e37be6c5c","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6e3b159-9fb8-4a75-aa9a-8edc6c02590d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Location: /v1/accounts/qa-720e37be6c5c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0fdfc31-db41-4471-b50a-b85355ccb804","handle":"qa-720e37be6c5c","displayName":"QA 720e37be6c5c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.530506448Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-db8cf098-5fe0-4f07-8c40-563c35176946

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db8cf098-5fe0-4f07-8c40-563c35176946
Content-Type: application/json

--- request body ---
{"handle":"qa-6e568ee95f40","displayName":"QA 6e568ee95f40","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-db8cf098-5fe0-4f07-8c40-563c35176946
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Location: /v1/accounts/qa-6e568ee95f40
X-Served-Region: eu
Content-Length: 181

{"id":"acc_17b71a7c-d9f9-4c26-9710-650bbad0754d","handle":"qa-6e568ee95f40","displayName":"QA 6e568ee95f40","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.578745129Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3ba7a9c9-3f79-4fd0-ad0f-382c5ae61a8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ba7a9c9-3f79-4fd0-ad0f-382c5ae61a8a
Content-Type: application/json

--- request body ---
{"handle":"qa-720e37be6c5c","password":"****"}

--- response: 200 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ba7a9c9-3f79-4fd0-ad0f-382c5ae61a8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0fdfc31-db41-4471-b50a-b85355ccb804"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5e0b02d5-e154-475e-936e-11efe0851600

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e0b02d5-e154-475e-936e-11efe0851600
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6e568ee95f40","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e0b02d5-e154-475e-936e-11efe0851600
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
Location: /v1/conversations/cnv_c2f733f6-9f46-4c61-90b3-4077637f9684
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c2f733f6-9f46-4c61-90b3-4077637f9684","subject":"Error contract","status":"open","region":"eu","participants":["qa-720e37be6c5c","qa-6e568ee95f40"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.672036438Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c2f733f6-9f46-4c61-90b3-4077637f9684/messages
correlation: qa-119b73f2-3d82-44a8-ab81-4b7fce1b0baa

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 6e5669bd-51f6-4536-8439-05ba660a527c
X-Correlation-Id: qa-119b73f2-3d82-44a8-ab81-4b7fce1b0baa
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-119b73f2-3d82-44a8-ab81-4b7fce1b0baa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_c2f733f6-9f46-4c61-90b3-4077637f9684/messages","correlationId":"qa-119b73f2-3d82-44a8-ab81-4b7fce1b0baa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a994b0d5-2747-4ae9-8317-bad795b048ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a994b0d5-2747-4ae9-8317-bad795b048ae
Content-Type: application/json

--- request body ---
{"handle":"qa-6e568ee95f40","password":"****"}

--- response: 200 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a994b0d5-2747-4ae9-8317-bad795b048ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_17b71a7c-d9f9-4c26-9710-650bbad0754d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05ea4ec8-3272-4669-8e7e-4c0d638c8001

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05ea4ec8-3272-4669-8e7e-4c0d638c8001
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05ea4ec8-3272-4669-8e7e-4c0d638c8001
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
correlation: qa-76c72654-2fa9-4fc1-9ac0-939e4e4ba573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76c72654-2fa9-4fc1-9ac0-939e4e4ba573
Content-Type: application/json

--- request body ---
{"handle":"qa-6e568ee95f40","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76c72654-2fa9-4fc1-9ac0-939e4e4ba573
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-76c72654-2fa9-4fc1-9ac0-939e4e4ba573"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c6763826-a4e5-426b-ba3a-cdcfdd66e529

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6763826-a4e5-426b-ba3a-cdcfdd66e529
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c6763826-a4e5-426b-ba3a-cdcfdd66e529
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
correlation: qa-74b47ede-921c-452b-8b36-694848589a4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74b47ede-921c-452b-8b36-694848589a4f
Content-Type: application/json

--- request body ---
{"handle":"qa-720e37be6c5c","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74b47ede-921c-452b-8b36-694848589a4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-74b47ede-921c-452b-8b36-694848589a4f"}
```
