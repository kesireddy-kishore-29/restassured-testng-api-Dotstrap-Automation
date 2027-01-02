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
| 1 | `POST /v1/accounts` | 201 | 491 | `qa-456fe5fc-3c0d-4a18-b1b9-a0e809a8b307` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-322f142b-ba7c-4f94-a2e3-0e0fa63d031e` |
| 3 | `POST /v1/auth/token` | 200 | 74 | `qa-5f86cc24-9d3f-4b37-adad-a9e805e6e6b8` |
| 4 | `POST /v1/conversations` | 201 | 78 | `qa-8bb6b3c9-dc45-4af6-86bb-d21468b39b1d` |
| 5 | `POST /v1/accounts` | 503 | 40 | `qa-291f9c6c-e449-4321-a5b2-1ad8534b8312` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-3db53a92-644b-4df2-bd5c-953a19710197` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-3565b7fb-d739-4c27-86fc-86d8d2d43611` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-2c71f21a-18a0-47ea-9aba-22f46b787d94` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-530f71dc-060e-49ee-97bb-d643502dee67` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-cf08cddd-8b3d-4d98-905c-4e3cd5cf7e65` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-456fe5fc-3c0d-4a18-b1b9-a0e809a8b307

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-456fe5fc-3c0d-4a18-b1b9-a0e809a8b307
Content-Type: application/json

--- request body ---
{"handle":"qa-f0043e9a1d60","displayName":"QA f0043e9a1d60","password":"****","region":"eu"}

--- response: 201 in 491 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-456fe5fc-3c0d-4a18-b1b9-a0e809a8b307
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-f0043e9a1d60
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0987cb23-6674-4c52-822a-bffa0662aa20","handle":"qa-f0043e9a1d60","displayName":"QA f0043e9a1d60","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.398166947Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-322f142b-ba7c-4f94-a2e3-0e0fa63d031e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-322f142b-ba7c-4f94-a2e3-0e0fa63d031e
Content-Type: application/json

--- request body ---
{"handle":"qa-89b915f345c5","displayName":"QA 89b915f345c5","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-322f142b-ba7c-4f94-a2e3-0e0fa63d031e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-89b915f345c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1ed8c76-b41b-4807-8173-07d59b3c5350","handle":"qa-89b915f345c5","displayName":"QA 89b915f345c5","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.873099572Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5f86cc24-9d3f-4b37-adad-a9e805e6e6b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f86cc24-9d3f-4b37-adad-a9e805e6e6b8
Content-Type: application/json

--- request body ---
{"handle":"qa-f0043e9a1d60","password":"****"}

--- response: 200 in 74 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f86cc24-9d3f-4b37-adad-a9e805e6e6b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0987cb23-6674-4c52-822a-bffa0662aa20"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8bb6b3c9-dc45-4af6-86bb-d21468b39b1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bb6b3c9-dc45-4af6-86bb-d21468b39b1d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-89b915f345c5","subject":"Error contract","message":"Hi"}

--- response: 201 in 78 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bb6b3c9-dc45-4af6-86bb-d21468b39b1d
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
Location: /v1/conversations/cnv_c3f9f598-2155-46fa-8dc8-5d179562c8f8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c3f9f598-2155-46fa-8dc8-5d179562c8f8","subject":"Error contract","status":"open","region":"eu","participants":["qa-f0043e9a1d60","qa-89b915f345c5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.093929212Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-291f9c6c-e449-4321-a5b2-1ad8534b8312

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 2ed6b89f-a0b4-4a6c-b805-c131055eb56b
X-Correlation-Id: qa-291f9c6c-e449-4321-a5b2-1ad8534b8312
Content-Type: application/json

--- request body ---
{"handle":"qa-71b3d35092b0","displayName":"QA 71b3d35092b0","password":"****","region":"eu"}

--- response: 503 in 40 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-291f9c6c-e449-4321-a5b2-1ad8534b8312
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-291f9c6c-e449-4321-a5b2-1ad8534b8312"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3db53a92-644b-4df2-bd5c-953a19710197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3db53a92-644b-4df2-bd5c-953a19710197
Content-Type: application/json

--- request body ---
{"handle":"qa-89b915f345c5","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3db53a92-644b-4df2-bd5c-953a19710197
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1ed8c76-b41b-4807-8173-07d59b3c5350"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3565b7fb-d739-4c27-86fc-86d8d2d43611

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3565b7fb-d739-4c27-86fc-86d8d2d43611
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3565b7fb-d739-4c27-86fc-86d8d2d43611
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
correlation: qa-2c71f21a-18a0-47ea-9aba-22f46b787d94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c71f21a-18a0-47ea-9aba-22f46b787d94
Content-Type: application/json

--- request body ---
{"handle":"qa-89b915f345c5","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c71f21a-18a0-47ea-9aba-22f46b787d94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c71f21a-18a0-47ea-9aba-22f46b787d94"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-530f71dc-060e-49ee-97bb-d643502dee67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-530f71dc-060e-49ee-97bb-d643502dee67
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-530f71dc-060e-49ee-97bb-d643502dee67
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
correlation: qa-cf08cddd-8b3d-4d98-905c-4e3cd5cf7e65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf08cddd-8b3d-4d98-905c-4e3cd5cf7e65
Content-Type: application/json

--- request body ---
{"handle":"qa-f0043e9a1d60","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf08cddd-8b3d-4d98-905c-4e3cd5cf7e65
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cf08cddd-8b3d-4d98-905c-4e3cd5cf7e65"}
```
