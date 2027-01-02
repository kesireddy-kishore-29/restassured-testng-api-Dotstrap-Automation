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
| 1 | `POST /v1/accounts` | 201 | 343 | `qa-fd1e7e38-04cb-4dea-ab2a-9b691b4c6fb1` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-4be0173b-5f94-492f-982e-0c98c0cd7906` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-e1112285-a4dd-4523-803b-fe290533cee6` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-37c3bf94-0c79-4b3d-ac2f-e29eaa2a7841` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 33 | `qa-a3bd6702-0608-487a-a431-6e7280b0548d` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-2ef8042d-34af-43bf-b8f9-22ee8079a0e7` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 36 | `qa-a4b4d604-0c98-420a-8e55-89925a0b519c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-24313e7c-b4db-4b60-9770-474940426e78` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-3406e353-dc72-4766-9f4a-913abde5c16b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-e268ebaa-1812-425c-9c0f-9cc7294db229` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-40348560-6f9c-4a06-afea-4b4fcbbb4e6d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fd1e7e38-04cb-4dea-ab2a-9b691b4c6fb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd1e7e38-04cb-4dea-ab2a-9b691b4c6fb1
Content-Type: application/json

--- request body ---
{"handle":"qa-5540fe5aebdd","displayName":"QA 5540fe5aebdd","password":"****","region":"eu"}

--- response: 201 in 343 ms ---
Date: Wed, 30 Dec 2026 09:31:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd1e7e38-04cb-4dea-ab2a-9b691b4c6fb1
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
Location: /v1/accounts/qa-5540fe5aebdd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9c60775-7e4d-42b3-933d-5b2fd123cdb4","handle":"qa-5540fe5aebdd","displayName":"QA 5540fe5aebdd","region":"eu","role":"user","createdAt":"2026-12-30T09:31:13.855268968Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4be0173b-5f94-492f-982e-0c98c0cd7906

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4be0173b-5f94-492f-982e-0c98c0cd7906
Content-Type: application/json

--- request body ---
{"handle":"qa-33bc45569e27","displayName":"QA 33bc45569e27","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4be0173b-5f94-492f-982e-0c98c0cd7906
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
Location: /v1/accounts/qa-33bc45569e27
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf24f023-d579-4b63-bb7e-fd3d048fe91e","handle":"qa-33bc45569e27","displayName":"QA 33bc45569e27","region":"eu","role":"user","createdAt":"2026-12-30T09:31:14.180385975Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1112285-a4dd-4523-803b-fe290533cee6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1112285-a4dd-4523-803b-fe290533cee6
Content-Type: application/json

--- request body ---
{"handle":"qa-5540fe5aebdd","password":"****"}

--- response: 200 in 44 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1112285-a4dd-4523-803b-fe290533cee6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9c60775-7e4d-42b3-933d-5b2fd123cdb4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-37c3bf94-0c79-4b3d-ac2f-e29eaa2a7841

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37c3bf94-0c79-4b3d-ac2f-e29eaa2a7841
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-33bc45569e27","subject":"Quick question","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-37c3bf94-0c79-4b3d-ac2f-e29eaa2a7841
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
Location: /v1/conversations/cnv_a401b3d1-d2d3-482e-9067-256580019b12
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a401b3d1-d2d3-482e-9067-256580019b12","subject":"Quick question","status":"open","region":"eu","participants":["qa-5540fe5aebdd","qa-33bc45569e27"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:14.303684232Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a401b3d1-d2d3-482e-9067-256580019b12/close
correlation: qa-a3bd6702-0608-487a-a431-6e7280b0548d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3bd6702-0608-487a-a431-6e7280b0548d
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3bd6702-0608-487a-a431-6e7280b0548d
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

{"id":"cnv_a401b3d1-d2d3-482e-9067-256580019b12","subject":"Quick question","status":"closed","region":"eu","participants":["qa-5540fe5aebdd","qa-33bc45569e27"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:14.303684232Z","closedAt":"2026-12-30T09:31:14.432487334Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2ef8042d-34af-43bf-b8f9-22ee8079a0e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ef8042d-34af-43bf-b8f9-22ee8079a0e7
Content-Type: application/json

--- request body ---
{"handle":"qa-33bc45569e27","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ef8042d-34af-43bf-b8f9-22ee8079a0e7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf24f023-d579-4b63-bb7e-fd3d048fe91e"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a401b3d1-d2d3-482e-9067-256580019b12/messages
correlation: qa-a4b4d604-0c98-420a-8e55-89925a0b519c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4b4d604-0c98-420a-8e55-89925a0b519c
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4b4d604-0c98-420a-8e55-89925a0b519c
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_a401b3d1-d2d3-482e-9067-256580019b12/messages","correlationId":"qa-a4b4d604-0c98-420a-8e55-89925a0b519c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24313e7c-b4db-4b60-9770-474940426e78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24313e7c-b4db-4b60-9770-474940426e78
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24313e7c-b4db-4b60-9770-474940426e78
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
correlation: qa-3406e353-dc72-4766-9f4a-913abde5c16b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3406e353-dc72-4766-9f4a-913abde5c16b
Content-Type: application/json

--- request body ---
{"handle":"qa-33bc45569e27","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3406e353-dc72-4766-9f4a-913abde5c16b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3406e353-dc72-4766-9f4a-913abde5c16b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e268ebaa-1812-425c-9c0f-9cc7294db229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e268ebaa-1812-425c-9c0f-9cc7294db229
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e268ebaa-1812-425c-9c0f-9cc7294db229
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
correlation: qa-40348560-6f9c-4a06-afea-4b4fcbbb4e6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40348560-6f9c-4a06-afea-4b4fcbbb4e6d
Content-Type: application/json

--- request body ---
{"handle":"qa-5540fe5aebdd","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40348560-6f9c-4a06-afea-4b4fcbbb4e6d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40348560-6f9c-4a06-afea-4b4fcbbb4e6d"}
```
