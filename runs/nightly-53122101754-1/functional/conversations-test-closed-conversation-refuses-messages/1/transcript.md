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
| 1 | `POST /v1/accounts` | 201 | 369 | `qa-41ec4046-2e27-45c9-84d2-6c0de1865287` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-cf2c67e8-678f-4af3-9454-ef9ef9545cce` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-869a6b77-196b-41be-8cf1-7d0ac6708065` |
| 4 | `POST /v1/conversations` | 201 | 67 | `qa-ae6ca134-0fc9-4683-974e-8782b46340a8` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 9 | `qa-7e780071-ec2c-4c3a-9afe-08a011c3cef1` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-4213a4d8-b995-494a-af4e-7a6ffe510d0a` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 17 | `qa-cf809433-1d75-4f02-ab2a-75b94d427fd4` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-004b1cbc-e653-448f-8c6a-eac6629e48bf` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-c756fab3-1b8f-48a7-a8ac-3626d37a1064` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-e4aaf2db-ed19-4f69-8275-f661a9f85253` |
| 11 | `POST /v1/auth/token` | 401 | 18 | `qa-833d48c5-16d2-46bb-8d10-41f8c5354120` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-41ec4046-2e27-45c9-84d2-6c0de1865287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41ec4046-2e27-45c9-84d2-6c0de1865287
Content-Type: application/json

--- request body ---
{"handle":"qa-82f048024bea","displayName":"QA 82f048024bea","password":"****","region":"eu"}

--- response: 201 in 369 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-41ec4046-2e27-45c9-84d2-6c0de1865287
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
Location: /v1/accounts/qa-82f048024bea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8dfab493-1237-45f8-85ba-35a8978ed70b","handle":"qa-82f048024bea","displayName":"QA 82f048024bea","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.103708608Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cf2c67e8-678f-4af3-9454-ef9ef9545cce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf2c67e8-678f-4af3-9454-ef9ef9545cce
Content-Type: application/json

--- request body ---
{"handle":"qa-3f2565a08525","displayName":"QA 3f2565a08525","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf2c67e8-678f-4af3-9454-ef9ef9545cce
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
Location: /v1/accounts/qa-3f2565a08525
X-Served-Region: eu
Content-Length: 181

{"id":"acc_acaac424-b96d-4cde-aa45-4faf23c6856b","handle":"qa-3f2565a08525","displayName":"QA 3f2565a08525","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.473293634Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-869a6b77-196b-41be-8cf1-7d0ac6708065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-869a6b77-196b-41be-8cf1-7d0ac6708065
Content-Type: application/json

--- request body ---
{"handle":"qa-82f048024bea","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-869a6b77-196b-41be-8cf1-7d0ac6708065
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8dfab493-1237-45f8-85ba-35a8978ed70b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ae6ca134-0fc9-4683-974e-8782b46340a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae6ca134-0fc9-4683-974e-8782b46340a8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3f2565a08525","subject":"Quick question","message":"Hi"}

--- response: 201 in 67 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae6ca134-0fc9-4683-974e-8782b46340a8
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
Location: /v1/conversations/cnv_9890f86d-c6ed-4bcb-973e-54723314d1cb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9890f86d-c6ed-4bcb-973e-54723314d1cb","subject":"Quick question","status":"open","region":"eu","participants":["qa-82f048024bea","qa-3f2565a08525"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:13.593692165Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9890f86d-c6ed-4bcb-973e-54723314d1cb/close
correlation: qa-7e780071-ec2c-4c3a-9afe-08a011c3cef1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e780071-ec2c-4c3a-9afe-08a011c3cef1
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e780071-ec2c-4c3a-9afe-08a011c3cef1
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

{"id":"cnv_9890f86d-c6ed-4bcb-973e-54723314d1cb","subject":"Quick question","status":"closed","region":"eu","participants":["qa-82f048024bea","qa-3f2565a08525"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:13.593692165Z","closedAt":"2027-01-01T09:55:13.664084025Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4213a4d8-b995-494a-af4e-7a6ffe510d0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4213a4d8-b995-494a-af4e-7a6ffe510d0a
Content-Type: application/json

--- request body ---
{"handle":"qa-3f2565a08525","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-4213a4d8-b995-494a-af4e-7a6ffe510d0a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_acaac424-b96d-4cde-aa45-4faf23c6856b"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_9890f86d-c6ed-4bcb-973e-54723314d1cb/messages
correlation: qa-cf809433-1d75-4f02-ab2a-75b94d427fd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf809433-1d75-4f02-ab2a-75b94d427fd4
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf809433-1d75-4f02-ab2a-75b94d427fd4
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_9890f86d-c6ed-4bcb-973e-54723314d1cb/messages","correlationId":"qa-cf809433-1d75-4f02-ab2a-75b94d427fd4"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-004b1cbc-e653-448f-8c6a-eac6629e48bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-004b1cbc-e653-448f-8c6a-eac6629e48bf
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-004b1cbc-e653-448f-8c6a-eac6629e48bf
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
correlation: qa-c756fab3-1b8f-48a7-a8ac-3626d37a1064

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c756fab3-1b8f-48a7-a8ac-3626d37a1064
Content-Type: application/json

--- request body ---
{"handle":"qa-3f2565a08525","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c756fab3-1b8f-48a7-a8ac-3626d37a1064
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c756fab3-1b8f-48a7-a8ac-3626d37a1064"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4aaf2db-ed19-4f69-8275-f661a9f85253

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4aaf2db-ed19-4f69-8275-f661a9f85253
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4aaf2db-ed19-4f69-8275-f661a9f85253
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
correlation: qa-833d48c5-16d2-46bb-8d10-41f8c5354120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-833d48c5-16d2-46bb-8d10-41f8c5354120
Content-Type: application/json

--- request body ---
{"handle":"qa-82f048024bea","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-833d48c5-16d2-46bb-8d10-41f8c5354120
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-833d48c5-16d2-46bb-8d10-41f8c5354120"}
```
