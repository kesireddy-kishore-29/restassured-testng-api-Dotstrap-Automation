# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-b22cfaf7-a477-477f-bb5f-8fb0eaa1e21a` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-6154c300-0b69-4118-80e7-1bf898392497` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-6cec828d-9b55-46fc-b7b2-c11382bcf39e` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-06080cc4-0fa8-414a-8ccf-f58b29b1337e` |
| 5 | `GET /v1/credits/ledger` | 503 | 15 | `qa-879bcf54-2a6c-4375-971b-2e733dec51a3` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-ec5d33e9-a3d6-4e28-b38b-ad089e34d647` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-97b19c13-218b-4b78-ae63-af2d0525c69b` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-b4e487bd-626d-45cd-979c-51216f1be1e4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-d49abe2c-b1fc-468b-8ca5-6920c96c46e7` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-25106cd8-36b6-485f-b3c8-7a24974638c2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b22cfaf7-a477-477f-bb5f-8fb0eaa1e21a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b22cfaf7-a477-477f-bb5f-8fb0eaa1e21a
Content-Type: application/json

--- request body ---
{"handle":"qa-e755b9c8efa0","displayName":"QA e755b9c8efa0","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-b22cfaf7-a477-477f-bb5f-8fb0eaa1e21a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 6
Location: /v1/accounts/qa-e755b9c8efa0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60ff912b-2774-44cf-a8d5-1988ac5abc7e","handle":"qa-e755b9c8efa0","displayName":"QA e755b9c8efa0","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.961925291Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6154c300-0b69-4118-80e7-1bf898392497

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6154c300-0b69-4118-80e7-1bf898392497
Content-Type: application/json

--- request body ---
{"handle":"qa-486ab541192f","displayName":"QA 486ab541192f","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6154c300-0b69-4118-80e7-1bf898392497
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Location: /v1/accounts/qa-486ab541192f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e3e2dfd-050b-451f-b6b2-d7a57ecc81a6","handle":"qa-486ab541192f","displayName":"QA 486ab541192f","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.017341445Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6cec828d-9b55-46fc-b7b2-c11382bcf39e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cec828d-9b55-46fc-b7b2-c11382bcf39e
Content-Type: application/json

--- request body ---
{"handle":"qa-e755b9c8efa0","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cec828d-9b55-46fc-b7b2-c11382bcf39e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60ff912b-2774-44cf-a8d5-1988ac5abc7e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-06080cc4-0fa8-414a-8ccf-f58b29b1337e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06080cc4-0fa8-414a-8ccf-f58b29b1337e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-486ab541192f","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-06080cc4-0fa8-414a-8ccf-f58b29b1337e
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
Location: /v1/conversations/cnv_ea378fc2-3752-4f2a-af58-e1aeba12a86b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ea378fc2-3752-4f2a-af58-e1aeba12a86b","subject":"Error contract","status":"open","region":"eu","participants":["qa-e755b9c8efa0","qa-486ab541192f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.102716906Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-879bcf54-2a6c-4375-971b-2e733dec51a3

--- request headers ---
Accept: application/json
X-Fault-Key: 8e1c8131-ef6d-405d-ac96-fef82a121227
X-Fault: unavailable-once
X-Correlation-Id: qa-879bcf54-2a6c-4375-971b-2e733dec51a3
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-879bcf54-2a6c-4375-971b-2e733dec51a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-879bcf54-2a6c-4375-971b-2e733dec51a3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ec5d33e9-a3d6-4e28-b38b-ad089e34d647

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec5d33e9-a3d6-4e28-b38b-ad089e34d647
Content-Type: application/json

--- request body ---
{"handle":"qa-486ab541192f","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec5d33e9-a3d6-4e28-b38b-ad089e34d647
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e3e2dfd-050b-451f-b6b2-d7a57ecc81a6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97b19c13-218b-4b78-ae63-af2d0525c69b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97b19c13-218b-4b78-ae63-af2d0525c69b
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97b19c13-218b-4b78-ae63-af2d0525c69b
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
correlation: qa-b4e487bd-626d-45cd-979c-51216f1be1e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4e487bd-626d-45cd-979c-51216f1be1e4
Content-Type: application/json

--- request body ---
{"handle":"qa-486ab541192f","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4e487bd-626d-45cd-979c-51216f1be1e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4e487bd-626d-45cd-979c-51216f1be1e4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d49abe2c-b1fc-468b-8ca5-6920c96c46e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d49abe2c-b1fc-468b-8ca5-6920c96c46e7
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d49abe2c-b1fc-468b-8ca5-6920c96c46e7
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
correlation: qa-25106cd8-36b6-485f-b3c8-7a24974638c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25106cd8-36b6-485f-b3c8-7a24974638c2
Content-Type: application/json

--- request body ---
{"handle":"qa-e755b9c8efa0","password":"****"}

--- response: 401 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25106cd8-36b6-485f-b3c8-7a24974638c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25106cd8-36b6-485f-b3c8-7a24974638c2"}
```
