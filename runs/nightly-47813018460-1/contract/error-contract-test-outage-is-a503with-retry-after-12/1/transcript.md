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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-cd928247-5b3b-4464-9bd1-227df154da95` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-1afa8065-09e1-4f39-8d36-eaeac5df526a` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-134e0d98-8363-499b-9946-1a7d69025078` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-3e9f2415-51a6-40a5-95b1-dbf7a20486e1` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 15 | `qa-bf1317da-c656-410b-81e8-f259cd7dd308` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-917a2e58-30c6-4cc1-b78f-2a4fc7bcf369` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-1da26767-059b-45f8-9e61-2aec4fa02875` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-12ca841a-8c5c-4ccc-a4e5-c20e0756903d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-0ad43e25-d2fb-4708-9579-caff19c741b8` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-227c575d-ae7e-4136-a900-da42b3d298c3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd928247-5b3b-4464-9bd1-227df154da95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd928247-5b3b-4464-9bd1-227df154da95
Content-Type: application/json

--- request body ---
{"handle":"qa-c1e332e1660e","displayName":"QA c1e332e1660e","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd928247-5b3b-4464-9bd1-227df154da95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 6
Location: /v1/accounts/qa-c1e332e1660e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8cd63864-6a3e-4b48-b7ee-394b2f4530ee","handle":"qa-c1e332e1660e","displayName":"QA c1e332e1660e","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.141113224Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1afa8065-09e1-4f39-8d36-eaeac5df526a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1afa8065-09e1-4f39-8d36-eaeac5df526a
Content-Type: application/json

--- request body ---
{"handle":"qa-caaeac4a882d","displayName":"QA caaeac4a882d","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1afa8065-09e1-4f39-8d36-eaeac5df526a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 6
Location: /v1/accounts/qa-caaeac4a882d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f28e227c-e38f-48de-abf6-c03ab43b78fd","handle":"qa-caaeac4a882d","displayName":"QA caaeac4a882d","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.179755584Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-134e0d98-8363-499b-9946-1a7d69025078

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-134e0d98-8363-499b-9946-1a7d69025078
Content-Type: application/json

--- request body ---
{"handle":"qa-c1e332e1660e","password":"****"}

--- response: 200 in 41 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-134e0d98-8363-499b-9946-1a7d69025078
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8cd63864-6a3e-4b48-b7ee-394b2f4530ee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3e9f2415-51a6-40a5-95b1-dbf7a20486e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e9f2415-51a6-40a5-95b1-dbf7a20486e1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-caaeac4a882d","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e9f2415-51a6-40a5-95b1-dbf7a20486e1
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
Location: /v1/conversations/cnv_f2524649-3de3-4dab-bcb3-07132e071078
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f2524649-3de3-4dab-bcb3-07132e071078","subject":"Error contract","status":"open","region":"eu","participants":["qa-c1e332e1660e","qa-caaeac4a882d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.269497096Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f2524649-3de3-4dab-bcb3-07132e071078/close
correlation: qa-bf1317da-c656-410b-81e8-f259cd7dd308

--- request headers ---
Accept: application/json
X-Fault-Key: 82aadfe5-6162-4872-848f-9418b9f5f11c
X-Fault: unavailable-once
X-Correlation-Id: qa-bf1317da-c656-410b-81e8-f259cd7dd308
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf1317da-c656-410b-81e8-f259cd7dd308
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_f2524649-3de3-4dab-bcb3-07132e071078/close","correlationId":"qa-bf1317da-c656-410b-81e8-f259cd7dd308"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-917a2e58-30c6-4cc1-b78f-2a4fc7bcf369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-917a2e58-30c6-4cc1-b78f-2a4fc7bcf369
Content-Type: application/json

--- request body ---
{"handle":"qa-caaeac4a882d","password":"****"}

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-917a2e58-30c6-4cc1-b78f-2a4fc7bcf369
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f28e227c-e38f-48de-abf6-c03ab43b78fd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1da26767-059b-45f8-9e61-2aec4fa02875

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1da26767-059b-45f8-9e61-2aec4fa02875
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1da26767-059b-45f8-9e61-2aec4fa02875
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
correlation: qa-12ca841a-8c5c-4ccc-a4e5-c20e0756903d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12ca841a-8c5c-4ccc-a4e5-c20e0756903d
Content-Type: application/json

--- request body ---
{"handle":"qa-caaeac4a882d","password":"****"}

--- response: 401 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12ca841a-8c5c-4ccc-a4e5-c20e0756903d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-12ca841a-8c5c-4ccc-a4e5-c20e0756903d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ad43e25-d2fb-4708-9579-caff19c741b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ad43e25-d2fb-4708-9579-caff19c741b8
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ad43e25-d2fb-4708-9579-caff19c741b8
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
correlation: qa-227c575d-ae7e-4136-a900-da42b3d298c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-227c575d-ae7e-4136-a900-da42b3d298c3
Content-Type: application/json

--- request body ---
{"handle":"qa-c1e332e1660e","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-227c575d-ae7e-4136-a900-da42b3d298c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-227c575d-ae7e-4136-a900-da42b3d298c3"}
```
