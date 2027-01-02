# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 68 | `qa-3940e2ff-d4a4-4c7d-a128-9e161ab1dcbe` |
| 2 | `POST /v1/accounts` | 201 | 69 | `qa-fa4e03d3-7038-47fe-94bd-8cb06b7c1155` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-d5463f3f-dbf3-413c-b0e8-5508f183d17c` |
| 4 | `POST /v1/conversations` | 201 | 53 | `qa-c9ab8590-5a1b-41fb-bf9d-ef5ae4bb0790` |
| 5 | `POST /v1/conversations` | 503 | 38 | `qa-21d3ce8a-b248-4e47-bc10-9553292b099c` |
| 6 | `POST /v1/auth/token` | 200 | 88 | `qa-2c97b666-e40c-4032-8c95-f72d5d9382cb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-efbbe63e-8b8d-4ec1-9541-03f8f00bb1d2` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-c7b91254-498a-4945-9e15-99257f50032c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6e7f5426-4b8d-4d1c-8f33-f4f89b81b742` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-c333666a-0a8f-4450-a0e1-a70f103fae04` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3940e2ff-d4a4-4c7d-a128-9e161ab1dcbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3940e2ff-d4a4-4c7d-a128-9e161ab1dcbe
Content-Type: application/json

--- request body ---
{"handle":"qa-d2214eefba75","displayName":"QA d2214eefba75","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-3940e2ff-d4a4-4c7d-a128-9e161ab1dcbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Location: /v1/accounts/qa-d2214eefba75
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a431a22-e9e1-4a94-b0f4-8abf1c3b54c9","handle":"qa-d2214eefba75","displayName":"QA d2214eefba75","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.785192372Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fa4e03d3-7038-47fe-94bd-8cb06b7c1155

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa4e03d3-7038-47fe-94bd-8cb06b7c1155
Content-Type: application/json

--- request body ---
{"handle":"qa-6a956e011b03","displayName":"QA 6a956e011b03","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa4e03d3-7038-47fe-94bd-8cb06b7c1155
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Location: /v1/accounts/qa-6a956e011b03
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9bd14cd5-5208-4f72-b5ef-3938f945780f","handle":"qa-6a956e011b03","displayName":"QA 6a956e011b03","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.889694755Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d5463f3f-dbf3-413c-b0e8-5508f183d17c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5463f3f-dbf3-413c-b0e8-5508f183d17c
Content-Type: application/json

--- request body ---
{"handle":"qa-d2214eefba75","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5463f3f-dbf3-413c-b0e8-5508f183d17c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a431a22-e9e1-4a94-b0f4-8abf1c3b54c9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c9ab8590-5a1b-41fb-bf9d-ef5ae4bb0790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9ab8590-5a1b-41fb-bf9d-ef5ae4bb0790
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6a956e011b03","subject":"Error contract","message":"Hi"}

--- response: 201 in 53 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9ab8590-5a1b-41fb-bf9d-ef5ae4bb0790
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
Location: /v1/conversations/cnv_7051a0df-aaa9-42d0-9b94-cccf4bc23d85
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7051a0df-aaa9-42d0-9b94-cccf4bc23d85","subject":"Error contract","status":"open","region":"eu","participants":["qa-d2214eefba75","qa-6a956e011b03"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.023147684Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-21d3ce8a-b248-4e47-bc10-9553292b099c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1874cc58-2e4f-4b98-907d-812750eddae4
X-Correlation-Id: qa-21d3ce8a-b248-4e47-bc10-9553292b099c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d2214eefba75","subject":"Probe","message":"Hi"}

--- response: 503 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21d3ce8a-b248-4e47-bc10-9553292b099c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-21d3ce8a-b248-4e47-bc10-9553292b099c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2c97b666-e40c-4032-8c95-f72d5d9382cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c97b666-e40c-4032-8c95-f72d5d9382cb
Content-Type: application/json

--- request body ---
{"handle":"qa-6a956e011b03","password":"****"}

--- response: 200 in 88 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c97b666-e40c-4032-8c95-f72d5d9382cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9bd14cd5-5208-4f72-b5ef-3938f945780f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-efbbe63e-8b8d-4ec1-9541-03f8f00bb1d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efbbe63e-8b8d-4ec1-9541-03f8f00bb1d2
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-efbbe63e-8b8d-4ec1-9541-03f8f00bb1d2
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
correlation: qa-c7b91254-498a-4945-9e15-99257f50032c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7b91254-498a-4945-9e15-99257f50032c
Content-Type: application/json

--- request body ---
{"handle":"qa-6a956e011b03","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7b91254-498a-4945-9e15-99257f50032c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c7b91254-498a-4945-9e15-99257f50032c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e7f5426-4b8d-4d1c-8f33-f4f89b81b742

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e7f5426-4b8d-4d1c-8f33-f4f89b81b742
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e7f5426-4b8d-4d1c-8f33-f4f89b81b742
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
correlation: qa-c333666a-0a8f-4450-a0e1-a70f103fae04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c333666a-0a8f-4450-a0e1-a70f103fae04
Content-Type: application/json

--- request body ---
{"handle":"qa-d2214eefba75","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c333666a-0a8f-4450-a0e1-a70f103fae04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c333666a-0a8f-4450-a0e1-a70f103fae04"}
```
