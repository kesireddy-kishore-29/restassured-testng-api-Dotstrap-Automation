# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 503 | `qa-1d43bb7b-62cd-4956-9d83-e9d5da703c24` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-2201af2f-6a34-4111-ad8e-16eb2e9deae3` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-c5fe94c6-9a95-49b6-ae9a-114e6d865ae7` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-84fc5d0d-f843-405d-b59f-e6d1be03f62a` |
| 5 | `GET /v1/conversations` | 200 | 42 | `qa-38afd0a1-1b8b-462a-a4a7-eaff7cde5838` |
| 6 | `GET /v1/conversations/{id}` | 200 | 19 | `qa-e145e1e4-3722-4fd8-86b1-ce32bda14f7e` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-6e340557-4262-44bf-a3b2-f2d6a4f3b3cf` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-dd6ef291-4fc2-415d-9f75-a1f58d5a6f40` |
| 9 | `POST /v1/auth/token` | 200 | 11 | `qa-38dc104c-f4df-46d2-ac95-ec2b57217a2d` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 11 | `qa-f81109d1-7f24-48dd-bd48-a2f89a53c2a5` |
| 11 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a8b8ce0a-e8de-4216-a1d1-f365b46252d9` |
| 12 | `POST /v1/auth/token` | 401 | 6 | `qa-ce896351-c0eb-4a3a-b0b0-864c21584bc8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-b4935251-4b99-448b-ac10-8a6bc403e61b` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-67836ffa-7a1c-445e-aaa1-8d24ad703560` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d43bb7b-62cd-4956-9d83-e9d5da703c24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d43bb7b-62cd-4956-9d83-e9d5da703c24
Content-Type: application/json

--- request body ---
{"handle":"qa-c9ffc5465a9a","displayName":"QA c9ffc5465a9a","password":"****","region":"eu"}

--- response: 201 in 503 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d43bb7b-62cd-4956-9d83-e9d5da703c24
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
Location: /v1/accounts/qa-c9ffc5465a9a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a51cb91-335e-4017-8954-f7bd7df89dc6","handle":"qa-c9ffc5465a9a","displayName":"QA c9ffc5465a9a","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.130586431Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2201af2f-6a34-4111-ad8e-16eb2e9deae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2201af2f-6a34-4111-ad8e-16eb2e9deae3
Content-Type: application/json

