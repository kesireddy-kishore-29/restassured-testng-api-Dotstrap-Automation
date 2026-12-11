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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-0257cd3c-f401-47e9-af22-a988f5ac9f32` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-bbe2c16f-6100-44c9-92cc-2d8e0e2fedd9` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-a487605b-a8fa-4da4-9550-3fb87ccd0252` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-49c42c1d-51e0-4af0-96d1-35e68516b09a` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-621cbf3f-ecdf-4112-aa71-c0e2414b52b5` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-eb814fd0-ef16-43b9-8b76-530aff03ea65` |
| 7 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-80f970ff-48f4-4d5a-90a8-6912b8e5382c` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-8f6d717f-bed1-4f8d-bd40-744c75ca0e1a` |
| 9 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-b55edcf8-349e-4960-a2ce-69e772794981` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-8086a732-46b0-4519-9d27-f008ea6d2eb5` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-fbaad9cb-8fcd-4cb7-ac1d-fc34a2f63f5d` |
| 12 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-8e901f12-d301-492d-af9e-d0ccb36cc181` |
| 13 | `POST /v1/auth/token` | 401 | 6 | `qa-91284d1f-15e7-48c4-bf25-6e9002bb7c5c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0257cd3c-f401-47e9-af22-a988f5ac9f32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0257cd3c-f401-47e9-af22-a988f5ac9f32
Content-Type: application/json

--- request body ---
{"handle":"qa-8b3547d167f1","displayName":"QA 8b3547d167f1","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0257cd3c-f401-47e9-af22-a988f5ac9f32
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
Location: /v1/accounts/qa-8b3547d167f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a1b3ff8-9931-43e3-b199-ee3c9235f27b","handle":"qa-8b3547d167f1","displayName":"QA 8b3547d167f1","region":"eu","role":"user","createdAt":"2026-12-08T13:25:13.182000151Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bbe2c16f-6100-44c9-92cc-2d8e0e2fedd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbe2c16f-6100-44c9-92cc-2d8e0e2fedd9
Content-Type: application/json

--- request body ---
{"handle":"qa-c4b082011a36","displayName":"QA c4b082011a36","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbe2c16f-6100-44c9-92cc-2d8e0e2fedd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-c4b082011a36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a0da4ce9-d744-4c74-a4b9-75c594163b06","handle":"qa-c4b082011a36","displayName":"QA c4b082011a36","region":"eu","role":"user","createdAt":"2026-12-08T13:25:13.206719948Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a487605b-a8fa-4da4-9550-3fb87ccd0252

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a487605b-a8fa-4da4-9550-3fb87ccd0252
Content-Type: application/json

--- request body ---
{"handle":"qa-8b3547d167f1","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-a487605b-a8fa-4da4-9550-3fb87ccd0252
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a1b3ff8-9931-43e3-b199-ee3c9235f27b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-49c42c1d-51e0-4af0-96d1-35e68516b09a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49c42c1d-51e0-4af0-96d1-35e68516b09a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c4b082011a36","subject":"Updates","message":"First"}

--- response: 201 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-49c42c1d-51e0-4af0-96d1-35e68516b09a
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
Location: /v1/conversations/cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5","subject":"Updates","status":"open","region":"eu","participants":["qa-8b3547d167f1","qa-c4b082011a36"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:13.248700727Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5/messages
correlation: qa-621cbf3f-ecdf-4112-aa71-c0e2414b52b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-621cbf3f-ecdf-4112-aa71-c0e2414b52b5
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-621cbf3f-ecdf-4112-aa71-c0e2414b52b5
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

{"id":"msg_fda4fa38-c2b8-4915-8f24-91698aad584d","conversationId":"cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5","sender":"qa-8b3547d167f1","body":"Second","createdAt":"2026-12-08T13:25:13.268053761Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eb814fd0-ef16-43b9-8b76-530aff03ea65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb814fd0-ef16-43b9-8b76-530aff03ea65
Content-Type: application/json

--- request body ---
{"handle":"qa-c4b082011a36","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb814fd0-ef16-43b9-8b76-530aff03ea65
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a0da4ce9-d744-4c74-a4b9-75c594163b06"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5
correlation: qa-80f970ff-48f4-4d5a-90a8-6912b8e5382c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80f970ff-48f4-4d5a-90a8-6912b8e5382c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-80f970ff-48f4-4d5a-90a8-6912b8e5382c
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

{"id":"cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5","subject":"Updates","status":"open","region":"eu","participants":["qa-8b3547d167f1","qa-c4b082011a36"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-08T13:25:13.248700727Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5/read
correlation: qa-8f6d717f-bed1-4f8d-bd40-744c75ca0e1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f6d717f-bed1-4f8d-bd40-744c75ca0e1a
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f6d717f-bed1-4f8d-bd40-744c75ca0e1a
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

{"conversationId":"cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5
correlation: qa-b55edcf8-349e-4960-a2ce-69e772794981

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b55edcf8-349e-4960-a2ce-69e772794981
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b55edcf8-349e-4960-a2ce-69e772794981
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

{"id":"cnv_8e2ab77c-16cf-4606-88eb-eec1c5a5b9e5","subject":"Updates","status":"open","region":"eu","participants":["qa-8b3547d167f1","qa-c4b082011a36"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-08T13:25:13.248700727Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8086a732-46b0-4519-9d27-f008ea6d2eb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8086a732-46b0-4519-9d27-f008ea6d2eb5
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8086a732-46b0-4519-9d27-f008ea6d2eb5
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
correlation: qa-fbaad9cb-8fcd-4cb7-ac1d-fc34a2f63f5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbaad9cb-8fcd-4cb7-ac1d-fc34a2f63f5d
Content-Type: application/json

--- request body ---
{"handle":"qa-c4b082011a36","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbaad9cb-8fcd-4cb7-ac1d-fc34a2f63f5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbaad9cb-8fcd-4cb7-ac1d-fc34a2f63f5d"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e901f12-d301-492d-af9e-d0ccb36cc181

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e901f12-d301-492d-af9e-d0ccb36cc181
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e901f12-d301-492d-af9e-d0ccb36cc181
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
correlation: qa-91284d1f-15e7-48c4-bf25-6e9002bb7c5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91284d1f-15e7-48c4-bf25-6e9002bb7c5c
Content-Type: application/json

--- request body ---
{"handle":"qa-8b3547d167f1","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91284d1f-15e7-48c4-bf25-6e9002bb7c5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91284d1f-15e7-48c4-bf25-6e9002bb7c5c"}
```
