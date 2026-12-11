# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-5d81292e-e013-4931-a603-24a95a2cf530` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-9f24388a-6c95-45fa-ada6-33374d819642` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-59eff17a-e4df-46c3-80a9-b4799c4553a4` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-c9ed1429-0b58-4077-9426-0ae78c9da069` |
| 5 | `GET /v1/credits/ledger` | 503 | 33 | `qa-9c0550fd-2e59-4be3-85c4-2a2aa4da29ed` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-31a1ae43-8d94-4cc9-abe1-83de3f8e7d40` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ae77e124-fc9c-4f4f-a228-7fbea2bd02d9` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-cd9b6fe8-27a9-41f0-a024-fd01bd9709d0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-b8c7a037-3a8b-49ba-8e09-c24ee4e5a0e8` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-ef7085fd-b887-46df-a069-70287022952b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5d81292e-e013-4931-a603-24a95a2cf530

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d81292e-e013-4931-a603-24a95a2cf530
Content-Type: application/json

--- request body ---
{"handle":"qa-b56e9c18b5a9","displayName":"QA b56e9c18b5a9","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d81292e-e013-4931-a603-24a95a2cf530
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 6
Location: /v1/accounts/qa-b56e9c18b5a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_70f671f6-8539-4122-aea7-70658d5ae5b5","handle":"qa-b56e9c18b5a9","displayName":"QA b56e9c18b5a9","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.601295045Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9f24388a-6c95-45fa-ada6-33374d819642

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f24388a-6c95-45fa-ada6-33374d819642
Content-Type: application/json

--- request body ---
{"handle":"qa-d0890f402cf8","displayName":"QA d0890f402cf8","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f24388a-6c95-45fa-ada6-33374d819642
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 6
Location: /v1/accounts/qa-d0890f402cf8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d1703116-44bc-412e-b42a-51fe106244a0","handle":"qa-d0890f402cf8","displayName":"QA d0890f402cf8","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.655506047Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-59eff17a-e4df-46c3-80a9-b4799c4553a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59eff17a-e4df-46c3-80a9-b4799c4553a4
Content-Type: application/json

--- request body ---
{"handle":"qa-b56e9c18b5a9","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-59eff17a-e4df-46c3-80a9-b4799c4553a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70f671f6-8539-4122-aea7-70658d5ae5b5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c9ed1429-0b58-4077-9426-0ae78c9da069

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9ed1429-0b58-4077-9426-0ae78c9da069
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d0890f402cf8","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9ed1429-0b58-4077-9426-0ae78c9da069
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
Location: /v1/conversations/cnv_4416f022-b299-422d-93be-49d67c52297c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4416f022-b299-422d-93be-49d67c52297c","subject":"Error contract","status":"open","region":"eu","participants":["qa-b56e9c18b5a9","qa-d0890f402cf8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.757546237Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-9c0550fd-2e59-4be3-85c4-2a2aa4da29ed

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b78234f3-d92c-458f-9b59-8e5d2b2a4cf7
X-Correlation-Id: qa-9c0550fd-2e59-4be3-85c4-2a2aa4da29ed
Content-Type: application/json

--- response: 503 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c0550fd-2e59-4be3-85c4-2a2aa4da29ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-9c0550fd-2e59-4be3-85c4-2a2aa4da29ed"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-31a1ae43-8d94-4cc9-abe1-83de3f8e7d40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31a1ae43-8d94-4cc9-abe1-83de3f8e7d40
Content-Type: application/json

--- request body ---
{"handle":"qa-d0890f402cf8","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-31a1ae43-8d94-4cc9-abe1-83de3f8e7d40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1703116-44bc-412e-b42a-51fe106244a0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ae77e124-fc9c-4f4f-a228-7fbea2bd02d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae77e124-fc9c-4f4f-a228-7fbea2bd02d9
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ae77e124-fc9c-4f4f-a228-7fbea2bd02d9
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
correlation: qa-cd9b6fe8-27a9-41f0-a024-fd01bd9709d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd9b6fe8-27a9-41f0-a024-fd01bd9709d0
Content-Type: application/json

--- request body ---
{"handle":"qa-d0890f402cf8","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd9b6fe8-27a9-41f0-a024-fd01bd9709d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cd9b6fe8-27a9-41f0-a024-fd01bd9709d0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8c7a037-3a8b-49ba-8e09-c24ee4e5a0e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8c7a037-3a8b-49ba-8e09-c24ee4e5a0e8
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8c7a037-3a8b-49ba-8e09-c24ee4e5a0e8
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
correlation: qa-ef7085fd-b887-46df-a069-70287022952b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef7085fd-b887-46df-a069-70287022952b
Content-Type: application/json

--- request body ---
{"handle":"qa-b56e9c18b5a9","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef7085fd-b887-46df-a069-70287022952b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef7085fd-b887-46df-a069-70287022952b"}
```
