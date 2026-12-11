# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-b41c8ce2-98fd-4379-9387-3cbada71f47d` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-09de4e94-83fd-4275-a5e6-480e19ebd96d` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-5705348e-d2e6-4952-80ce-558ff355be27` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-762ca34e-0b9d-49b0-a487-9479ababdf6a` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 17 | `qa-247b1d90-6639-4972-b26e-139b8fbfc466` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-12befc01-6129-4bd1-94df-5f9d18361136` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-c3c92e02-2590-48d6-8c7f-f82c81244678` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-7b4ffbe5-366a-4584-8b4d-6dbc7a41dffe` |
| 9 | `DELETE /v1/accounts/me` | 204 | 46 | `qa-a7a2b761-0ce7-48b9-8d6f-af2f6d3f052c` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-70427665-db6a-408a-b0b3-e9bfb23c6fd7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b41c8ce2-98fd-4379-9387-3cbada71f47d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b41c8ce2-98fd-4379-9387-3cbada71f47d
Content-Type: application/json

--- request body ---
{"handle":"qa-19d9ab188327","displayName":"QA 19d9ab188327","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b41c8ce2-98fd-4379-9387-3cbada71f47d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Location: /v1/accounts/qa-19d9ab188327
X-Served-Region: eu
Content-Length: 181

{"id":"acc_33b5b338-a85c-432f-a241-8184ec30a80c","handle":"qa-19d9ab188327","displayName":"QA 19d9ab188327","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.205300270Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-09de4e94-83fd-4275-a5e6-480e19ebd96d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09de4e94-83fd-4275-a5e6-480e19ebd96d
Content-Type: application/json

--- request body ---
{"handle":"qa-7aa260d387ea","displayName":"QA 7aa260d387ea","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-09de4e94-83fd-4275-a5e6-480e19ebd96d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Location: /v1/accounts/qa-7aa260d387ea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8fa45e32-44b8-485f-a6f9-dada0f0edcd2","handle":"qa-7aa260d387ea","displayName":"QA 7aa260d387ea","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.237568339Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5705348e-d2e6-4952-80ce-558ff355be27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5705348e-d2e6-4952-80ce-558ff355be27
Content-Type: application/json

--- request body ---
{"handle":"qa-19d9ab188327","password":"****"}

--- response: 200 in 41 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-5705348e-d2e6-4952-80ce-558ff355be27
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_33b5b338-a85c-432f-a241-8184ec30a80c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-762ca34e-0b9d-49b0-a487-9479ababdf6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-762ca34e-0b9d-49b0-a487-9479ababdf6a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7aa260d387ea","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-762ca34e-0b9d-49b0-a487-9479ababdf6a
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
Location: /v1/conversations/cnv_f692cd9b-b46e-4a86-8163-90a31f2078e1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f692cd9b-b46e-4a86-8163-90a31f2078e1","subject":"Error contract","status":"open","region":"eu","participants":["qa-19d9ab188327","qa-7aa260d387ea"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.337333411Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f692cd9b-b46e-4a86-8163-90a31f2078e1/messages
correlation: qa-247b1d90-6639-4972-b26e-139b8fbfc466

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-247b1d90-6639-4972-b26e-139b8fbfc466
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-247b1d90-6639-4972-b26e-139b8fbfc466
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_f692cd9b-b46e-4a86-8163-90a31f2078e1/messages","correlationId":"qa-247b1d90-6639-4972-b26e-139b8fbfc466","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-12befc01-6129-4bd1-94df-5f9d18361136

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12befc01-6129-4bd1-94df-5f9d18361136
Content-Type: application/json

--- request body ---
{"handle":"qa-7aa260d387ea","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-12befc01-6129-4bd1-94df-5f9d18361136
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8fa45e32-44b8-485f-a6f9-dada0f0edcd2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3c92e02-2590-48d6-8c7f-f82c81244678

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3c92e02-2590-48d6-8c7f-f82c81244678
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3c92e02-2590-48d6-8c7f-f82c81244678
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
correlation: qa-7b4ffbe5-366a-4584-8b4d-6dbc7a41dffe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b4ffbe5-366a-4584-8b4d-6dbc7a41dffe
Content-Type: application/json

--- request body ---
{"handle":"qa-7aa260d387ea","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b4ffbe5-366a-4584-8b4d-6dbc7a41dffe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7b4ffbe5-366a-4584-8b4d-6dbc7a41dffe"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a7a2b761-0ce7-48b9-8d6f-af2f6d3f052c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7a2b761-0ce7-48b9-8d6f-af2f6d3f052c
Content-Type: application/json

--- response: 204 in 46 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a7a2b761-0ce7-48b9-8d6f-af2f6d3f052c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-70427665-db6a-408a-b0b3-e9bfb23c6fd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70427665-db6a-408a-b0b3-e9bfb23c6fd7
Content-Type: application/json

--- request body ---
{"handle":"qa-19d9ab188327","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70427665-db6a-408a-b0b3-e9bfb23c6fd7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-70427665-db6a-408a-b0b3-e9bfb23c6fd7"}
```
