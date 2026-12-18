# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-c61e62ff-e0f9-4e77-8b04-1885d6a75a09` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-43ef4f8c-a1a7-464d-8c44-5f5254193f79` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-10dd5381-9a10-4fab-a2e0-051181007493` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-1569bcbf-c439-420c-b4d3-929a681ca181` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 30 | `qa-223b8894-4748-41df-8548-386d5a5ec16b` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-0819a558-1b55-4c77-8f29-fa4a7fccbe9a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-275a461d-61e3-4a04-98c8-f0e6070d2743` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-b698d3b7-408c-479c-95eb-fa7dc604a1f8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-09ba49de-3e84-4e9e-92c5-f2c7c171dd55` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-da68d5cb-8660-4f91-98d6-30824ec183a0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c61e62ff-e0f9-4e77-8b04-1885d6a75a09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c61e62ff-e0f9-4e77-8b04-1885d6a75a09
Content-Type: application/json

--- request body ---
{"handle":"qa-16eca87e2065","displayName":"QA 16eca87e2065","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c61e62ff-e0f9-4e77-8b04-1885d6a75a09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Location: /v1/accounts/qa-16eca87e2065
X-Served-Region: eu
Content-Length: 181

{"id":"acc_288c5aaa-abae-4207-8785-82103214900b","handle":"qa-16eca87e2065","displayName":"QA 16eca87e2065","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.548557402Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-43ef4f8c-a1a7-464d-8c44-5f5254193f79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43ef4f8c-a1a7-464d-8c44-5f5254193f79
Content-Type: application/json

--- request body ---
{"handle":"qa-b03c730cd030","displayName":"QA b03c730cd030","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-43ef4f8c-a1a7-464d-8c44-5f5254193f79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Location: /v1/accounts/qa-b03c730cd030
X-Served-Region: eu
Content-Length: 181

{"id":"acc_34d78c4d-d8de-41f9-b337-2910928111dd","handle":"qa-b03c730cd030","displayName":"QA b03c730cd030","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.579974425Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-10dd5381-9a10-4fab-a2e0-051181007493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10dd5381-9a10-4fab-a2e0-051181007493
Content-Type: application/json

--- request body ---
{"handle":"qa-16eca87e2065","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-10dd5381-9a10-4fab-a2e0-051181007493
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_288c5aaa-abae-4207-8785-82103214900b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1569bcbf-c439-420c-b4d3-929a681ca181

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1569bcbf-c439-420c-b4d3-929a681ca181
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b03c730cd030","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1569bcbf-c439-420c-b4d3-929a681ca181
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
Location: /v1/conversations/cnv_21ab6e67-5f94-4089-a475-d7d679d35b88
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_21ab6e67-5f94-4089-a475-d7d679d35b88","subject":"Error contract","status":"open","region":"eu","participants":["qa-16eca87e2065","qa-b03c730cd030"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.642262295Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_21ab6e67-5f94-4089-a475-d7d679d35b88/close
correlation: qa-223b8894-4748-41df-8548-386d5a5ec16b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b59db89a-c0bc-44ed-a252-deb445efb177
X-Correlation-Id: qa-223b8894-4748-41df-8548-386d5a5ec16b
Content-Type: application/json

--- response: 503 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-223b8894-4748-41df-8548-386d5a5ec16b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_21ab6e67-5f94-4089-a475-d7d679d35b88/close","correlationId":"qa-223b8894-4748-41df-8548-386d5a5ec16b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0819a558-1b55-4c77-8f29-fa4a7fccbe9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0819a558-1b55-4c77-8f29-fa4a7fccbe9a
Content-Type: application/json

--- request body ---
{"handle":"qa-b03c730cd030","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0819a558-1b55-4c77-8f29-fa4a7fccbe9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_34d78c4d-d8de-41f9-b337-2910928111dd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-275a461d-61e3-4a04-98c8-f0e6070d2743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-275a461d-61e3-4a04-98c8-f0e6070d2743
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-275a461d-61e3-4a04-98c8-f0e6070d2743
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
correlation: qa-b698d3b7-408c-479c-95eb-fa7dc604a1f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b698d3b7-408c-479c-95eb-fa7dc604a1f8
Content-Type: application/json

--- request body ---
{"handle":"qa-b03c730cd030","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b698d3b7-408c-479c-95eb-fa7dc604a1f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b698d3b7-408c-479c-95eb-fa7dc604a1f8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09ba49de-3e84-4e9e-92c5-f2c7c171dd55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09ba49de-3e84-4e9e-92c5-f2c7c171dd55
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09ba49de-3e84-4e9e-92c5-f2c7c171dd55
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
correlation: qa-da68d5cb-8660-4f91-98d6-30824ec183a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da68d5cb-8660-4f91-98d6-30824ec183a0
Content-Type: application/json

--- request body ---
{"handle":"qa-16eca87e2065","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da68d5cb-8660-4f91-98d6-30824ec183a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-da68d5cb-8660-4f91-98d6-30824ec183a0"}
```
