# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-a2321164-38c5-4d90-9b6b-8db4bd116573` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-83379856-585f-4819-abc8-7d78e2ca860d` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-fa15a19d-dc1b-4117-8c66-ad1f8de3df51` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-acefa277-d739-4a88-8706-073d822c6991` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 43 | `qa-0bbfc337-0897-4743-b85f-7e7c04851ac6` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-0c2f0ffd-465c-4d20-a7a2-238e8a0d300a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-3d2694f7-6876-4ba1-88d8-b785f2b3c4a6` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-650184de-0383-493b-8a74-6e8e77671a5c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-5d017d42-aee4-410a-961b-69371918f80f` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-f38c4174-8020-4f51-9d18-aa72bbb6a1a4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a2321164-38c5-4d90-9b6b-8db4bd116573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2321164-38c5-4d90-9b6b-8db4bd116573
Content-Type: application/json

--- request body ---
{"handle":"qa-e1b41e8ab0f1","displayName":"QA e1b41e8ab0f1","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2321164-38c5-4d90-9b6b-8db4bd116573
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Location: /v1/accounts/qa-e1b41e8ab0f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2197d078-ba0f-481e-9eac-bb6d4f4a1c01","handle":"qa-e1b41e8ab0f1","displayName":"QA e1b41e8ab0f1","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.574520368Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-83379856-585f-4819-abc8-7d78e2ca860d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83379856-585f-4819-abc8-7d78e2ca860d
Content-Type: application/json

--- request body ---
{"handle":"qa-f2feb3135ce9","displayName":"QA f2feb3135ce9","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-83379856-585f-4819-abc8-7d78e2ca860d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Location: /v1/accounts/qa-f2feb3135ce9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cc8d2e54-f8bb-4e2b-96cd-eb4cc7a79db9","handle":"qa-f2feb3135ce9","displayName":"QA f2feb3135ce9","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.662880978Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa15a19d-dc1b-4117-8c66-ad1f8de3df51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa15a19d-dc1b-4117-8c66-ad1f8de3df51
Content-Type: application/json

--- request body ---
{"handle":"qa-e1b41e8ab0f1","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa15a19d-dc1b-4117-8c66-ad1f8de3df51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2197d078-ba0f-481e-9eac-bb6d4f4a1c01"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-acefa277-d739-4a88-8706-073d822c6991

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acefa277-d739-4a88-8706-073d822c6991
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f2feb3135ce9","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-acefa277-d739-4a88-8706-073d822c6991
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
Location: /v1/conversations/cnv_21b5e132-049e-4b6f-8be9-44067996407b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_21b5e132-049e-4b6f-8be9-44067996407b","subject":"Error contract","status":"open","region":"eu","participants":["qa-e1b41e8ab0f1","qa-f2feb3135ce9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.780412981Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-e1b41e8ab0f1
correlation: qa-0bbfc337-0897-4743-b85f-7e7c04851ac6

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 96df44fa-2ae6-4eef-9a9a-dc9ea88f5346
X-Correlation-Id: qa-0bbfc337-0897-4743-b85f-7e7c04851ac6
Content-Type: application/json

--- response: 503 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bbfc337-0897-4743-b85f-7e7c04851ac6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-e1b41e8ab0f1","correlationId":"qa-0bbfc337-0897-4743-b85f-7e7c04851ac6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0c2f0ffd-465c-4d20-a7a2-238e8a0d300a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c2f0ffd-465c-4d20-a7a2-238e8a0d300a
Content-Type: application/json

--- request body ---
{"handle":"qa-f2feb3135ce9","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c2f0ffd-465c-4d20-a7a2-238e8a0d300a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc8d2e54-f8bb-4e2b-96cd-eb4cc7a79db9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d2694f7-6876-4ba1-88d8-b785f2b3c4a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d2694f7-6876-4ba1-88d8-b785f2b3c4a6
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d2694f7-6876-4ba1-88d8-b785f2b3c4a6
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
correlation: qa-650184de-0383-493b-8a74-6e8e77671a5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-650184de-0383-493b-8a74-6e8e77671a5c
Content-Type: application/json

--- request body ---
{"handle":"qa-f2feb3135ce9","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-650184de-0383-493b-8a74-6e8e77671a5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-650184de-0383-493b-8a74-6e8e77671a5c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5d017d42-aee4-410a-961b-69371918f80f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d017d42-aee4-410a-961b-69371918f80f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5d017d42-aee4-410a-961b-69371918f80f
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
correlation: qa-f38c4174-8020-4f51-9d18-aa72bbb6a1a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f38c4174-8020-4f51-9d18-aa72bbb6a1a4
Content-Type: application/json

--- request body ---
{"handle":"qa-e1b41e8ab0f1","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f38c4174-8020-4f51-9d18-aa72bbb6a1a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f38c4174-8020-4f51-9d18-aa72bbb6a1a4"}
```
