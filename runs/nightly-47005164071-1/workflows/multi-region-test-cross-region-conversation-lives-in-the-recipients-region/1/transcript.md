# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 357 | `qa-4f9828af-83a0-45e6-a1e8-aafd306e514e` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-f23f4ff4-dd32-497a-af58-356bd45b9182` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-69da4baf-77b4-42b7-b766-3dede6141a97` |
| 4 | `POST /v1/conversations` | 201 | 63 | `qa-1f53df77-1682-4332-900a-eb106195a3a5` |
| 5 | `GET /v1/conversations/{id}` | 200 | 26 | `qa-4038f2d4-95c4-433c-9d28-2a7ca7e7b0a4` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-5e580ae9-7e5c-46f9-85d3-c052dd32faf3` |
| 7 | `GET /v1/conversations/{id}` | 200 | 18 | `qa-758de73b-d328-4eaf-bfdc-3e47143a5453` |
| 8 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-b911cad1-fa02-46d0-8bb6-b3f0f37709b8` |
| 9 | `POST /v1/auth/token` | 401 | 24 | `qa-a0468181-ee74-4c8b-bb0e-ac8e99acb2ec` |
| 10 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-90a853c6-f0e4-462f-8c0d-f82e8d8ad288` |
| 11 | `POST /v1/auth/token` | 401 | 18 | `qa-e0aac009-512d-46c7-b0fa-a7e76e36eb49` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4f9828af-83a0-45e6-a1e8-aafd306e514e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f9828af-83a0-45e6-a1e8-aafd306e514e
Content-Type: application/json

--- request body ---
{"handle":"qa-b1b1acc64b9b","displayName":"QA b1b1acc64b9b","password":"****","region":"in"}

--- response: 201 in 357 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f9828af-83a0-45e6-a1e8-aafd306e514e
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
Location: /v1/accounts/qa-b1b1acc64b9b
X-Served-Region: in
Content-Length: 181

{"id":"acc_1ff90dd4-0bc4-4d8a-805d-22e6d5117ed9","handle":"qa-b1b1acc64b9b","displayName":"QA b1b1acc64b9b","region":"in","role":"user","createdAt":"2026-12-03T00:40:39.041318492Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f23f4ff4-dd32-497a-af58-356bd45b9182

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f23f4ff4-dd32-497a-af58-356bd45b9182
Content-Type: application/json

--- request body ---
{"handle":"qa-1665490723e4","displayName":"QA 1665490723e4","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f23f4ff4-dd32-497a-af58-356bd45b9182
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
Location: /v1/accounts/qa-1665490723e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_553028f2-28c6-4f44-a4e6-95c9b4902e4a","handle":"qa-1665490723e4","displayName":"QA 1665490723e4","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.357567980Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-69da4baf-77b4-42b7-b766-3dede6141a97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69da4baf-77b4-42b7-b766-3dede6141a97
Content-Type: application/json

--- request body ---
{"handle":"qa-b1b1acc64b9b","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-69da4baf-77b4-42b7-b766-3dede6141a97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ff90dd4-0bc4-4d8a-805d-22e6d5117ed9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1f53df77-1682-4332-900a-eb106195a3a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f53df77-1682-4332-900a-eb106195a3a5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1665490723e4","subject":"Across regions","message":"Namaste"}

--- response: 201 in 63 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f53df77-1682-4332-900a-eb106195a3a5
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
X-Served-Region: in
Location: /v1/conversations/cnv_ab92ae21-032f-462d-b90d-f4f7c0fa4536
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ab92ae21-032f-462d-b90d-f4f7c0fa4536","subject":"Across regions","status":"open","region":"eu","participants":["qa-b1b1acc64b9b","qa-1665490723e4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.490321079Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_ab92ae21-032f-462d-b90d-f4f7c0fa4536
correlation: qa-4038f2d4-95c4-433c-9d28-2a7ca7e7b0a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4038f2d4-95c4-433c-9d28-2a7ca7e7b0a4
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-4038f2d4-95c4-433c-9d28-2a7ca7e7b0a4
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
X-Served-Region: in
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ab92ae21-032f-462d-b90d-f4f7c0fa4536","subject":"Across regions","status":"open","region":"eu","participants":["qa-b1b1acc64b9b","qa-1665490723e4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.490321079Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5e580ae9-7e5c-46f9-85d3-c052dd32faf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e580ae9-7e5c-46f9-85d3-c052dd32faf3
Content-Type: application/json

--- request body ---
{"handle":"qa-1665490723e4","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e580ae9-7e5c-46f9-85d3-c052dd32faf3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_553028f2-28c6-4f44-a4e6-95c9b4902e4a"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_ab92ae21-032f-462d-b90d-f4f7c0fa4536
correlation: qa-758de73b-d328-4eaf-bfdc-3e47143a5453

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-758de73b-d328-4eaf-bfdc-3e47143a5453
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-758de73b-d328-4eaf-bfdc-3e47143a5453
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ab92ae21-032f-462d-b90d-f4f7c0fa4536","subject":"Across regions","status":"open","region":"eu","participants":["qa-b1b1acc64b9b","qa-1665490723e4"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-03T00:40:39.490321079Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b911cad1-fa02-46d0-8bb6-b3f0f37709b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b911cad1-fa02-46d0-8bb6-b3f0f37709b8
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b911cad1-fa02-46d0-8bb6-b3f0f37709b8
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
correlation: qa-a0468181-ee74-4c8b-bb0e-ac8e99acb2ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0468181-ee74-4c8b-bb0e-ac8e99acb2ec
Content-Type: application/json

--- request body ---
{"handle":"qa-1665490723e4","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0468181-ee74-4c8b-bb0e-ac8e99acb2ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0468181-ee74-4c8b-bb0e-ac8e99acb2ec"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90a853c6-f0e4-462f-8c0d-f82e8d8ad288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90a853c6-f0e4-462f-8c0d-f82e8d8ad288
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90a853c6-f0e4-462f-8c0d-f82e8d8ad288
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
X-Served-Region: in
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-e0aac009-512d-46c7-b0fa-a7e76e36eb49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0aac009-512d-46c7-b0fa-a7e76e36eb49
Content-Type: application/json

--- request body ---
{"handle":"qa-b1b1acc64b9b","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0aac009-512d-46c7-b0fa-a7e76e36eb49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0aac009-512d-46c7-b0fa-a7e76e36eb49"}
```
