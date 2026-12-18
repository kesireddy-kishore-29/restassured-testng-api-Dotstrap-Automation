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
| 1 | `POST /v1/accounts` | 201 | 392 | `qa-191b6e71-47cb-48de-bd56-9fd0c3a3b5c1` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-6c95d2f6-588d-4e7e-8a2e-5713d5a06bad` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-5672069c-f2cf-4ee1-a96a-58394674c3d2` |
| 4 | `POST /v1/conversations` | 201 | 60 | `qa-2754ef30-94b2-4006-8623-c74e9a7d93f9` |
| 5 | `POST /v1/auth/token` | 200 | 18 | `qa-cd93b926-9b99-4eac-9b53-0e767e3b1914` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 21 | `qa-b21ed916-978e-46e7-a483-53ae18085c77` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 18 | `qa-e43761af-3ff8-4ac5-80f6-eefcdd0f7910` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-9b4ecf4b-7b91-4e5a-88be-f81eaedfa5ff` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-692ea7b2-b510-4f60-89c2-0b4f67429382` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f402a0e7-78dd-468a-92fc-9dc2eb03ee9c` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-6b19d566-160d-4aa6-a3dc-0346e8eb93e6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-191b6e71-47cb-48de-bd56-9fd0c3a3b5c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-191b6e71-47cb-48de-bd56-9fd0c3a3b5c1
Content-Type: application/json

--- request body ---
{"handle":"qa-86d38ddbf7b9","displayName":"QA 86d38ddbf7b9","password":"****","region":"eu"}

--- response: 201 in 392 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-191b6e71-47cb-48de-bd56-9fd0c3a3b5c1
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
Location: /v1/accounts/qa-86d38ddbf7b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5871e33e-2007-4c9f-892f-1c372328520e","handle":"qa-86d38ddbf7b9","displayName":"QA 86d38ddbf7b9","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.899693811Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6c95d2f6-588d-4e7e-8a2e-5713d5a06bad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c95d2f6-588d-4e7e-8a2e-5713d5a06bad
Content-Type: application/json

--- request body ---
{"handle":"qa-0414c32681be","displayName":"QA 0414c32681be","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c95d2f6-588d-4e7e-8a2e-5713d5a06bad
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
Location: /v1/accounts/qa-0414c32681be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01493bdc-e861-41c8-84c4-8aed329869d8","handle":"qa-0414c32681be","displayName":"QA 0414c32681be","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.259201131Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5672069c-f2cf-4ee1-a96a-58394674c3d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5672069c-f2cf-4ee1-a96a-58394674c3d2
Content-Type: application/json

--- request body ---
{"handle":"qa-86d38ddbf7b9","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-5672069c-f2cf-4ee1-a96a-58394674c3d2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5871e33e-2007-4c9f-892f-1c372328520e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2754ef30-94b2-4006-8623-c74e9a7d93f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2754ef30-94b2-4006-8623-c74e9a7d93f9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0414c32681be","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 60 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-2754ef30-94b2-4006-8623-c74e9a7d93f9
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
Location: /v1/conversations/cnv_8f1c9ba0-469d-490e-9b3e-aea6b30928a7
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_8f1c9ba0-469d-490e-9b3e-aea6b30928a7","subject":"Lunch?","status":"open","region":"eu","participants":["qa-86d38ddbf7b9","qa-0414c32681be"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:31.400939787Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cd93b926-9b99-4eac-9b53-0e767e3b1914

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd93b926-9b99-4eac-9b53-0e767e3b1914
Content-Type: application/json

--- request body ---
{"handle":"qa-0414c32681be","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd93b926-9b99-4eac-9b53-0e767e3b1914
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01493bdc-e861-41c8-84c4-8aed329869d8"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_8f1c9ba0-469d-490e-9b3e-aea6b30928a7/messages
correlation: qa-b21ed916-978e-46e7-a483-53ae18085c77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b21ed916-978e-46e7-a483-53ae18085c77
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-b21ed916-978e-46e7-a483-53ae18085c77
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

{"id":"msg_53fc321e-5019-4e60-8c59-45da2d27f85d","conversationId":"cnv_8f1c9ba0-469d-490e-9b3e-aea6b30928a7","sender":"qa-0414c32681be","body":"Friday works","createdAt":"2026-12-13T16:11:31.535658873Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_8f1c9ba0-469d-490e-9b3e-aea6b30928a7/messages
correlation: qa-e43761af-3ff8-4ac5-80f6-eefcdd0f7910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e43761af-3ff8-4ac5-80f6-eefcdd0f7910
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e43761af-3ff8-4ac5-80f6-eefcdd0f7910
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

{"items":[{"id":"msg_6cd0fa0d-d771-40c1-8528-41a4cb473322","conversationId":"cnv_8f1c9ba0-469d-490e-9b3e-aea6b30928a7","sender":"qa-86d38ddbf7b9","body":"Free on Friday?","createdAt":"2026-12-13T16:11:31.401916302Z"},{"id":"msg_53fc321e-5019-4e60-8c59-45da2d27f85d","conversationId":"cnv_8f1c9ba0-469d-490e-9b3e-aea6b30928a7","sender":"qa-0414c32681be","body":"Friday works","createdAt":"2026-12-13T16:11:31.535658873Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b4ecf4b-7b91-4e5a-88be-f81eaedfa5ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b4ecf4b-7b91-4e5a-88be-f81eaedfa5ff
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b4ecf4b-7b91-4e5a-88be-f81eaedfa5ff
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
correlation: qa-692ea7b2-b510-4f60-89c2-0b4f67429382

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-692ea7b2-b510-4f60-89c2-0b4f67429382
Content-Type: application/json

--- request body ---
{"handle":"qa-0414c32681be","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-692ea7b2-b510-4f60-89c2-0b4f67429382
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-692ea7b2-b510-4f60-89c2-0b4f67429382"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f402a0e7-78dd-468a-92fc-9dc2eb03ee9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f402a0e7-78dd-468a-92fc-9dc2eb03ee9c
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f402a0e7-78dd-468a-92fc-9dc2eb03ee9c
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
correlation: qa-6b19d566-160d-4aa6-a3dc-0346e8eb93e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b19d566-160d-4aa6-a3dc-0346e8eb93e6
Content-Type: application/json

--- request body ---
{"handle":"qa-86d38ddbf7b9","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b19d566-160d-4aa6-a3dc-0346e8eb93e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b19d566-160d-4aa6-a3dc-0346e8eb93e6"}
```
