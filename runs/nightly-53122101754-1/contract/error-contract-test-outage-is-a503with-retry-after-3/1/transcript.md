# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 60 | `qa-1063266b-20b2-45b4-8388-af8aab21cb8a` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-0df53eb2-076a-4747-9b60-cdfd22899e2c` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-fabd4fc3-35a5-4829-aebd-bbeb0dffa75c` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-d695f49f-31f7-4a89-961d-b2e363c3afba` |
| 5 | `PATCH /v1/accounts/me` | 503 | 45 | `qa-7a8b7971-8fbe-42c2-8758-419e34adf291` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-1c441239-3fe4-4a2d-9798-2905585832b8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 86 | `qa-f47008df-5254-48c3-8b2b-0570cd3fb124` |
| 8 | `POST /v1/auth/token` | 401 | 45 | `qa-41bc3ffe-3ff2-440b-85f9-a533d382c37c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-e0f1b44d-a76c-4e9a-885c-3de54f8174b6` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-515c177e-29b0-4e33-9247-e9ce07308205` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1063266b-20b2-45b4-8388-af8aab21cb8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1063266b-20b2-45b4-8388-af8aab21cb8a
Content-Type: application/json

--- request body ---
{"handle":"qa-517e2f7b9f57","displayName":"QA 517e2f7b9f57","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1063266b-20b2-45b4-8388-af8aab21cb8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Location: /v1/accounts/qa-517e2f7b9f57
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ddab8413-99ee-4946-b5dd-75a0ec2c9241","handle":"qa-517e2f7b9f57","displayName":"QA 517e2f7b9f57","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.356743840Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0df53eb2-076a-4747-9b60-cdfd22899e2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df53eb2-076a-4747-9b60-cdfd22899e2c
Content-Type: application/json

--- request body ---
{"handle":"qa-0a9356b42a93","displayName":"QA 0a9356b42a93","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0df53eb2-076a-4747-9b60-cdfd22899e2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Location: /v1/accounts/qa-0a9356b42a93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7ba51b0c-49c7-4d2f-b3fd-256eb2fcb3f4","handle":"qa-0a9356b42a93","displayName":"QA 0a9356b42a93","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.421507220Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fabd4fc3-35a5-4829-aebd-bbeb0dffa75c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fabd4fc3-35a5-4829-aebd-bbeb0dffa75c
Content-Type: application/json

--- request body ---
{"handle":"qa-517e2f7b9f57","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-fabd4fc3-35a5-4829-aebd-bbeb0dffa75c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ddab8413-99ee-4946-b5dd-75a0ec2c9241"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d695f49f-31f7-4a89-961d-b2e363c3afba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d695f49f-31f7-4a89-961d-b2e363c3afba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0a9356b42a93","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d695f49f-31f7-4a89-961d-b2e363c3afba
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
Location: /v1/conversations/cnv_97d7a6e8-a090-4a18-9bf7-2c6dcf805a2a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_97d7a6e8-a090-4a18-9bf7-2c6dcf805a2a","subject":"Error contract","status":"open","region":"eu","participants":["qa-517e2f7b9f57","qa-0a9356b42a93"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.538630586Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-7a8b7971-8fbe-42c2-8758-419e34adf291

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: eb0729a7-4776-4db0-a8ea-a6be61018843
X-Correlation-Id: qa-7a8b7971-8fbe-42c2-8758-419e34adf291
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 45 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a8b7971-8fbe-42c2-8758-419e34adf291
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-7a8b7971-8fbe-42c2-8758-419e34adf291"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1c441239-3fe4-4a2d-9798-2905585832b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c441239-3fe4-4a2d-9798-2905585832b8
Content-Type: application/json

--- request body ---
{"handle":"qa-0a9356b42a93","password":"****"}

--- response: 200 in 65 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c441239-3fe4-4a2d-9798-2905585832b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ba51b0c-49c7-4d2f-b3fd-256eb2fcb3f4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f47008df-5254-48c3-8b2b-0570cd3fb124

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f47008df-5254-48c3-8b2b-0570cd3fb124
Content-Type: application/json

--- response: 204 in 86 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f47008df-5254-48c3-8b2b-0570cd3fb124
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
correlation: qa-41bc3ffe-3ff2-440b-85f9-a533d382c37c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41bc3ffe-3ff2-440b-85f9-a533d382c37c
Content-Type: application/json

--- request body ---
{"handle":"qa-0a9356b42a93","password":"****"}

--- response: 401 in 45 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41bc3ffe-3ff2-440b-85f9-a533d382c37c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-41bc3ffe-3ff2-440b-85f9-a533d382c37c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e0f1b44d-a76c-4e9a-885c-3de54f8174b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0f1b44d-a76c-4e9a-885c-3de54f8174b6
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e0f1b44d-a76c-4e9a-885c-3de54f8174b6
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-515c177e-29b0-4e33-9247-e9ce07308205

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-515c177e-29b0-4e33-9247-e9ce07308205
Content-Type: application/json

--- request body ---
{"handle":"qa-517e2f7b9f57","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-515c177e-29b0-4e33-9247-e9ce07308205
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-515c177e-29b0-4e33-9247-e9ce07308205"}
```
