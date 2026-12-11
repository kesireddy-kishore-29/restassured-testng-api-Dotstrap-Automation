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
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-e0eb3399-5a1c-4d7b-97bf-03af8a0e508a` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-fbee7685-0aaa-4c00-92bd-0a02d04c3cdb` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-a0feca91-9cdb-4ca1-9e60-57e1201cb53b` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-7b4b3890-ddb0-48d5-afab-b1c5363858a8` |
| 5 | `POST /v1/accounts` | 503 | 9 | `qa-2671f563-3eec-40e6-8b92-b8d7074e9a9c` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-bbafd05e-630a-485c-97cf-bacc889abb67` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-f3e15654-086c-4515-8c39-722af7ab9329` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-a2e8ce57-6262-48fa-9b10-5b62396a4de0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 47 | `qa-335c98a8-bf77-4826-9210-da299d1ee5bd` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-51ef51ea-7687-47d8-b361-234edb7c3606` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0eb3399-5a1c-4d7b-97bf-03af8a0e508a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0eb3399-5a1c-4d7b-97bf-03af8a0e508a
Content-Type: application/json

--- request body ---
{"handle":"qa-137b94818c5f","displayName":"QA 137b94818c5f","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0eb3399-5a1c-4d7b-97bf-03af8a0e508a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-137b94818c5f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_21d24c25-0494-453a-9664-f5dc242a0f51","handle":"qa-137b94818c5f","displayName":"QA 137b94818c5f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.754031904Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fbee7685-0aaa-4c00-92bd-0a02d04c3cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbee7685-0aaa-4c00-92bd-0a02d04c3cdb
Content-Type: application/json

--- request body ---
{"handle":"qa-abc0b1b84ecb","displayName":"QA abc0b1b84ecb","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbee7685-0aaa-4c00-92bd-0a02d04c3cdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Location: /v1/accounts/qa-abc0b1b84ecb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e41b9b15-a672-47c4-b227-356b57ee1062","handle":"qa-abc0b1b84ecb","displayName":"QA abc0b1b84ecb","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.819641879Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a0feca91-9cdb-4ca1-9e60-57e1201cb53b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0feca91-9cdb-4ca1-9e60-57e1201cb53b
Content-Type: application/json

--- request body ---
{"handle":"qa-137b94818c5f","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0feca91-9cdb-4ca1-9e60-57e1201cb53b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_21d24c25-0494-453a-9664-f5dc242a0f51"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7b4b3890-ddb0-48d5-afab-b1c5363858a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b4b3890-ddb0-48d5-afab-b1c5363858a8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-abc0b1b84ecb","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b4b3890-ddb0-48d5-afab-b1c5363858a8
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
Location: /v1/conversations/cnv_188f35d2-082d-435b-bf13-9239d933fe4e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_188f35d2-082d-435b-bf13-9239d933fe4e","subject":"Error contract","status":"open","region":"eu","participants":["qa-137b94818c5f","qa-abc0b1b84ecb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.907087121Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-2671f563-3eec-40e6-8b92-b8d7074e9a9c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: eab1f17d-c2ea-4dc0-a121-bfb2e5b4cd1f
X-Correlation-Id: qa-2671f563-3eec-40e6-8b92-b8d7074e9a9c
Content-Type: application/json

--- request body ---
{"handle":"qa-5fb0bbaf5f61","displayName":"QA 5fb0bbaf5f61","password":"****","region":"eu"}

--- response: 503 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2671f563-3eec-40e6-8b92-b8d7074e9a9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-2671f563-3eec-40e6-8b92-b8d7074e9a9c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bbafd05e-630a-485c-97cf-bacc889abb67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbafd05e-630a-485c-97cf-bacc889abb67
Content-Type: application/json

--- request body ---
{"handle":"qa-abc0b1b84ecb","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbafd05e-630a-485c-97cf-bacc889abb67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e41b9b15-a672-47c4-b227-356b57ee1062"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3e15654-086c-4515-8c39-722af7ab9329

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3e15654-086c-4515-8c39-722af7ab9329
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3e15654-086c-4515-8c39-722af7ab9329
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
correlation: qa-a2e8ce57-6262-48fa-9b10-5b62396a4de0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2e8ce57-6262-48fa-9b10-5b62396a4de0
Content-Type: application/json

--- request body ---
{"handle":"qa-abc0b1b84ecb","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2e8ce57-6262-48fa-9b10-5b62396a4de0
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2e8ce57-6262-48fa-9b10-5b62396a4de0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-335c98a8-bf77-4826-9210-da299d1ee5bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-335c98a8-bf77-4826-9210-da299d1ee5bd
Content-Type: application/json

--- response: 204 in 47 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-335c98a8-bf77-4826-9210-da299d1ee5bd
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
correlation: qa-51ef51ea-7687-47d8-b361-234edb7c3606

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51ef51ea-7687-47d8-b361-234edb7c3606
Content-Type: application/json

--- request body ---
{"handle":"qa-137b94818c5f","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51ef51ea-7687-47d8-b361-234edb7c3606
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51ef51ea-7687-47d8-b361-234edb7c3606"}
```
