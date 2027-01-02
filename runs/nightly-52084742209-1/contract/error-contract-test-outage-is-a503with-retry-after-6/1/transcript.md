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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-64d783ee-c650-48c0-b059-9acf36287f8d` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-d700773f-a4ea-460c-abe9-837496bbd0a6` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-28e0f206-60f5-4d99-b946-41f110bdad07` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-a65907aa-096f-4af9-af83-cd9c51ba5f6a` |
| 5 | `POST /v1/conversations` | 503 | 25 | `qa-de63deb7-67ab-4898-9ef0-5f1b1e62e887` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-174cbb43-5749-43aa-8d57-f1dda72129cb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-61b93603-0c96-40a1-8387-9bf64b898e51` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-9aab6d7a-b064-4c65-86fb-3e92345e3454` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-5f98f8c6-b700-4898-9128-0cfe8b6458b1` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-fce626f5-95be-4a4d-b300-7316e0c69a0c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-64d783ee-c650-48c0-b059-9acf36287f8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64d783ee-c650-48c0-b059-9acf36287f8d
Content-Type: application/json

--- request body ---
{"handle":"qa-f0e7b6c0f6ef","displayName":"QA f0e7b6c0f6ef","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-64d783ee-c650-48c0-b059-9acf36287f8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 9
Location: /v1/accounts/qa-f0e7b6c0f6ef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e021297-38bf-442a-ad20-0e3dec62b175","handle":"qa-f0e7b6c0f6ef","displayName":"QA f0e7b6c0f6ef","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.528439699Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d700773f-a4ea-460c-abe9-837496bbd0a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d700773f-a4ea-460c-abe9-837496bbd0a6
Content-Type: application/json

--- request body ---
{"handle":"qa-1f4d8aacce1b","displayName":"QA 1f4d8aacce1b","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d700773f-a4ea-460c-abe9-837496bbd0a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 9
Location: /v1/accounts/qa-1f4d8aacce1b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ca02bd6-7ba1-4870-92e3-ea5da3cca092","handle":"qa-1f4d8aacce1b","displayName":"QA 1f4d8aacce1b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.555749508Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-28e0f206-60f5-4d99-b946-41f110bdad07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28e0f206-60f5-4d99-b946-41f110bdad07
Content-Type: application/json

--- request body ---
{"handle":"qa-f0e7b6c0f6ef","password":"****"}

--- response: 200 in 38 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-28e0f206-60f5-4d99-b946-41f110bdad07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e021297-38bf-442a-ad20-0e3dec62b175"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a65907aa-096f-4af9-af83-cd9c51ba5f6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a65907aa-096f-4af9-af83-cd9c51ba5f6a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1f4d8aacce1b","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-a65907aa-096f-4af9-af83-cd9c51ba5f6a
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
Location: /v1/conversations/cnv_3542d087-6791-4474-b63a-3d1d9dbe6219
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3542d087-6791-4474-b63a-3d1d9dbe6219","subject":"Error contract","status":"open","region":"eu","participants":["qa-f0e7b6c0f6ef","qa-1f4d8aacce1b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.645523819Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-de63deb7-67ab-4898-9ef0-5f1b1e62e887

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 2a910e2b-10d3-4792-a66e-e313caf2ea65
X-Correlation-Id: qa-de63deb7-67ab-4898-9ef0-5f1b1e62e887
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f0e7b6c0f6ef","subject":"Probe","message":"Hi"}

--- response: 503 in 25 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de63deb7-67ab-4898-9ef0-5f1b1e62e887
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-de63deb7-67ab-4898-9ef0-5f1b1e62e887"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-174cbb43-5749-43aa-8d57-f1dda72129cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-174cbb43-5749-43aa-8d57-f1dda72129cb
Content-Type: application/json

--- request body ---
{"handle":"qa-1f4d8aacce1b","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-174cbb43-5749-43aa-8d57-f1dda72129cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ca02bd6-7ba1-4870-92e3-ea5da3cca092"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-61b93603-0c96-40a1-8387-9bf64b898e51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61b93603-0c96-40a1-8387-9bf64b898e51
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-61b93603-0c96-40a1-8387-9bf64b898e51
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
correlation: qa-9aab6d7a-b064-4c65-86fb-3e92345e3454

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aab6d7a-b064-4c65-86fb-3e92345e3454
Content-Type: application/json

--- request body ---
{"handle":"qa-1f4d8aacce1b","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9aab6d7a-b064-4c65-86fb-3e92345e3454
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9aab6d7a-b064-4c65-86fb-3e92345e3454"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f98f8c6-b700-4898-9128-0cfe8b6458b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f98f8c6-b700-4898-9128-0cfe8b6458b1
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f98f8c6-b700-4898-9128-0cfe8b6458b1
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
correlation: qa-fce626f5-95be-4a4d-b300-7316e0c69a0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fce626f5-95be-4a4d-b300-7316e0c69a0c
Content-Type: application/json

--- request body ---
{"handle":"qa-f0e7b6c0f6ef","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fce626f5-95be-4a4d-b300-7316e0c69a0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fce626f5-95be-4a4d-b300-7316e0c69a0c"}
```
