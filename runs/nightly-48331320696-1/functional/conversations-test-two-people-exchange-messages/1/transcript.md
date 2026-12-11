# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 313 | `qa-01d77a75-a7a0-41ba-8507-28bd0e653db8` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-45a21e3c-48e6-4b82-be7d-f6f965a97d91` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-80f77907-c96f-41c5-b77c-fe6678589d00` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-086872f0-6146-4f26-b113-c51450605aa0` |
| 5 | `POST /v1/auth/token` | 200 | 14 | `qa-bc95eb2a-18a9-4441-a3a8-f157bc0a47c3` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 26 | `qa-a1087f48-07ac-4f53-92a7-4e77ec4fb3c7` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 19 | `qa-ef31d940-36c6-41e5-bd5b-31a2fc3f193f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ce0c88bd-2570-4e82-b277-5d53c4275953` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-c596b546-1f23-4849-903a-1532d024dcc3` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-5ad0c152-ca22-4df3-80af-65ac3226c59e` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-7a5980e1-018a-4706-9296-49eb2de98f5c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-01d77a75-a7a0-41ba-8507-28bd0e653db8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01d77a75-a7a0-41ba-8507-28bd0e653db8
Content-Type: application/json

--- request body ---
{"handle":"qa-e6a1d17ee29d","displayName":"QA e6a1d17ee29d","password":"****","region":"eu"}

--- response: 201 in 313 ms ---
Date: Wed, 09 Dec 2026 15:03:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-01d77a75-a7a0-41ba-8507-28bd0e653db8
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
Location: /v1/accounts/qa-e6a1d17ee29d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1d842f44-d0a3-4a13-be34-fa1dfaa81663","handle":"qa-e6a1d17ee29d","displayName":"QA e6a1d17ee29d","region":"eu","role":"user","createdAt":"2026-12-09T15:03:17.806414321Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-45a21e3c-48e6-4b82-be7d-f6f965a97d91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45a21e3c-48e6-4b82-be7d-f6f965a97d91
Content-Type: application/json

--- request body ---
{"handle":"qa-02d19d58d7a5","displayName":"QA 02d19d58d7a5","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-45a21e3c-48e6-4b82-be7d-f6f965a97d91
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
Location: /v1/accounts/qa-02d19d58d7a5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1706f214-278c-4d4f-82c0-a1c16a816185","handle":"qa-02d19d58d7a5","displayName":"QA 02d19d58d7a5","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.213601506Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-80f77907-c96f-41c5-b77c-fe6678589d00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80f77907-c96f-41c5-b77c-fe6678589d00
Content-Type: application/json

--- request body ---
{"handle":"qa-e6a1d17ee29d","password":"****"}

--- response: 200 in 34 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-80f77907-c96f-41c5-b77c-fe6678589d00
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1d842f44-d0a3-4a13-be34-fa1dfaa81663"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-086872f0-6146-4f26-b113-c51450605aa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-086872f0-6146-4f26-b113-c51450605aa0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-02d19d58d7a5","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 34 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-086872f0-6146-4f26-b113-c51450605aa0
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
Location: /v1/conversations/cnv_0ff3cd3d-129b-453c-8fc5-dc07bc292395
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_0ff3cd3d-129b-453c-8fc5-dc07bc292395","subject":"Lunch?","status":"open","region":"eu","participants":["qa-e6a1d17ee29d","qa-02d19d58d7a5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:18.361702353Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-bc95eb2a-18a9-4441-a3a8-f157bc0a47c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc95eb2a-18a9-4441-a3a8-f157bc0a47c3
Content-Type: application/json

--- request body ---
{"handle":"qa-02d19d58d7a5","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc95eb2a-18a9-4441-a3a8-f157bc0a47c3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1706f214-278c-4d4f-82c0-a1c16a816185"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_0ff3cd3d-129b-453c-8fc5-dc07bc292395/messages
correlation: qa-a1087f48-07ac-4f53-92a7-4e77ec4fb3c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1087f48-07ac-4f53-92a7-4e77ec4fb3c7
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1087f48-07ac-4f53-92a7-4e77ec4fb3c7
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
Content-Length: 203

{"id":"msg_26f853f4-eb1d-424e-963d-f01b4bd7bb21","conversationId":"cnv_0ff3cd3d-129b-453c-8fc5-dc07bc292395","sender":"qa-02d19d58d7a5","body":"Friday works","createdAt":"2026-12-09T15:03:18.460860109Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_0ff3cd3d-129b-453c-8fc5-dc07bc292395/messages
correlation: qa-ef31d940-36c6-41e5-bd5b-31a2fc3f193f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef31d940-36c6-41e5-bd5b-31a2fc3f193f
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef31d940-36c6-41e5-bd5b-31a2fc3f193f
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
Content-Length: 432

{"items":[{"id":"msg_20a6b7d0-604d-4c49-a5a5-75cf308c5034","conversationId":"cnv_0ff3cd3d-129b-453c-8fc5-dc07bc292395","sender":"qa-e6a1d17ee29d","body":"Free on Friday?","createdAt":"2026-12-09T15:03:18.361922475Z"},{"id":"msg_26f853f4-eb1d-424e-963d-f01b4bd7bb21","conversationId":"cnv_0ff3cd3d-129b-453c-8fc5-dc07bc292395","sender":"qa-02d19d58d7a5","body":"Friday works","createdAt":"2026-12-09T15:03:18.460860109Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce0c88bd-2570-4e82-b277-5d53c4275953

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce0c88bd-2570-4e82-b277-5d53c4275953
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce0c88bd-2570-4e82-b277-5d53c4275953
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
correlation: qa-c596b546-1f23-4849-903a-1532d024dcc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c596b546-1f23-4849-903a-1532d024dcc3
Content-Type: application/json

--- request body ---
{"handle":"qa-02d19d58d7a5","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c596b546-1f23-4849-903a-1532d024dcc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c596b546-1f23-4849-903a-1532d024dcc3"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ad0c152-ca22-4df3-80af-65ac3226c59e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad0c152-ca22-4df3-80af-65ac3226c59e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ad0c152-ca22-4df3-80af-65ac3226c59e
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
correlation: qa-7a5980e1-018a-4706-9296-49eb2de98f5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a5980e1-018a-4706-9296-49eb2de98f5c
Content-Type: application/json

--- request body ---
{"handle":"qa-e6a1d17ee29d","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a5980e1-018a-4706-9296-49eb2de98f5c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a5980e1-018a-4706-9296-49eb2de98f5c"}
```
