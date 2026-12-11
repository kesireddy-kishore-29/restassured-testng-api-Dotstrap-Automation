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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-c8909bfb-15e1-42d8-b546-f46ba8c770e5` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-bc12c979-b6f1-4561-9ce3-b547cfd7d5d2` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-ef13365a-b3f8-4e37-b1e3-2804f3f5aea6` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-bd260bfe-7991-410d-9fce-7965c5aac43a` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 29 | `qa-50dc6cd5-23aa-4954-9a7a-b86b07429d5c` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-6a0970c0-00c0-4b58-90d0-acfd16dd5659` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-d9ac5b48-3a18-429f-8974-b4d9905b577c` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-e15d3d2a-247c-456a-b8d2-37c834209151` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-19c8b93e-4f86-4bdb-b4e0-9dca74116465` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-db49a458-99f6-406e-b2bc-c9665896cfc3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c8909bfb-15e1-42d8-b546-f46ba8c770e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8909bfb-15e1-42d8-b546-f46ba8c770e5
Content-Type: application/json

--- request body ---
{"handle":"qa-1670b1feefc0","displayName":"QA 1670b1feefc0","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8909bfb-15e1-42d8-b546-f46ba8c770e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Location: /v1/accounts/qa-1670b1feefc0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96b9a7ce-7fe0-41cc-8047-f0375dfc99a8","handle":"qa-1670b1feefc0","displayName":"QA 1670b1feefc0","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.302024254Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bc12c979-b6f1-4561-9ce3-b547cfd7d5d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc12c979-b6f1-4561-9ce3-b547cfd7d5d2
Content-Type: application/json

--- request body ---
{"handle":"qa-929a46124778","displayName":"QA 929a46124778","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc12c979-b6f1-4561-9ce3-b547cfd7d5d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Location: /v1/accounts/qa-929a46124778
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7e0f7aa5-3c3e-46a6-ad2e-6ddf39c5a8fe","handle":"qa-929a46124778","displayName":"QA 929a46124778","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.332811296Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ef13365a-b3f8-4e37-b1e3-2804f3f5aea6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef13365a-b3f8-4e37-b1e3-2804f3f5aea6
Content-Type: application/json

--- request body ---
{"handle":"qa-1670b1feefc0","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef13365a-b3f8-4e37-b1e3-2804f3f5aea6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96b9a7ce-7fe0-41cc-8047-f0375dfc99a8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bd260bfe-7991-410d-9fce-7965c5aac43a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd260bfe-7991-410d-9fce-7965c5aac43a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-929a46124778","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd260bfe-7991-410d-9fce-7965c5aac43a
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
Location: /v1/conversations/cnv_62d77ee7-1dc7-4c21-a6fc-4e4ad8db14b6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_62d77ee7-1dc7-4c21-a6fc-4e4ad8db14b6","subject":"Error contract","status":"open","region":"eu","participants":["qa-1670b1feefc0","qa-929a46124778"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.386469099Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_62d77ee7-1dc7-4c21-a6fc-4e4ad8db14b6/close
correlation: qa-50dc6cd5-23aa-4954-9a7a-b86b07429d5c

--- request headers ---
Accept: application/json
X-Fault-Key: 68dcfadd-7eba-4ee7-add2-cf0ac7eff543
X-Fault: unavailable-once
X-Correlation-Id: qa-50dc6cd5-23aa-4954-9a7a-b86b07429d5c
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50dc6cd5-23aa-4954-9a7a-b86b07429d5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_62d77ee7-1dc7-4c21-a6fc-4e4ad8db14b6/close","correlationId":"qa-50dc6cd5-23aa-4954-9a7a-b86b07429d5c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6a0970c0-00c0-4b58-90d0-acfd16dd5659

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a0970c0-00c0-4b58-90d0-acfd16dd5659
Content-Type: application/json

--- request body ---
{"handle":"qa-929a46124778","password":"****"}

--- response: 200 in 54 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a0970c0-00c0-4b58-90d0-acfd16dd5659
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e0f7aa5-3c3e-46a6-ad2e-6ddf39c5a8fe"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d9ac5b48-3a18-429f-8974-b4d9905b577c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9ac5b48-3a18-429f-8974-b4d9905b577c
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d9ac5b48-3a18-429f-8974-b4d9905b577c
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
correlation: qa-e15d3d2a-247c-456a-b8d2-37c834209151

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e15d3d2a-247c-456a-b8d2-37c834209151
Content-Type: application/json

--- request body ---
{"handle":"qa-929a46124778","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e15d3d2a-247c-456a-b8d2-37c834209151
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e15d3d2a-247c-456a-b8d2-37c834209151"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-19c8b93e-4f86-4bdb-b4e0-9dca74116465

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19c8b93e-4f86-4bdb-b4e0-9dca74116465
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-19c8b93e-4f86-4bdb-b4e0-9dca74116465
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
correlation: qa-db49a458-99f6-406e-b2bc-c9665896cfc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db49a458-99f6-406e-b2bc-c9665896cfc3
Content-Type: application/json

--- request body ---
{"handle":"qa-1670b1feefc0","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db49a458-99f6-406e-b2bc-c9665896cfc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db49a458-99f6-406e-b2bc-c9665896cfc3"}
```
