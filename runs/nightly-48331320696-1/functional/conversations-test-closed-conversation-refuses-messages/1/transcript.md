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
| 1 | `POST /v1/accounts` | 201 | 393 | `qa-08848e80-7bad-42e6-b3b7-e24b85e90399` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-1a203bcf-5509-43f5-9f7c-4ac435238bdf` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-55ebf043-d9e1-43c6-8d26-3768d27d4694` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-c88608b7-1c64-4e22-bf03-77ff52b8a638` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 39 | `qa-3fbb60f4-055b-4e86-955a-b2527b1606e0` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-209baa5e-440c-43dc-8c8d-72277b14e579` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 33 | `qa-e34e2547-c593-4006-8a9a-f199124b506a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-01ee28c6-5e8c-4a8e-801f-152c30446f4d` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-57ea11a3-ddae-41c3-a32d-e272b95604e8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-05f5ce1a-e1b4-4f5f-bd2a-f25c71dacf6b` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-7256a077-7170-4875-858c-a13885f812c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-08848e80-7bad-42e6-b3b7-e24b85e90399

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08848e80-7bad-42e6-b3b7-e24b85e90399
Content-Type: application/json

--- request body ---
{"handle":"qa-866fc3481a7c","displayName":"QA 866fc3481a7c","password":"****","region":"eu"}

--- response: 201 in 393 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-08848e80-7bad-42e6-b3b7-e24b85e90399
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
Location: /v1/accounts/qa-866fc3481a7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3576bf4c-76c6-413e-8315-186aedbeffb0","handle":"qa-866fc3481a7c","displayName":"QA 866fc3481a7c","region":"eu","role":"user","createdAt":"2026-12-09T15:03:23.603221425Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1a203bcf-5509-43f5-9f7c-4ac435238bdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a203bcf-5509-43f5-9f7c-4ac435238bdf
Content-Type: application/json

--- request body ---
{"handle":"qa-909c298849d6","displayName":"QA 909c298849d6","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a203bcf-5509-43f5-9f7c-4ac435238bdf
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
Location: /v1/accounts/qa-909c298849d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bd3e8562-43e2-4e05-9eb9-10b8ab1110f3","handle":"qa-909c298849d6","displayName":"QA 909c298849d6","region":"eu","role":"user","createdAt":"2026-12-09T15:03:23.875823959Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-55ebf043-d9e1-43c6-8d26-3768d27d4694

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55ebf043-d9e1-43c6-8d26-3768d27d4694
Content-Type: application/json

--- request body ---
{"handle":"qa-866fc3481a7c","password":"****"}

--- response: 200 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-55ebf043-d9e1-43c6-8d26-3768d27d4694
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3576bf4c-76c6-413e-8315-186aedbeffb0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c88608b7-1c64-4e22-bf03-77ff52b8a638

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c88608b7-1c64-4e22-bf03-77ff52b8a638
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-909c298849d6","subject":"Quick question","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c88608b7-1c64-4e22-bf03-77ff52b8a638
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
Location: /v1/conversations/cnv_fab3218d-025e-4ec1-a2c0-56ca09ec67a4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fab3218d-025e-4ec1-a2c0-56ca09ec67a4","subject":"Quick question","status":"open","region":"eu","participants":["qa-866fc3481a7c","qa-909c298849d6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:23.980121053Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_fab3218d-025e-4ec1-a2c0-56ca09ec67a4/close
correlation: qa-3fbb60f4-055b-4e86-955a-b2527b1606e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fbb60f4-055b-4e86-955a-b2527b1606e0
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fbb60f4-055b-4e86-955a-b2527b1606e0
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

{"id":"cnv_fab3218d-025e-4ec1-a2c0-56ca09ec67a4","subject":"Quick question","status":"closed","region":"eu","participants":["qa-866fc3481a7c","qa-909c298849d6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:23.980121053Z","closedAt":"2026-12-09T15:03:24.064694008Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-209baa5e-440c-43dc-8c8d-72277b14e579

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-209baa5e-440c-43dc-8c8d-72277b14e579
Content-Type: application/json

--- request body ---
{"handle":"qa-909c298849d6","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-209baa5e-440c-43dc-8c8d-72277b14e579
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bd3e8562-43e2-4e05-9eb9-10b8ab1110f3"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_fab3218d-025e-4ec1-a2c0-56ca09ec67a4/messages
correlation: qa-e34e2547-c593-4006-8a9a-f199124b506a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e34e2547-c593-4006-8a9a-f199124b506a
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 33 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e34e2547-c593-4006-8a9a-f199124b506a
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_fab3218d-025e-4ec1-a2c0-56ca09ec67a4/messages","correlationId":"qa-e34e2547-c593-4006-8a9a-f199124b506a"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01ee28c6-5e8c-4a8e-801f-152c30446f4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01ee28c6-5e8c-4a8e-801f-152c30446f4d
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01ee28c6-5e8c-4a8e-801f-152c30446f4d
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
correlation: qa-57ea11a3-ddae-41c3-a32d-e272b95604e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57ea11a3-ddae-41c3-a32d-e272b95604e8
Content-Type: application/json

--- request body ---
{"handle":"qa-909c298849d6","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-57ea11a3-ddae-41c3-a32d-e272b95604e8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-57ea11a3-ddae-41c3-a32d-e272b95604e8"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05f5ce1a-e1b4-4f5f-bd2a-f25c71dacf6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05f5ce1a-e1b4-4f5f-bd2a-f25c71dacf6b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05f5ce1a-e1b4-4f5f-bd2a-f25c71dacf6b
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
correlation: qa-7256a077-7170-4875-858c-a13885f812c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7256a077-7170-4875-858c-a13885f812c4
Content-Type: application/json

--- request body ---
{"handle":"qa-866fc3481a7c","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7256a077-7170-4875-858c-a13885f812c4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7256a077-7170-4875-858c-a13885f812c4"}
```
