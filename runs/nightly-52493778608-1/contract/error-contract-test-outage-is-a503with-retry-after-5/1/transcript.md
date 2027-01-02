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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-ee1653ba-9cba-403f-b09c-48ac07f7255e` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-2b3d50a3-8fb6-4428-ad26-87b3a96bc342` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-d8574baf-516a-456f-ac7f-fb812ea0c688` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-1a12bdda-e1d4-43b4-9dd1-4eccc3d367b3` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 34 | `qa-8be9ad32-00e2-4cfe-8769-6c153a90edf7` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-5dd53146-d5e9-4b69-9257-06e192110b62` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-45d94111-6fbd-4a7b-96f5-14d9564fa8f6` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-cc7f5109-35de-4409-962a-324518b39249` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-c3cb162e-704a-4a83-9d8f-5e3ea693ae17` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-063bc92b-2376-47ba-8127-be22be0e8912` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ee1653ba-9cba-403f-b09c-48ac07f7255e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee1653ba-9cba-403f-b09c-48ac07f7255e
Content-Type: application/json

--- request body ---
{"handle":"qa-6e34b38e19c7","displayName":"QA 6e34b38e19c7","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee1653ba-9cba-403f-b09c-48ac07f7255e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Location: /v1/accounts/qa-6e34b38e19c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d48db6dd-2834-4eac-bd5f-30f0fe406b5e","handle":"qa-6e34b38e19c7","displayName":"QA 6e34b38e19c7","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.126368670Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2b3d50a3-8fb6-4428-ad26-87b3a96bc342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b3d50a3-8fb6-4428-ad26-87b3a96bc342
Content-Type: application/json

--- request body ---
{"handle":"qa-074be0c16090","displayName":"QA 074be0c16090","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b3d50a3-8fb6-4428-ad26-87b3a96bc342
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Location: /v1/accounts/qa-074be0c16090
X-Served-Region: eu
Content-Length: 181

{"id":"acc_85b15903-4b56-4519-9c6c-86970b81af07","handle":"qa-074be0c16090","displayName":"QA 074be0c16090","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.189497345Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d8574baf-516a-456f-ac7f-fb812ea0c688

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8574baf-516a-456f-ac7f-fb812ea0c688
Content-Type: application/json

--- request body ---
{"handle":"qa-6e34b38e19c7","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8574baf-516a-456f-ac7f-fb812ea0c688
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d48db6dd-2834-4eac-bd5f-30f0fe406b5e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1a12bdda-e1d4-43b4-9dd1-4eccc3d367b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a12bdda-e1d4-43b4-9dd1-4eccc3d367b3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-074be0c16090","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a12bdda-e1d4-43b4-9dd1-4eccc3d367b3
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
Location: /v1/conversations/cnv_019ff156-4cba-4cb1-ae7d-0099bc4e7991
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_019ff156-4cba-4cb1-ae7d-0099bc4e7991","subject":"Error contract","status":"open","region":"eu","participants":["qa-6e34b38e19c7","qa-074be0c16090"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.298200800Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-6e34b38e19c7
correlation: qa-8be9ad32-00e2-4cfe-8769-6c153a90edf7

--- request headers ---
Accept: application/json
X-Fault-Key: 1170a388-b76e-436c-bcaf-58696225a67b
X-Fault: unavailable-once
X-Correlation-Id: qa-8be9ad32-00e2-4cfe-8769-6c153a90edf7
Content-Type: application/json

--- response: 503 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8be9ad32-00e2-4cfe-8769-6c153a90edf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-6e34b38e19c7","correlationId":"qa-8be9ad32-00e2-4cfe-8769-6c153a90edf7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5dd53146-d5e9-4b69-9257-06e192110b62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dd53146-d5e9-4b69-9257-06e192110b62
Content-Type: application/json

--- request body ---
{"handle":"qa-074be0c16090","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dd53146-d5e9-4b69-9257-06e192110b62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85b15903-4b56-4519-9c6c-86970b81af07"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45d94111-6fbd-4a7b-96f5-14d9564fa8f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45d94111-6fbd-4a7b-96f5-14d9564fa8f6
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45d94111-6fbd-4a7b-96f5-14d9564fa8f6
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
correlation: qa-cc7f5109-35de-4409-962a-324518b39249

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc7f5109-35de-4409-962a-324518b39249
Content-Type: application/json

--- request body ---
{"handle":"qa-074be0c16090","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc7f5109-35de-4409-962a-324518b39249
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc7f5109-35de-4409-962a-324518b39249"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3cb162e-704a-4a83-9d8f-5e3ea693ae17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3cb162e-704a-4a83-9d8f-5e3ea693ae17
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3cb162e-704a-4a83-9d8f-5e3ea693ae17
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
correlation: qa-063bc92b-2376-47ba-8127-be22be0e8912

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-063bc92b-2376-47ba-8127-be22be0e8912
Content-Type: application/json

--- request body ---
{"handle":"qa-6e34b38e19c7","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-063bc92b-2376-47ba-8127-be22be0e8912
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-063bc92b-2376-47ba-8127-be22be0e8912"}
```
