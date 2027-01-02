# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 501 | `qa-1d04264b-6ba6-4ccc-aafb-d597344ba2af` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-9913e46c-8bf0-4fea-9d86-a1228acfa878` |
| 3 | `POST /v1/auth/token` | 200 | 74 | `qa-98e25181-70a7-4a9f-9fbe-c014d2c193cd` |
| 4 | `POST /v1/conversations` | 201 | 72 | `qa-6e832e8a-5d2b-4f32-bd09-d9a619f4c004` |
| 5 | `POST /v1/accounts` | 503 | 10 | `qa-4249d3d3-c28b-49f7-be49-a40cb8bf008b` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-07a91c8a-23bf-438f-85cb-854e40a3d30e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-317159b9-b078-4170-97ba-d2787e6eacf8` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-8d8807bb-74cc-47b7-aa4d-14e63620558a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-4aa9e8a4-9c7a-44f9-b491-7cf3be264ca7` |
| 10 | `POST /v1/auth/token` | 401 | 43 | `qa-1ae78613-77ad-4a64-812d-d55bf1e32025` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d04264b-6ba6-4ccc-aafb-d597344ba2af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d04264b-6ba6-4ccc-aafb-d597344ba2af
Content-Type: application/json

--- request body ---
{"handle":"qa-6cfa2e6e1bb4","displayName":"QA 6cfa2e6e1bb4","password":"****","region":"eu"}

--- response: 201 in 501 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d04264b-6ba6-4ccc-aafb-d597344ba2af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-6cfa2e6e1bb4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6b099c20-fa51-4ddf-b61b-4be12aca9573","handle":"qa-6cfa2e6e1bb4","displayName":"QA 6cfa2e6e1bb4","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.704800343Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9913e46c-8bf0-4fea-9d86-a1228acfa878

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9913e46c-8bf0-4fea-9d86-a1228acfa878
Content-Type: application/json

--- request body ---
{"handle":"qa-fb07abcf8c8a","displayName":"QA fb07abcf8c8a","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-9913e46c-8bf0-4fea-9d86-a1228acfa878
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-fb07abcf8c8a
X-Served-Region: eu
Content-Length: 178

{"id":"acc_3c3a9a39-d29d-4c65-9388-d06e4e006a44","handle":"qa-fb07abcf8c8a","displayName":"QA fb07abcf8c8a","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.208959Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-98e25181-70a7-4a9f-9fbe-c014d2c193cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98e25181-70a7-4a9f-9fbe-c014d2c193cd
Content-Type: application/json

--- request body ---
{"handle":"qa-6cfa2e6e1bb4","password":"****"}

--- response: 200 in 74 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-98e25181-70a7-4a9f-9fbe-c014d2c193cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6b099c20-fa51-4ddf-b61b-4be12aca9573"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6e832e8a-5d2b-4f32-bd09-d9a619f4c004

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e832e8a-5d2b-4f32-bd09-d9a619f4c004
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fb07abcf8c8a","subject":"Error contract","message":"Hi"}

--- response: 201 in 72 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e832e8a-5d2b-4f32-bd09-d9a619f4c004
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
Location: /v1/conversations/cnv_9df43feb-012d-46e7-a692-2a2a50293746
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9df43feb-012d-46e7-a692-2a2a50293746","subject":"Error contract","status":"open","region":"eu","participants":["qa-6cfa2e6e1bb4","qa-fb07abcf8c8a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.471412470Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-4249d3d3-c28b-49f7-be49-a40cb8bf008b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 861a7dd5-3077-4333-b4f0-869eaa0fa75f
X-Correlation-Id: qa-4249d3d3-c28b-49f7-be49-a40cb8bf008b
Content-Type: application/json

--- request body ---
{"handle":"qa-e09fd99a2906","displayName":"QA e09fd99a2906","password":"****","region":"eu"}

--- response: 503 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4249d3d3-c28b-49f7-be49-a40cb8bf008b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-4249d3d3-c28b-49f7-be49-a40cb8bf008b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-07a91c8a-23bf-438f-85cb-854e40a3d30e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07a91c8a-23bf-438f-85cb-854e40a3d30e
Content-Type: application/json

--- request body ---
{"handle":"qa-fb07abcf8c8a","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-07a91c8a-23bf-438f-85cb-854e40a3d30e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c3a9a39-d29d-4c65-9388-d06e4e006a44"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-317159b9-b078-4170-97ba-d2787e6eacf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-317159b9-b078-4170-97ba-d2787e6eacf8
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-317159b9-b078-4170-97ba-d2787e6eacf8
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
correlation: qa-8d8807bb-74cc-47b7-aa4d-14e63620558a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d8807bb-74cc-47b7-aa4d-14e63620558a
Content-Type: application/json

--- request body ---
{"handle":"qa-fb07abcf8c8a","password":"****"}

--- response: 401 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d8807bb-74cc-47b7-aa4d-14e63620558a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d8807bb-74cc-47b7-aa4d-14e63620558a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4aa9e8a4-9c7a-44f9-b491-7cf3be264ca7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aa9e8a4-9c7a-44f9-b491-7cf3be264ca7
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4aa9e8a4-9c7a-44f9-b491-7cf3be264ca7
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
correlation: qa-1ae78613-77ad-4a64-812d-d55bf1e32025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ae78613-77ad-4a64-812d-d55bf1e32025
Content-Type: application/json

--- request body ---
{"handle":"qa-6cfa2e6e1bb4","password":"****"}

--- response: 401 in 43 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ae78613-77ad-4a64-812d-d55bf1e32025
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1ae78613-77ad-4a64-812d-d55bf1e32025"}
```