--- request body ---
{"handle":"qa-d1294c4333d2","displayName":"QA d1294c4333d2","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2201af2f-6a34-4111-ad8e-16eb2e9deae3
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
Location: /v1/accounts/qa-d1294c4333d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1fced567-c303-4f68-87b8-b85444206522","handle":"qa-d1294c4333d2","displayName":"QA d1294c4333d2","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.676930596Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c5fe94c6-9a95-49b6-ae9a-114e6d865ae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5fe94c6-9a95-49b6-ae9a-114e6d865ae7
Content-Type: application/json

--- request body ---
{"handle":"qa-c9ffc5465a9a","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5fe94c6-9a95-49b6-ae9a-114e6d865ae7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a51cb91-335e-4017-8954-f7bd7df89dc6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-84fc5d0d-f843-405d-b59f-e6d1be03f62a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84fc5d0d-f843-405d-b59f-e6d1be03f62a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d1294c4333d2","subject":"Contract check","message":"Hello"}

--- response: 201 in 59 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-84fc5d0d-f843-405d-b59f-e6d1be03f62a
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
Location: /v1/conversations/cnv_171cfe47-d10b-4886-8f34-024630738198
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_171cfe47-d10b-4886-8f34-024630738198","subject":"Contract check","status":"open","region":"eu","participants":["qa-c9ffc5465a9a","qa-d1294c4333d2"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.832114631Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-38afd0a1-1b8b-462a-a4a7-eaff7cde5838

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38afd0a1-1b8b-462a-a4a7-eaff7cde5838
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-38afd0a1-1b8b-462a-a4a7-eaff7cde5838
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
Content-Length: 259

{"items":[{"id":"cnv_171cfe47-d10b-4886-8f34-024630738198","subject":"Contract check","status":"open","region":"eu","participants":["qa-c9ffc5465a9a","qa-d1294c4333d2"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.832114631Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_171cfe47-d10b-4886-8f34-024630738198
correlation: qa-e145e1e4-3722-4fd8-86b1-ce32bda14f7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e145e1e4-3722-4fd8-86b1-ce32bda14f7e
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e145e1e4-3722-4fd8-86b1-ce32bda14f7e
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
Content-Length: 237

{"id":"cnv_171cfe47-d10b-4886-8f34-024630738198","subject":"Contract check","status":"open","region":"eu","participants":["qa-c9ffc5465a9a","qa-d1294c4333d2"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.832114631Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_171cfe47-d10b-4886-8f34-024630738198/messages
correlation: qa-6e340557-4262-44bf-a3b2-f2d6a4f3b3cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e340557-4262-44bf-a3b2-f2d6a4f3b3cf
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e340557-4262-44bf-a3b2-f2d6a4f3b3cf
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
Content-Length: 197

{"id":"msg_2e3de12d-8774-44d6-a2d6-579eb9e1cd30","conversationId":"cnv_171cfe47-d10b-4886-8f34-024630738198","sender":"qa-c9ffc5465a9a","body":"Second","createdAt":"2027-01-01T09:55:09.050877531Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_171cfe47-d10b-4886-8f34-024630738198/messages
correlation: qa-dd6ef291-4fc2-415d-9f75-a1f58d5a6f40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd6ef291-4fc2-415d-9f75-a1f58d5a6f40
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd6ef291-4fc2-415d-9f75-a1f58d5a6f40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_31316faa-cb31-48d3-b826-fb4dff0b3bcd","conversationId":"cnv_171cfe47-d10b-4886-8f34-024630738198","sender":"qa-c9ffc5465a9a","body":"Hello","createdAt":"2027-01-01T09:55:08.832384325Z"},{"id":"msg_2e3de12d-8774-44d6-a2d6-579eb9e1cd30","conversationId":"cnv_171cfe47-d10b-4886-8f34-024630738198","sender":"qa-c9ffc5465a9a","body":"Second","createdAt":"2027-01-01T09:55:09.050877531Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-38dc104c-f4df-46d2-ac95-ec2b57217a2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38dc104c-f4df-46d2-ac95-ec2b57217a2d
Content-Type: application/json

--- request body ---
{"handle":"qa-d1294c4333d2","password":"****"}

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-38dc104c-f4df-46d2-ac95-ec2b57217a2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1fced567-c303-4f68-87b8-b85444206522"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_171cfe47-d10b-4886-8f34-024630738198/read
correlation: qa-f81109d1-7f24-48dd-bd48-a2f89a53c2a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f81109d1-7f24-48dd-bd48-a2f89a53c2a5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-f81109d1-7f24-48dd-bd48-a2f89a53c2a5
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
Content-Length: 77

{"conversationId":"cnv_171cfe47-d10b-4886-8f34-024630738198","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a8b8ce0a-e8de-4216-a1d1-f365b46252d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8b8ce0a-e8de-4216-a1d1-f365b46252d9
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a8b8ce0a-e8de-4216-a1d1-f365b46252d9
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-ce896351-c0eb-4a3a-b0b0-864c21584bc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce896351-c0eb-4a3a-b0b0-864c21584bc8
Content-Type: application/json

--- request body ---
{"handle":"qa-d1294c4333d2","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce896351-c0eb-4a3a-b0b0-864c21584bc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce896351-c0eb-4a3a-b0b0-864c21584bc8"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4935251-4b99-448b-ac10-8a6bc403e61b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4935251-4b99-448b-ac10-8a6bc403e61b
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4935251-4b99-448b-ac10-8a6bc403e61b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-67836ffa-7a1c-445e-aaa1-8d24ad703560

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67836ffa-7a1c-445e-aaa1-8d24ad703560
Content-Type: application/json

--- request body ---
{"handle":"qa-c9ffc5465a9a","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67836ffa-7a1c-445e-aaa1-8d24ad703560
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-67836ffa-7a1c-445e-aaa1-8d24ad703560"}
```
