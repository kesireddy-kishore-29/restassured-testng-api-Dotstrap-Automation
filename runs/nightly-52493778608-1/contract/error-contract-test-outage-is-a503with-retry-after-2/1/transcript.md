# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 492 | `qa-645cc020-e42c-4b5d-a90a-e4b7467dc531` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-1a0cc047-0872-4803-b4a5-f3f3b32c5c6d` |
| 3 | `POST /v1/auth/token` | 200 | 70 | `qa-4a69e765-b5c7-4937-9a67-8dcc7b0d48de` |
| 4 | `POST /v1/conversations` | 201 | 82 | `qa-316c2ca6-7a66-4cff-a908-c9e88fac88ee` |
| 5 | `GET /v1/accounts/me` | 503 | 23 | `qa-dccb6c49-953b-40cf-b79e-a4678218f1b8` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-d71f7871-64ec-4b23-bca8-f361ddeac3c3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-22fd08d9-4116-411e-b89e-cf66b1985481` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-7b019536-cb90-4a76-880b-d93e53251f4b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-0ede5a48-0eb0-4ad3-bbbd-e9705bee4108` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-78fc92bd-1643-4de5-a866-3440c19cd2c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-645cc020-e42c-4b5d-a90a-e4b7467dc531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-645cc020-e42c-4b5d-a90a-e4b7467dc531
Content-Type: application/json

--- request body ---
{"handle":"qa-b6a13edb5ed7","displayName":"QA b6a13edb5ed7","password":"****","region":"eu"}

--- response: 201 in 492 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-645cc020-e42c-4b5d-a90a-e4b7467dc531
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 11
Location: /v1/accounts/qa-b6a13edb5ed7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_125b07aa-36f6-4509-95c1-d25c56a62eef","handle":"qa-b6a13edb5ed7","displayName":"QA b6a13edb5ed7","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.116560900Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1a0cc047-0872-4803-b4a5-f3f3b32c5c6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a0cc047-0872-4803-b4a5-f3f3b32c5c6d
Content-Type: application/json

--- request body ---
{"handle":"qa-9d21a2c72902","displayName":"QA 9d21a2c72902","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a0cc047-0872-4803-b4a5-f3f3b32c5c6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-9d21a2c72902
X-Served-Region: eu
Content-Length: 181

{"id":"acc_de781a97-8fae-4ddb-9784-20100ab3d80c","handle":"qa-9d21a2c72902","displayName":"QA 9d21a2c72902","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.675046036Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4a69e765-b5c7-4937-9a67-8dcc7b0d48de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a69e765-b5c7-4937-9a67-8dcc7b0d48de
Content-Type: application/json

--- request body ---
{"handle":"qa-b6a13edb5ed7","password":"****"}

--- response: 200 in 70 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a69e765-b5c7-4937-9a67-8dcc7b0d48de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_125b07aa-36f6-4509-95c1-d25c56a62eef"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-316c2ca6-7a66-4cff-a908-c9e88fac88ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-316c2ca6-7a66-4cff-a908-c9e88fac88ee
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9d21a2c72902","subject":"Error contract","message":"Hi"}

--- response: 201 in 82 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-316c2ca6-7a66-4cff-a908-c9e88fac88ee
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
Location: /v1/conversations/cnv_e962f7cb-799b-4de0-84b3-b2182d1c008d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e962f7cb-799b-4de0-84b3-b2182d1c008d","subject":"Error contract","status":"open","region":"eu","participants":["qa-b6a13edb5ed7","qa-9d21a2c72902"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.879201448Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-dccb6c49-953b-40cf-b79e-a4678218f1b8

--- request headers ---
Accept: application/json
X-Fault-Key: d7f04c8d-ea3d-4a56-8e0d-afca904cf84b
X-Fault: unavailable-once
X-Correlation-Id: qa-dccb6c49-953b-40cf-b79e-a4678218f1b8
Content-Type: application/json

--- response: 503 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dccb6c49-953b-40cf-b79e-a4678218f1b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-dccb6c49-953b-40cf-b79e-a4678218f1b8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d71f7871-64ec-4b23-bca8-f361ddeac3c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d71f7871-64ec-4b23-bca8-f361ddeac3c3
Content-Type: application/json

--- request body ---
{"handle":"qa-9d21a2c72902","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d71f7871-64ec-4b23-bca8-f361ddeac3c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_de781a97-8fae-4ddb-9784-20100ab3d80c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22fd08d9-4116-411e-b89e-cf66b1985481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22fd08d9-4116-411e-b89e-cf66b1985481
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22fd08d9-4116-411e-b89e-cf66b1985481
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
correlation: qa-7b019536-cb90-4a76-880b-d93e53251f4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b019536-cb90-4a76-880b-d93e53251f4b
Content-Type: application/json

--- request body ---
{"handle":"qa-9d21a2c72902","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b019536-cb90-4a76-880b-d93e53251f4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7b019536-cb90-4a76-880b-d93e53251f4b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ede5a48-0eb0-4ad3-bbbd-e9705bee4108

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ede5a48-0eb0-4ad3-bbbd-e9705bee4108
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ede5a48-0eb0-4ad3-bbbd-e9705bee4108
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
correlation: qa-78fc92bd-1643-4de5-a866-3440c19cd2c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78fc92bd-1643-4de5-a866-3440c19cd2c4
Content-Type: application/json

--- request body ---
{"handle":"qa-b6a13edb5ed7","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78fc92bd-1643-4de5-a866-3440c19cd2c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78fc92bd-1643-4de5-a866-3440c19cd2c4"}
```
