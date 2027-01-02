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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-772c8aeb-7679-45a4-8310-09487f659c78` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-506e551f-e7c9-4b15-82b3-c35060eded13` |
| 3 | `POST /v1/auth/token` | 200 | 4 | `qa-c5fc13e4-4b85-4969-b870-db5b2ac1fb89` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-d84b88f8-55cd-4277-9614-45b2a6395ca1` |
| 5 | `GET /v1/admin/stats` | 503 | 15 | `qa-7652e066-8bb2-48ae-b4de-541392e1cf50` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-6cdf6d24-6bd0-40eb-93d7-0a1772fff1f3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-4c84cb97-cec4-43d7-a8a1-4e27e2c79d3c` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-92839fc0-51a8-481e-90dd-a6afbec4e85f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-4d4ece10-45d6-4a73-bbf9-2004d78ac48a` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-1b001d8a-7026-4e87-9bb7-fe46cdda325a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-772c8aeb-7679-45a4-8310-09487f659c78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-772c8aeb-7679-45a4-8310-09487f659c78
Content-Type: application/json

--- request body ---
{"handle":"qa-b167225f130f","displayName":"QA b167225f130f","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-772c8aeb-7679-45a4-8310-09487f659c78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 8
Location: /v1/accounts/qa-b167225f130f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c511dd21-a7f4-4ffb-85f4-98d7386745f3","handle":"qa-b167225f130f","displayName":"QA b167225f130f","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.582512388Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-506e551f-e7c9-4b15-82b3-c35060eded13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-506e551f-e7c9-4b15-82b3-c35060eded13
Content-Type: application/json

--- request body ---
{"handle":"qa-f518ac2f1bd4","displayName":"QA f518ac2f1bd4","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-506e551f-e7c9-4b15-82b3-c35060eded13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 8
Location: /v1/accounts/qa-f518ac2f1bd4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e769401-bbbd-42e5-9765-9b22e1559f19","handle":"qa-f518ac2f1bd4","displayName":"QA f518ac2f1bd4","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.622201669Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c5fc13e4-4b85-4969-b870-db5b2ac1fb89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5fc13e4-4b85-4969-b870-db5b2ac1fb89
Content-Type: application/json

--- request body ---
{"handle":"qa-b167225f130f","password":"****"}

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5fc13e4-4b85-4969-b870-db5b2ac1fb89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c511dd21-a7f4-4ffb-85f4-98d7386745f3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d84b88f8-55cd-4277-9614-45b2a6395ca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d84b88f8-55cd-4277-9614-45b2a6395ca1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f518ac2f1bd4","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d84b88f8-55cd-4277-9614-45b2a6395ca1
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
Location: /v1/conversations/cnv_bd9159bd-b8f6-44b7-85e9-3f3307a4e195
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd9159bd-b8f6-44b7-85e9-3f3307a4e195","subject":"Error contract","status":"open","region":"eu","participants":["qa-b167225f130f","qa-f518ac2f1bd4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.655000602Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-7652e066-8bb2-48ae-b4de-541392e1cf50

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 010150d9-4768-400b-b74f-481d50150ba7
X-Correlation-Id: qa-7652e066-8bb2-48ae-b4de-541392e1cf50
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7652e066-8bb2-48ae-b4de-541392e1cf50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-7652e066-8bb2-48ae-b4de-541392e1cf50"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6cdf6d24-6bd0-40eb-93d7-0a1772fff1f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cdf6d24-6bd0-40eb-93d7-0a1772fff1f3
Content-Type: application/json

--- request body ---
{"handle":"qa-f518ac2f1bd4","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cdf6d24-6bd0-40eb-93d7-0a1772fff1f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e769401-bbbd-42e5-9765-9b22e1559f19"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c84cb97-cec4-43d7-a8a1-4e27e2c79d3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c84cb97-cec4-43d7-a8a1-4e27e2c79d3c
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c84cb97-cec4-43d7-a8a1-4e27e2c79d3c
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
correlation: qa-92839fc0-51a8-481e-90dd-a6afbec4e85f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92839fc0-51a8-481e-90dd-a6afbec4e85f
Content-Type: application/json

--- request body ---
{"handle":"qa-f518ac2f1bd4","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92839fc0-51a8-481e-90dd-a6afbec4e85f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-92839fc0-51a8-481e-90dd-a6afbec4e85f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4d4ece10-45d6-4a73-bbf9-2004d78ac48a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d4ece10-45d6-4a73-bbf9-2004d78ac48a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4d4ece10-45d6-4a73-bbf9-2004d78ac48a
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
correlation: qa-1b001d8a-7026-4e87-9bb7-fe46cdda325a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b001d8a-7026-4e87-9bb7-fe46cdda325a
Content-Type: application/json

--- request body ---
{"handle":"qa-b167225f130f","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b001d8a-7026-4e87-9bb7-fe46cdda325a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1b001d8a-7026-4e87-9bb7-fe46cdda325a"}
```
