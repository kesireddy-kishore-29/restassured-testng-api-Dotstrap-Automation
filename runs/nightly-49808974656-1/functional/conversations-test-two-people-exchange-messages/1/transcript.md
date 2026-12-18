# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 490 | `qa-fb0c1e57-1b6a-43a5-96db-5bd6a8047dfb` |
| 2 | `POST /v1/accounts` | 201 | 71 | `qa-2ff5c36f-cf96-4969-a30f-3fc0f310e2ef` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-15f9b0ea-2eca-45ec-ad86-b159ea93ca67` |
| 4 | `POST /v1/conversations` | 201 | 48 | `qa-3f4c50c8-4103-4016-96a9-10b3110f58f7` |
| 5 | `POST /v1/auth/token` | 200 | 38 | `qa-feafdded-6ba5-4439-80ed-61489a124b43` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-1487e88e-be85-42da-92c5-27fb00ad861e` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 24 | `qa-1ed132f2-4ace-4ba4-9602-41a7a02ade04` |
| 8 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-58968589-e252-4d58-94b5-8fb856974fa5` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-4c31c65a-03d7-447f-8cfa-1e8c46a59c4f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-e1f305f0-fc53-4856-809e-53e585323a53` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-79d84484-a78e-422c-99df-257a63da53f3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fb0c1e57-1b6a-43a5-96db-5bd6a8047dfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb0c1e57-1b6a-43a5-96db-5bd6a8047dfb
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f73b2a527b","displayName":"QA e3f73b2a527b","password":"****","region":"eu"}

--- response: 201 in 490 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb0c1e57-1b6a-43a5-96db-5bd6a8047dfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-e3f73b2a527b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_403e8b11-4e1b-40e9-9282-3210baa7457f","handle":"qa-e3f73b2a527b","displayName":"QA e3f73b2a527b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.783136913Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ff5c36f-cf96-4969-a30f-3fc0f310e2ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ff5c36f-cf96-4969-a30f-3fc0f310e2ef
Content-Type: application/json

--- request body ---
{"handle":"qa-a84f2a72c1db","displayName":"QA a84f2a72c1db","password":"****","region":"eu"}

--- response: 201 in 71 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ff5c36f-cf96-4969-a30f-3fc0f310e2ef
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
Location: /v1/accounts/qa-a84f2a72c1db
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c084d077-fc2c-4dd9-94f2-a1c3208812d8","handle":"qa-a84f2a72c1db","displayName":"QA a84f2a72c1db","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.306337586Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-15f9b0ea-2eca-45ec-ad86-b159ea93ca67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15f9b0ea-2eca-45ec-ad86-b159ea93ca67
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f73b2a527b","password":"****"}

--- response: 200 in 30 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-15f9b0ea-2eca-45ec-ad86-b159ea93ca67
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_403e8b11-4e1b-40e9-9282-3210baa7457f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3f4c50c8-4103-4016-96a9-10b3110f58f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f4c50c8-4103-4016-96a9-10b3110f58f7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a84f2a72c1db","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 48 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f4c50c8-4103-4016-96a9-10b3110f58f7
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
Location: /v1/conversations/cnv_99845f2d-f8de-4d24-98d3-064f3152b65c
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_99845f2d-f8de-4d24-98d3-064f3152b65c","subject":"Lunch?","status":"open","region":"eu","participants":["qa-e3f73b2a527b","qa-a84f2a72c1db"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:43.431435696Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-feafdded-6ba5-4439-80ed-61489a124b43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-feafdded-6ba5-4439-80ed-61489a124b43
Content-Type: application/json

--- request body ---
{"handle":"qa-a84f2a72c1db","password":"****"}

--- response: 200 in 38 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-feafdded-6ba5-4439-80ed-61489a124b43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c084d077-fc2c-4dd9-94f2-a1c3208812d8"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_99845f2d-f8de-4d24-98d3-064f3152b65c/messages
correlation: qa-1487e88e-be85-42da-92c5-27fb00ad861e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1487e88e-be85-42da-92c5-27fb00ad861e
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 30 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1487e88e-be85-42da-92c5-27fb00ad861e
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
Content-Length: 203

{"id":"msg_e2297552-9fb9-4283-ad7f-87490c235a06","conversationId":"cnv_99845f2d-f8de-4d24-98d3-064f3152b65c","sender":"qa-a84f2a72c1db","body":"Friday works","createdAt":"2026-12-16T13:34:43.588822940Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_99845f2d-f8de-4d24-98d3-064f3152b65c/messages
correlation: qa-1ed132f2-4ace-4ba4-9602-41a7a02ade04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ed132f2-4ace-4ba4-9602-41a7a02ade04
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ed132f2-4ace-4ba4-9602-41a7a02ade04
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
Content-Length: 432

{"items":[{"id":"msg_cd9e2612-cd41-42cc-8903-990786fbf018","conversationId":"cnv_99845f2d-f8de-4d24-98d3-064f3152b65c","sender":"qa-e3f73b2a527b","body":"Free on Friday?","createdAt":"2026-12-16T13:34:43.431755108Z"},{"id":"msg_e2297552-9fb9-4283-ad7f-87490c235a06","conversationId":"cnv_99845f2d-f8de-4d24-98d3-064f3152b65c","sender":"qa-a84f2a72c1db","body":"Friday works","createdAt":"2026-12-16T13:34:43.588822940Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-58968589-e252-4d58-94b5-8fb856974fa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58968589-e252-4d58-94b5-8fb856974fa5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-58968589-e252-4d58-94b5-8fb856974fa5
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
correlation: qa-4c31c65a-03d7-447f-8cfa-1e8c46a59c4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c31c65a-03d7-447f-8cfa-1e8c46a59c4f
Content-Type: application/json

--- request body ---
{"handle":"qa-a84f2a72c1db","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c31c65a-03d7-447f-8cfa-1e8c46a59c4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c31c65a-03d7-447f-8cfa-1e8c46a59c4f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1f305f0-fc53-4856-809e-53e585323a53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1f305f0-fc53-4856-809e-53e585323a53
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1f305f0-fc53-4856-809e-53e585323a53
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
correlation: qa-79d84484-a78e-422c-99df-257a63da53f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79d84484-a78e-422c-99df-257a63da53f3
Content-Type: application/json

--- request body ---
{"handle":"qa-e3f73b2a527b","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79d84484-a78e-422c-99df-257a63da53f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-79d84484-a78e-422c-99df-257a63da53f3"}
```
