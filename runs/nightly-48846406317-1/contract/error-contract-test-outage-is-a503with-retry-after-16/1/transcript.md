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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-d1534862-7fe3-4269-a33e-d30809705799` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-fea6c2b6-ed55-4737-9671-65a5dc015944` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-5ba8bb34-ae38-461e-aabc-1a01c7b29159` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-00734514-1e13-444b-aba8-2d6f6f7008f0` |
| 5 | `GET /v1/admin/stats` | 503 | 6 | `qa-413e62c2-2f96-4321-9f21-009b92f678b7` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-4396ebfb-785f-460a-b511-982387590ff5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-7954a3a7-10b5-4bc3-91b2-66e9893cd7d1` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-860578e4-9859-461a-9c37-c43053fe972d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-c5509fe2-7432-4270-86f2-d767e79b91c0` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-fb0ba765-d81d-4639-9ede-896d91ee04b7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d1534862-7fe3-4269-a33e-d30809705799

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1534862-7fe3-4269-a33e-d30809705799
Content-Type: application/json

--- request body ---
{"handle":"qa-6e03f5cbcea5","displayName":"QA 6e03f5cbcea5","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1534862-7fe3-4269-a33e-d30809705799
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Location: /v1/accounts/qa-6e03f5cbcea5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3758581-bc98-4dfe-ad85-625a336313b2","handle":"qa-6e03f5cbcea5","displayName":"QA 6e03f5cbcea5","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.874541373Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fea6c2b6-ed55-4737-9671-65a5dc015944

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fea6c2b6-ed55-4737-9671-65a5dc015944
Content-Type: application/json

--- request body ---
{"handle":"qa-c2db89ea6fcb","displayName":"QA c2db89ea6fcb","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fea6c2b6-ed55-4737-9671-65a5dc015944
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Location: /v1/accounts/qa-c2db89ea6fcb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d57dd3b5-49a3-4fb2-950e-8d6c6eb909a4","handle":"qa-c2db89ea6fcb","displayName":"QA c2db89ea6fcb","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.915184963Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5ba8bb34-ae38-461e-aabc-1a01c7b29159

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ba8bb34-ae38-461e-aabc-1a01c7b29159
Content-Type: application/json

--- request body ---
{"handle":"qa-6e03f5cbcea5","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ba8bb34-ae38-461e-aabc-1a01c7b29159
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3758581-bc98-4dfe-ad85-625a336313b2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-00734514-1e13-444b-aba8-2d6f6f7008f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00734514-1e13-444b-aba8-2d6f6f7008f0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c2db89ea6fcb","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-00734514-1e13-444b-aba8-2d6f6f7008f0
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
Location: /v1/conversations/cnv_a7c898aa-4381-40c6-be47-b627cdada04e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a7c898aa-4381-40c6-be47-b627cdada04e","subject":"Error contract","status":"open","region":"eu","participants":["qa-6e03f5cbcea5","qa-c2db89ea6fcb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:19.000181586Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-413e62c2-2f96-4321-9f21-009b92f678b7

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 0db8d931-d9ed-47ab-ae2a-b8febe492022
X-Correlation-Id: qa-413e62c2-2f96-4321-9f21-009b92f678b7
Content-Type: application/json

--- response: 503 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-413e62c2-2f96-4321-9f21-009b92f678b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-413e62c2-2f96-4321-9f21-009b92f678b7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4396ebfb-785f-460a-b511-982387590ff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4396ebfb-785f-460a-b511-982387590ff5
Content-Type: application/json

--- request body ---
{"handle":"qa-c2db89ea6fcb","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4396ebfb-785f-460a-b511-982387590ff5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d57dd3b5-49a3-4fb2-950e-8d6c6eb909a4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7954a3a7-10b5-4bc3-91b2-66e9893cd7d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7954a3a7-10b5-4bc3-91b2-66e9893cd7d1
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7954a3a7-10b5-4bc3-91b2-66e9893cd7d1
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
correlation: qa-860578e4-9859-461a-9c37-c43053fe972d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-860578e4-9859-461a-9c37-c43053fe972d
Content-Type: application/json

--- request body ---
{"handle":"qa-c2db89ea6fcb","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-860578e4-9859-461a-9c37-c43053fe972d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-860578e4-9859-461a-9c37-c43053fe972d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c5509fe2-7432-4270-86f2-d767e79b91c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5509fe2-7432-4270-86f2-d767e79b91c0
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c5509fe2-7432-4270-86f2-d767e79b91c0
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
correlation: qa-fb0ba765-d81d-4639-9ede-896d91ee04b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb0ba765-d81d-4639-9ede-896d91ee04b7
Content-Type: application/json

--- request body ---
{"handle":"qa-6e03f5cbcea5","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb0ba765-d81d-4639-9ede-896d91ee04b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb0ba765-d81d-4639-9ede-896d91ee04b7"}
```
