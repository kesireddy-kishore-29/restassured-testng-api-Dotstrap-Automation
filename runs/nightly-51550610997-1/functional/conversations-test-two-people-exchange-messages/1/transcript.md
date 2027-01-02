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
| 1 | `POST /v1/accounts` | 201 | 355 | `qa-66b6896e-9793-4c94-a492-96232de02d21` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-d0dffeb0-058f-4cf1-8e5a-6dd78aec429a` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-0e8361a7-d989-4d52-97df-622dd39bbd27` |
| 4 | `POST /v1/conversations` | 201 | 63 | `qa-5a96c953-0611-41a0-8356-6826e2388d8d` |
| 5 | `POST /v1/auth/token` | 200 | 18 | `qa-1d0ec7e9-1016-4edb-a588-9c3d33b95ecc` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-d725a686-2306-4e20-95e6-79ac4672b329` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 26 | `qa-881b0358-0985-404f-9898-eb3258a09065` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-77ba4a1f-7f0f-41ef-8c2e-f6b361bab16a` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-7207afce-bfa1-4475-bf0d-ef4417f79341` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e3b7a10c-ed3a-47f3-9c32-87652ebf46e6` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-7356aa44-e9d5-47d7-88a0-9ffd9c2ceb2d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-66b6896e-9793-4c94-a492-96232de02d21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66b6896e-9793-4c94-a492-96232de02d21
Content-Type: application/json

--- request body ---
{"handle":"qa-68cfbd9f0ac5","displayName":"QA 68cfbd9f0ac5","password":"****","region":"eu"}

--- response: 201 in 355 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-66b6896e-9793-4c94-a492-96232de02d21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-68cfbd9f0ac5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e020935-fcc5-4de6-8d36-5c378c9223f1","handle":"qa-68cfbd9f0ac5","displayName":"QA 68cfbd9f0ac5","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.886609258Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d0dffeb0-058f-4cf1-8e5a-6dd78aec429a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0dffeb0-058f-4cf1-8e5a-6dd78aec429a
Content-Type: application/json

--- request body ---
{"handle":"qa-b05c6129967d","displayName":"QA b05c6129967d","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0dffeb0-058f-4cf1-8e5a-6dd78aec429a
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
Location: /v1/accounts/qa-b05c6129967d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6033c275-dd12-41d9-987f-d1126fb2a127","handle":"qa-b05c6129967d","displayName":"QA b05c6129967d","region":"eu","role":"user","createdAt":"2026-12-24T08:59:10.234063393Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0e8361a7-d989-4d52-97df-622dd39bbd27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e8361a7-d989-4d52-97df-622dd39bbd27
Content-Type: application/json

--- request body ---
{"handle":"qa-68cfbd9f0ac5","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e8361a7-d989-4d52-97df-622dd39bbd27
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e020935-fcc5-4de6-8d36-5c378c9223f1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5a96c953-0611-41a0-8356-6826e2388d8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a96c953-0611-41a0-8356-6826e2388d8d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b05c6129967d","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 63 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a96c953-0611-41a0-8356-6826e2388d8d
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
Location: /v1/conversations/cnv_2c1e84ad-dc85-4551-8a41-4c58d12c97f3
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_2c1e84ad-dc85-4551-8a41-4c58d12c97f3","subject":"Lunch?","status":"open","region":"eu","participants":["qa-68cfbd9f0ac5","qa-b05c6129967d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:10.368352093Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-1d0ec7e9-1016-4edb-a588-9c3d33b95ecc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d0ec7e9-1016-4edb-a588-9c3d33b95ecc
Content-Type: application/json

--- request body ---
{"handle":"qa-b05c6129967d","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d0ec7e9-1016-4edb-a588-9c3d33b95ecc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6033c275-dd12-41d9-987f-d1126fb2a127"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_2c1e84ad-dc85-4551-8a41-4c58d12c97f3/messages
correlation: qa-d725a686-2306-4e20-95e6-79ac4672b329

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d725a686-2306-4e20-95e6-79ac4672b329
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d725a686-2306-4e20-95e6-79ac4672b329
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

{"id":"msg_70c6362c-1b43-4754-a682-1910df939b4c","conversationId":"cnv_2c1e84ad-dc85-4551-8a41-4c58d12c97f3","sender":"qa-b05c6129967d","body":"Friday works","createdAt":"2026-12-24T08:59:10.505525132Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_2c1e84ad-dc85-4551-8a41-4c58d12c97f3/messages
correlation: qa-881b0358-0985-404f-9898-eb3258a09065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-881b0358-0985-404f-9898-eb3258a09065
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-881b0358-0985-404f-9898-eb3258a09065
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

{"items":[{"id":"msg_e3eed27c-a315-4fec-a482-ea4074db2096","conversationId":"cnv_2c1e84ad-dc85-4551-8a41-4c58d12c97f3","sender":"qa-68cfbd9f0ac5","body":"Free on Friday?","createdAt":"2026-12-24T08:59:10.368540018Z"},{"id":"msg_70c6362c-1b43-4754-a682-1910df939b4c","conversationId":"cnv_2c1e84ad-dc85-4551-8a41-4c58d12c97f3","sender":"qa-b05c6129967d","body":"Friday works","createdAt":"2026-12-24T08:59:10.505525132Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-77ba4a1f-7f0f-41ef-8c2e-f6b361bab16a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77ba4a1f-7f0f-41ef-8c2e-f6b361bab16a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-77ba4a1f-7f0f-41ef-8c2e-f6b361bab16a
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
correlation: qa-7207afce-bfa1-4475-bf0d-ef4417f79341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7207afce-bfa1-4475-bf0d-ef4417f79341
Content-Type: application/json

--- request body ---
{"handle":"qa-b05c6129967d","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7207afce-bfa1-4475-bf0d-ef4417f79341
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7207afce-bfa1-4475-bf0d-ef4417f79341"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e3b7a10c-ed3a-47f3-9c32-87652ebf46e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b7a10c-ed3a-47f3-9c32-87652ebf46e6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e3b7a10c-ed3a-47f3-9c32-87652ebf46e6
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
correlation: qa-7356aa44-e9d5-47d7-88a0-9ffd9c2ceb2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7356aa44-e9d5-47d7-88a0-9ffd9c2ceb2d
Content-Type: application/json

--- request body ---
{"handle":"qa-68cfbd9f0ac5","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7356aa44-e9d5-47d7-88a0-9ffd9c2ceb2d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7356aa44-e9d5-47d7-88a0-9ffd9c2ceb2d"}
```
