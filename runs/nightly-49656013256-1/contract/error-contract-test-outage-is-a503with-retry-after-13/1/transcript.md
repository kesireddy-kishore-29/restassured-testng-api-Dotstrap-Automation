# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-2c83b896-67c1-4c36-8279-d30c4657eb37` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-78021a9d-55a8-47ba-9842-e5eb77f8a961` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-b6acf26b-7744-4e54-a58b-cef800c85b50` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-8cbf9760-d43d-44a7-bbda-0dce345541b2` |
| 5 | `GET /v1/credits/balance` | 503 | 17 | `qa-3decfe2e-8d5b-452f-a11f-450ed0541965` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-73250c20-473d-4999-a8bd-ed64b7b2c9fb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-9e402c3f-3329-4b7a-8787-31821557ddd9` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-d31e1a03-a751-4dbf-9d9b-0d4de664900d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-9567590d-aec1-4465-a7fc-1ce91e1dc8f2` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-4a5ee6c1-1465-49ee-8897-98ce2a3aef13` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2c83b896-67c1-4c36-8279-d30c4657eb37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c83b896-67c1-4c36-8279-d30c4657eb37
Content-Type: application/json

--- request body ---
{"handle":"qa-143bd8414d07","displayName":"QA 143bd8414d07","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c83b896-67c1-4c36-8279-d30c4657eb37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Location: /v1/accounts/qa-143bd8414d07
X-Served-Region: eu
Content-Length: 181

{"id":"acc_80f40741-d831-4091-8425-ace2752e3fed","handle":"qa-143bd8414d07","displayName":"QA 143bd8414d07","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.664250129Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-78021a9d-55a8-47ba-9842-e5eb77f8a961

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78021a9d-55a8-47ba-9842-e5eb77f8a961
Content-Type: application/json

--- request body ---
{"handle":"qa-a66d033cd51f","displayName":"QA a66d033cd51f","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-78021a9d-55a8-47ba-9842-e5eb77f8a961
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Location: /v1/accounts/qa-a66d033cd51f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e3206a9-3c8c-49a2-9124-c45179ab0849","handle":"qa-a66d033cd51f","displayName":"QA a66d033cd51f","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.738658885Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b6acf26b-7744-4e54-a58b-cef800c85b50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6acf26b-7744-4e54-a58b-cef800c85b50
Content-Type: application/json

--- request body ---
{"handle":"qa-143bd8414d07","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6acf26b-7744-4e54-a58b-cef800c85b50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_80f40741-d831-4091-8425-ace2752e3fed"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8cbf9760-d43d-44a7-bbda-0dce345541b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cbf9760-d43d-44a7-bbda-0dce345541b2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a66d033cd51f","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cbf9760-d43d-44a7-bbda-0dce345541b2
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
Location: /v1/conversations/cnv_874a272b-0566-4527-bf87-d27b13593d87
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_874a272b-0566-4527-bf87-d27b13593d87","subject":"Error contract","status":"open","region":"eu","participants":["qa-143bd8414d07","qa-a66d033cd51f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.831208564Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-3decfe2e-8d5b-452f-a11f-450ed0541965

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ecf6997b-ca5f-4a10-bbfc-c344b0c40d61
X-Correlation-Id: qa-3decfe2e-8d5b-452f-a11f-450ed0541965
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3decfe2e-8d5b-452f-a11f-450ed0541965
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-3decfe2e-8d5b-452f-a11f-450ed0541965"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-73250c20-473d-4999-a8bd-ed64b7b2c9fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73250c20-473d-4999-a8bd-ed64b7b2c9fb
Content-Type: application/json

--- request body ---
{"handle":"qa-a66d033cd51f","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-73250c20-473d-4999-a8bd-ed64b7b2c9fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e3206a9-3c8c-49a2-9124-c45179ab0849"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e402c3f-3329-4b7a-8787-31821557ddd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e402c3f-3329-4b7a-8787-31821557ddd9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e402c3f-3329-4b7a-8787-31821557ddd9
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
correlation: qa-d31e1a03-a751-4dbf-9d9b-0d4de664900d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d31e1a03-a751-4dbf-9d9b-0d4de664900d
Content-Type: application/json

--- request body ---
{"handle":"qa-a66d033cd51f","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d31e1a03-a751-4dbf-9d9b-0d4de664900d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d31e1a03-a751-4dbf-9d9b-0d4de664900d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9567590d-aec1-4465-a7fc-1ce91e1dc8f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9567590d-aec1-4465-a7fc-1ce91e1dc8f2
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9567590d-aec1-4465-a7fc-1ce91e1dc8f2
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
correlation: qa-4a5ee6c1-1465-49ee-8897-98ce2a3aef13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a5ee6c1-1465-49ee-8897-98ce2a3aef13
Content-Type: application/json

--- request body ---
{"handle":"qa-143bd8414d07","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a5ee6c1-1465-49ee-8897-98ce2a3aef13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4a5ee6c1-1465-49ee-8897-98ce2a3aef13"}
```
