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
| 1 | `POST /v1/accounts` | 201 | 448 | `qa-9361e987-52fd-4e05-96be-22717c7558e8` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-449f50cc-9452-4c1e-abd9-620a2e966cfa` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-77360ece-cb85-48be-b48a-16af326caeee` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-8d66f91c-2124-4a4b-9a38-beaf4c3d90a9` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 23 | `qa-4da80ddd-6290-4b27-b681-6ed9f79dd81c` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-0500942f-0f9c-4395-92b8-38b9cbfcbbe3` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 41 | `qa-36f341a6-5640-4e7c-9627-372d10dff339` |
| 8 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-78126b18-7367-4326-b7e8-008d62a44141` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-69024447-1cc2-4b4a-9194-937b32fd501b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-4f5970a3-b949-4f64-8899-24b0514ad462` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-97600d25-b951-4cab-b18d-389412526788` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9361e987-52fd-4e05-96be-22717c7558e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9361e987-52fd-4e05-96be-22717c7558e8
Content-Type: application/json

--- request body ---
{"handle":"qa-85c56d6e0174","displayName":"QA 85c56d6e0174","password":"****","region":"eu"}

--- response: 201 in 448 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-9361e987-52fd-4e05-96be-22717c7558e8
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
Location: /v1/accounts/qa-85c56d6e0174
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2a420911-17be-4a59-ac0d-da5a2afe1802","handle":"qa-85c56d6e0174","displayName":"QA 85c56d6e0174","region":"eu","role":"user","createdAt":"2026-12-14T17:40:26.876624880Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-449f50cc-9452-4c1e-abd9-620a2e966cfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-449f50cc-9452-4c1e-abd9-620a2e966cfa
Content-Type: application/json

--- request body ---
{"handle":"qa-e8f0b69ff59e","displayName":"QA e8f0b69ff59e","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-449f50cc-9452-4c1e-abd9-620a2e966cfa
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
Location: /v1/accounts/qa-e8f0b69ff59e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1cf44012-7e69-4659-a115-fcd20311c95d","handle":"qa-e8f0b69ff59e","displayName":"QA e8f0b69ff59e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:27.309020204Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-77360ece-cb85-48be-b48a-16af326caeee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77360ece-cb85-48be-b48a-16af326caeee
Content-Type: application/json

--- request body ---
{"handle":"qa-85c56d6e0174","password":"****"}

--- response: 200 in 46 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-77360ece-cb85-48be-b48a-16af326caeee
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2a420911-17be-4a59-ac0d-da5a2afe1802"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8d66f91c-2124-4a4b-9a38-beaf4c3d90a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d66f91c-2124-4a4b-9a38-beaf4c3d90a9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e8f0b69ff59e","subject":"Quick question","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d66f91c-2124-4a4b-9a38-beaf4c3d90a9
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
Location: /v1/conversations/cnv_261003c8-bdcc-478e-b654-fb1b70b1abaf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_261003c8-bdcc-478e-b654-fb1b70b1abaf","subject":"Quick question","status":"open","region":"eu","participants":["qa-85c56d6e0174","qa-e8f0b69ff59e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:27.457632380Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_261003c8-bdcc-478e-b654-fb1b70b1abaf/close
correlation: qa-4da80ddd-6290-4b27-b681-6ed9f79dd81c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4da80ddd-6290-4b27-b681-6ed9f79dd81c
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4da80ddd-6290-4b27-b681-6ed9f79dd81c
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

{"id":"cnv_261003c8-bdcc-478e-b654-fb1b70b1abaf","subject":"Quick question","status":"closed","region":"eu","participants":["qa-85c56d6e0174","qa-e8f0b69ff59e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:27.457632380Z","closedAt":"2026-12-14T17:40:27.567988394Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0500942f-0f9c-4395-92b8-38b9cbfcbbe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0500942f-0f9c-4395-92b8-38b9cbfcbbe3
Content-Type: application/json

--- request body ---
{"handle":"qa-e8f0b69ff59e","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0500942f-0f9c-4395-92b8-38b9cbfcbbe3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1cf44012-7e69-4659-a115-fcd20311c95d"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_261003c8-bdcc-478e-b654-fb1b70b1abaf/messages
correlation: qa-36f341a6-5640-4e7c-9627-372d10dff339

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36f341a6-5640-4e7c-9627-372d10dff339
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 41 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36f341a6-5640-4e7c-9627-372d10dff339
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_261003c8-bdcc-478e-b654-fb1b70b1abaf/messages","correlationId":"qa-36f341a6-5640-4e7c-9627-372d10dff339"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78126b18-7367-4326-b7e8-008d62a44141

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78126b18-7367-4326-b7e8-008d62a44141
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78126b18-7367-4326-b7e8-008d62a44141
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
correlation: qa-69024447-1cc2-4b4a-9194-937b32fd501b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69024447-1cc2-4b4a-9194-937b32fd501b
Content-Type: application/json

--- request body ---
{"handle":"qa-e8f0b69ff59e","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69024447-1cc2-4b4a-9194-937b32fd501b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69024447-1cc2-4b4a-9194-937b32fd501b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4f5970a3-b949-4f64-8899-24b0514ad462

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f5970a3-b949-4f64-8899-24b0514ad462
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4f5970a3-b949-4f64-8899-24b0514ad462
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
correlation: qa-97600d25-b951-4cab-b18d-389412526788

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97600d25-b951-4cab-b18d-389412526788
Content-Type: application/json

--- request body ---
{"handle":"qa-85c56d6e0174","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97600d25-b951-4cab-b18d-389412526788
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-97600d25-b951-4cab-b18d-389412526788"}
```
