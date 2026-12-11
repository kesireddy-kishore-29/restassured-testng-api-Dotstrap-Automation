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
| 1 | `POST /v1/accounts` | 201 | 351 | `qa-137ae53d-8aa6-4a83-b6b9-2a797345ca2c` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-eef63a33-2897-4a87-8604-2832dbdaf297` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-14437b76-3b56-4721-9756-faa52e16997e` |
| 4 | `POST /v1/conversations` | 201 | 44 | `qa-86755790-5acd-4520-98c7-41c75285f477` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 23 | `qa-323b3453-9051-48bf-a0f2-fd4b3e7e5ba9` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-ba24fa71-08b6-4bbf-87cf-519690eb3333` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 37 | `qa-85bd1891-eba4-4ff9-8bc0-919d8e48c453` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-3196720a-1bb6-4936-ad88-a856ee98d81d` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-7d20e492-6906-4f82-840b-49c94c3680d1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-5f94721f-27a8-41b3-98c2-27e71fe6a6b1` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-ae0a73ee-28a3-4083-8d4b-29dc714c3755` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-137ae53d-8aa6-4a83-b6b9-2a797345ca2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-137ae53d-8aa6-4a83-b6b9-2a797345ca2c
Content-Type: application/json

--- request body ---
{"handle":"qa-5813bda8fc9b","displayName":"QA 5813bda8fc9b","password":"****","region":"eu"}

--- response: 201 in 351 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-137ae53d-8aa6-4a83-b6b9-2a797345ca2c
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
Location: /v1/accounts/qa-5813bda8fc9b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c61baabe-486e-47e6-bf45-83b86e1920e0","handle":"qa-5813bda8fc9b","displayName":"QA 5813bda8fc9b","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.371708753Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-eef63a33-2897-4a87-8604-2832dbdaf297

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eef63a33-2897-4a87-8604-2832dbdaf297
Content-Type: application/json

--- request body ---
{"handle":"qa-00f07b2c815a","displayName":"QA 00f07b2c815a","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-eef63a33-2897-4a87-8604-2832dbdaf297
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
Location: /v1/accounts/qa-00f07b2c815a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6e23b16-3185-4311-af56-1adc4bb6eb38","handle":"qa-00f07b2c815a","displayName":"QA 00f07b2c815a","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.767792950Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-14437b76-3b56-4721-9756-faa52e16997e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14437b76-3b56-4721-9756-faa52e16997e
Content-Type: application/json

--- request body ---
{"handle":"qa-5813bda8fc9b","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-14437b76-3b56-4721-9756-faa52e16997e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c61baabe-486e-47e6-bf45-83b86e1920e0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-86755790-5acd-4520-98c7-41c75285f477

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86755790-5acd-4520-98c7-41c75285f477
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-00f07b2c815a","subject":"Quick question","message":"Hi"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-86755790-5acd-4520-98c7-41c75285f477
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
Location: /v1/conversations/cnv_d137e41c-70ad-46d3-82eb-3bf4f2a6509f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d137e41c-70ad-46d3-82eb-3bf4f2a6509f","subject":"Quick question","status":"open","region":"eu","participants":["qa-5813bda8fc9b","qa-00f07b2c815a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:49.908372483Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d137e41c-70ad-46d3-82eb-3bf4f2a6509f/close
correlation: qa-323b3453-9051-48bf-a0f2-fd4b3e7e5ba9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-323b3453-9051-48bf-a0f2-fd4b3e7e5ba9
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-323b3453-9051-48bf-a0f2-fd4b3e7e5ba9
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

{"id":"cnv_d137e41c-70ad-46d3-82eb-3bf4f2a6509f","subject":"Quick question","status":"closed","region":"eu","participants":["qa-5813bda8fc9b","qa-00f07b2c815a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:49.908372483Z","closedAt":"2026-12-04T03:19:50.034083352Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ba24fa71-08b6-4bbf-87cf-519690eb3333

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba24fa71-08b6-4bbf-87cf-519690eb3333
Content-Type: application/json

--- request body ---
{"handle":"qa-00f07b2c815a","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba24fa71-08b6-4bbf-87cf-519690eb3333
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6e23b16-3185-4311-af56-1adc4bb6eb38"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d137e41c-70ad-46d3-82eb-3bf4f2a6509f/messages
correlation: qa-85bd1891-eba4-4ff9-8bc0-919d8e48c453

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85bd1891-eba4-4ff9-8bc0-919d8e48c453
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85bd1891-eba4-4ff9-8bc0-919d8e48c453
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_d137e41c-70ad-46d3-82eb-3bf4f2a6509f/messages","correlationId":"qa-85bd1891-eba4-4ff9-8bc0-919d8e48c453"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3196720a-1bb6-4936-ad88-a856ee98d81d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3196720a-1bb6-4936-ad88-a856ee98d81d
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3196720a-1bb6-4936-ad88-a856ee98d81d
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
correlation: qa-7d20e492-6906-4f82-840b-49c94c3680d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d20e492-6906-4f82-840b-49c94c3680d1
Content-Type: application/json

--- request body ---
{"handle":"qa-00f07b2c815a","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d20e492-6906-4f82-840b-49c94c3680d1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d20e492-6906-4f82-840b-49c94c3680d1"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f94721f-27a8-41b3-98c2-27e71fe6a6b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f94721f-27a8-41b3-98c2-27e71fe6a6b1
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f94721f-27a8-41b3-98c2-27e71fe6a6b1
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
correlation: qa-ae0a73ee-28a3-4083-8d4b-29dc714c3755

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae0a73ee-28a3-4083-8d4b-29dc714c3755
Content-Type: application/json

--- request body ---
{"handle":"qa-5813bda8fc9b","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae0a73ee-28a3-4083-8d4b-29dc714c3755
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ae0a73ee-28a3-4083-8d4b-29dc714c3755"}
```
