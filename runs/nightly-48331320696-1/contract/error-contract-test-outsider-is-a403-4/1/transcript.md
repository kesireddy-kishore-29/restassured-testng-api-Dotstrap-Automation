# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-5bef19ac-16d2-4a10-8e73-f53217d204b4` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-10871935-bbb9-43d1-910c-a7c85c12e16c` |
| 3 | `POST /v1/accounts` | 201 | 27 | `qa-f671ebd7-a56d-41e5-a4e0-6668c8073031` |
| 4 | `POST /v1/auth/token` | 200 | 9 | `qa-6cc2eaa4-8739-4759-9d66-9802b7a1a9c2` |
| 5 | `POST /v1/conversations` | 201 | 11 | `qa-5c66bd62-9a1d-4f8f-af3c-5648de6dbd86` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-57498214-5f10-43c5-942f-4cfc3c8d71b5` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 6 | `qa-b93b1307-75a0-499d-9f15-c94a65de4a63` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-0039053f-1286-4245-8c52-6545530b6e58` |
| 9 | `POST /v1/auth/token` | 401 | 16 | `qa-a99464cc-4d40-4b1d-afd5-4b6aaa67692a` |
| 10 | `POST /v1/auth/token` | 200 | 38 | `qa-07b31ed1-5351-4261-90d1-349f5449fa1b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-be222840-09e2-4ce8-9b3d-69097558d0e8` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-b261902d-44d5-4539-a726-4ef151e945c6` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-bcb05c49-e9b0-4d26-b893-b529a0aa2b5d` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-19218380-3c8d-46c8-85d9-28b390bf9878` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bef19ac-16d2-4a10-8e73-f53217d204b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bef19ac-16d2-4a10-8e73-f53217d204b4
Content-Type: application/json

--- request body ---
{"handle":"qa-35c7d778d7be","displayName":"QA 35c7d778d7be","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bef19ac-16d2-4a10-8e73-f53217d204b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Location: /v1/accounts/qa-35c7d778d7be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f6b8372-26a9-4ddc-b055-8ab77014b36c","handle":"qa-35c7d778d7be","displayName":"QA 35c7d778d7be","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.291427128Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-10871935-bbb9-43d1-910c-a7c85c12e16c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10871935-bbb9-43d1-910c-a7c85c12e16c
Content-Type: application/json

--- request body ---
{"handle":"qa-ed605840ba1e","displayName":"QA ed605840ba1e","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-10871935-bbb9-43d1-910c-a7c85c12e16c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Location: /v1/accounts/qa-ed605840ba1e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0714fea1-db62-4884-af24-e00c00881e50","handle":"qa-ed605840ba1e","displayName":"QA ed605840ba1e","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.355187419Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f671ebd7-a56d-41e5-a4e0-6668c8073031

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f671ebd7-a56d-41e5-a4e0-6668c8073031
Content-Type: application/json

--- request body ---
{"handle":"qa-2d889667d6e4","displayName":"QA 2d889667d6e4","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f671ebd7-a56d-41e5-a4e0-6668c8073031
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Location: /v1/accounts/qa-2d889667d6e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2453b449-9db7-43c3-a4de-c9044c20d9c7","handle":"qa-2d889667d6e4","displayName":"QA 2d889667d6e4","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.386707034Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-6cc2eaa4-8739-4759-9d66-9802b7a1a9c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cc2eaa4-8739-4759-9d66-9802b7a1a9c2
Content-Type: application/json

--- request body ---
{"handle":"qa-35c7d778d7be","password":"****"}

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cc2eaa4-8739-4759-9d66-9802b7a1a9c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f6b8372-26a9-4ddc-b055-8ab77014b36c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5c66bd62-9a1d-4f8f-af3c-5648de6dbd86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c66bd62-9a1d-4f8f-af3c-5648de6dbd86
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ed605840ba1e","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c66bd62-9a1d-4f8f-af3c-5648de6dbd86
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
Location: /v1/conversations/cnv_b7a9caf4-5d54-48e8-b822-b2ba9064b636
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b7a9caf4-5d54-48e8-b822-b2ba9064b636","subject":"Error contract","status":"open","region":"eu","participants":["qa-35c7d778d7be","qa-ed605840ba1e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.428196828Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-57498214-5f10-43c5-942f-4cfc3c8d71b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57498214-5f10-43c5-942f-4cfc3c8d71b5
Content-Type: application/json

--- request body ---
{"handle":"qa-2d889667d6e4","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-57498214-5f10-43c5-942f-4cfc3c8d71b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2453b449-9db7-43c3-a4de-c9044c20d9c7"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_b7a9caf4-5d54-48e8-b822-b2ba9064b636/close
correlation: qa-b93b1307-75a0-499d-9f15-c94a65de4a63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b93b1307-75a0-499d-9f15-c94a65de4a63
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b93b1307-75a0-499d-9f15-c94a65de4a63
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_b7a9caf4-5d54-48e8-b822-b2ba9064b636/close","correlationId":"qa-b93b1307-75a0-499d-9f15-c94a65de4a63"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0039053f-1286-4245-8c52-6545530b6e58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0039053f-1286-4245-8c52-6545530b6e58
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0039053f-1286-4245-8c52-6545530b6e58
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a99464cc-4d40-4b1d-afd5-4b6aaa67692a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a99464cc-4d40-4b1d-afd5-4b6aaa67692a
Content-Type: application/json

--- request body ---
{"handle":"qa-2d889667d6e4","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a99464cc-4d40-4b1d-afd5-4b6aaa67692a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a99464cc-4d40-4b1d-afd5-4b6aaa67692a"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-07b31ed1-5351-4261-90d1-349f5449fa1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07b31ed1-5351-4261-90d1-349f5449fa1b
Content-Type: application/json

--- request body ---
{"handle":"qa-ed605840ba1e","password":"****"}

--- response: 200 in 38 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-07b31ed1-5351-4261-90d1-349f5449fa1b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0714fea1-db62-4884-af24-e00c00881e50"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be222840-09e2-4ce8-9b3d-69097558d0e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be222840-09e2-4ce8-9b3d-69097558d0e8
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be222840-09e2-4ce8-9b3d-69097558d0e8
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-b261902d-44d5-4539-a726-4ef151e945c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b261902d-44d5-4539-a726-4ef151e945c6
Content-Type: application/json

--- request body ---
{"handle":"qa-ed605840ba1e","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b261902d-44d5-4539-a726-4ef151e945c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b261902d-44d5-4539-a726-4ef151e945c6"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bcb05c49-e9b0-4d26-b893-b529a0aa2b5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcb05c49-e9b0-4d26-b893-b529a0aa2b5d
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bcb05c49-e9b0-4d26-b893-b529a0aa2b5d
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-19218380-3c8d-46c8-85d9-28b390bf9878

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19218380-3c8d-46c8-85d9-28b390bf9878
Content-Type: application/json

--- request body ---
{"handle":"qa-35c7d778d7be","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19218380-3c8d-46c8-85d9-28b390bf9878
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19218380-3c8d-46c8-85d9-28b390bf9878"}
```
