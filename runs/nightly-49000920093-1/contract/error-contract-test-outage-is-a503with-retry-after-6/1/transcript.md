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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-dee33072-d785-4736-ad61-deb402deca98` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-12548047-ce7e-46b7-9163-67fa4ee54f89` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-e26a9251-9b87-4c65-a465-ce56dd6c48e4` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-8145238f-9c8d-492c-ab14-c388201a92cf` |
| 5 | `POST /v1/conversations` | 503 | 28 | `qa-aced6218-a3f5-4211-93e5-926aecdfacaa` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-afb30ac9-66ce-452a-95e9-2302a8be6bc8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-3ed496c1-7eec-4075-aaa1-c5bafbb42bb9` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-0ddddd1b-45d9-4697-8dac-a4f9b891f13c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-b5d53c0b-2976-4d1b-a730-da30d1e1e695` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-505cfe5c-a21f-4561-bb3b-e86e97a21979` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dee33072-d785-4736-ad61-deb402deca98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dee33072-d785-4736-ad61-deb402deca98
Content-Type: application/json

--- request body ---
{"handle":"qa-0e668247517d","displayName":"QA 0e668247517d","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-dee33072-d785-4736-ad61-deb402deca98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-0e668247517d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a0fc973e-5c37-4f50-89a3-63604f3417b5","handle":"qa-0e668247517d","displayName":"QA 0e668247517d","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.898864574Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-12548047-ce7e-46b7-9163-67fa4ee54f89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12548047-ce7e-46b7-9163-67fa4ee54f89
Content-Type: application/json

--- request body ---
{"handle":"qa-4c66299f6d73","displayName":"QA 4c66299f6d73","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-12548047-ce7e-46b7-9163-67fa4ee54f89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Location: /v1/accounts/qa-4c66299f6d73
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bf16be5f-f4ea-4ced-b35b-8986d5c0be6f","handle":"qa-4c66299f6d73","displayName":"QA 4c66299f6d73","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.961758331Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e26a9251-9b87-4c65-a465-ce56dd6c48e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e26a9251-9b87-4c65-a465-ce56dd6c48e4
Content-Type: application/json

--- request body ---
{"handle":"qa-0e668247517d","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e26a9251-9b87-4c65-a465-ce56dd6c48e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a0fc973e-5c37-4f50-89a3-63604f3417b5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8145238f-9c8d-492c-ab14-c388201a92cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8145238f-9c8d-492c-ab14-c388201a92cf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4c66299f6d73","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8145238f-9c8d-492c-ab14-c388201a92cf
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
Location: /v1/conversations/cnv_5f669a54-6a66-40db-b32b-489463f35fa2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5f669a54-6a66-40db-b32b-489463f35fa2","subject":"Error contract","status":"open","region":"eu","participants":["qa-0e668247517d","qa-4c66299f6d73"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.038794926Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-aced6218-a3f5-4211-93e5-926aecdfacaa

--- request headers ---
Accept: application/json
X-Fault-Key: 3d32882c-2b6d-432a-9e24-1af07e3cd8a0
X-Fault: unavailable-once
X-Correlation-Id: qa-aced6218-a3f5-4211-93e5-926aecdfacaa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0e668247517d","subject":"Probe","message":"Hi"}

--- response: 503 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aced6218-a3f5-4211-93e5-926aecdfacaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-aced6218-a3f5-4211-93e5-926aecdfacaa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-afb30ac9-66ce-452a-95e9-2302a8be6bc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afb30ac9-66ce-452a-95e9-2302a8be6bc8
Content-Type: application/json

--- request body ---
{"handle":"qa-4c66299f6d73","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-afb30ac9-66ce-452a-95e9-2302a8be6bc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bf16be5f-f4ea-4ced-b35b-8986d5c0be6f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ed496c1-7eec-4075-aaa1-c5bafbb42bb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ed496c1-7eec-4075-aaa1-c5bafbb42bb9
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ed496c1-7eec-4075-aaa1-c5bafbb42bb9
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
correlation: qa-0ddddd1b-45d9-4697-8dac-a4f9b891f13c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ddddd1b-45d9-4697-8dac-a4f9b891f13c
Content-Type: application/json

--- request body ---
{"handle":"qa-4c66299f6d73","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ddddd1b-45d9-4697-8dac-a4f9b891f13c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ddddd1b-45d9-4697-8dac-a4f9b891f13c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b5d53c0b-2976-4d1b-a730-da30d1e1e695

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5d53c0b-2976-4d1b-a730-da30d1e1e695
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b5d53c0b-2976-4d1b-a730-da30d1e1e695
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
correlation: qa-505cfe5c-a21f-4561-bb3b-e86e97a21979

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-505cfe5c-a21f-4561-bb3b-e86e97a21979
Content-Type: application/json

--- request body ---
{"handle":"qa-0e668247517d","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-505cfe5c-a21f-4561-bb3b-e86e97a21979
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-505cfe5c-a21f-4561-bb3b-e86e97a21979"}
```
