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
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-aacad38e-0628-498b-beb7-1c38779dca5b` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-52499e7b-d44a-41d3-b8cb-dd08894b27ec` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-43a2f707-14a2-4062-a966-8842610a6d41` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-4f05dcd2-b417-4ac1-836a-bcacdab4a3aa` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 18 | `qa-a10251bb-6660-49a4-92bf-09303b9c95ec` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-7890e57c-4961-4b15-b56b-c30548ff8cca` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-1723f2e0-4ec5-4adc-9244-d746a1ead75d` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-5df05d28-7a6f-43c1-a820-1f6c42138b9d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-87c8fda9-b611-40bc-842c-a298eeb7ae1c` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-9db9e3a3-4b38-4700-adef-ffb9f2a12154` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aacad38e-0628-498b-beb7-1c38779dca5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aacad38e-0628-498b-beb7-1c38779dca5b
Content-Type: application/json

--- request body ---
{"handle":"qa-7c8708f7b5e2","displayName":"QA 7c8708f7b5e2","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-aacad38e-0628-498b-beb7-1c38779dca5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Location: /v1/accounts/qa-7c8708f7b5e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b7bf50e2-a9da-4fb4-8193-fc30528f238d","handle":"qa-7c8708f7b5e2","displayName":"QA 7c8708f7b5e2","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.412493709Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-52499e7b-d44a-41d3-b8cb-dd08894b27ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52499e7b-d44a-41d3-b8cb-dd08894b27ec
Content-Type: application/json

--- request body ---
{"handle":"qa-4c15a8dbf1cc","displayName":"QA 4c15a8dbf1cc","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-52499e7b-d44a-41d3-b8cb-dd08894b27ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 7
Location: /v1/accounts/qa-4c15a8dbf1cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ae55faf-ba2d-45b1-9986-fe0ba7a60be4","handle":"qa-4c15a8dbf1cc","displayName":"QA 4c15a8dbf1cc","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.469202792Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-43a2f707-14a2-4062-a966-8842610a6d41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43a2f707-14a2-4062-a966-8842610a6d41
Content-Type: application/json

--- request body ---
{"handle":"qa-7c8708f7b5e2","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-43a2f707-14a2-4062-a966-8842610a6d41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b7bf50e2-a9da-4fb4-8193-fc30528f238d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4f05dcd2-b417-4ac1-836a-bcacdab4a3aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f05dcd2-b417-4ac1-836a-bcacdab4a3aa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4c15a8dbf1cc","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f05dcd2-b417-4ac1-836a-bcacdab4a3aa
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
Location: /v1/conversations/cnv_07363af2-0bdb-4670-b908-c7a277e7a638
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_07363af2-0bdb-4670-b908-c7a277e7a638","subject":"Error contract","status":"open","region":"eu","participants":["qa-7c8708f7b5e2","qa-4c15a8dbf1cc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.542942352Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_07363af2-0bdb-4670-b908-c7a277e7a638/close
correlation: qa-a10251bb-6660-49a4-92bf-09303b9c95ec

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 939c7852-cea8-40f9-82e3-30312b323de2
X-Correlation-Id: qa-a10251bb-6660-49a4-92bf-09303b9c95ec
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a10251bb-6660-49a4-92bf-09303b9c95ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_07363af2-0bdb-4670-b908-c7a277e7a638/close","correlationId":"qa-a10251bb-6660-49a4-92bf-09303b9c95ec"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7890e57c-4961-4b15-b56b-c30548ff8cca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7890e57c-4961-4b15-b56b-c30548ff8cca
Content-Type: application/json

--- request body ---
{"handle":"qa-4c15a8dbf1cc","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7890e57c-4961-4b15-b56b-c30548ff8cca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ae55faf-ba2d-45b1-9986-fe0ba7a60be4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1723f2e0-4ec5-4adc-9244-d746a1ead75d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1723f2e0-4ec5-4adc-9244-d746a1ead75d
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1723f2e0-4ec5-4adc-9244-d746a1ead75d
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
correlation: qa-5df05d28-7a6f-43c1-a820-1f6c42138b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5df05d28-7a6f-43c1-a820-1f6c42138b9d
Content-Type: application/json

--- request body ---
{"handle":"qa-4c15a8dbf1cc","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5df05d28-7a6f-43c1-a820-1f6c42138b9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5df05d28-7a6f-43c1-a820-1f6c42138b9d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87c8fda9-b611-40bc-842c-a298eeb7ae1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87c8fda9-b611-40bc-842c-a298eeb7ae1c
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87c8fda9-b611-40bc-842c-a298eeb7ae1c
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
correlation: qa-9db9e3a3-4b38-4700-adef-ffb9f2a12154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9db9e3a3-4b38-4700-adef-ffb9f2a12154
Content-Type: application/json

--- request body ---
{"handle":"qa-7c8708f7b5e2","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9db9e3a3-4b38-4700-adef-ffb9f2a12154
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9db9e3a3-4b38-4700-adef-ffb9f2a12154"}
```
