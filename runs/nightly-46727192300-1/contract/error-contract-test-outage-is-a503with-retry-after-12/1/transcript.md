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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-af2e524b-fb6f-4629-976b-6ba01f66a90d` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-3360529b-e1a3-47b2-b78c-ba44607c7318` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-67412e67-dc8d-4cb7-95b0-a12471b3e07d` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-f8fc0a44-4f6b-449f-95ea-a4042d0912af` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 30 | `qa-eefc2df7-303f-43eb-b8bc-f308ef908b95` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-d964a42f-4965-4409-8fa8-9b1a6ddc43e3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-a54ed3b3-756f-43d1-ae66-54f99bcca6df` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-7f8251f2-247c-4523-b30a-748a414f6156` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-5ba5ef18-aed2-43a0-8e83-68829a03715c` |
| 10 | `POST /v1/auth/token` | 401 | 50 | `qa-193a47a7-c597-416a-a7e0-5ceb281cbd9e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-af2e524b-fb6f-4629-976b-6ba01f66a90d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af2e524b-fb6f-4629-976b-6ba01f66a90d
Content-Type: application/json

--- request body ---
{"handle":"qa-6a0cfbf33146","displayName":"QA 6a0cfbf33146","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-af2e524b-fb6f-4629-976b-6ba01f66a90d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 6
Location: /v1/accounts/qa-6a0cfbf33146
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0eddd4f8-ff39-46dd-b64b-866b3771ac3d","handle":"qa-6a0cfbf33146","displayName":"QA 6a0cfbf33146","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.859260675Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3360529b-e1a3-47b2-b78c-ba44607c7318

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3360529b-e1a3-47b2-b78c-ba44607c7318
Content-Type: application/json

--- request body ---
{"handle":"qa-257077368fdb","displayName":"QA 257077368fdb","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-3360529b-e1a3-47b2-b78c-ba44607c7318
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 6
Location: /v1/accounts/qa-257077368fdb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da316151-9f9d-4056-ae6d-d436b6fe3565","handle":"qa-257077368fdb","displayName":"QA 257077368fdb","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.905527958Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-67412e67-dc8d-4cb7-95b0-a12471b3e07d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67412e67-dc8d-4cb7-95b0-a12471b3e07d
Content-Type: application/json

--- request body ---
{"handle":"qa-6a0cfbf33146","password":"****"}

--- response: 200 in 53 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-67412e67-dc8d-4cb7-95b0-a12471b3e07d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0eddd4f8-ff39-46dd-b64b-866b3771ac3d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f8fc0a44-4f6b-449f-95ea-a4042d0912af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8fc0a44-4f6b-449f-95ea-a4042d0912af
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-257077368fdb","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8fc0a44-4f6b-449f-95ea-a4042d0912af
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
Location: /v1/conversations/cnv_b97f0a94-4ace-4014-b704-5396c390655d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b97f0a94-4ace-4014-b704-5396c390655d","subject":"Error contract","status":"open","region":"eu","participants":["qa-6a0cfbf33146","qa-257077368fdb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.025445153Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b97f0a94-4ace-4014-b704-5396c390655d/close
correlation: qa-eefc2df7-303f-43eb-b8bc-f308ef908b95

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4829cb43-bddd-410d-b692-fe9f0b82f52b
X-Correlation-Id: qa-eefc2df7-303f-43eb-b8bc-f308ef908b95
Content-Type: application/json

--- response: 503 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eefc2df7-303f-43eb-b8bc-f308ef908b95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_b97f0a94-4ace-4014-b704-5396c390655d/close","correlationId":"qa-eefc2df7-303f-43eb-b8bc-f308ef908b95"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d964a42f-4965-4409-8fa8-9b1a6ddc43e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d964a42f-4965-4409-8fa8-9b1a6ddc43e3
Content-Type: application/json

--- request body ---
{"handle":"qa-257077368fdb","password":"****"}

--- response: 200 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d964a42f-4965-4409-8fa8-9b1a6ddc43e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da316151-9f9d-4056-ae6d-d436b6fe3565"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a54ed3b3-756f-43d1-ae66-54f99bcca6df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a54ed3b3-756f-43d1-ae66-54f99bcca6df
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a54ed3b3-756f-43d1-ae66-54f99bcca6df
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
correlation: qa-7f8251f2-247c-4523-b30a-748a414f6156

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f8251f2-247c-4523-b30a-748a414f6156
Content-Type: application/json

--- request body ---
{"handle":"qa-257077368fdb","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f8251f2-247c-4523-b30a-748a414f6156
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7f8251f2-247c-4523-b30a-748a414f6156"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ba5ef18-aed2-43a0-8e83-68829a03715c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ba5ef18-aed2-43a0-8e83-68829a03715c
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ba5ef18-aed2-43a0-8e83-68829a03715c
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
correlation: qa-193a47a7-c597-416a-a7e0-5ceb281cbd9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-193a47a7-c597-416a-a7e0-5ceb281cbd9e
Content-Type: application/json

--- request body ---
{"handle":"qa-6a0cfbf33146","password":"****"}

--- response: 401 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-193a47a7-c597-416a-a7e0-5ceb281cbd9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-193a47a7-c597-416a-a7e0-5ceb281cbd9e"}
```
