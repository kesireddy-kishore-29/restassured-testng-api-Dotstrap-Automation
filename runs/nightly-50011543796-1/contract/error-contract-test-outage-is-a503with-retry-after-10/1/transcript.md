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
| 1 | `POST /v1/accounts` | 201 | 65 | `qa-4d7738f5-1938-4aa4-b8ae-0239b278b498` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-144bb9ed-a2ef-4862-997e-cf5fe9919e8e` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-6ab49d1a-ca81-4889-a3b0-4546f025e656` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-559930f4-a37e-4bd4-aa8c-1bd1e65d0f5a` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 25 | `qa-40813b37-53b8-45da-af16-f9602afbbf89` |
| 6 | `POST /v1/auth/token` | 200 | 79 | `qa-2829e861-2f87-4563-b138-8d048d9b369e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-db8615d9-fe32-4a29-9302-fddc8c791d07` |
| 8 | `POST /v1/auth/token` | 401 | 35 | `qa-b7d1b809-c650-441f-a3f6-4eb0c72bf19c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-3633bb37-3e74-435f-b41b-54f28f4bb05b` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-ba6081fc-eae1-406d-b9e2-a868c53319e0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4d7738f5-1938-4aa4-b8ae-0239b278b498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d7738f5-1938-4aa4-b8ae-0239b278b498
Content-Type: application/json

--- request body ---
{"handle":"qa-46525c0f7e11","displayName":"QA 46525c0f7e11","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d7738f5-1938-4aa4-b8ae-0239b278b498
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Location: /v1/accounts/qa-46525c0f7e11
X-Served-Region: eu
Content-Length: 181

{"id":"acc_743e4641-8dac-4589-a8a4-ea66a4eaf934","handle":"qa-46525c0f7e11","displayName":"QA 46525c0f7e11","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.392113246Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-144bb9ed-a2ef-4862-997e-cf5fe9919e8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-144bb9ed-a2ef-4862-997e-cf5fe9919e8e
Content-Type: application/json

--- request body ---
{"handle":"qa-75b633fb02e0","displayName":"QA 75b633fb02e0","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-144bb9ed-a2ef-4862-997e-cf5fe9919e8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Location: /v1/accounts/qa-75b633fb02e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_12002a40-be5c-4933-860c-9dc5226d769e","handle":"qa-75b633fb02e0","displayName":"QA 75b633fb02e0","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.481618769Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6ab49d1a-ca81-4889-a3b0-4546f025e656

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ab49d1a-ca81-4889-a3b0-4546f025e656
Content-Type: application/json

--- request body ---
{"handle":"qa-46525c0f7e11","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ab49d1a-ca81-4889-a3b0-4546f025e656
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_743e4641-8dac-4589-a8a4-ea66a4eaf934"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-559930f4-a37e-4bd4-aa8c-1bd1e65d0f5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-559930f4-a37e-4bd4-aa8c-1bd1e65d0f5a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-75b633fb02e0","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-559930f4-a37e-4bd4-aa8c-1bd1e65d0f5a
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
Location: /v1/conversations/cnv_2375dc87-25f5-4c29-a9c0-54cc344c3e50
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2375dc87-25f5-4c29-a9c0-54cc344c3e50","subject":"Error contract","status":"open","region":"eu","participants":["qa-46525c0f7e11","qa-75b633fb02e0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.568850287Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_2375dc87-25f5-4c29-a9c0-54cc344c3e50/messages
correlation: qa-40813b37-53b8-45da-af16-f9602afbbf89

--- request headers ---
Accept: application/json
X-Fault-Key: 603dbc72-eb26-4262-8fc3-62516cfe5941
X-Fault: unavailable-once
X-Correlation-Id: qa-40813b37-53b8-45da-af16-f9602afbbf89
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 25 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40813b37-53b8-45da-af16-f9602afbbf89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_2375dc87-25f5-4c29-a9c0-54cc344c3e50/messages","correlationId":"qa-40813b37-53b8-45da-af16-f9602afbbf89"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2829e861-2f87-4563-b138-8d048d9b369e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2829e861-2f87-4563-b138-8d048d9b369e
Content-Type: application/json

--- request body ---
{"handle":"qa-75b633fb02e0","password":"****"}

--- response: 200 in 79 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2829e861-2f87-4563-b138-8d048d9b369e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_12002a40-be5c-4933-860c-9dc5226d769e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db8615d9-fe32-4a29-9302-fddc8c791d07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db8615d9-fe32-4a29-9302-fddc8c791d07
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db8615d9-fe32-4a29-9302-fddc8c791d07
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
correlation: qa-b7d1b809-c650-441f-a3f6-4eb0c72bf19c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7d1b809-c650-441f-a3f6-4eb0c72bf19c
Content-Type: application/json

--- request body ---
{"handle":"qa-75b633fb02e0","password":"****"}

--- response: 401 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7d1b809-c650-441f-a3f6-4eb0c72bf19c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b7d1b809-c650-441f-a3f6-4eb0c72bf19c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3633bb37-3e74-435f-b41b-54f28f4bb05b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3633bb37-3e74-435f-b41b-54f28f4bb05b
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3633bb37-3e74-435f-b41b-54f28f4bb05b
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
correlation: qa-ba6081fc-eae1-406d-b9e2-a868c53319e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba6081fc-eae1-406d-b9e2-a868c53319e0
Content-Type: application/json

--- request body ---
{"handle":"qa-46525c0f7e11","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba6081fc-eae1-406d-b9e2-a868c53319e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba6081fc-eae1-406d-b9e2-a868c53319e0"}
```
