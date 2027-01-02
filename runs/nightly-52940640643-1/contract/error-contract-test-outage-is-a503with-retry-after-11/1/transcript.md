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
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-fa083671-d313-4b69-bc17-262b842d7b9c` |
| 2 | `POST /v1/accounts` | 201 | 9 | `qa-7ddacf24-bec6-4680-9299-ef52e5523cb3` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-51e07dd8-f57c-4b47-b90e-bb59b7f187b6` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-8340f600-453c-48e7-9fa5-05e95621295d` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 13 | `qa-890d8666-6f10-4c30-99ec-0c7292efde2e` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-e12cd447-528f-43c5-8c34-4d7fb5b8c0cc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-3447fe77-63b4-4e31-ab09-d4093c0ab218` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-940e214c-bd1e-4a13-a523-1536eda62c87` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-edc4a4e0-77d8-4c17-ae3f-def677200206` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-92a05ecc-2ff9-463d-901d-2f32e560a926` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fa083671-d313-4b69-bc17-262b842d7b9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa083671-d313-4b69-bc17-262b842d7b9c
Content-Type: application/json

--- request body ---
{"handle":"qa-d45d6a91debf","displayName":"QA d45d6a91debf","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa083671-d313-4b69-bc17-262b842d7b9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Location: /v1/accounts/qa-d45d6a91debf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e8eec43-7244-4411-99ab-9561f77eda94","handle":"qa-d45d6a91debf","displayName":"QA d45d6a91debf","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.648130842Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7ddacf24-bec6-4680-9299-ef52e5523cb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ddacf24-bec6-4680-9299-ef52e5523cb3
Content-Type: application/json

--- request body ---
{"handle":"qa-fae606d21ce9","displayName":"QA fae606d21ce9","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ddacf24-bec6-4680-9299-ef52e5523cb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Location: /v1/accounts/qa-fae606d21ce9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6cc0675c-ac41-46af-9fa6-37705169d17e","handle":"qa-fae606d21ce9","displayName":"QA fae606d21ce9","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.683657344Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-51e07dd8-f57c-4b47-b90e-bb59b7f187b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51e07dd8-f57c-4b47-b90e-bb59b7f187b6
Content-Type: application/json

--- request body ---
{"handle":"qa-d45d6a91debf","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-51e07dd8-f57c-4b47-b90e-bb59b7f187b6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e8eec43-7244-4411-99ab-9561f77eda94"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8340f600-453c-48e7-9fa5-05e95621295d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8340f600-453c-48e7-9fa5-05e95621295d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fae606d21ce9","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-8340f600-453c-48e7-9fa5-05e95621295d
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
Location: /v1/conversations/cnv_48c41ed7-e388-4b49-aab9-6d68191c7faf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_48c41ed7-e388-4b49-aab9-6d68191c7faf","subject":"Error contract","status":"open","region":"eu","participants":["qa-d45d6a91debf","qa-fae606d21ce9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.764334707Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_48c41ed7-e388-4b49-aab9-6d68191c7faf/read
correlation: qa-890d8666-6f10-4c30-99ec-0c7292efde2e

--- request headers ---
Accept: application/json
X-Fault-Key: 3f0c5645-a0ff-47c7-afd1-e016e263bd2a
X-Fault: unavailable-once
X-Correlation-Id: qa-890d8666-6f10-4c30-99ec-0c7292efde2e
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-890d8666-6f10-4c30-99ec-0c7292efde2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_48c41ed7-e388-4b49-aab9-6d68191c7faf/read","correlationId":"qa-890d8666-6f10-4c30-99ec-0c7292efde2e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e12cd447-528f-43c5-8c34-4d7fb5b8c0cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e12cd447-528f-43c5-8c34-4d7fb5b8c0cc
Content-Type: application/json

--- request body ---
{"handle":"qa-fae606d21ce9","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e12cd447-528f-43c5-8c34-4d7fb5b8c0cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6cc0675c-ac41-46af-9fa6-37705169d17e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3447fe77-63b4-4e31-ab09-d4093c0ab218

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3447fe77-63b4-4e31-ab09-d4093c0ab218
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3447fe77-63b4-4e31-ab09-d4093c0ab218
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
correlation: qa-940e214c-bd1e-4a13-a523-1536eda62c87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-940e214c-bd1e-4a13-a523-1536eda62c87
Content-Type: application/json

--- request body ---
{"handle":"qa-fae606d21ce9","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-940e214c-bd1e-4a13-a523-1536eda62c87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-940e214c-bd1e-4a13-a523-1536eda62c87"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-edc4a4e0-77d8-4c17-ae3f-def677200206

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edc4a4e0-77d8-4c17-ae3f-def677200206
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-edc4a4e0-77d8-4c17-ae3f-def677200206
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
correlation: qa-92a05ecc-2ff9-463d-901d-2f32e560a926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92a05ecc-2ff9-463d-901d-2f32e560a926
Content-Type: application/json

--- request body ---
{"handle":"qa-d45d6a91debf","password":"****"}

--- response: 401 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92a05ecc-2ff9-463d-901d-2f32e560a926
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-92a05ecc-2ff9-463d-901d-2f32e560a926"}
```
