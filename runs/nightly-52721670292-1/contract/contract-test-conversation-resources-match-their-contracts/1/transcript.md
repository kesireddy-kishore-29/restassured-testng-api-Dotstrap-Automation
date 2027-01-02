# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-728ba581-b85e-40ae-bbee-eda53a9ec5cd` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-5d6c4b09-7d95-4ab2-8b71-1b5643549b4c` |
| 3 | `POST /v1/auth/token` | 200 | 6 | `qa-8f5f4fc1-2055-41a1-ae01-5857b60cb334` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-622a324d-ab4d-456c-b861-c9edaf3474a8` |
| 5 | `GET /v1/conversations` | 200 | 10 | `qa-133409ca-1f41-4212-b72d-0a7822091805` |
| 6 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-a396d9b7-c7f5-4a73-910d-dbb94b339669` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-417f16e0-8cbe-4bed-a762-9b79a4cdba89` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-7aac3481-e014-4603-825d-9834dbebb539` |
| 9 | `POST /v1/auth/token` | 200 | 12 | `qa-30e6aaa3-1c57-414c-b046-de777664e5bb` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 9 | `qa-6b313390-3900-485b-b631-b2c3c01f3275` |
| 11 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-272c47e7-fb0e-48fe-abbd-a99c2c22a26e` |
| 12 | `POST /v1/auth/token` | 401 | 7 | `qa-9ebba00b-a350-41d4-8ff6-c7707128c211` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-60e684fb-ec5a-4787-a6f4-002ec5af0a17` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-18f06fb2-55b7-42c1-ba89-e54f51dcb4ef` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-728ba581-b85e-40ae-bbee-eda53a9ec5cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-728ba581-b85e-40ae-bbee-eda53a9ec5cd
Content-Type: application/json

--- request body ---
{"handle":"qa-2f7f9265be9a","displayName":"QA 2f7f9265be9a","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-728ba581-b85e-40ae-bbee-eda53a9ec5cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 7
Location: /v1/accounts/qa-2f7f9265be9a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2dcce2dd-8908-4d83-ba8f-3e2d9f73188e","handle":"qa-2f7f9265be9a","displayName":"QA 2f7f9265be9a","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.931652652Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5d6c4b09-7d95-4ab2-8b71-1b5643549b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d6c4b09-7d95-4ab2-8b71-1b5643549b4c
Content-Type: application/json

--- request body ---
{"handle":"qa-4dcbb1d5bd63","displayName":"QA 4dcbb1d5bd63","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d6c4b09-7d95-4ab2-8b71-1b5643549b4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 7
Location: /v1/accounts/qa-4dcbb1d5bd63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9db934f1-a193-4a6b-9c9d-4e6a44d08277","handle":"qa-4dcbb1d5bd63","displayName":"QA 4dcbb1d5bd63","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.952554838Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8f5f4fc1-2055-41a1-ae01-5857b60cb334

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f5f4fc1-2055-41a1-ae01-5857b60cb334
Content-Type: application/json

--- request body ---
{"handle":"qa-2f7f9265be9a","password":"****"}

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f5f4fc1-2055-41a1-ae01-5857b60cb334
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dcce2dd-8908-4d83-ba8f-3e2d9f73188e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-622a324d-ab4d-456c-b861-c9edaf3474a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-622a324d-ab4d-456c-b861-c9edaf3474a8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4dcbb1d5bd63","subject":"Contract check","message":"Hello"}

--- response: 201 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-622a324d-ab4d-456c-b861-c9edaf3474a8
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
Location: /v1/conversations/cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30","subject":"Contract check","status":"open","region":"eu","participants":["qa-2f7f9265be9a","qa-4dcbb1d5bd63"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.976380933Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-133409ca-1f41-4212-b72d-0a7822091805

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-133409ca-1f41-4212-b72d-0a7822091805
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-133409ca-1f41-4212-b72d-0a7822091805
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
Content-Length: 259

{"items":[{"id":"cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30","subject":"Contract check","status":"open","region":"eu","participants":["qa-2f7f9265be9a","qa-4dcbb1d5bd63"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.976380933Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30
correlation: qa-a396d9b7-c7f5-4a73-910d-dbb94b339669

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a396d9b7-c7f5-4a73-910d-dbb94b339669
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a396d9b7-c7f5-4a73-910d-dbb94b339669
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30","subject":"Contract check","status":"open","region":"eu","participants":["qa-2f7f9265be9a","qa-4dcbb1d5bd63"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.976380933Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30/messages
correlation: qa-417f16e0-8cbe-4bed-a762-9b79a4cdba89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-417f16e0-8cbe-4bed-a762-9b79a4cdba89
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-417f16e0-8cbe-4bed-a762-9b79a4cdba89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 197

{"id":"msg_c9124f6a-3436-43ac-878e-cdc7d0d8b501","conversationId":"cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30","sender":"qa-2f7f9265be9a","body":"Second","createdAt":"2026-12-30T09:31:20.026250675Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30/messages
correlation: qa-7aac3481-e014-4603-825d-9834dbebb539

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aac3481-e014-4603-825d-9834dbebb539
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7aac3481-e014-4603-825d-9834dbebb539
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_d3455b37-626b-4129-8343-4be9b9d1df88","conversationId":"cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30","sender":"qa-2f7f9265be9a","body":"Hello","createdAt":"2026-12-30T09:31:19.976385961Z"},{"id":"msg_c9124f6a-3436-43ac-878e-cdc7d0d8b501","conversationId":"cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30","sender":"qa-2f7f9265be9a","body":"Second","createdAt":"2026-12-30T09:31:20.026250675Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-30e6aaa3-1c57-414c-b046-de777664e5bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30e6aaa3-1c57-414c-b046-de777664e5bb
Content-Type: application/json

--- request body ---
{"handle":"qa-4dcbb1d5bd63","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-30e6aaa3-1c57-414c-b046-de777664e5bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9db934f1-a193-4a6b-9c9d-4e6a44d08277"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30/read
correlation: qa-6b313390-3900-485b-b631-b2c3c01f3275

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b313390-3900-485b-b631-b2c3c01f3275
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b313390-3900-485b-b631-b2c3c01f3275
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
Content-Length: 77

{"conversationId":"cnv_6cc58ee4-73c3-4386-aa94-5e05cc2cda30","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-272c47e7-fb0e-48fe-abbd-a99c2c22a26e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272c47e7-fb0e-48fe-abbd-a99c2c22a26e
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-272c47e7-fb0e-48fe-abbd-a99c2c22a26e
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-9ebba00b-a350-41d4-8ff6-c7707128c211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ebba00b-a350-41d4-8ff6-c7707128c211
Content-Type: application/json

--- request body ---
{"handle":"qa-4dcbb1d5bd63","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ebba00b-a350-41d4-8ff6-c7707128c211
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9ebba00b-a350-41d4-8ff6-c7707128c211"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-60e684fb-ec5a-4787-a6f4-002ec5af0a17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60e684fb-ec5a-4787-a6f4-002ec5af0a17
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-60e684fb-ec5a-4787-a6f4-002ec5af0a17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-18f06fb2-55b7-42c1-ba89-e54f51dcb4ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18f06fb2-55b7-42c1-ba89-e54f51dcb4ef
Content-Type: application/json

--- request body ---
{"handle":"qa-2f7f9265be9a","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18f06fb2-55b7-42c1-ba89-e54f51dcb4ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18f06fb2-55b7-42c1-ba89-e54f51dcb4ef"}
```
