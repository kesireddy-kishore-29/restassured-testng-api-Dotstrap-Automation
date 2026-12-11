# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-8156d730-6b09-4832-9d3b-7a327f728ff0` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-76ff2320-c031-48a3-866c-845a10e077ff` |
| 3 | `POST /v1/accounts` | 201 | 43 | `qa-79213dc2-22d8-4a67-8beb-47b0644a8c92` |
| 4 | `POST /v1/auth/token` | 200 | 26 | `qa-a3343ba3-9cea-4e11-a943-468da9ca1131` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-16b12f63-81ee-423f-a029-e8ac267ad3de` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-19284565-847e-4352-98ed-546609695c7c` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 21 | `qa-a4152f1c-9fc4-4cc9-9b7d-092d99acdd69` |
| 8 | `DELETE /v1/accounts/me` | 204 | 55 | `qa-3d11beba-4ce9-418d-858f-81f433bc1271` |
| 9 | `POST /v1/auth/token` | 401 | 22 | `qa-a16a72ec-f920-46b3-83c1-cf272ea7695a` |
| 10 | `POST /v1/auth/token` | 200 | 70 | `qa-ba9d32d5-863c-4002-b7af-079900707bc8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 77 | `qa-b9251348-3e22-4738-a216-62a1b3f37996` |
| 12 | `POST /v1/auth/token` | 401 | 31 | `qa-0d700453-29c3-460f-be20-f472fa1ab06a` |
| 13 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-eeb4ccda-66fe-482b-a614-fc992a2754a8` |
| 14 | `POST /v1/auth/token` | 401 | 20 | `qa-afe23d42-6d84-4a0e-bd2f-89d5294701f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8156d730-6b09-4832-9d3b-7a327f728ff0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8156d730-6b09-4832-9d3b-7a327f728ff0
Content-Type: application/json

--- request body ---
{"handle":"qa-7696cadad3f6","displayName":"QA 7696cadad3f6","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-8156d730-6b09-4832-9d3b-7a327f728ff0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Location: /v1/accounts/qa-7696cadad3f6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dfba2d4d-1b3f-42cc-b8a4-af642bfab691","handle":"qa-7696cadad3f6","displayName":"QA 7696cadad3f6","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.135418251Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-76ff2320-c031-48a3-866c-845a10e077ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76ff2320-c031-48a3-866c-845a10e077ff
Content-Type: application/json

--- request body ---
{"handle":"qa-a63a22a5a5c3","displayName":"QA a63a22a5a5c3","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-76ff2320-c031-48a3-866c-845a10e077ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-a63a22a5a5c3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ff3442f1-9b43-4153-8402-a470fd7efc52","handle":"qa-a63a22a5a5c3","displayName":"QA a63a22a5a5c3","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.224491248Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-79213dc2-22d8-4a67-8beb-47b0644a8c92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79213dc2-22d8-4a67-8beb-47b0644a8c92
Content-Type: application/json

--- request body ---
{"handle":"qa-8fb73c53be8c","displayName":"QA 8fb73c53be8c","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-79213dc2-22d8-4a67-8beb-47b0644a8c92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Location: /v1/accounts/qa-8fb73c53be8c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6326eea-fa62-48f9-a6ca-bf9fedd7f378","handle":"qa-8fb73c53be8c","displayName":"QA 8fb73c53be8c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.309676749Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a3343ba3-9cea-4e11-a943-468da9ca1131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3343ba3-9cea-4e11-a943-468da9ca1131
Content-Type: application/json

--- request body ---
{"handle":"qa-7696cadad3f6","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3343ba3-9cea-4e11-a943-468da9ca1131
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dfba2d4d-1b3f-42cc-b8a4-af642bfab691"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-16b12f63-81ee-423f-a029-e8ac267ad3de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16b12f63-81ee-423f-a029-e8ac267ad3de
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a63a22a5a5c3","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-16b12f63-81ee-423f-a029-e8ac267ad3de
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
Location: /v1/conversations/cnv_09a8c208-a57d-4c3b-9e0f-64d7487ad0d5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_09a8c208-a57d-4c3b-9e0f-64d7487ad0d5","subject":"Error contract","status":"open","region":"eu","participants":["qa-7696cadad3f6","qa-a63a22a5a5c3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.411276472Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-19284565-847e-4352-98ed-546609695c7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19284565-847e-4352-98ed-546609695c7c
Content-Type: application/json

--- request body ---
{"handle":"qa-8fb73c53be8c","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-19284565-847e-4352-98ed-546609695c7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6326eea-fa62-48f9-a6ca-bf9fedd7f378"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_09a8c208-a57d-4c3b-9e0f-64d7487ad0d5/messages
correlation: qa-a4152f1c-9fc4-4cc9-9b7d-092d99acdd69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4152f1c-9fc4-4cc9-9b7d-092d99acdd69
Content-Type: application/json

--- response: 403 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4152f1c-9fc4-4cc9-9b7d-092d99acdd69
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_09a8c208-a57d-4c3b-9e0f-64d7487ad0d5/messages","correlationId":"qa-a4152f1c-9fc4-4cc9-9b7d-092d99acdd69"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d11beba-4ce9-418d-858f-81f433bc1271

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d11beba-4ce9-418d-858f-81f433bc1271
Content-Type: application/json

--- response: 204 in 55 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d11beba-4ce9-418d-858f-81f433bc1271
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
correlation: qa-a16a72ec-f920-46b3-83c1-cf272ea7695a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a16a72ec-f920-46b3-83c1-cf272ea7695a
Content-Type: application/json

--- request body ---
{"handle":"qa-8fb73c53be8c","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a16a72ec-f920-46b3-83c1-cf272ea7695a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a16a72ec-f920-46b3-83c1-cf272ea7695a"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ba9d32d5-863c-4002-b7af-079900707bc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba9d32d5-863c-4002-b7af-079900707bc8
Content-Type: application/json

--- request body ---
{"handle":"qa-a63a22a5a5c3","password":"****"}

--- response: 200 in 70 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba9d32d5-863c-4002-b7af-079900707bc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ff3442f1-9b43-4153-8402-a470fd7efc52"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9251348-3e22-4738-a216-62a1b3f37996

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9251348-3e22-4738-a216-62a1b3f37996
Content-Type: application/json

--- response: 204 in 77 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9251348-3e22-4738-a216-62a1b3f37996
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
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-0d700453-29c3-460f-be20-f472fa1ab06a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d700453-29c3-460f-be20-f472fa1ab06a
Content-Type: application/json

--- request body ---
{"handle":"qa-a63a22a5a5c3","password":"****"}

--- response: 401 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d700453-29c3-460f-be20-f472fa1ab06a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0d700453-29c3-460f-be20-f472fa1ab06a"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eeb4ccda-66fe-482b-a614-fc992a2754a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeb4ccda-66fe-482b-a614-fc992a2754a8
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eeb4ccda-66fe-482b-a614-fc992a2754a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-afe23d42-6d84-4a0e-bd2f-89d5294701f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afe23d42-6d84-4a0e-bd2f-89d5294701f6
Content-Type: application/json

--- request body ---
{"handle":"qa-7696cadad3f6","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afe23d42-6d84-4a0e-bd2f-89d5294701f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afe23d42-6d84-4a0e-bd2f-89d5294701f6"}
```
