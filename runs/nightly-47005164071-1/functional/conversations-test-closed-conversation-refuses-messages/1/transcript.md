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
| 1 | `POST /v1/accounts` | 201 | 308 | `qa-db53df59-1cfa-40cd-b249-c6a2c5ef27c2` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-c9d03cdd-563a-48d1-b5b9-20fead7bef41` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-58e9d2fe-52a0-432d-a7c5-8259f03b4573` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-675a8ba7-407c-4f12-b14b-7e1a66c5d4cb` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 33 | `qa-f48813d7-bbb3-45e5-9ce4-d51282dda29a` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-e983b652-70ce-4b5a-a32b-f0dba8a68d0c` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 40 | `qa-f9111cea-a11a-4d2f-bf57-ed3bba2b0c5c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-8fb4c1b6-765a-42ce-be78-5cd540c4271b` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-99c1d3fb-097a-476d-b918-f3e7bb458c0b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-e743411b-3062-434a-a2cf-d74581a66c83` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-17deaa3b-d476-4543-9161-b368fcb27653` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-db53df59-1cfa-40cd-b249-c6a2c5ef27c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db53df59-1cfa-40cd-b249-c6a2c5ef27c2
Content-Type: application/json

--- request body ---
{"handle":"qa-48d4d6bd48fd","displayName":"QA 48d4d6bd48fd","password":"****","region":"eu"}

--- response: 201 in 308 ms ---
Date: Thu, 03 Dec 2026 00:40:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-db53df59-1cfa-40cd-b249-c6a2c5ef27c2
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
Location: /v1/accounts/qa-48d4d6bd48fd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8a7302d1-6f64-4f60-b22b-60eb23611935","handle":"qa-48d4d6bd48fd","displayName":"QA 48d4d6bd48fd","region":"eu","role":"user","createdAt":"2026-12-03T00:40:34.845624833Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c9d03cdd-563a-48d1-b5b9-20fead7bef41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9d03cdd-563a-48d1-b5b9-20fead7bef41
Content-Type: application/json

--- request body ---
{"handle":"qa-a77d0b96df4e","displayName":"QA a77d0b96df4e","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9d03cdd-563a-48d1-b5b9-20fead7bef41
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
Location: /v1/accounts/qa-a77d0b96df4e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6dc411f5-a046-4996-9c7d-a2957b2688ff","handle":"qa-a77d0b96df4e","displayName":"QA a77d0b96df4e","region":"eu","role":"user","createdAt":"2026-12-03T00:40:35.111894173Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-58e9d2fe-52a0-432d-a7c5-8259f03b4573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e9d2fe-52a0-432d-a7c5-8259f03b4573
Content-Type: application/json

--- request body ---
{"handle":"qa-48d4d6bd48fd","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-58e9d2fe-52a0-432d-a7c5-8259f03b4573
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a7302d1-6f64-4f60-b22b-60eb23611935"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-675a8ba7-407c-4f12-b14b-7e1a66c5d4cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-675a8ba7-407c-4f12-b14b-7e1a66c5d4cb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a77d0b96df4e","subject":"Quick question","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-675a8ba7-407c-4f12-b14b-7e1a66c5d4cb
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
Location: /v1/conversations/cnv_45374a07-9633-45b0-a5e2-6858a32ab01f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_45374a07-9633-45b0-a5e2-6858a32ab01f","subject":"Quick question","status":"open","region":"eu","participants":["qa-48d4d6bd48fd","qa-a77d0b96df4e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:35.244010797Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_45374a07-9633-45b0-a5e2-6858a32ab01f/close
correlation: qa-f48813d7-bbb3-45e5-9ce4-d51282dda29a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f48813d7-bbb3-45e5-9ce4-d51282dda29a
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-f48813d7-bbb3-45e5-9ce4-d51282dda29a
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

{"id":"cnv_45374a07-9633-45b0-a5e2-6858a32ab01f","subject":"Quick question","status":"closed","region":"eu","participants":["qa-48d4d6bd48fd","qa-a77d0b96df4e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:35.244010797Z","closedAt":"2026-12-03T00:40:35.314226647Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e983b652-70ce-4b5a-a32b-f0dba8a68d0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e983b652-70ce-4b5a-a32b-f0dba8a68d0c
Content-Type: application/json

--- request body ---
{"handle":"qa-a77d0b96df4e","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-e983b652-70ce-4b5a-a32b-f0dba8a68d0c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6dc411f5-a046-4996-9c7d-a2957b2688ff"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_45374a07-9633-45b0-a5e2-6858a32ab01f/messages
correlation: qa-f9111cea-a11a-4d2f-bf57-ed3bba2b0c5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9111cea-a11a-4d2f-bf57-ed3bba2b0c5c
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 40 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9111cea-a11a-4d2f-bf57-ed3bba2b0c5c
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_45374a07-9633-45b0-a5e2-6858a32ab01f/messages","correlationId":"qa-f9111cea-a11a-4d2f-bf57-ed3bba2b0c5c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8fb4c1b6-765a-42ce-be78-5cd540c4271b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fb4c1b6-765a-42ce-be78-5cd540c4271b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8fb4c1b6-765a-42ce-be78-5cd540c4271b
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
correlation: qa-99c1d3fb-097a-476d-b918-f3e7bb458c0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99c1d3fb-097a-476d-b918-f3e7bb458c0b
Content-Type: application/json

--- request body ---
{"handle":"qa-a77d0b96df4e","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99c1d3fb-097a-476d-b918-f3e7bb458c0b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99c1d3fb-097a-476d-b918-f3e7bb458c0b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e743411b-3062-434a-a2cf-d74581a66c83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e743411b-3062-434a-a2cf-d74581a66c83
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e743411b-3062-434a-a2cf-d74581a66c83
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
correlation: qa-17deaa3b-d476-4543-9161-b368fcb27653

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17deaa3b-d476-4543-9161-b368fcb27653
Content-Type: application/json

--- request body ---
{"handle":"qa-48d4d6bd48fd","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17deaa3b-d476-4543-9161-b368fcb27653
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17deaa3b-d476-4543-9161-b368fcb27653"}
```
