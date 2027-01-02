# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 53 | `qa-93520e56-0a87-448e-801e-e379219b6f21` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-35961f85-3af9-4183-8e45-1b40057cb50f` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-21a3884f-d928-4f0f-91cc-db25f90318f3` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-1bca32c0-96e2-4c9b-8a75-f1550510132a` |
| 5 | `GET /v1/credits/balance` | 503 | 44 | `qa-965b4778-1314-4489-a1ff-8588bb84e9cd` |
| 6 | `POST /v1/auth/token` | 200 | 68 | `qa-bdcd54a1-1331-4158-8673-7d2ff4856476` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-5797f4e4-a593-4821-a141-01819d5564bb` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-e429bb04-203b-4f2f-a26d-1c95f2c5eb17` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-e29e651c-1ff4-44d0-ae09-105084f62bc6` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-68f76a71-2625-4167-9af1-dde5518d1c6f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-93520e56-0a87-448e-801e-e379219b6f21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93520e56-0a87-448e-801e-e379219b6f21
Content-Type: application/json

--- request body ---
{"handle":"qa-b61fa3f14b32","displayName":"QA b61fa3f14b32","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-93520e56-0a87-448e-801e-e379219b6f21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Location: /v1/accounts/qa-b61fa3f14b32
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ef780304-e80d-4dc2-82d8-0a2aebdd7839","handle":"qa-b61fa3f14b32","displayName":"QA b61fa3f14b32","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.955673595Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-35961f85-3af9-4183-8e45-1b40057cb50f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35961f85-3af9-4183-8e45-1b40057cb50f
Content-Type: application/json

--- request body ---
{"handle":"qa-81e6cc62a123","displayName":"QA 81e6cc62a123","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-35961f85-3af9-4183-8e45-1b40057cb50f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Location: /v1/accounts/qa-81e6cc62a123
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9826f256-4c17-4d28-b9d2-a6a04834f488","handle":"qa-81e6cc62a123","displayName":"QA 81e6cc62a123","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.016617398Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-21a3884f-d928-4f0f-91cc-db25f90318f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21a3884f-d928-4f0f-91cc-db25f90318f3
Content-Type: application/json

--- request body ---
{"handle":"qa-b61fa3f14b32","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-21a3884f-d928-4f0f-91cc-db25f90318f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ef780304-e80d-4dc2-82d8-0a2aebdd7839"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1bca32c0-96e2-4c9b-8a75-f1550510132a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bca32c0-96e2-4c9b-8a75-f1550510132a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-81e6cc62a123","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bca32c0-96e2-4c9b-8a75-f1550510132a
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
Location: /v1/conversations/cnv_431282de-4225-4e0d-87a5-b93ffdc5566b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_431282de-4225-4e0d-87a5-b93ffdc5566b","subject":"Error contract","status":"open","region":"eu","participants":["qa-b61fa3f14b32","qa-81e6cc62a123"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.101890691Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-965b4778-1314-4489-a1ff-8588bb84e9cd

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: fe6e4d76-71bb-4c7e-987a-a35fc1dd9280
X-Correlation-Id: qa-965b4778-1314-4489-a1ff-8588bb84e9cd
Content-Type: application/json

--- response: 503 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-965b4778-1314-4489-a1ff-8588bb84e9cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-965b4778-1314-4489-a1ff-8588bb84e9cd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bdcd54a1-1331-4158-8673-7d2ff4856476

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdcd54a1-1331-4158-8673-7d2ff4856476
Content-Type: application/json

--- request body ---
{"handle":"qa-81e6cc62a123","password":"****"}

--- response: 200 in 68 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdcd54a1-1331-4158-8673-7d2ff4856476
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9826f256-4c17-4d28-b9d2-a6a04834f488"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5797f4e4-a593-4821-a141-01819d5564bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5797f4e4-a593-4821-a141-01819d5564bb
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5797f4e4-a593-4821-a141-01819d5564bb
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-e429bb04-203b-4f2f-a26d-1c95f2c5eb17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e429bb04-203b-4f2f-a26d-1c95f2c5eb17
Content-Type: application/json

--- request body ---
{"handle":"qa-81e6cc62a123","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e429bb04-203b-4f2f-a26d-1c95f2c5eb17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e429bb04-203b-4f2f-a26d-1c95f2c5eb17"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e29e651c-1ff4-44d0-ae09-105084f62bc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e29e651c-1ff4-44d0-ae09-105084f62bc6
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e29e651c-1ff4-44d0-ae09-105084f62bc6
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-68f76a71-2625-4167-9af1-dde5518d1c6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68f76a71-2625-4167-9af1-dde5518d1c6f
Content-Type: application/json

--- request body ---
{"handle":"qa-b61fa3f14b32","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68f76a71-2625-4167-9af1-dde5518d1c6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-68f76a71-2625-4167-9af1-dde5518d1c6f"}
```
