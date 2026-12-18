# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-94ac800e-e78b-4f90-b88f-9a8c69ba4521` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-cbf3d7b6-b6e5-4708-8ac8-855efc553c9c` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-67ff3a8f-31b3-4268-8359-b7b944af1d7e` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-8e600865-fa74-4fbc-984d-78be70ea6e27` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 14 | `qa-bd90356f-262a-446e-81af-b9c8fcc686a0` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-dfeabc16-baf0-41dc-9b0d-627d615c5a39` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-42495ba1-0168-4940-b2b6-b54cbac5e8b3` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-b430c62a-e7d5-42fd-a67b-5966fdc1748f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-26b6fdc8-72c4-430f-a1f6-df6810bd7089` |
| 10 | `POST /v1/auth/token` | 401 | 32 | `qa-9b4410a8-adf6-4647-ad5d-7f59ebcdcf4b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-94ac800e-e78b-4f90-b88f-9a8c69ba4521

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94ac800e-e78b-4f90-b88f-9a8c69ba4521
Content-Type: application/json

--- request body ---
{"handle":"qa-4f19330c0e1f","displayName":"QA 4f19330c0e1f","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-94ac800e-e78b-4f90-b88f-9a8c69ba4521
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Location: /v1/accounts/qa-4f19330c0e1f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0b386974-a00a-438a-b0a3-7e51c99a2e98","handle":"qa-4f19330c0e1f","displayName":"QA 4f19330c0e1f","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.864069608Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cbf3d7b6-b6e5-4708-8ac8-855efc553c9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbf3d7b6-b6e5-4708-8ac8-855efc553c9c
Content-Type: application/json

--- request body ---
{"handle":"qa-a453cf6660a3","displayName":"QA a453cf6660a3","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbf3d7b6-b6e5-4708-8ac8-855efc553c9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Location: /v1/accounts/qa-a453cf6660a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7cfd6326-7801-4f46-9408-4548405bc50f","handle":"qa-a453cf6660a3","displayName":"QA a453cf6660a3","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.912049060Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-67ff3a8f-31b3-4268-8359-b7b944af1d7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67ff3a8f-31b3-4268-8359-b7b944af1d7e
Content-Type: application/json

--- request body ---
{"handle":"qa-4f19330c0e1f","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-67ff3a8f-31b3-4268-8359-b7b944af1d7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0b386974-a00a-438a-b0a3-7e51c99a2e98"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8e600865-fa74-4fbc-984d-78be70ea6e27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e600865-fa74-4fbc-984d-78be70ea6e27
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a453cf6660a3","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e600865-fa74-4fbc-984d-78be70ea6e27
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
Location: /v1/conversations/cnv_63eaaa01-f6ef-489e-8363-37014e1c26e0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_63eaaa01-f6ef-489e-8363-37014e1c26e0","subject":"Error contract","status":"open","region":"eu","participants":["qa-4f19330c0e1f","qa-a453cf6660a3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.014489996Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_63eaaa01-f6ef-489e-8363-37014e1c26e0/close
correlation: qa-bd90356f-262a-446e-81af-b9c8fcc686a0

--- request headers ---
Accept: application/json
X-Fault-Key: 1f03c346-ceed-491a-9e8e-f26c123e5db0
X-Fault: unavailable-once
X-Correlation-Id: qa-bd90356f-262a-446e-81af-b9c8fcc686a0
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd90356f-262a-446e-81af-b9c8fcc686a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_63eaaa01-f6ef-489e-8363-37014e1c26e0/close","correlationId":"qa-bd90356f-262a-446e-81af-b9c8fcc686a0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dfeabc16-baf0-41dc-9b0d-627d615c5a39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfeabc16-baf0-41dc-9b0d-627d615c5a39
Content-Type: application/json

--- request body ---
{"handle":"qa-a453cf6660a3","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfeabc16-baf0-41dc-9b0d-627d615c5a39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7cfd6326-7801-4f46-9408-4548405bc50f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42495ba1-0168-4940-b2b6-b54cbac5e8b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42495ba1-0168-4940-b2b6-b54cbac5e8b3
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42495ba1-0168-4940-b2b6-b54cbac5e8b3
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
correlation: qa-b430c62a-e7d5-42fd-a67b-5966fdc1748f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b430c62a-e7d5-42fd-a67b-5966fdc1748f
Content-Type: application/json

--- request body ---
{"handle":"qa-a453cf6660a3","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b430c62a-e7d5-42fd-a67b-5966fdc1748f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b430c62a-e7d5-42fd-a67b-5966fdc1748f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26b6fdc8-72c4-430f-a1f6-df6810bd7089

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b6fdc8-72c4-430f-a1f6-df6810bd7089
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26b6fdc8-72c4-430f-a1f6-df6810bd7089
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
correlation: qa-9b4410a8-adf6-4647-ad5d-7f59ebcdcf4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b4410a8-adf6-4647-ad5d-7f59ebcdcf4b
Content-Type: application/json

--- request body ---
{"handle":"qa-4f19330c0e1f","password":"****"}

--- response: 401 in 32 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b4410a8-adf6-4647-ad5d-7f59ebcdcf4b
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b4410a8-adf6-4647-ad5d-7f59ebcdcf4b"}
```
