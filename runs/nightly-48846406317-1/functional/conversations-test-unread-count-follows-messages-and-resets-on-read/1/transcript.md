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
| 1 | `POST /v1/accounts` | 201 | 411 | `qa-1d3ad805-18d4-40db-b36b-6f47c83b9a55` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-3b713527-5fbc-47df-9305-1888d0c4e77f` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-8422495c-33e7-4aa5-93a7-21cbb35c0143` |
| 4 | `POST /v1/conversations` | 201 | 49 | `qa-e319e6ea-2443-4797-8541-7966d81e6119` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 38 | `qa-b6220eeb-08c6-46ae-8bfe-f385898abe42` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-37b86515-5c8a-4cab-a3ee-2db33aa3c6b9` |
| 7 | `GET /v1/conversations/{id}` | 200 | 19 | `qa-a9333e36-13af-4864-a039-ac30c9adc5dc` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 12 | `qa-0873a63c-8024-415f-89c1-43c89693cf8b` |
| 9 | `GET /v1/conversations/{id}` | 200 | 18 | `qa-0ca3bf0a-9c07-49f4-9cd3-46129ad05006` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-8d5fc345-94b9-46ef-a893-81e0d1f30871` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-27985609-ead0-4fc3-b99d-ed9f16f6557e` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-629d7795-13aa-4d89-9ea4-991a992de66e` |
| 13 | `POST /v1/auth/token` | 401 | 6 | `qa-bfc075cd-cf15-4391-9bc8-54f615b4c6fe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d3ad805-18d4-40db-b36b-6f47c83b9a55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d3ad805-18d4-40db-b36b-6f47c83b9a55
Content-Type: application/json

--- request body ---
{"handle":"qa-6bd1f5deb43f","displayName":"QA 6bd1f5deb43f","password":"****","region":"eu"}

--- response: 201 in 411 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d3ad805-18d4-40db-b36b-6f47c83b9a55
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
Location: /v1/accounts/qa-6bd1f5deb43f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7cbd6c2-a4a9-40d6-86b7-d661624b6eaa","handle":"qa-6bd1f5deb43f","displayName":"QA 6bd1f5deb43f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.495928901Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3b713527-5fbc-47df-9305-1888d0c4e77f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b713527-5fbc-47df-9305-1888d0c4e77f
Content-Type: application/json

--- request body ---
{"handle":"qa-45d35130be63","displayName":"QA 45d35130be63","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b713527-5fbc-47df-9305-1888d0c4e77f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-45d35130be63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a6da887-a5cb-4313-a93d-a7dec1c8e6d6","handle":"qa-45d35130be63","displayName":"QA 45d35130be63","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.859146956Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8422495c-33e7-4aa5-93a7-21cbb35c0143

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8422495c-33e7-4aa5-93a7-21cbb35c0143
Content-Type: application/json

--- request body ---
{"handle":"qa-6bd1f5deb43f","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8422495c-33e7-4aa5-93a7-21cbb35c0143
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7cbd6c2-a4a9-40d6-86b7-d661624b6eaa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e319e6ea-2443-4797-8541-7966d81e6119

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e319e6ea-2443-4797-8541-7966d81e6119
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-45d35130be63","subject":"Updates","message":"First"}

--- response: 201 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e319e6ea-2443-4797-8541-7966d81e6119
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
Location: /v1/conversations/cnv_969b4d9b-be72-4152-ae94-821063b6a722
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_969b4d9b-be72-4152-ae94-821063b6a722","subject":"Updates","status":"open","region":"eu","participants":["qa-6bd1f5deb43f","qa-45d35130be63"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:08.970108516Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_969b4d9b-be72-4152-ae94-821063b6a722/messages
correlation: qa-b6220eeb-08c6-46ae-8bfe-f385898abe42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6220eeb-08c6-46ae-8bfe-f385898abe42
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6220eeb-08c6-46ae-8bfe-f385898abe42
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

{"id":"msg_2a57d01a-e512-4804-96b7-3aaa651478ca","conversationId":"cnv_969b4d9b-be72-4152-ae94-821063b6a722","sender":"qa-6bd1f5deb43f","body":"Second","createdAt":"2026-12-11T18:22:09.077236198Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-37b86515-5c8a-4cab-a3ee-2db33aa3c6b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37b86515-5c8a-4cab-a3ee-2db33aa3c6b9
Content-Type: application/json

--- request body ---
{"handle":"qa-45d35130be63","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-37b86515-5c8a-4cab-a3ee-2db33aa3c6b9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a6da887-a5cb-4313-a93d-a7dec1c8e6d6"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_969b4d9b-be72-4152-ae94-821063b6a722
correlation: qa-a9333e36-13af-4864-a039-ac30c9adc5dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9333e36-13af-4864-a039-ac30c9adc5dc
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9333e36-13af-4864-a039-ac30c9adc5dc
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

{"id":"cnv_969b4d9b-be72-4152-ae94-821063b6a722","subject":"Updates","status":"open","region":"eu","participants":["qa-6bd1f5deb43f","qa-45d35130be63"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-11T18:22:08.970108516Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_969b4d9b-be72-4152-ae94-821063b6a722/read
correlation: qa-0873a63c-8024-415f-89c1-43c89693cf8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0873a63c-8024-415f-89c1-43c89693cf8b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0873a63c-8024-415f-89c1-43c89693cf8b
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

{"conversationId":"cnv_969b4d9b-be72-4152-ae94-821063b6a722","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_969b4d9b-be72-4152-ae94-821063b6a722
correlation: qa-0ca3bf0a-9c07-49f4-9cd3-46129ad05006

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ca3bf0a-9c07-49f4-9cd3-46129ad05006
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ca3bf0a-9c07-49f4-9cd3-46129ad05006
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

{"id":"cnv_969b4d9b-be72-4152-ae94-821063b6a722","subject":"Updates","status":"open","region":"eu","participants":["qa-6bd1f5deb43f","qa-45d35130be63"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-11T18:22:08.970108516Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d5fc345-94b9-46ef-a893-81e0d1f30871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d5fc345-94b9-46ef-a893-81e0d1f30871
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d5fc345-94b9-46ef-a893-81e0d1f30871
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
correlation: qa-27985609-ead0-4fc3-b99d-ed9f16f6557e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27985609-ead0-4fc3-b99d-ed9f16f6557e
Content-Type: application/json

--- request body ---
{"handle":"qa-45d35130be63","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27985609-ead0-4fc3-b99d-ed9f16f6557e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-27985609-ead0-4fc3-b99d-ed9f16f6557e"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-629d7795-13aa-4d89-9ea4-991a992de66e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-629d7795-13aa-4d89-9ea4-991a992de66e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-629d7795-13aa-4d89-9ea4-991a992de66e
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
correlation: qa-bfc075cd-cf15-4391-9bc8-54f615b4c6fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfc075cd-cf15-4391-9bc8-54f615b4c6fe
Content-Type: application/json

--- request body ---
{"handle":"qa-6bd1f5deb43f","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfc075cd-cf15-4391-9bc8-54f615b4c6fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bfc075cd-cf15-4391-9bc8-54f615b4c6fe"}
```
