# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 376 | `qa-fe2cb0f1-9d58-437f-bd11-5fdbe01e4ffe` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-3993abe6-9c96-48c3-a710-1e6fac9cccb9` |
| 3 | `POST /v1/accounts` | 201 | 42 | `qa-336da82c-b3d6-4060-8524-1a4580c5bdfd` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-62d50831-7abd-487e-a292-80c43468958a` |
| 5 | `POST /v1/conversations` | 201 | 26 | `qa-b4fa4924-9b94-44f2-b262-778afb64336d` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-c05482b4-c08e-44bb-a2dc-9c385be39ac5` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 11 | `qa-5429bb5e-757c-4555-b566-1e6869d177cb` |
| 8 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-0e019c92-0fa7-4da1-9cfd-2802a1f466a6` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-e8758e7e-45c5-48a9-98d7-052c67a0538a` |
| 10 | `POST /v1/auth/token` | 200 | 22 | `qa-f2202f1c-c89b-4ef1-826c-88457a2b7ee3` |
| 11 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-924665f0-ac79-4952-8a9f-038d22681949` |
| 12 | `POST /v1/auth/token` | 401 | 20 | `qa-8f8501d1-6576-48f0-b06d-9940218d73a0` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-30ef9dc2-f9a1-4c02-b029-a2e316f168a7` |
| 14 | `POST /v1/auth/token` | 401 | 16 | `qa-07f2a88d-5b7c-4750-b0ac-ee1c9a4452b5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fe2cb0f1-9d58-437f-bd11-5fdbe01e4ffe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe2cb0f1-9d58-437f-bd11-5fdbe01e4ffe
Content-Type: application/json

--- request body ---
{"handle":"qa-5b2c5e54d7ec","displayName":"QA 5b2c5e54d7ec","password":"****","region":"eu"}

--- response: 201 in 376 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe2cb0f1-9d58-437f-bd11-5fdbe01e4ffe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-5b2c5e54d7ec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e9e2f4f3-942a-47cf-9be8-717a373a9dce","handle":"qa-5b2c5e54d7ec","displayName":"QA 5b2c5e54d7ec","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.381649997Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3993abe6-9c96-48c3-a710-1e6fac9cccb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3993abe6-9c96-48c3-a710-1e6fac9cccb9
Content-Type: application/json

--- request body ---
{"handle":"qa-0e02305132e1","displayName":"QA 0e02305132e1","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3993abe6-9c96-48c3-a710-1e6fac9cccb9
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
Location: /v1/accounts/qa-0e02305132e1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7510b8a0-4be6-4d34-9bcf-131dae78f75c","handle":"qa-0e02305132e1","displayName":"QA 0e02305132e1","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.835887977Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-336da82c-b3d6-4060-8524-1a4580c5bdfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336da82c-b3d6-4060-8524-1a4580c5bdfd
Content-Type: application/json

--- request body ---
{"handle":"qa-64551182fbc2","displayName":"QA 64551182fbc2","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-336da82c-b3d6-4060-8524-1a4580c5bdfd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-64551182fbc2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1813d43-bec8-43ec-a42e-5307dda2f63f","handle":"qa-64551182fbc2","displayName":"QA 64551182fbc2","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.901574516Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-62d50831-7abd-487e-a292-80c43468958a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62d50831-7abd-487e-a292-80c43468958a
Content-Type: application/json

--- request body ---
{"handle":"qa-5b2c5e54d7ec","password":"****"}

--- response: 200 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-62d50831-7abd-487e-a292-80c43468958a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e9e2f4f3-942a-47cf-9be8-717a373a9dce"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b4fa4924-9b94-44f2-b262-778afb64336d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4fa4924-9b94-44f2-b262-778afb64336d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0e02305132e1","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4fa4924-9b94-44f2-b262-778afb64336d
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
Location: /v1/conversations/cnv_2c882167-e3d7-4d5e-8a57-f77ff9370723
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2c882167-e3d7-4d5e-8a57-f77ff9370723","subject":"Error contract","status":"open","region":"eu","participants":["qa-5b2c5e54d7ec","qa-0e02305132e1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.028190654Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c05482b4-c08e-44bb-a2dc-9c385be39ac5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c05482b4-c08e-44bb-a2dc-9c385be39ac5
Content-Type: application/json

--- request body ---
{"handle":"qa-64551182fbc2","password":"****"}

--- response: 200 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c05482b4-c08e-44bb-a2dc-9c385be39ac5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1813d43-bec8-43ec-a42e-5307dda2f63f"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_2c882167-e3d7-4d5e-8a57-f77ff9370723/messages
correlation: qa-5429bb5e-757c-4555-b566-1e6869d177cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5429bb5e-757c-4555-b566-1e6869d177cb
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5429bb5e-757c-4555-b566-1e6869d177cb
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_2c882167-e3d7-4d5e-8a57-f77ff9370723/messages","correlationId":"qa-5429bb5e-757c-4555-b566-1e6869d177cb"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0e019c92-0fa7-4da1-9cfd-2802a1f466a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e019c92-0fa7-4da1-9cfd-2802a1f466a6
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0e019c92-0fa7-4da1-9cfd-2802a1f466a6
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-e8758e7e-45c5-48a9-98d7-052c67a0538a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8758e7e-45c5-48a9-98d7-052c67a0538a
Content-Type: application/json

--- request body ---
{"handle":"qa-64551182fbc2","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8758e7e-45c5-48a9-98d7-052c67a0538a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e8758e7e-45c5-48a9-98d7-052c67a0538a"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f2202f1c-c89b-4ef1-826c-88457a2b7ee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2202f1c-c89b-4ef1-826c-88457a2b7ee3
Content-Type: application/json

--- request body ---
{"handle":"qa-0e02305132e1","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2202f1c-c89b-4ef1-826c-88457a2b7ee3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7510b8a0-4be6-4d34-9bcf-131dae78f75c"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-924665f0-ac79-4952-8a9f-038d22681949

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-924665f0-ac79-4952-8a9f-038d22681949
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-924665f0-ac79-4952-8a9f-038d22681949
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-8f8501d1-6576-48f0-b06d-9940218d73a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f8501d1-6576-48f0-b06d-9940218d73a0
Content-Type: application/json

--- request body ---
{"handle":"qa-0e02305132e1","password":"****"}

--- response: 401 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f8501d1-6576-48f0-b06d-9940218d73a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f8501d1-6576-48f0-b06d-9940218d73a0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30ef9dc2-f9a1-4c02-b029-a2e316f168a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30ef9dc2-f9a1-4c02-b029-a2e316f168a7
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30ef9dc2-f9a1-4c02-b029-a2e316f168a7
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-07f2a88d-5b7c-4750-b0ac-ee1c9a4452b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07f2a88d-5b7c-4750-b0ac-ee1c9a4452b5
Content-Type: application/json

--- request body ---
{"handle":"qa-5b2c5e54d7ec","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07f2a88d-5b7c-4750-b0ac-ee1c9a4452b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-07f2a88d-5b7c-4750-b0ac-ee1c9a4452b5"}
```
