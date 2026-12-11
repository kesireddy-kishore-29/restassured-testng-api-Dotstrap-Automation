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
| 1 | `POST /v1/accounts` | 201 | 287 | `qa-9ed820fa-76c8-4def-a5d5-f80e09f2ceff` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-66815fc1-718d-41cb-8e56-716bd465d70d` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-4b828888-55b6-4ea4-999d-39961956b1d7` |
| 4 | `POST /v1/conversations` | 201 | 37 | `qa-1965938c-af86-49d1-992e-4622254ede0d` |
| 5 | `POST /v1/auth/token` | 200 | 19 | `qa-909487e6-0277-4941-9a69-aab7284a6345` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-9ebe8f3c-8788-4586-ae1e-cecbaee8e58c` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-70080756-634b-42a6-80f3-35bbd735914c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-57f095cd-d599-4747-b032-adeec177b934` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-a095e4b8-22ef-49dc-ad9f-bfbe9ddfa883` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1e2e7d6b-1280-49ec-80a5-dde0c52dc107` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-d4e0923c-7c9b-494a-89b7-cf20504789bf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9ed820fa-76c8-4def-a5d5-f80e09f2ceff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ed820fa-76c8-4def-a5d5-f80e09f2ceff
Content-Type: application/json

--- request body ---
{"handle":"qa-9f0c78619530","displayName":"QA 9f0c78619530","password":"****","region":"eu"}

--- response: 201 in 287 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ed820fa-76c8-4def-a5d5-f80e09f2ceff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-9f0c78619530
X-Served-Region: eu
Content-Length: 181

{"id":"acc_813e7082-e79a-4aa4-88c2-a73c24df6a7f","handle":"qa-9f0c78619530","displayName":"QA 9f0c78619530","region":"eu","role":"user","createdAt":"2026-12-10T16:58:07.468073867Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-66815fc1-718d-41cb-8e56-716bd465d70d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66815fc1-718d-41cb-8e56-716bd465d70d
Content-Type: application/json

--- request body ---
{"handle":"qa-d0a6926588c2","displayName":"QA d0a6926588c2","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-66815fc1-718d-41cb-8e56-716bd465d70d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-d0a6926588c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fb616d1b-80eb-4ebf-93e8-48920b729d07","handle":"qa-d0a6926588c2","displayName":"QA d0a6926588c2","region":"eu","role":"user","createdAt":"2026-12-10T16:58:07.746763930Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4b828888-55b6-4ea4-999d-39961956b1d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b828888-55b6-4ea4-999d-39961956b1d7
Content-Type: application/json

--- request body ---
{"handle":"qa-9f0c78619530","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b828888-55b6-4ea4-999d-39961956b1d7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_813e7082-e79a-4aa4-88c2-a73c24df6a7f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1965938c-af86-49d1-992e-4622254ede0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1965938c-af86-49d1-992e-4622254ede0d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d0a6926588c2","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-1965938c-af86-49d1-992e-4622254ede0d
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
Location: /v1/conversations/cnv_91d47c75-7b52-4241-853b-f04a4b5760c6
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_91d47c75-7b52-4241-853b-f04a4b5760c6","subject":"Lunch?","status":"open","region":"eu","participants":["qa-9f0c78619530","qa-d0a6926588c2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:07.834409101Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-909487e6-0277-4941-9a69-aab7284a6345

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-909487e6-0277-4941-9a69-aab7284a6345
Content-Type: application/json

--- request body ---
{"handle":"qa-d0a6926588c2","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-909487e6-0277-4941-9a69-aab7284a6345
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fb616d1b-80eb-4ebf-93e8-48920b729d07"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_91d47c75-7b52-4241-853b-f04a4b5760c6/messages
correlation: qa-9ebe8f3c-8788-4586-ae1e-cecbaee8e58c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ebe8f3c-8788-4586-ae1e-cecbaee8e58c
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ebe8f3c-8788-4586-ae1e-cecbaee8e58c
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

{"id":"msg_1a35ecd8-df90-49a3-8c76-aab8b5783afa","conversationId":"cnv_91d47c75-7b52-4241-853b-f04a4b5760c6","sender":"qa-d0a6926588c2","body":"Friday works","createdAt":"2026-12-10T16:58:07.943550598Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_91d47c75-7b52-4241-853b-f04a4b5760c6/messages
correlation: qa-70080756-634b-42a6-80f3-35bbd735914c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70080756-634b-42a6-80f3-35bbd735914c
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-70080756-634b-42a6-80f3-35bbd735914c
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

{"items":[{"id":"msg_a07bf96d-899d-4c9f-ba6f-893d0b6ada31","conversationId":"cnv_91d47c75-7b52-4241-853b-f04a4b5760c6","sender":"qa-9f0c78619530","body":"Free on Friday?","createdAt":"2026-12-10T16:58:07.834559920Z"},{"id":"msg_1a35ecd8-df90-49a3-8c76-aab8b5783afa","conversationId":"cnv_91d47c75-7b52-4241-853b-f04a4b5760c6","sender":"qa-d0a6926588c2","body":"Friday works","createdAt":"2026-12-10T16:58:07.943550598Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-57f095cd-d599-4747-b032-adeec177b934

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57f095cd-d599-4747-b032-adeec177b934
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-57f095cd-d599-4747-b032-adeec177b934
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
correlation: qa-a095e4b8-22ef-49dc-ad9f-bfbe9ddfa883

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a095e4b8-22ef-49dc-ad9f-bfbe9ddfa883
Content-Type: application/json

--- request body ---
{"handle":"qa-d0a6926588c2","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a095e4b8-22ef-49dc-ad9f-bfbe9ddfa883
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a095e4b8-22ef-49dc-ad9f-bfbe9ddfa883"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e2e7d6b-1280-49ec-80a5-dde0c52dc107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e2e7d6b-1280-49ec-80a5-dde0c52dc107
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e2e7d6b-1280-49ec-80a5-dde0c52dc107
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
correlation: qa-d4e0923c-7c9b-494a-89b7-cf20504789bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4e0923c-7c9b-494a-89b7-cf20504789bf
Content-Type: application/json

--- request body ---
{"handle":"qa-9f0c78619530","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4e0923c-7c9b-494a-89b7-cf20504789bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4e0923c-7c9b-494a-89b7-cf20504789bf"}
```
