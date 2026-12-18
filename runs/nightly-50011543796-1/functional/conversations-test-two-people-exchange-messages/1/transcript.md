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
| 1 | `POST /v1/accounts` | 201 | 318 | `qa-4efa4e5a-eedb-41df-a94e-57903fd15098` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-2c5e4918-01ad-42ad-8721-fa2cd556108c` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-51675aec-56e5-4e43-bfee-707e5cc55dfa` |
| 4 | `POST /v1/conversations` | 201 | 43 | `qa-6ae355d0-8620-49dc-9227-d940dc55cc79` |
| 5 | `POST /v1/auth/token` | 200 | 13 | `qa-a0fbdf6d-521b-4c74-8a36-92eeabe42b59` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-0533bc5e-a2d6-4ead-88a8-f7d4c42cf71c` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-c5664bff-456e-4c8c-9588-f8214d8a62c6` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-95ff26f2-1178-4972-84a7-56aaa7012295` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-4f5ceb8a-ef2e-4175-801e-e7ba8f161f05` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-5baa9b85-8d64-46fa-a96b-c00213d4fc51` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-2d0df1ed-302d-4fd9-99dc-b23f35ca7a4e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4efa4e5a-eedb-41df-a94e-57903fd15098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4efa4e5a-eedb-41df-a94e-57903fd15098
Content-Type: application/json

--- request body ---
{"handle":"qa-b89c055dfac6","displayName":"QA b89c055dfac6","password":"****","region":"eu"}

--- response: 201 in 318 ms ---
Date: Thu, 17 Dec 2026 08:35:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4efa4e5a-eedb-41df-a94e-57903fd15098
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
Location: /v1/accounts/qa-b89c055dfac6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1429cc75-a844-422e-8586-3960182b412a","handle":"qa-b89c055dfac6","displayName":"QA b89c055dfac6","region":"eu","role":"user","createdAt":"2026-12-17T08:35:40.657055884Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2c5e4918-01ad-42ad-8721-fa2cd556108c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c5e4918-01ad-42ad-8721-fa2cd556108c
Content-Type: application/json

--- request body ---
{"handle":"qa-678331d3482b","displayName":"QA 678331d3482b","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c5e4918-01ad-42ad-8721-fa2cd556108c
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
Location: /v1/accounts/qa-678331d3482b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7aad8386-ac80-47da-81fb-96824696dcfc","handle":"qa-678331d3482b","displayName":"QA 678331d3482b","region":"eu","role":"user","createdAt":"2026-12-17T08:35:40.968445687Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-51675aec-56e5-4e43-bfee-707e5cc55dfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51675aec-56e5-4e43-bfee-707e5cc55dfa
Content-Type: application/json

--- request body ---
{"handle":"qa-b89c055dfac6","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-51675aec-56e5-4e43-bfee-707e5cc55dfa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1429cc75-a844-422e-8586-3960182b412a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6ae355d0-8620-49dc-9227-d940dc55cc79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ae355d0-8620-49dc-9227-d940dc55cc79
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-678331d3482b","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 43 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ae355d0-8620-49dc-9227-d940dc55cc79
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
Location: /v1/conversations/cnv_fffc0a17-a1fb-4949-9cd3-a345851a7761
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_fffc0a17-a1fb-4949-9cd3-a345851a7761","subject":"Lunch?","status":"open","region":"eu","participants":["qa-b89c055dfac6","qa-678331d3482b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:41.109261947Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a0fbdf6d-521b-4c74-8a36-92eeabe42b59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0fbdf6d-521b-4c74-8a36-92eeabe42b59
Content-Type: application/json

--- request body ---
{"handle":"qa-678331d3482b","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0fbdf6d-521b-4c74-8a36-92eeabe42b59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7aad8386-ac80-47da-81fb-96824696dcfc"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_fffc0a17-a1fb-4949-9cd3-a345851a7761/messages
correlation: qa-0533bc5e-a2d6-4ead-88a8-f7d4c42cf71c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0533bc5e-a2d6-4ead-88a8-f7d4c42cf71c
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0533bc5e-a2d6-4ead-88a8-f7d4c42cf71c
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

{"id":"msg_a3b3b034-ef16-43c2-af0a-f05f7e1b5c69","conversationId":"cnv_fffc0a17-a1fb-4949-9cd3-a345851a7761","sender":"qa-678331d3482b","body":"Friday works","createdAt":"2026-12-17T08:35:41.215775602Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_fffc0a17-a1fb-4949-9cd3-a345851a7761/messages
correlation: qa-c5664bff-456e-4c8c-9588-f8214d8a62c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5664bff-456e-4c8c-9588-f8214d8a62c6
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5664bff-456e-4c8c-9588-f8214d8a62c6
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

{"items":[{"id":"msg_2e275c8a-8dae-43dc-9f02-b9dd4e57520a","conversationId":"cnv_fffc0a17-a1fb-4949-9cd3-a345851a7761","sender":"qa-b89c055dfac6","body":"Free on Friday?","createdAt":"2026-12-17T08:35:41.109470945Z"},{"id":"msg_a3b3b034-ef16-43c2-af0a-f05f7e1b5c69","conversationId":"cnv_fffc0a17-a1fb-4949-9cd3-a345851a7761","sender":"qa-678331d3482b","body":"Friday works","createdAt":"2026-12-17T08:35:41.215775602Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95ff26f2-1178-4972-84a7-56aaa7012295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95ff26f2-1178-4972-84a7-56aaa7012295
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95ff26f2-1178-4972-84a7-56aaa7012295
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
correlation: qa-4f5ceb8a-ef2e-4175-801e-e7ba8f161f05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f5ceb8a-ef2e-4175-801e-e7ba8f161f05
Content-Type: application/json

--- request body ---
{"handle":"qa-678331d3482b","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f5ceb8a-ef2e-4175-801e-e7ba8f161f05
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f5ceb8a-ef2e-4175-801e-e7ba8f161f05"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5baa9b85-8d64-46fa-a96b-c00213d4fc51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5baa9b85-8d64-46fa-a96b-c00213d4fc51
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5baa9b85-8d64-46fa-a96b-c00213d4fc51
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
correlation: qa-2d0df1ed-302d-4fd9-99dc-b23f35ca7a4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d0df1ed-302d-4fd9-99dc-b23f35ca7a4e
Content-Type: application/json

--- request body ---
{"handle":"qa-b89c055dfac6","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d0df1ed-302d-4fd9-99dc-b23f35ca7a4e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d0df1ed-302d-4fd9-99dc-b23f35ca7a4e"}
```
