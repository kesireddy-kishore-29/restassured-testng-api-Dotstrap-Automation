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
| 1 | `POST /v1/accounts` | 201 | 330 | `qa-27a855b1-d462-49eb-a8e9-5c4162ef9079` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-2226ef6c-6275-46db-ae3d-78cf9cd1c3a3` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-f7c78a26-a13f-4ca8-9655-00c6171b2f9c` |
| 4 | `POST /v1/conversations` | 201 | 47 | `qa-aa15e352-a765-4978-a943-f2828050aca3` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 32 | `qa-16a88179-5e02-47ee-90f1-58ebdc50417c` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-f519dc10-13de-43c2-af90-dbd069af497b` |
| 7 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-55c4c81c-b78b-45b1-b8ff-7577d395ddc6` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 19 | `qa-15a71765-d169-4d2e-b193-79a67104044d` |
| 9 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-eb0268f6-ef7d-4a37-8cba-d294775080d1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-79a42b81-d6de-4fa3-b78f-8f836193b37c` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-f5cf6a84-b5ba-400e-912e-b6e0f75aea8e` |
| 12 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-654e9cc6-029d-40bb-8b91-3496bde40fd7` |
| 13 | `POST /v1/auth/token` | 401 | 21 | `qa-ec603413-3f2f-4826-9bac-de4d4a77548a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-27a855b1-d462-49eb-a8e9-5c4162ef9079

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27a855b1-d462-49eb-a8e9-5c4162ef9079
Content-Type: application/json

--- request body ---
{"handle":"qa-96e85e915745","displayName":"QA 96e85e915745","password":"****","region":"eu"}

--- response: 201 in 330 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-27a855b1-d462-49eb-a8e9-5c4162ef9079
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
Location: /v1/accounts/qa-96e85e915745
X-Served-Region: eu
Content-Length: 181

{"id":"acc_682c6f58-2b38-4bfa-9ec1-2000b7ed3ef1","handle":"qa-96e85e915745","displayName":"QA 96e85e915745","region":"eu","role":"user","createdAt":"2026-12-10T16:58:15.391163392Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2226ef6c-6275-46db-ae3d-78cf9cd1c3a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2226ef6c-6275-46db-ae3d-78cf9cd1c3a3
Content-Type: application/json

--- request body ---
{"handle":"qa-df428cf86f83","displayName":"QA df428cf86f83","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2226ef6c-6275-46db-ae3d-78cf9cd1c3a3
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
Location: /v1/accounts/qa-df428cf86f83
X-Served-Region: eu
Content-Length: 181

{"id":"acc_352d8def-0217-4b35-9839-64ab0cb334ee","handle":"qa-df428cf86f83","displayName":"QA df428cf86f83","region":"eu","role":"user","createdAt":"2026-12-10T16:58:15.683430301Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f7c78a26-a13f-4ca8-9655-00c6171b2f9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7c78a26-a13f-4ca8-9655-00c6171b2f9c
Content-Type: application/json

--- request body ---
{"handle":"qa-96e85e915745","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7c78a26-a13f-4ca8-9655-00c6171b2f9c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_682c6f58-2b38-4bfa-9ec1-2000b7ed3ef1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-aa15e352-a765-4978-a943-f2828050aca3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa15e352-a765-4978-a943-f2828050aca3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-df428cf86f83","subject":"Updates","message":"First"}

--- response: 201 in 47 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa15e352-a765-4978-a943-f2828050aca3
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
Location: /v1/conversations/cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c","subject":"Updates","status":"open","region":"eu","participants":["qa-96e85e915745","qa-df428cf86f83"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:15.800058183Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c/messages
correlation: qa-16a88179-5e02-47ee-90f1-58ebdc50417c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16a88179-5e02-47ee-90f1-58ebdc50417c
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-16a88179-5e02-47ee-90f1-58ebdc50417c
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

{"id":"msg_8ef3194b-985a-4248-a2c2-64c38a37b0a0","conversationId":"cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c","sender":"qa-96e85e915745","body":"Second","createdAt":"2026-12-10T16:58:15.912691048Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f519dc10-13de-43c2-af90-dbd069af497b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f519dc10-13de-43c2-af90-dbd069af497b
Content-Type: application/json

--- request body ---
{"handle":"qa-df428cf86f83","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f519dc10-13de-43c2-af90-dbd069af497b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_352d8def-0217-4b35-9839-64ab0cb334ee"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c
correlation: qa-55c4c81c-b78b-45b1-b8ff-7577d395ddc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55c4c81c-b78b-45b1-b8ff-7577d395ddc6
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-55c4c81c-b78b-45b1-b8ff-7577d395ddc6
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

{"id":"cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c","subject":"Updates","status":"open","region":"eu","participants":["qa-96e85e915745","qa-df428cf86f83"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-10T16:58:15.800058183Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c/read
correlation: qa-15a71765-d169-4d2e-b193-79a67104044d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15a71765-d169-4d2e-b193-79a67104044d
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-15a71765-d169-4d2e-b193-79a67104044d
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

{"conversationId":"cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c
correlation: qa-eb0268f6-ef7d-4a37-8cba-d294775080d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb0268f6-ef7d-4a37-8cba-d294775080d1
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb0268f6-ef7d-4a37-8cba-d294775080d1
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

{"id":"cnv_133ec8fb-8466-4a43-a692-7dec3bc5fc5c","subject":"Updates","status":"open","region":"eu","participants":["qa-96e85e915745","qa-df428cf86f83"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-10T16:58:15.800058183Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79a42b81-d6de-4fa3-b78f-8f836193b37c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79a42b81-d6de-4fa3-b78f-8f836193b37c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79a42b81-d6de-4fa3-b78f-8f836193b37c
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
correlation: qa-f5cf6a84-b5ba-400e-912e-b6e0f75aea8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5cf6a84-b5ba-400e-912e-b6e0f75aea8e
Content-Type: application/json

--- request body ---
{"handle":"qa-df428cf86f83","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5cf6a84-b5ba-400e-912e-b6e0f75aea8e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f5cf6a84-b5ba-400e-912e-b6e0f75aea8e"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-654e9cc6-029d-40bb-8b91-3496bde40fd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-654e9cc6-029d-40bb-8b91-3496bde40fd7
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-654e9cc6-029d-40bb-8b91-3496bde40fd7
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
correlation: qa-ec603413-3f2f-4826-9bac-de4d4a77548a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec603413-3f2f-4826-9bac-de4d4a77548a
Content-Type: application/json

--- request body ---
{"handle":"qa-96e85e915745","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec603413-3f2f-4826-9bac-de4d4a77548a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ec603413-3f2f-4826-9bac-de4d4a77548a"}
```
