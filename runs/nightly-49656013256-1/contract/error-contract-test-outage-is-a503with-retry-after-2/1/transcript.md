# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-dfcac33c-bafd-40e4-b14c-0a1d615c4006` |
| 2 | `POST /v1/accounts` | 201 | 70 | `qa-3b9c7021-5204-4d7c-bb5c-ed10da1a6e64` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-7c1cdb39-ff90-41ef-a548-5e9f7e223aff` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-b35b8315-fa6c-4c36-8512-4badc83eed6c` |
| 5 | `GET /v1/accounts/me` | 503 | 22 | `qa-aba16c1f-c25d-47e9-9cbf-dd1ed8ebbb86` |
| 6 | `POST /v1/auth/token` | 200 | 68 | `qa-b472df54-6c8c-4cda-bcf7-5a62f37de0d0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-02aaefa2-4dce-4a2f-9452-28b43a3624a4` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-18fbf9a3-8699-4ae2-812f-1cc88a43359a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-76bccaaa-5dd1-4115-b227-04a5bed0f1b9` |
| 10 | `POST /v1/auth/token` | 401 | 60 | `qa-b7e2a074-15f9-45cc-875d-e16940bd3ca5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dfcac33c-bafd-40e4-b14c-0a1d615c4006

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfcac33c-bafd-40e4-b14c-0a1d615c4006
Content-Type: application/json

--- request body ---
{"handle":"qa-30cff881059c","displayName":"QA 30cff881059c","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfcac33c-bafd-40e4-b14c-0a1d615c4006
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Location: /v1/accounts/qa-30cff881059c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e033fa3-9a9d-4459-a7be-4337978088c1","handle":"qa-30cff881059c","displayName":"QA 30cff881059c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.860312490Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3b9c7021-5204-4d7c-bb5c-ed10da1a6e64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b9c7021-5204-4d7c-bb5c-ed10da1a6e64
Content-Type: application/json

--- request body ---
{"handle":"qa-42933d904aa8","displayName":"QA 42933d904aa8","password":"****","region":"eu"}

--- response: 201 in 70 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b9c7021-5204-4d7c-bb5c-ed10da1a6e64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Location: /v1/accounts/qa-42933d904aa8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9019afa2-76fe-4573-965a-5ee74e9b6317","handle":"qa-42933d904aa8","displayName":"QA 42933d904aa8","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.944909264Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7c1cdb39-ff90-41ef-a548-5e9f7e223aff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c1cdb39-ff90-41ef-a548-5e9f7e223aff
Content-Type: application/json

--- request body ---
{"handle":"qa-30cff881059c","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c1cdb39-ff90-41ef-a548-5e9f7e223aff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e033fa3-9a9d-4459-a7be-4337978088c1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b35b8315-fa6c-4c36-8512-4badc83eed6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b35b8315-fa6c-4c36-8512-4badc83eed6c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-42933d904aa8","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-b35b8315-fa6c-4c36-8512-4badc83eed6c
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
Location: /v1/conversations/cnv_7d0fb3d8-9e01-4556-9204-6206dfbd4963
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7d0fb3d8-9e01-4556-9204-6206dfbd4963","subject":"Error contract","status":"open","region":"eu","participants":["qa-30cff881059c","qa-42933d904aa8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.052887302Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-aba16c1f-c25d-47e9-9cbf-dd1ed8ebbb86

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 83eb0afe-cf14-488a-8814-8e47a6556da6
X-Correlation-Id: qa-aba16c1f-c25d-47e9-9cbf-dd1ed8ebbb86
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aba16c1f-c25d-47e9-9cbf-dd1ed8ebbb86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-aba16c1f-c25d-47e9-9cbf-dd1ed8ebbb86"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b472df54-6c8c-4cda-bcf7-5a62f37de0d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b472df54-6c8c-4cda-bcf7-5a62f37de0d0
Content-Type: application/json

--- request body ---
{"handle":"qa-42933d904aa8","password":"****"}

--- response: 200 in 68 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-b472df54-6c8c-4cda-bcf7-5a62f37de0d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9019afa2-76fe-4573-965a-5ee74e9b6317"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-02aaefa2-4dce-4a2f-9452-28b43a3624a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02aaefa2-4dce-4a2f-9452-28b43a3624a4
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-02aaefa2-4dce-4a2f-9452-28b43a3624a4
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
correlation: qa-18fbf9a3-8699-4ae2-812f-1cc88a43359a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18fbf9a3-8699-4ae2-812f-1cc88a43359a
Content-Type: application/json

--- request body ---
{"handle":"qa-42933d904aa8","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18fbf9a3-8699-4ae2-812f-1cc88a43359a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18fbf9a3-8699-4ae2-812f-1cc88a43359a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-76bccaaa-5dd1-4115-b227-04a5bed0f1b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76bccaaa-5dd1-4115-b227-04a5bed0f1b9
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-76bccaaa-5dd1-4115-b227-04a5bed0f1b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b7e2a074-15f9-45cc-875d-e16940bd3ca5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7e2a074-15f9-45cc-875d-e16940bd3ca5
Content-Type: application/json

--- request body ---
{"handle":"qa-30cff881059c","password":"****"}

--- response: 401 in 60 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7e2a074-15f9-45cc-875d-e16940bd3ca5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b7e2a074-15f9-45cc-875d-e16940bd3ca5"}
```
