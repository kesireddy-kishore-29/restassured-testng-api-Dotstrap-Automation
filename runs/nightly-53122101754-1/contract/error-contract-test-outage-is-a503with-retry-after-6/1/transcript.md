# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-972e7a51-6ab4-4fda-8d7e-5a3ed08bcc1a` |
| 2 | `POST /v1/accounts` | 201 | 64 | `qa-5a6e3277-d814-493e-a804-252ecedd2b6f` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-c3b98bbb-d12b-4e0c-bb2d-6db2f6f76d61` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-27d88b5b-12f4-4a8e-807c-9ca304679834` |
| 5 | `POST /v1/conversations` | 503 | 65 | `qa-426247f1-72b1-4257-a49c-5f14c11908d8` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-5d9e0706-e8a8-49cf-a14a-a15bc76a98a0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-1eb922eb-79ea-49a5-93f9-2572d766b81e` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-fb194d5a-d71f-472d-80af-e482024ecadd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-b74d7c11-b45f-4582-bbe0-e30d93380771` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-fa9ef030-f032-4c9c-a801-db73250b65aa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-972e7a51-6ab4-4fda-8d7e-5a3ed08bcc1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-972e7a51-6ab4-4fda-8d7e-5a3ed08bcc1a
Content-Type: application/json

--- request body ---
{"handle":"qa-d1e8378113b5","displayName":"QA d1e8378113b5","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-972e7a51-6ab4-4fda-8d7e-5a3ed08bcc1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Location: /v1/accounts/qa-d1e8378113b5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_278cf1f1-4368-492c-9660-26e87c808af0","handle":"qa-d1e8378113b5","displayName":"QA d1e8378113b5","region":"eu","role":"user","createdAt":"2027-01-01T09:55:10.962701253Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5a6e3277-d814-493e-a804-252ecedd2b6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a6e3277-d814-493e-a804-252ecedd2b6f
Content-Type: application/json

--- request body ---
{"handle":"qa-0778f39f123a","displayName":"QA 0778f39f123a","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a6e3277-d814-493e-a804-252ecedd2b6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Location: /v1/accounts/qa-0778f39f123a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54834127-ff25-4f6a-8642-03e61984fcea","handle":"qa-0778f39f123a","displayName":"QA 0778f39f123a","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.035227907Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c3b98bbb-d12b-4e0c-bb2d-6db2f6f76d61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3b98bbb-d12b-4e0c-bb2d-6db2f6f76d61
Content-Type: application/json

--- request body ---
{"handle":"qa-d1e8378113b5","password":"****"}

--- response: 200 in 48 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3b98bbb-d12b-4e0c-bb2d-6db2f6f76d61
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_278cf1f1-4368-492c-9660-26e87c808af0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-27d88b5b-12f4-4a8e-807c-9ca304679834

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27d88b5b-12f4-4a8e-807c-9ca304679834
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0778f39f123a","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-27d88b5b-12f4-4a8e-807c-9ca304679834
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
Location: /v1/conversations/cnv_0f11309f-28c1-465d-867f-7675a9550ff5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0f11309f-28c1-465d-867f-7675a9550ff5","subject":"Error contract","status":"open","region":"eu","participants":["qa-d1e8378113b5","qa-0778f39f123a"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.148312691Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-426247f1-72b1-4257-a49c-5f14c11908d8

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 65b972a9-3ff7-46c6-bb73-eb0454c03477
X-Correlation-Id: qa-426247f1-72b1-4257-a49c-5f14c11908d8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d1e8378113b5","subject":"Probe","message":"Hi"}

--- response: 503 in 65 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-426247f1-72b1-4257-a49c-5f14c11908d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-426247f1-72b1-4257-a49c-5f14c11908d8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5d9e0706-e8a8-49cf-a14a-a15bc76a98a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d9e0706-e8a8-49cf-a14a-a15bc76a98a0
Content-Type: application/json

--- request body ---
{"handle":"qa-0778f39f123a","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d9e0706-e8a8-49cf-a14a-a15bc76a98a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54834127-ff25-4f6a-8642-03e61984fcea"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1eb922eb-79ea-49a5-93f9-2572d766b81e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1eb922eb-79ea-49a5-93f9-2572d766b81e
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1eb922eb-79ea-49a5-93f9-2572d766b81e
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
correlation: qa-fb194d5a-d71f-472d-80af-e482024ecadd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb194d5a-d71f-472d-80af-e482024ecadd
Content-Type: application/json

--- request body ---
{"handle":"qa-0778f39f123a","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb194d5a-d71f-472d-80af-e482024ecadd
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb194d5a-d71f-472d-80af-e482024ecadd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b74d7c11-b45f-4582-bbe0-e30d93380771

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b74d7c11-b45f-4582-bbe0-e30d93380771
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b74d7c11-b45f-4582-bbe0-e30d93380771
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
correlation: qa-fa9ef030-f032-4c9c-a801-db73250b65aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa9ef030-f032-4c9c-a801-db73250b65aa
Content-Type: application/json

--- request body ---
{"handle":"qa-d1e8378113b5","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa9ef030-f032-4c9c-a801-db73250b65aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa9ef030-f032-4c9c-a801-db73250b65aa"}
```
