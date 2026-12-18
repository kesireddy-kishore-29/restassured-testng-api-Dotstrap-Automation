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
| 1 | `POST /v1/accounts` | 201 | 481 | `qa-d974c715-5732-4a7b-a787-7c5c55643c54` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-8b75c125-0af0-4665-a397-1e2d99116025` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-2c2b0ab2-42d8-418f-bd73-2c0edea733aa` |
| 4 | `POST /v1/conversations` | 201 | 57 | `qa-f115ec33-ecb1-43c2-a208-96033ad52756` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 55 | `qa-72806ffe-33ad-4557-b7ee-8dccc97c3d01` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-0d45732c-373f-406d-868a-3ef5bbec9c47` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 38 | `qa-fd7980ae-7fe8-4170-b156-c95801e6ef58` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-76c967f0-b1fc-4d7a-b413-ccde184e07c8` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-e44c16dc-e80b-4f02-ad7d-3876b0be645e` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-75f84a17-3da3-4003-b496-c21f1f074aaa` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-0f8118d5-1a17-4f11-b8cc-b141b0c32847` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d974c715-5732-4a7b-a787-7c5c55643c54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d974c715-5732-4a7b-a787-7c5c55643c54
Content-Type: application/json

--- request body ---
{"handle":"qa-02d8e971789b","displayName":"QA 02d8e971789b","password":"****","region":"eu"}

--- response: 201 in 481 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-d974c715-5732-4a7b-a787-7c5c55643c54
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
Location: /v1/accounts/qa-02d8e971789b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c32a776-b381-4c2c-b549-3d0cd4dee148","handle":"qa-02d8e971789b","displayName":"QA 02d8e971789b","region":"eu","role":"user","createdAt":"2026-12-12T17:00:14.306289008Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8b75c125-0af0-4665-a397-1e2d99116025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b75c125-0af0-4665-a397-1e2d99116025
Content-Type: application/json

--- request body ---
{"handle":"qa-4d9e9cca10b0","displayName":"QA 4d9e9cca10b0","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b75c125-0af0-4665-a397-1e2d99116025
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
Location: /v1/accounts/qa-4d9e9cca10b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e8c2808-c452-4a05-89fa-d905208b8a5a","handle":"qa-4d9e9cca10b0","displayName":"QA 4d9e9cca10b0","region":"eu","role":"user","createdAt":"2026-12-12T17:00:14.742731897Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2c2b0ab2-42d8-418f-bd73-2c0edea733aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c2b0ab2-42d8-418f-bd73-2c0edea733aa
Content-Type: application/json

--- request body ---
{"handle":"qa-02d8e971789b","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c2b0ab2-42d8-418f-bd73-2c0edea733aa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c32a776-b381-4c2c-b549-3d0cd4dee148"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f115ec33-ecb1-43c2-a208-96033ad52756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f115ec33-ecb1-43c2-a208-96033ad52756
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4d9e9cca10b0","subject":"Quick question","message":"Hi"}

--- response: 201 in 57 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f115ec33-ecb1-43c2-a208-96033ad52756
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
Location: /v1/conversations/cnv_e58fc521-5c2c-4337-83fc-4399f6fabaa9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e58fc521-5c2c-4337-83fc-4399f6fabaa9","subject":"Quick question","status":"open","region":"eu","participants":["qa-02d8e971789b","qa-4d9e9cca10b0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:14.895436352Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_e58fc521-5c2c-4337-83fc-4399f6fabaa9/close
correlation: qa-72806ffe-33ad-4557-b7ee-8dccc97c3d01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72806ffe-33ad-4557-b7ee-8dccc97c3d01
Content-Type: application/json

--- response: 200 in 55 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-72806ffe-33ad-4557-b7ee-8dccc97c3d01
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

{"id":"cnv_e58fc521-5c2c-4337-83fc-4399f6fabaa9","subject":"Quick question","status":"closed","region":"eu","participants":["qa-02d8e971789b","qa-4d9e9cca10b0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:14.895436352Z","closedAt":"2026-12-12T17:00:15.041614016Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0d45732c-373f-406d-868a-3ef5bbec9c47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d45732c-373f-406d-868a-3ef5bbec9c47
Content-Type: application/json

--- request body ---
{"handle":"qa-4d9e9cca10b0","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d45732c-373f-406d-868a-3ef5bbec9c47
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8c2808-c452-4a05-89fa-d905208b8a5a"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_e58fc521-5c2c-4337-83fc-4399f6fabaa9/messages
correlation: qa-fd7980ae-7fe8-4170-b156-c95801e6ef58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd7980ae-7fe8-4170-b156-c95801e6ef58
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 38 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd7980ae-7fe8-4170-b156-c95801e6ef58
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_e58fc521-5c2c-4337-83fc-4399f6fabaa9/messages","correlationId":"qa-fd7980ae-7fe8-4170-b156-c95801e6ef58"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-76c967f0-b1fc-4d7a-b413-ccde184e07c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76c967f0-b1fc-4d7a-b413-ccde184e07c8
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-76c967f0-b1fc-4d7a-b413-ccde184e07c8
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
correlation: qa-e44c16dc-e80b-4f02-ad7d-3876b0be645e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e44c16dc-e80b-4f02-ad7d-3876b0be645e
Content-Type: application/json

--- request body ---
{"handle":"qa-4d9e9cca10b0","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e44c16dc-e80b-4f02-ad7d-3876b0be645e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e44c16dc-e80b-4f02-ad7d-3876b0be645e"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75f84a17-3da3-4003-b496-c21f1f074aaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75f84a17-3da3-4003-b496-c21f1f074aaa
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75f84a17-3da3-4003-b496-c21f1f074aaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-0f8118d5-1a17-4f11-b8cc-b141b0c32847

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f8118d5-1a17-4f11-b8cc-b141b0c32847
Content-Type: application/json

--- request body ---
{"handle":"qa-02d8e971789b","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f8118d5-1a17-4f11-b8cc-b141b0c32847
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f8118d5-1a17-4f11-b8cc-b141b0c32847"}
```
