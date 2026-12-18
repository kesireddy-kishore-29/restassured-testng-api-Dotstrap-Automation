# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-9aebaf43-dc62-4ead-a8a0-de2889d3dc8d` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-2b1832af-3bd6-4386-affd-094270a3248f` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-2ede1162-7333-4352-ad5f-dfefa45d5052` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-669a6ea2-f5d2-4666-a552-c9e8f342409e` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 16 | `qa-2361b627-b433-4d27-870d-54ffa7653829` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-d526b799-1fe9-416f-852c-f9b28bcf6bc3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-7f17e768-c0b8-44ef-9490-60dddd0cb92d` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-94378925-6ab8-47ce-bb5e-76454632e43c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-755ac24b-8569-41bd-8b47-2ca112b912f5` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-d145840d-9ba4-4902-83b5-18110fe82da3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9aebaf43-dc62-4ead-a8a0-de2889d3dc8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aebaf43-dc62-4ead-a8a0-de2889d3dc8d
Content-Type: application/json

--- request body ---
{"handle":"qa-5bfe72efbc3b","displayName":"QA 5bfe72efbc3b","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9aebaf43-dc62-4ead-a8a0-de2889d3dc8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Location: /v1/accounts/qa-5bfe72efbc3b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_45efc13b-4812-4dd2-9112-037e10048f39","handle":"qa-5bfe72efbc3b","displayName":"QA 5bfe72efbc3b","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.445534517Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2b1832af-3bd6-4386-affd-094270a3248f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b1832af-3bd6-4386-affd-094270a3248f
Content-Type: application/json

--- request body ---
{"handle":"qa-a399160793df","displayName":"QA a399160793df","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b1832af-3bd6-4386-affd-094270a3248f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Location: /v1/accounts/qa-a399160793df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_799045ef-8017-48ef-8cce-4dcfce5284eb","handle":"qa-a399160793df","displayName":"QA a399160793df","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.473554999Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2ede1162-7333-4352-ad5f-dfefa45d5052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ede1162-7333-4352-ad5f-dfefa45d5052
Content-Type: application/json

--- request body ---
{"handle":"qa-5bfe72efbc3b","password":"****"}

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ede1162-7333-4352-ad5f-dfefa45d5052
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_45efc13b-4812-4dd2-9112-037e10048f39"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-669a6ea2-f5d2-4666-a552-c9e8f342409e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-669a6ea2-f5d2-4666-a552-c9e8f342409e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a399160793df","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-669a6ea2-f5d2-4666-a552-c9e8f342409e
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
Location: /v1/conversations/cnv_1e1acc2f-8c41-4fff-8b59-e382b6d48bcc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1e1acc2f-8c41-4fff-8b59-e382b6d48bcc","subject":"Error contract","status":"open","region":"eu","participants":["qa-5bfe72efbc3b","qa-a399160793df"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.529226113Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1e1acc2f-8c41-4fff-8b59-e382b6d48bcc/read
correlation: qa-2361b627-b433-4d27-870d-54ffa7653829

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: fea9aef5-8574-495d-a133-022a5de6a09d
X-Correlation-Id: qa-2361b627-b433-4d27-870d-54ffa7653829
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2361b627-b433-4d27-870d-54ffa7653829
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_1e1acc2f-8c41-4fff-8b59-e382b6d48bcc/read","correlationId":"qa-2361b627-b433-4d27-870d-54ffa7653829"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d526b799-1fe9-416f-852c-f9b28bcf6bc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d526b799-1fe9-416f-852c-f9b28bcf6bc3
Content-Type: application/json

--- request body ---
{"handle":"qa-a399160793df","password":"****"}

--- response: 200 in 54 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d526b799-1fe9-416f-852c-f9b28bcf6bc3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_799045ef-8017-48ef-8cce-4dcfce5284eb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7f17e768-c0b8-44ef-9490-60dddd0cb92d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f17e768-c0b8-44ef-9490-60dddd0cb92d
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7f17e768-c0b8-44ef-9490-60dddd0cb92d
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
correlation: qa-94378925-6ab8-47ce-bb5e-76454632e43c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94378925-6ab8-47ce-bb5e-76454632e43c
Content-Type: application/json

--- request body ---
{"handle":"qa-a399160793df","password":"****"}

--- response: 401 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94378925-6ab8-47ce-bb5e-76454632e43c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94378925-6ab8-47ce-bb5e-76454632e43c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-755ac24b-8569-41bd-8b47-2ca112b912f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-755ac24b-8569-41bd-8b47-2ca112b912f5
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-755ac24b-8569-41bd-8b47-2ca112b912f5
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
correlation: qa-d145840d-9ba4-4902-83b5-18110fe82da3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d145840d-9ba4-4902-83b5-18110fe82da3
Content-Type: application/json

--- request body ---
{"handle":"qa-5bfe72efbc3b","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d145840d-9ba4-4902-83b5-18110fe82da3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d145840d-9ba4-4902-83b5-18110fe82da3"}
```
