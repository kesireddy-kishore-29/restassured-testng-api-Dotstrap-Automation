# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-a872349d-c275-4a14-ad4e-e9412a3bb04a` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-ee66533c-2125-4a94-a360-256a0926cf61` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-01aebbb6-0c1b-45c7-be74-f48bd1a41b7d` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-94ad4b2a-2357-4518-8c27-9e2885321267` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 12 | `qa-90dd4126-f20f-461a-b1a3-a3feb182cf06` |
| 6 | `POST /v1/auth/token` | 200 | 58 | `qa-5fe7e453-38ff-46cb-905b-dd4c8e170eb6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-6c2c9df8-8f18-4b14-a793-6b5e5b6808b5` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-a0b4c90b-3551-4839-9775-09b520793911` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-251a161d-c280-49c1-8ec4-a640ba4e2e47` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-4bb8c949-6b11-4bf3-a5bb-57c9e2198300` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a872349d-c275-4a14-ad4e-e9412a3bb04a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a872349d-c275-4a14-ad4e-e9412a3bb04a
Content-Type: application/json

--- request body ---
{"handle":"qa-65df6be68da8","displayName":"QA 65df6be68da8","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a872349d-c275-4a14-ad4e-e9412a3bb04a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Location: /v1/accounts/qa-65df6be68da8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48ae4cfd-024d-4be8-bb94-95625d8a9a10","handle":"qa-65df6be68da8","displayName":"QA 65df6be68da8","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.358347677Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ee66533c-2125-4a94-a360-256a0926cf61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee66533c-2125-4a94-a360-256a0926cf61
Content-Type: application/json

--- request body ---
{"handle":"qa-27cfad012f5b","displayName":"QA 27cfad012f5b","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee66533c-2125-4a94-a360-256a0926cf61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Location: /v1/accounts/qa-27cfad012f5b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_24d01400-6766-4265-87a7-099d46cfaf72","handle":"qa-27cfad012f5b","displayName":"QA 27cfad012f5b","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.398437147Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-01aebbb6-0c1b-45c7-be74-f48bd1a41b7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01aebbb6-0c1b-45c7-be74-f48bd1a41b7d
Content-Type: application/json

--- request body ---
{"handle":"qa-65df6be68da8","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-01aebbb6-0c1b-45c7-be74-f48bd1a41b7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48ae4cfd-024d-4be8-bb94-95625d8a9a10"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-94ad4b2a-2357-4518-8c27-9e2885321267

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94ad4b2a-2357-4518-8c27-9e2885321267
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-27cfad012f5b","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-94ad4b2a-2357-4518-8c27-9e2885321267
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
Location: /v1/conversations/cnv_7b50af0b-17fa-43d2-9374-1ce82bd5c2a6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7b50af0b-17fa-43d2-9374-1ce82bd5c2a6","subject":"Error contract","status":"open","region":"eu","participants":["qa-65df6be68da8","qa-27cfad012f5b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.467709534Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7b50af0b-17fa-43d2-9374-1ce82bd5c2a6/messages
correlation: qa-90dd4126-f20f-461a-b1a3-a3feb182cf06

--- request headers ---
Accept: application/json
X-Fault-Key: 5c11439b-0809-4fba-8277-4e04a2c49df1
X-Fault: unavailable-once
X-Correlation-Id: qa-90dd4126-f20f-461a-b1a3-a3feb182cf06
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90dd4126-f20f-461a-b1a3-a3feb182cf06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_7b50af0b-17fa-43d2-9374-1ce82bd5c2a6/messages","correlationId":"qa-90dd4126-f20f-461a-b1a3-a3feb182cf06"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5fe7e453-38ff-46cb-905b-dd4c8e170eb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fe7e453-38ff-46cb-905b-dd4c8e170eb6
Content-Type: application/json

--- request body ---
{"handle":"qa-27cfad012f5b","password":"****"}

--- response: 200 in 58 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fe7e453-38ff-46cb-905b-dd4c8e170eb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_24d01400-6766-4265-87a7-099d46cfaf72"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c2c9df8-8f18-4b14-a793-6b5e5b6808b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c2c9df8-8f18-4b14-a793-6b5e5b6808b5
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c2c9df8-8f18-4b14-a793-6b5e5b6808b5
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
correlation: qa-a0b4c90b-3551-4839-9775-09b520793911

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0b4c90b-3551-4839-9775-09b520793911
Content-Type: application/json

--- request body ---
{"handle":"qa-27cfad012f5b","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0b4c90b-3551-4839-9775-09b520793911
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0b4c90b-3551-4839-9775-09b520793911"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-251a161d-c280-49c1-8ec4-a640ba4e2e47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-251a161d-c280-49c1-8ec4-a640ba4e2e47
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-251a161d-c280-49c1-8ec4-a640ba4e2e47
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
correlation: qa-4bb8c949-6b11-4bf3-a5bb-57c9e2198300

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bb8c949-6b11-4bf3-a5bb-57c9e2198300
Content-Type: application/json

--- request body ---
{"handle":"qa-65df6be68da8","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4bb8c949-6b11-4bf3-a5bb-57c9e2198300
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4bb8c949-6b11-4bf3-a5bb-57c9e2198300"}
```
