# Transcript: A closed conversation refuses new messages with 409

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#closedConversationRefusesMessages` |
| Features | FEAT-CONV-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 292 | `qa-58e0067e-4516-4a0f-833b-8b9709ed19a5` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-f4172cdd-eff1-4015-89e2-0be80189f3ae` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-9db89f75-f7f5-4ef7-b317-e02b78ab9416` |
| 4 | `POST /v1/conversations` | 201 | 40 | `qa-f9e8c0f3-6beb-493c-bfe2-02737b75c794` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 31 | `qa-a9a06b71-6a7f-44ff-b4a7-ee12ed9bed80` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-891969bc-2b90-4a2f-b061-6d1eba0b84bf` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 35 | `qa-5bc2d109-dba4-44f9-9738-4109688ee3e8` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-993bb039-a2b2-4a50-ba8e-35c54a171d6d` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-861bc01b-7cb0-48b3-9bd9-9d950bb588dd` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-892284e8-afa2-421f-a2ca-8e000c1c9187` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-9342a5ed-2abe-4f58-8a8a-aa8d583cc6af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-58e0067e-4516-4a0f-833b-8b9709ed19a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e0067e-4516-4a0f-833b-8b9709ed19a5
Content-Type: application/json

--- request body ---
{"handle":"qa-9fa1bb7a6c25","displayName":"QA 9fa1bb7a6c25","password":"****","region":"eu"}

--- response: 201 in 292 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-58e0067e-4516-4a0f-833b-8b9709ed19a5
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
Location: /v1/accounts/qa-9fa1bb7a6c25
X-Served-Region: eu
Content-Length: 181

{"id":"acc_79f4bf84-1134-419c-9c15-75221f1ece02","handle":"qa-9fa1bb7a6c25","displayName":"QA 9fa1bb7a6c25","region":"eu","role":"user","createdAt":"2026-12-28T09:57:16.089211674Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f4172cdd-eff1-4015-89e2-0be80189f3ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4172cdd-eff1-4015-89e2-0be80189f3ae
Content-Type: application/json

--- request body ---
{"handle":"qa-7b3d3ddaff88","displayName":"QA 7b3d3ddaff88","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4172cdd-eff1-4015-89e2-0be80189f3ae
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
Location: /v1/accounts/qa-7b3d3ddaff88
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac6f1162-b9f1-4ec1-b001-8ba573c52e2f","handle":"qa-7b3d3ddaff88","displayName":"QA 7b3d3ddaff88","region":"eu","role":"user","createdAt":"2026-12-28T09:57:16.408869120Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9db89f75-f7f5-4ef7-b317-e02b78ab9416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9db89f75-f7f5-4ef7-b317-e02b78ab9416
Content-Type: application/json

--- request body ---
{"handle":"qa-9fa1bb7a6c25","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9db89f75-f7f5-4ef7-b317-e02b78ab9416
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_79f4bf84-1134-419c-9c15-75221f1ece02"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f9e8c0f3-6beb-493c-bfe2-02737b75c794

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9e8c0f3-6beb-493c-bfe2-02737b75c794
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7b3d3ddaff88","subject":"Quick question","message":"Hi"}

--- response: 201 in 40 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9e8c0f3-6beb-493c-bfe2-02737b75c794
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
Location: /v1/conversations/cnv_f750d662-1b46-4d94-b1f3-3896d41d0fa0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f750d662-1b46-4d94-b1f3-3896d41d0fa0","subject":"Quick question","status":"open","region":"eu","participants":["qa-9fa1bb7a6c25","qa-7b3d3ddaff88"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:16.495615341Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f750d662-1b46-4d94-b1f3-3896d41d0fa0/close
correlation: qa-a9a06b71-6a7f-44ff-b4a7-ee12ed9bed80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9a06b71-6a7f-44ff-b4a7-ee12ed9bed80
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9a06b71-6a7f-44ff-b4a7-ee12ed9bed80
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
Content-Length: 283

{"id":"cnv_f750d662-1b46-4d94-b1f3-3896d41d0fa0","subject":"Quick question","status":"closed","region":"eu","participants":["qa-9fa1bb7a6c25","qa-7b3d3ddaff88"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:16.495615341Z","closedAt":"2026-12-28T09:57:16.567787589Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-891969bc-2b90-4a2f-b061-6d1eba0b84bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-891969bc-2b90-4a2f-b061-6d1eba0b84bf
Content-Type: application/json

--- request body ---
{"handle":"qa-7b3d3ddaff88","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-891969bc-2b90-4a2f-b061-6d1eba0b84bf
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac6f1162-b9f1-4ec1-b001-8ba573c52e2f"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_f750d662-1b46-4d94-b1f3-3896d41d0fa0/messages
correlation: qa-5bc2d109-dba4-44f9-9738-4109688ee3e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bc2d109-dba4-44f9-9738-4109688ee3e8
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bc2d109-dba4-44f9-9738-4109688ee3e8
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
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_f750d662-1b46-4d94-b1f3-3896d41d0fa0/messages","correlationId":"qa-5bc2d109-dba4-44f9-9738-4109688ee3e8"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-993bb039-a2b2-4a50-ba8e-35c54a171d6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-993bb039-a2b2-4a50-ba8e-35c54a171d6d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-993bb039-a2b2-4a50-ba8e-35c54a171d6d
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
correlation: qa-861bc01b-7cb0-48b3-9bd9-9d950bb588dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-861bc01b-7cb0-48b3-9bd9-9d950bb588dd
Content-Type: application/json

--- request body ---
{"handle":"qa-7b3d3ddaff88","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-861bc01b-7cb0-48b3-9bd9-9d950bb588dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-861bc01b-7cb0-48b3-9bd9-9d950bb588dd"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-892284e8-afa2-421f-a2ca-8e000c1c9187

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-892284e8-afa2-421f-a2ca-8e000c1c9187
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-892284e8-afa2-421f-a2ca-8e000c1c9187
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
correlation: qa-9342a5ed-2abe-4f58-8a8a-aa8d583cc6af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9342a5ed-2abe-4f58-8a8a-aa8d583cc6af
Content-Type: application/json

--- request body ---
{"handle":"qa-9fa1bb7a6c25","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9342a5ed-2abe-4f58-8a8a-aa8d583cc6af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9342a5ed-2abe-4f58-8a8a-aa8d583cc6af"}
```
