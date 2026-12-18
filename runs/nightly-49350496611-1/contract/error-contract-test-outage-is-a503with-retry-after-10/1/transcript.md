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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-811aa076-4d41-465f-ac00-07ed41415256` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-e1ba6df2-61d2-4be4-82d1-33110bd5e4be` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-3d1b09e1-6c0e-4a25-94af-77093ccd021b` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-242fb7aa-3537-4da8-b2b5-e540a3ff460b` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 8 | `qa-7446a9d8-0578-46a6-afcf-902e8509d8a1` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-142ddc3b-1d4c-47f7-8da5-a69bd7b3bcc3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-f58e260a-7133-4c61-816a-bdd5ab1e9685` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-5d19c1ce-3771-4444-965c-9f4d7f6cd43b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-81da8b63-26c9-4120-bc02-8d4dcfeb4542` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-6b302448-ec04-4e63-b09b-7fdcdc44b9da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-811aa076-4d41-465f-ac00-07ed41415256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-811aa076-4d41-465f-ac00-07ed41415256
Content-Type: application/json

--- request body ---
{"handle":"qa-f8f46c70be6d","displayName":"QA f8f46c70be6d","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-811aa076-4d41-465f-ac00-07ed41415256
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Location: /v1/accounts/qa-f8f46c70be6d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c85a575-8029-442d-a2a5-a20be89ba1a7","handle":"qa-f8f46c70be6d","displayName":"QA f8f46c70be6d","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.392390133Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e1ba6df2-61d2-4be4-82d1-33110bd5e4be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1ba6df2-61d2-4be4-82d1-33110bd5e4be
Content-Type: application/json

--- request body ---
{"handle":"qa-88841a9893e9","displayName":"QA 88841a9893e9","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1ba6df2-61d2-4be4-82d1-33110bd5e4be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Location: /v1/accounts/qa-88841a9893e9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1fa783b1-07f7-4b83-a904-0aeb7de40bc0","handle":"qa-88841a9893e9","displayName":"QA 88841a9893e9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.419525479Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3d1b09e1-6c0e-4a25-94af-77093ccd021b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d1b09e1-6c0e-4a25-94af-77093ccd021b
Content-Type: application/json

--- request body ---
{"handle":"qa-f8f46c70be6d","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d1b09e1-6c0e-4a25-94af-77093ccd021b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c85a575-8029-442d-a2a5-a20be89ba1a7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-242fb7aa-3537-4da8-b2b5-e540a3ff460b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-242fb7aa-3537-4da8-b2b5-e540a3ff460b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-88841a9893e9","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-242fb7aa-3537-4da8-b2b5-e540a3ff460b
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
Location: /v1/conversations/cnv_c721371a-3600-48d5-bd65-165155c4b4f5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c721371a-3600-48d5-bd65-165155c4b4f5","subject":"Error contract","status":"open","region":"eu","participants":["qa-f8f46c70be6d","qa-88841a9893e9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.477817403Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c721371a-3600-48d5-bd65-165155c4b4f5/messages
correlation: qa-7446a9d8-0578-46a6-afcf-902e8509d8a1

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1d981c41-7599-4e31-801e-0e560e20754a
X-Correlation-Id: qa-7446a9d8-0578-46a6-afcf-902e8509d8a1
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7446a9d8-0578-46a6-afcf-902e8509d8a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_c721371a-3600-48d5-bd65-165155c4b4f5/messages","correlationId":"qa-7446a9d8-0578-46a6-afcf-902e8509d8a1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-142ddc3b-1d4c-47f7-8da5-a69bd7b3bcc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-142ddc3b-1d4c-47f7-8da5-a69bd7b3bcc3
Content-Type: application/json

--- request body ---
{"handle":"qa-88841a9893e9","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-142ddc3b-1d4c-47f7-8da5-a69bd7b3bcc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1fa783b1-07f7-4b83-a904-0aeb7de40bc0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f58e260a-7133-4c61-816a-bdd5ab1e9685

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f58e260a-7133-4c61-816a-bdd5ab1e9685
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f58e260a-7133-4c61-816a-bdd5ab1e9685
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
correlation: qa-5d19c1ce-3771-4444-965c-9f4d7f6cd43b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d19c1ce-3771-4444-965c-9f4d7f6cd43b
Content-Type: application/json

--- request body ---
{"handle":"qa-88841a9893e9","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d19c1ce-3771-4444-965c-9f4d7f6cd43b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5d19c1ce-3771-4444-965c-9f4d7f6cd43b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-81da8b63-26c9-4120-bc02-8d4dcfeb4542

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81da8b63-26c9-4120-bc02-8d4dcfeb4542
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-81da8b63-26c9-4120-bc02-8d4dcfeb4542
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
correlation: qa-6b302448-ec04-4e63-b09b-7fdcdc44b9da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b302448-ec04-4e63-b09b-7fdcdc44b9da
Content-Type: application/json

--- request body ---
{"handle":"qa-f8f46c70be6d","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b302448-ec04-4e63-b09b-7fdcdc44b9da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b302448-ec04-4e63-b09b-7fdcdc44b9da"}
```
