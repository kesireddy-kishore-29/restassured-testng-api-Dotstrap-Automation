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
| 1 | `POST /v1/accounts` | 201 | 345 | `qa-f75b65d2-18f0-4844-9861-2c9316988ac1` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-ab371fa5-c889-4582-8cd6-86fb1e24a022` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-af5f5f5b-38a0-475f-b8e7-a8bdd662c6c0` |
| 4 | `POST /v1/conversations` | 201 | 48 | `qa-a9c9a71b-f870-4c68-9786-d61a4028b801` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 49 | `qa-67b3ac54-702c-446c-87c9-708ed234694c` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-d7233a59-162e-4dc7-b342-9aa0223f3f02` |
| 7 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-fffb1f41-4351-4f3f-980b-513573a3a993` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 13 | `qa-5d200f12-e86c-4906-bd4b-453492f84348` |
| 9 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-ce001b6c-d3d2-4c38-a8ee-27dd993b6bb8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-2df9618e-7671-408b-9da3-23633b493e58` |
| 11 | `POST /v1/auth/token` | 401 | 24 | `qa-04b93cf9-bf4d-4ac7-a1a6-d66b6bc6e140` |
| 12 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c156e7b3-8a56-4995-8c4e-392f249f255d` |
| 13 | `POST /v1/auth/token` | 401 | 5 | `qa-8a5d4eee-46b7-40b8-94a4-eac27e90c1c6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f75b65d2-18f0-4844-9861-2c9316988ac1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f75b65d2-18f0-4844-9861-2c9316988ac1
Content-Type: application/json

--- request body ---
{"handle":"qa-71093edd3017","displayName":"QA 71093edd3017","password":"****","region":"eu"}

--- response: 201 in 345 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f75b65d2-18f0-4844-9861-2c9316988ac1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-71093edd3017
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df3877bd-8f26-4818-b46a-100d658b6c5e","handle":"qa-71093edd3017","displayName":"QA 71093edd3017","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.407220243Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ab371fa5-c889-4582-8cd6-86fb1e24a022

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab371fa5-c889-4582-8cd6-86fb1e24a022
Content-Type: application/json

--- request body ---
{"handle":"qa-209a8d25d077","displayName":"QA 209a8d25d077","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab371fa5-c889-4582-8cd6-86fb1e24a022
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
Location: /v1/accounts/qa-209a8d25d077
X-Served-Region: eu
Content-Length: 181

{"id":"acc_810bb79c-2dc9-41fb-ac41-43cfff16bdc6","handle":"qa-209a8d25d077","displayName":"QA 209a8d25d077","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.679636970Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af5f5f5b-38a0-475f-b8e7-a8bdd662c6c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af5f5f5b-38a0-475f-b8e7-a8bdd662c6c0
Content-Type: application/json

--- request body ---
{"handle":"qa-71093edd3017","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-af5f5f5b-38a0-475f-b8e7-a8bdd662c6c0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df3877bd-8f26-4818-b46a-100d658b6c5e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a9c9a71b-f870-4c68-9786-d61a4028b801

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9c9a71b-f870-4c68-9786-d61a4028b801
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-209a8d25d077","subject":"Updates","message":"First"}

--- response: 201 in 48 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9c9a71b-f870-4c68-9786-d61a4028b801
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
Location: /v1/conversations/cnv_224ab872-a594-4cdc-b835-300a774d164a
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_224ab872-a594-4cdc-b835-300a774d164a","subject":"Updates","status":"open","region":"eu","participants":["qa-71093edd3017","qa-209a8d25d077"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:42.797436828Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_224ab872-a594-4cdc-b835-300a774d164a/messages
correlation: qa-67b3ac54-702c-446c-87c9-708ed234694c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67b3ac54-702c-446c-87c9-708ed234694c
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 49 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-67b3ac54-702c-446c-87c9-708ed234694c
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

{"id":"msg_25204dfa-21b5-4158-b286-150db552c5b9","conversationId":"cnv_224ab872-a594-4cdc-b835-300a774d164a","sender":"qa-71093edd3017","body":"Second","createdAt":"2026-12-16T13:34:42.884307294Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d7233a59-162e-4dc7-b342-9aa0223f3f02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7233a59-162e-4dc7-b342-9aa0223f3f02
Content-Type: application/json

--- request body ---
{"handle":"qa-209a8d25d077","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7233a59-162e-4dc7-b342-9aa0223f3f02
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_810bb79c-2dc9-41fb-ac41-43cfff16bdc6"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_224ab872-a594-4cdc-b835-300a774d164a
correlation: qa-fffb1f41-4351-4f3f-980b-513573a3a993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fffb1f41-4351-4f3f-980b-513573a3a993
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-fffb1f41-4351-4f3f-980b-513573a3a993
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

{"id":"cnv_224ab872-a594-4cdc-b835-300a774d164a","subject":"Updates","status":"open","region":"eu","participants":["qa-71093edd3017","qa-209a8d25d077"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-16T13:34:42.797436828Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_224ab872-a594-4cdc-b835-300a774d164a/read
correlation: qa-5d200f12-e86c-4906-bd4b-453492f84348

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d200f12-e86c-4906-bd4b-453492f84348
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d200f12-e86c-4906-bd4b-453492f84348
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

{"conversationId":"cnv_224ab872-a594-4cdc-b835-300a774d164a","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_224ab872-a594-4cdc-b835-300a774d164a
correlation: qa-ce001b6c-d3d2-4c38-a8ee-27dd993b6bb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce001b6c-d3d2-4c38-a8ee-27dd993b6bb8
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce001b6c-d3d2-4c38-a8ee-27dd993b6bb8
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

{"id":"cnv_224ab872-a594-4cdc-b835-300a774d164a","subject":"Updates","status":"open","region":"eu","participants":["qa-71093edd3017","qa-209a8d25d077"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-16T13:34:42.797436828Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2df9618e-7671-408b-9da3-23633b493e58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2df9618e-7671-408b-9da3-23633b493e58
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2df9618e-7671-408b-9da3-23633b493e58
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
correlation: qa-04b93cf9-bf4d-4ac7-a1a6-d66b6bc6e140

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04b93cf9-bf4d-4ac7-a1a6-d66b6bc6e140
Content-Type: application/json

--- request body ---
{"handle":"qa-209a8d25d077","password":"****"}

--- response: 401 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04b93cf9-bf4d-4ac7-a1a6-d66b6bc6e140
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-04b93cf9-bf4d-4ac7-a1a6-d66b6bc6e140"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c156e7b3-8a56-4995-8c4e-392f249f255d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c156e7b3-8a56-4995-8c4e-392f249f255d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c156e7b3-8a56-4995-8c4e-392f249f255d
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
correlation: qa-8a5d4eee-46b7-40b8-94a4-eac27e90c1c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a5d4eee-46b7-40b8-94a4-eac27e90c1c6
Content-Type: application/json

--- request body ---
{"handle":"qa-71093edd3017","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a5d4eee-46b7-40b8-94a4-eac27e90c1c6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a5d4eee-46b7-40b8-94a4-eac27e90c1c6"}
```
