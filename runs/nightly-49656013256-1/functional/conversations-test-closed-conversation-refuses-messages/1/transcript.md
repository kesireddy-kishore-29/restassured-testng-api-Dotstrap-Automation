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
| 1 | `POST /v1/accounts` | 201 | 355 | `qa-55fcf4b4-f9fe-4f8d-b7ee-516bf17fea8c` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-958fb145-640b-41fe-b6bb-eaac7913221a` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-ce87c55b-35e8-461f-a79d-e8071b12abb5` |
| 4 | `POST /v1/conversations` | 201 | 63 | `qa-55af0f6c-d6a2-454a-8ca3-ec96ec31232d` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 10 | `qa-2999609d-bdc4-4212-9684-b15ba74b30bb` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-753e636e-f6fb-466d-b8b7-496353c3d9e2` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 25 | `qa-db78c89a-9a4d-423c-b8ad-c88ae957e142` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ad1c373c-96fb-4399-9b60-06d0980d8e3d` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-44e74bbc-d0e4-4d33-bedb-b600fa85eae3` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-df8b722c-dd7e-4cad-ae18-fc9436938325` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-523316e0-8f96-40aa-8af2-32a73907a44c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-55fcf4b4-f9fe-4f8d-b7ee-516bf17fea8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55fcf4b4-f9fe-4f8d-b7ee-516bf17fea8c
Content-Type: application/json

--- request body ---
{"handle":"qa-b8de4ba8fea3","displayName":"QA b8de4ba8fea3","password":"****","region":"eu"}

--- response: 201 in 355 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-55fcf4b4-f9fe-4f8d-b7ee-516bf17fea8c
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
Location: /v1/accounts/qa-b8de4ba8fea3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9808c466-8af2-430c-91c2-58d8e8d3e401","handle":"qa-b8de4ba8fea3","displayName":"QA b8de4ba8fea3","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.482575252Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-958fb145-640b-41fe-b6bb-eaac7913221a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-958fb145-640b-41fe-b6bb-eaac7913221a
Content-Type: application/json

--- request body ---
{"handle":"qa-4a328bb0764d","displayName":"QA 4a328bb0764d","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-958fb145-640b-41fe-b6bb-eaac7913221a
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
Location: /v1/accounts/qa-4a328bb0764d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57f0a227-7d1e-47c6-9448-071e1d9473ed","handle":"qa-4a328bb0764d","displayName":"QA 4a328bb0764d","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.789916310Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ce87c55b-35e8-461f-a79d-e8071b12abb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce87c55b-35e8-461f-a79d-e8071b12abb5
Content-Type: application/json

--- request body ---
{"handle":"qa-b8de4ba8fea3","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce87c55b-35e8-461f-a79d-e8071b12abb5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9808c466-8af2-430c-91c2-58d8e8d3e401"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-55af0f6c-d6a2-454a-8ca3-ec96ec31232d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55af0f6c-d6a2-454a-8ca3-ec96ec31232d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4a328bb0764d","subject":"Quick question","message":"Hi"}

--- response: 201 in 63 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-55af0f6c-d6a2-454a-8ca3-ec96ec31232d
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
Location: /v1/conversations/cnv_265c150f-0d50-436f-a2fb-c8824cf126c9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_265c150f-0d50-436f-a2fb-c8824cf126c9","subject":"Quick question","status":"open","region":"eu","participants":["qa-b8de4ba8fea3","qa-4a328bb0764d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.898230155Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_265c150f-0d50-436f-a2fb-c8824cf126c9/close
correlation: qa-2999609d-bdc4-4212-9684-b15ba74b30bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2999609d-bdc4-4212-9684-b15ba74b30bb
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2999609d-bdc4-4212-9684-b15ba74b30bb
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

{"id":"cnv_265c150f-0d50-436f-a2fb-c8824cf126c9","subject":"Quick question","status":"closed","region":"eu","participants":["qa-b8de4ba8fea3","qa-4a328bb0764d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.898230155Z","closedAt":"2026-12-15T21:50:32.969500172Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-753e636e-f6fb-466d-b8b7-496353c3d9e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-753e636e-f6fb-466d-b8b7-496353c3d9e2
Content-Type: application/json

--- request body ---
{"handle":"qa-4a328bb0764d","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-753e636e-f6fb-466d-b8b7-496353c3d9e2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57f0a227-7d1e-47c6-9448-071e1d9473ed"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_265c150f-0d50-436f-a2fb-c8824cf126c9/messages
correlation: qa-db78c89a-9a4d-423c-b8ad-c88ae957e142

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db78c89a-9a4d-423c-b8ad-c88ae957e142
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db78c89a-9a4d-423c-b8ad-c88ae957e142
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_265c150f-0d50-436f-a2fb-c8824cf126c9/messages","correlationId":"qa-db78c89a-9a4d-423c-b8ad-c88ae957e142"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad1c373c-96fb-4399-9b60-06d0980d8e3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad1c373c-96fb-4399-9b60-06d0980d8e3d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad1c373c-96fb-4399-9b60-06d0980d8e3d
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
correlation: qa-44e74bbc-d0e4-4d33-bedb-b600fa85eae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44e74bbc-d0e4-4d33-bedb-b600fa85eae3
Content-Type: application/json

--- request body ---
{"handle":"qa-4a328bb0764d","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44e74bbc-d0e4-4d33-bedb-b600fa85eae3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-44e74bbc-d0e4-4d33-bedb-b600fa85eae3"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-df8b722c-dd7e-4cad-ae18-fc9436938325

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df8b722c-dd7e-4cad-ae18-fc9436938325
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-df8b722c-dd7e-4cad-ae18-fc9436938325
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
correlation: qa-523316e0-8f96-40aa-8af2-32a73907a44c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-523316e0-8f96-40aa-8af2-32a73907a44c
Content-Type: application/json

--- request body ---
{"handle":"qa-b8de4ba8fea3","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-523316e0-8f96-40aa-8af2-32a73907a44c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-523316e0-8f96-40aa-8af2-32a73907a44c"}
```
