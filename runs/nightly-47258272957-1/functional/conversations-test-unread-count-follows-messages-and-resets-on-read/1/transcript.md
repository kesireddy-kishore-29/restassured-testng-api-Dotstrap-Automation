# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 360 | `qa-ab2dcd63-a1ed-40c1-9864-8cfc16d12e41` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-fc9b1ec7-f1f3-4ea5-ae97-64847a99d19c` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-575ade95-6d39-4710-bffe-885d70bf33ce` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-8f04dfe9-8764-41d9-bf86-5052d66624b4` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 35 | `qa-145ae37d-320b-4626-b0d8-636a3d69c530` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-7b69b15d-298f-457a-a908-205e304702b7` |
| 7 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-62a3a606-c32a-4cf4-b052-f314f6b96a55` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 13 | `qa-392db03d-3ddb-45d6-a554-7f6e3f25b755` |
| 9 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-2f898e57-3402-4667-b4e9-df713d2f1575` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-09e3b54a-b726-43ef-8516-ac63b846db57` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-238a0b05-a5df-432b-b5ca-8fa9a28a4762` |
| 12 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-2505ceb2-ce43-48d8-9cef-471099b4c949` |
| 13 | `POST /v1/auth/token` | 401 | 5 | `qa-1403d51c-095e-4fa2-a801-93460cf28596` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ab2dcd63-a1ed-40c1-9864-8cfc16d12e41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab2dcd63-a1ed-40c1-9864-8cfc16d12e41
Content-Type: application/json

--- request body ---
{"handle":"qa-50e24819280f","displayName":"QA 50e24819280f","password":"****","region":"eu"}

--- response: 201 in 360 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab2dcd63-a1ed-40c1-9864-8cfc16d12e41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-50e24819280f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5552377a-c09e-4fa4-8d86-80aea0b27c42","handle":"qa-50e24819280f","displayName":"QA 50e24819280f","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.379434476Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fc9b1ec7-f1f3-4ea5-ae97-64847a99d19c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc9b1ec7-f1f3-4ea5-ae97-64847a99d19c
Content-Type: application/json

--- request body ---
{"handle":"qa-e9cb07daa092","displayName":"QA e9cb07daa092","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc9b1ec7-f1f3-4ea5-ae97-64847a99d19c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-e9cb07daa092
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da06bd13-7f31-4b8e-a039-8f49164ee23f","handle":"qa-e9cb07daa092","displayName":"QA e9cb07daa092","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.780673372Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-575ade95-6d39-4710-bffe-885d70bf33ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-575ade95-6d39-4710-bffe-885d70bf33ce
Content-Type: application/json

--- request body ---
{"handle":"qa-50e24819280f","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-575ade95-6d39-4710-bffe-885d70bf33ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5552377a-c09e-4fa4-8d86-80aea0b27c42"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8f04dfe9-8764-41d9-bf86-5052d66624b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f04dfe9-8764-41d9-bf86-5052d66624b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e9cb07daa092","subject":"Updates","message":"First"}

--- response: 201 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f04dfe9-8764-41d9-bf86-5052d66624b4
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
Location: /v1/conversations/cnv_75ce3a26-034a-4747-a9f1-005afdd48a14
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_75ce3a26-034a-4747-a9f1-005afdd48a14","subject":"Updates","status":"open","region":"eu","participants":["qa-50e24819280f","qa-e9cb07daa092"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:49.908517339Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_75ce3a26-034a-4747-a9f1-005afdd48a14/messages
correlation: qa-145ae37d-320b-4626-b0d8-636a3d69c530

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-145ae37d-320b-4626-b0d8-636a3d69c530
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-145ae37d-320b-4626-b0d8-636a3d69c530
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
Content-Length: 197

{"id":"msg_b99712a5-0de3-4368-a8bf-6dade0798c1d","conversationId":"cnv_75ce3a26-034a-4747-a9f1-005afdd48a14","sender":"qa-50e24819280f","body":"Second","createdAt":"2026-12-04T03:19:50.042033194Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7b69b15d-298f-457a-a908-205e304702b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b69b15d-298f-457a-a908-205e304702b7
Content-Type: application/json

--- request body ---
{"handle":"qa-e9cb07daa092","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b69b15d-298f-457a-a908-205e304702b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da06bd13-7f31-4b8e-a039-8f49164ee23f"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_75ce3a26-034a-4747-a9f1-005afdd48a14
correlation: qa-62a3a606-c32a-4cf4-b052-f314f6b96a55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62a3a606-c32a-4cf4-b052-f314f6b96a55
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-62a3a606-c32a-4cf4-b052-f314f6b96a55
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_75ce3a26-034a-4747-a9f1-005afdd48a14","subject":"Updates","status":"open","region":"eu","participants":["qa-50e24819280f","qa-e9cb07daa092"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-04T03:19:49.908517339Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_75ce3a26-034a-4747-a9f1-005afdd48a14/read
correlation: qa-392db03d-3ddb-45d6-a554-7f6e3f25b755

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-392db03d-3ddb-45d6-a554-7f6e3f25b755
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-392db03d-3ddb-45d6-a554-7f6e3f25b755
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
Content-Length: 77

{"conversationId":"cnv_75ce3a26-034a-4747-a9f1-005afdd48a14","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_75ce3a26-034a-4747-a9f1-005afdd48a14
correlation: qa-2f898e57-3402-4667-b4e9-df713d2f1575

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f898e57-3402-4667-b4e9-df713d2f1575
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f898e57-3402-4667-b4e9-df713d2f1575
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
Content-Length: 230

{"id":"cnv_75ce3a26-034a-4747-a9f1-005afdd48a14","subject":"Updates","status":"open","region":"eu","participants":["qa-50e24819280f","qa-e9cb07daa092"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-04T03:19:49.908517339Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09e3b54a-b726-43ef-8516-ac63b846db57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09e3b54a-b726-43ef-8516-ac63b846db57
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09e3b54a-b726-43ef-8516-ac63b846db57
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-238a0b05-a5df-432b-b5ca-8fa9a28a4762

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-238a0b05-a5df-432b-b5ca-8fa9a28a4762
Content-Type: application/json

--- request body ---
{"handle":"qa-e9cb07daa092","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-238a0b05-a5df-432b-b5ca-8fa9a28a4762
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-238a0b05-a5df-432b-b5ca-8fa9a28a4762"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2505ceb2-ce43-48d8-9cef-471099b4c949

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2505ceb2-ce43-48d8-9cef-471099b4c949
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2505ceb2-ce43-48d8-9cef-471099b4c949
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-1403d51c-095e-4fa2-a801-93460cf28596

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1403d51c-095e-4fa2-a801-93460cf28596
Content-Type: application/json

--- request body ---
{"handle":"qa-50e24819280f","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1403d51c-095e-4fa2-a801-93460cf28596
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1403d51c-095e-4fa2-a801-93460cf28596"}
```
