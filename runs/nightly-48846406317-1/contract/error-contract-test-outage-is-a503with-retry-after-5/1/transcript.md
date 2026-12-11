# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 73 | `qa-8d93ec27-87a7-42d8-8e1e-d739e5ee91c9` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-ef436fa8-3580-4411-a2b3-6fd2799e3245` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-d6c81f2a-9fd5-4745-ba1b-1a558ecba81e` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-c809f4fc-06f0-4e69-8b51-af1f19fc29f4` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 24 | `qa-8c0dd5d4-f9df-483a-b45a-5d30df115585` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-73060716-07ac-4b05-9a8e-0cf3173102a2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f6ea3083-9495-4ad5-b701-2dc8f994e6f5` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-fc71ca58-7eb5-49b1-a827-36b82b124f98` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-059852e7-2d91-4bc0-b25f-cfab8d070282` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-23cac5c2-69ca-4ee0-ba89-cfb79ecfe993` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8d93ec27-87a7-42d8-8e1e-d739e5ee91c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d93ec27-87a7-42d8-8e1e-d739e5ee91c9
Content-Type: application/json

--- request body ---
{"handle":"qa-1aa0566487c6","displayName":"QA 1aa0566487c6","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d93ec27-87a7-42d8-8e1e-d739e5ee91c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Location: /v1/accounts/qa-1aa0566487c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3b221af-a035-4a44-8e7a-41d7a8b245eb","handle":"qa-1aa0566487c6","displayName":"QA 1aa0566487c6","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.396741796Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ef436fa8-3580-4411-a2b3-6fd2799e3245

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef436fa8-3580-4411-a2b3-6fd2799e3245
Content-Type: application/json

--- request body ---
{"handle":"qa-fd9903f4f027","displayName":"QA fd9903f4f027","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef436fa8-3580-4411-a2b3-6fd2799e3245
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
Location: /v1/accounts/qa-fd9903f4f027
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d8c47eb-2758-4714-80cd-3d39f78359d7","handle":"qa-fd9903f4f027","displayName":"QA fd9903f4f027","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.443295010Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d6c81f2a-9fd5-4745-ba1b-1a558ecba81e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6c81f2a-9fd5-4745-ba1b-1a558ecba81e
Content-Type: application/json

--- request body ---
{"handle":"qa-1aa0566487c6","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6c81f2a-9fd5-4745-ba1b-1a558ecba81e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3b221af-a035-4a44-8e7a-41d7a8b245eb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c809f4fc-06f0-4e69-8b51-af1f19fc29f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c809f4fc-06f0-4e69-8b51-af1f19fc29f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fd9903f4f027","subject":"Error contract","message":"Hi"}

--- response: 201 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c809f4fc-06f0-4e69-8b51-af1f19fc29f4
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
Location: /v1/conversations/cnv_9c3ef1b8-fe7f-41db-9b78-0d1c4615f281
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9c3ef1b8-fe7f-41db-9b78-0d1c4615f281","subject":"Error contract","status":"open","region":"eu","participants":["qa-1aa0566487c6","qa-fd9903f4f027"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.513909201Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-1aa0566487c6
correlation: qa-8c0dd5d4-f9df-483a-b45a-5d30df115585

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b99d9cbc-0b49-43d4-82b2-ccd6217fd04f
X-Correlation-Id: qa-8c0dd5d4-f9df-483a-b45a-5d30df115585
Content-Type: application/json

--- response: 503 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c0dd5d4-f9df-483a-b45a-5d30df115585
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-1aa0566487c6","correlationId":"qa-8c0dd5d4-f9df-483a-b45a-5d30df115585"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-73060716-07ac-4b05-9a8e-0cf3173102a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73060716-07ac-4b05-9a8e-0cf3173102a2
Content-Type: application/json

--- request body ---
{"handle":"qa-fd9903f4f027","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-73060716-07ac-4b05-9a8e-0cf3173102a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d8c47eb-2758-4714-80cd-3d39f78359d7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6ea3083-9495-4ad5-b701-2dc8f994e6f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6ea3083-9495-4ad5-b701-2dc8f994e6f5
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6ea3083-9495-4ad5-b701-2dc8f994e6f5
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
correlation: qa-fc71ca58-7eb5-49b1-a827-36b82b124f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc71ca58-7eb5-49b1-a827-36b82b124f98
Content-Type: application/json

--- request body ---
{"handle":"qa-fd9903f4f027","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc71ca58-7eb5-49b1-a827-36b82b124f98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc71ca58-7eb5-49b1-a827-36b82b124f98"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-059852e7-2d91-4bc0-b25f-cfab8d070282

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-059852e7-2d91-4bc0-b25f-cfab8d070282
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-059852e7-2d91-4bc0-b25f-cfab8d070282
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
correlation: qa-23cac5c2-69ca-4ee0-ba89-cfb79ecfe993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23cac5c2-69ca-4ee0-ba89-cfb79ecfe993
Content-Type: application/json

--- request body ---
{"handle":"qa-1aa0566487c6","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23cac5c2-69ca-4ee0-ba89-cfb79ecfe993
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23cac5c2-69ca-4ee0-ba89-cfb79ecfe993"}
```
