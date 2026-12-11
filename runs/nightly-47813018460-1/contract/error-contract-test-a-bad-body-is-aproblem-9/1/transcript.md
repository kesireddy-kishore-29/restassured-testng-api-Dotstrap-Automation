# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-be71fd21-d57a-4af6-b6fa-2da1f5e782d8` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-9b2f0df1-f6cd-400b-9f64-c6b30404e557` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-9d576003-f4d5-4e06-8f83-28318e639ff6` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-65f49d21-a678-483a-b38a-54a7be67e6ea` |
| 5 | `POST /v1/conversations` | 400 | 28 | `qa-da48e722-266a-4549-b6fd-35d430fa4757` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-85fb77d2-cb36-4664-a2f5-2c736cf2560f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-fc04c6bc-97b6-4321-a010-797ae7a76111` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-f8fe539e-4e1e-463d-b86e-d7c3ec848448` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-554cab09-b8a9-4ac9-8b4d-2c410424c6cb` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-dc397b81-f4c9-438e-a968-23fee91e6a5c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-be71fd21-d57a-4af6-b6fa-2da1f5e782d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be71fd21-d57a-4af6-b6fa-2da1f5e782d8
Content-Type: application/json

--- request body ---
{"handle":"qa-2ec151cb94e6","displayName":"QA 2ec151cb94e6","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-be71fd21-d57a-4af6-b6fa-2da1f5e782d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Location: /v1/accounts/qa-2ec151cb94e6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bbfe9170-37f2-47ff-b889-b103c4cfe642","handle":"qa-2ec151cb94e6","displayName":"QA 2ec151cb94e6","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.627505442Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9b2f0df1-f6cd-400b-9f64-c6b30404e557

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b2f0df1-f6cd-400b-9f64-c6b30404e557
Content-Type: application/json

--- request body ---
{"handle":"qa-07483833559d","displayName":"QA 07483833559d","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b2f0df1-f6cd-400b-9f64-c6b30404e557
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Location: /v1/accounts/qa-07483833559d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46c50895-4f69-462b-9740-64ca2672af3e","handle":"qa-07483833559d","displayName":"QA 07483833559d","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.682795635Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9d576003-f4d5-4e06-8f83-28318e639ff6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d576003-f4d5-4e06-8f83-28318e639ff6
Content-Type: application/json

--- request body ---
{"handle":"qa-2ec151cb94e6","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d576003-f4d5-4e06-8f83-28318e639ff6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bbfe9170-37f2-47ff-b889-b103c4cfe642"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-65f49d21-a678-483a-b38a-54a7be67e6ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65f49d21-a678-483a-b38a-54a7be67e6ea
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-07483833559d","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-65f49d21-a678-483a-b38a-54a7be67e6ea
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
Location: /v1/conversations/cnv_7c83af18-38ae-462f-8831-986f8c850f38
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7c83af18-38ae-462f-8831-986f8c850f38","subject":"Error contract","status":"open","region":"eu","participants":["qa-2ec151cb94e6","qa-07483833559d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.823697469Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-da48e722-266a-4549-b6fd-35d430fa4757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da48e722-266a-4549-b6fd-35d430fa4757
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da48e722-266a-4549-b6fd-35d430fa4757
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-da48e722-266a-4549-b6fd-35d430fa4757"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-85fb77d2-cb36-4664-a2f5-2c736cf2560f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85fb77d2-cb36-4664-a2f5-2c736cf2560f
Content-Type: application/json

--- request body ---
{"handle":"qa-07483833559d","password":"****"}

--- response: 200 in 42 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-85fb77d2-cb36-4664-a2f5-2c736cf2560f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46c50895-4f69-462b-9740-64ca2672af3e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fc04c6bc-97b6-4321-a010-797ae7a76111

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc04c6bc-97b6-4321-a010-797ae7a76111
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fc04c6bc-97b6-4321-a010-797ae7a76111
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
correlation: qa-f8fe539e-4e1e-463d-b86e-d7c3ec848448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8fe539e-4e1e-463d-b86e-d7c3ec848448
Content-Type: application/json

--- request body ---
{"handle":"qa-07483833559d","password":"****"}

--- response: 401 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8fe539e-4e1e-463d-b86e-d7c3ec848448
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8fe539e-4e1e-463d-b86e-d7c3ec848448"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-554cab09-b8a9-4ac9-8b4d-2c410424c6cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-554cab09-b8a9-4ac9-8b4d-2c410424c6cb
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-554cab09-b8a9-4ac9-8b4d-2c410424c6cb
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-dc397b81-f4c9-438e-a968-23fee91e6a5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc397b81-f4c9-438e-a968-23fee91e6a5c
Content-Type: application/json

--- request body ---
{"handle":"qa-2ec151cb94e6","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc397b81-f4c9-438e-a968-23fee91e6a5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc397b81-f4c9-438e-a968-23fee91e6a5c"}
```
