# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-340ae404-dbda-4ccf-8950-71ceea8ac8e9` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-ffd0ea19-5e65-4783-aff7-68d057871fd6` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-b3450fff-2519-4b41-aaed-3a494cad7964` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-a2638217-ef56-43bd-a2b4-ce6d0d21c03a` |
| 5 | `GET /v1/admin/stats` | 503 | 20 | `qa-bfecb783-e7c1-4667-8f01-190473ecb2eb` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-6778a231-8a88-45f2-aed0-7916a8e34e0f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-2626dcba-6064-4494-9828-3ffcd3d8056c` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-d4f76303-cb74-4c93-9581-c8af0f8de723` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-2bd78fe7-3792-4799-90de-a7873d501a7d` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-8b1e0879-9b07-4da1-9a98-a5d7dca9d040` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-340ae404-dbda-4ccf-8950-71ceea8ac8e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-340ae404-dbda-4ccf-8950-71ceea8ac8e9
Content-Type: application/json

--- request body ---
{"handle":"qa-28548de6ccb4","displayName":"QA 28548de6ccb4","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-340ae404-dbda-4ccf-8950-71ceea8ac8e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Location: /v1/accounts/qa-28548de6ccb4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ffb33701-7dd2-4f1a-b886-a531334117fb","handle":"qa-28548de6ccb4","displayName":"QA 28548de6ccb4","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.339093461Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ffd0ea19-5e65-4783-aff7-68d057871fd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffd0ea19-5e65-4783-aff7-68d057871fd6
Content-Type: application/json

--- request body ---
{"handle":"qa-9b0777ec1e6f","displayName":"QA 9b0777ec1e6f","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffd0ea19-5e65-4783-aff7-68d057871fd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Location: /v1/accounts/qa-9b0777ec1e6f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fb4575f6-f18a-4541-b184-0f4eb63b3bb6","handle":"qa-9b0777ec1e6f","displayName":"QA 9b0777ec1e6f","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.377000561Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b3450fff-2519-4b41-aaed-3a494cad7964

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3450fff-2519-4b41-aaed-3a494cad7964
Content-Type: application/json

--- request body ---
{"handle":"qa-28548de6ccb4","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3450fff-2519-4b41-aaed-3a494cad7964
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ffb33701-7dd2-4f1a-b886-a531334117fb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a2638217-ef56-43bd-a2b4-ce6d0d21c03a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2638217-ef56-43bd-a2b4-ce6d0d21c03a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9b0777ec1e6f","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2638217-ef56-43bd-a2b4-ce6d0d21c03a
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
Location: /v1/conversations/cnv_f59e0a3a-be1d-44d8-ba03-358cf401582c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f59e0a3a-be1d-44d8-ba03-358cf401582c","subject":"Error contract","status":"open","region":"eu","participants":["qa-28548de6ccb4","qa-9b0777ec1e6f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.457471719Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-bfecb783-e7c1-4667-8f01-190473ecb2eb

--- request headers ---
Accept: application/json
X-Fault-Key: 16c7a4fd-a970-447a-90d6-d997f416b9e7
X-Fault: unavailable-once
X-Correlation-Id: qa-bfecb783-e7c1-4667-8f01-190473ecb2eb
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfecb783-e7c1-4667-8f01-190473ecb2eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-bfecb783-e7c1-4667-8f01-190473ecb2eb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6778a231-8a88-45f2-aed0-7916a8e34e0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6778a231-8a88-45f2-aed0-7916a8e34e0f
Content-Type: application/json

--- request body ---
{"handle":"qa-9b0777ec1e6f","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6778a231-8a88-45f2-aed0-7916a8e34e0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fb4575f6-f18a-4541-b184-0f4eb63b3bb6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2626dcba-6064-4494-9828-3ffcd3d8056c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2626dcba-6064-4494-9828-3ffcd3d8056c
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2626dcba-6064-4494-9828-3ffcd3d8056c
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
correlation: qa-d4f76303-cb74-4c93-9581-c8af0f8de723

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4f76303-cb74-4c93-9581-c8af0f8de723
Content-Type: application/json

--- request body ---
{"handle":"qa-9b0777ec1e6f","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4f76303-cb74-4c93-9581-c8af0f8de723
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4f76303-cb74-4c93-9581-c8af0f8de723"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2bd78fe7-3792-4799-90de-a7873d501a7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bd78fe7-3792-4799-90de-a7873d501a7d
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2bd78fe7-3792-4799-90de-a7873d501a7d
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
correlation: qa-8b1e0879-9b07-4da1-9a98-a5d7dca9d040

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b1e0879-9b07-4da1-9a98-a5d7dca9d040
Content-Type: application/json

--- request body ---
{"handle":"qa-28548de6ccb4","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b1e0879-9b07-4da1-9a98-a5d7dca9d040
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8b1e0879-9b07-4da1-9a98-a5d7dca9d040"}
```
