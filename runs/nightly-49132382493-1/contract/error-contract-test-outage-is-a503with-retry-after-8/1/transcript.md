# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-13a69106-b068-47f0-9d5d-4132e5e97ff8` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-40b8393a-f0ee-454f-8b3b-43aef66592a0` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-abc7b4d9-59df-41b4-ab68-0efe9fc2cf21` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-15f81ecc-3536-47be-84e6-3913f491ed75` |
| 5 | `GET /v1/conversations/{id}` | 503 | 40 | `qa-07d8eeb2-f992-4141-86eb-7063453c44a9` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-5d26785f-f0f2-4b25-9ea9-46c083825910` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-362a60f8-4d83-4924-83ff-8445f0abaca0` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-65b3effa-874e-4911-a92d-7d8ff8882587` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8f04106b-ab94-4e80-8f82-71ae2214b261` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-23ef7868-8c24-4254-874b-a1de95402034` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-13a69106-b068-47f0-9d5d-4132e5e97ff8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13a69106-b068-47f0-9d5d-4132e5e97ff8
Content-Type: application/json

--- request body ---
{"handle":"qa-bc935ae4c40c","displayName":"QA bc935ae4c40c","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-13a69106-b068-47f0-9d5d-4132e5e97ff8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Location: /v1/accounts/qa-bc935ae4c40c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bd175457-d4be-4086-a75d-a9311ac15edc","handle":"qa-bc935ae4c40c","displayName":"QA bc935ae4c40c","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.789297328Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-40b8393a-f0ee-454f-8b3b-43aef66592a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40b8393a-f0ee-454f-8b3b-43aef66592a0
Content-Type: application/json

--- request body ---
{"handle":"qa-35bd98398c04","displayName":"QA 35bd98398c04","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-40b8393a-f0ee-454f-8b3b-43aef66592a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Location: /v1/accounts/qa-35bd98398c04
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e57a105e-14b7-4aca-bd3b-5b751b385101","handle":"qa-35bd98398c04","displayName":"QA 35bd98398c04","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.841481297Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-abc7b4d9-59df-41b4-ab68-0efe9fc2cf21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abc7b4d9-59df-41b4-ab68-0efe9fc2cf21
Content-Type: application/json

--- request body ---
{"handle":"qa-bc935ae4c40c","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-abc7b4d9-59df-41b4-ab68-0efe9fc2cf21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bd175457-d4be-4086-a75d-a9311ac15edc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-15f81ecc-3536-47be-84e6-3913f491ed75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15f81ecc-3536-47be-84e6-3913f491ed75
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-35bd98398c04","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-15f81ecc-3536-47be-84e6-3913f491ed75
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
Location: /v1/conversations/cnv_66549fe0-27c9-4a73-99f1-b57a8a83d195
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_66549fe0-27c9-4a73-99f1-b57a8a83d195","subject":"Error contract","status":"open","region":"eu","participants":["qa-bc935ae4c40c","qa-35bd98398c04"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.928795533Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_66549fe0-27c9-4a73-99f1-b57a8a83d195
correlation: qa-07d8eeb2-f992-4141-86eb-7063453c44a9

--- request headers ---
Accept: application/json
X-Fault-Key: f15c9e96-37d8-4631-b52e-616431ad1336
X-Fault: unavailable-once
X-Correlation-Id: qa-07d8eeb2-f992-4141-86eb-7063453c44a9
Content-Type: application/json

--- response: 503 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07d8eeb2-f992-4141-86eb-7063453c44a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_66549fe0-27c9-4a73-99f1-b57a8a83d195","correlationId":"qa-07d8eeb2-f992-4141-86eb-7063453c44a9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5d26785f-f0f2-4b25-9ea9-46c083825910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d26785f-f0f2-4b25-9ea9-46c083825910
Content-Type: application/json

--- request body ---
{"handle":"qa-35bd98398c04","password":"****"}

--- response: 200 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d26785f-f0f2-4b25-9ea9-46c083825910
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e57a105e-14b7-4aca-bd3b-5b751b385101"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-362a60f8-4d83-4924-83ff-8445f0abaca0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-362a60f8-4d83-4924-83ff-8445f0abaca0
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-362a60f8-4d83-4924-83ff-8445f0abaca0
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
correlation: qa-65b3effa-874e-4911-a92d-7d8ff8882587

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65b3effa-874e-4911-a92d-7d8ff8882587
Content-Type: application/json

--- request body ---
{"handle":"qa-35bd98398c04","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65b3effa-874e-4911-a92d-7d8ff8882587
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-65b3effa-874e-4911-a92d-7d8ff8882587"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8f04106b-ab94-4e80-8f82-71ae2214b261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f04106b-ab94-4e80-8f82-71ae2214b261
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8f04106b-ab94-4e80-8f82-71ae2214b261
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
correlation: qa-23ef7868-8c24-4254-874b-a1de95402034

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23ef7868-8c24-4254-874b-a1de95402034
Content-Type: application/json

--- request body ---
{"handle":"qa-bc935ae4c40c","password":"****"}

--- response: 401 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23ef7868-8c24-4254-874b-a1de95402034
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23ef7868-8c24-4254-874b-a1de95402034"}
```
