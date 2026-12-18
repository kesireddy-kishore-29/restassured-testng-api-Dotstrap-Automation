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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-821145f3-2cd1-4eea-8361-e4b3205480c1` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-803b2bc3-7f32-4ab6-a6cd-aaac81dbd5dd` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-2e850e77-34f3-4a7b-b355-1f27c9a365f9` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-86e21a2b-9d79-473a-ac0e-459bfb985506` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 5 | `qa-610acf66-b73b-4a95-bfea-e5bccc059e54` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-7153531d-08c1-44ee-a594-56a3dd2c0f8b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-6dec4fff-71fc-4648-a747-8420d14becfe` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-0a9fd219-ed4c-4082-95c6-503630a760fd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-9bd9c51e-2d2c-4f7c-8654-451883e44021` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-16bef0f0-4953-4c90-8ecb-1ea6d84096ff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-821145f3-2cd1-4eea-8361-e4b3205480c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-821145f3-2cd1-4eea-8361-e4b3205480c1
Content-Type: application/json

--- request body ---
{"handle":"qa-b992ec0d0121","displayName":"QA b992ec0d0121","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-821145f3-2cd1-4eea-8361-e4b3205480c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Location: /v1/accounts/qa-b992ec0d0121
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5209666d-8193-4725-81b3-8eae02658a90","handle":"qa-b992ec0d0121","displayName":"QA b992ec0d0121","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.802096769Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-803b2bc3-7f32-4ab6-a6cd-aaac81dbd5dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-803b2bc3-7f32-4ab6-a6cd-aaac81dbd5dd
Content-Type: application/json

--- request body ---
{"handle":"qa-2a53aec93467","displayName":"QA 2a53aec93467","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-803b2bc3-7f32-4ab6-a6cd-aaac81dbd5dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Location: /v1/accounts/qa-2a53aec93467
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fcd886c3-785f-4330-a515-add393a19c5f","handle":"qa-2a53aec93467","displayName":"QA 2a53aec93467","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.837583189Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2e850e77-34f3-4a7b-b355-1f27c9a365f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e850e77-34f3-4a7b-b355-1f27c9a365f9
Content-Type: application/json

--- request body ---
{"handle":"qa-b992ec0d0121","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e850e77-34f3-4a7b-b355-1f27c9a365f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5209666d-8193-4725-81b3-8eae02658a90"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-86e21a2b-9d79-473a-ac0e-459bfb985506

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86e21a2b-9d79-473a-ac0e-459bfb985506
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a53aec93467","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-86e21a2b-9d79-473a-ac0e-459bfb985506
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
Location: /v1/conversations/cnv_beda3787-2e40-47f4-9ba7-c6b42e2d6645
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_beda3787-2e40-47f4-9ba7-c6b42e2d6645","subject":"Error contract","status":"open","region":"eu","participants":["qa-b992ec0d0121","qa-2a53aec93467"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.960604640Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_beda3787-2e40-47f4-9ba7-c6b42e2d6645/close
correlation: qa-610acf66-b73b-4a95-bfea-e5bccc059e54

--- request headers ---
Accept: application/json
X-Fault-Key: 407eca65-0f81-4b7f-b2df-9ea1c36e72ce
X-Fault: unavailable-once
X-Correlation-Id: qa-610acf66-b73b-4a95-bfea-e5bccc059e54
Content-Type: application/json

--- response: 503 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-610acf66-b73b-4a95-bfea-e5bccc059e54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_beda3787-2e40-47f4-9ba7-c6b42e2d6645/close","correlationId":"qa-610acf66-b73b-4a95-bfea-e5bccc059e54"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7153531d-08c1-44ee-a594-56a3dd2c0f8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7153531d-08c1-44ee-a594-56a3dd2c0f8b
Content-Type: application/json

--- request body ---
{"handle":"qa-2a53aec93467","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-7153531d-08c1-44ee-a594-56a3dd2c0f8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fcd886c3-785f-4330-a515-add393a19c5f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6dec4fff-71fc-4648-a747-8420d14becfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dec4fff-71fc-4648-a747-8420d14becfe
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6dec4fff-71fc-4648-a747-8420d14becfe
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
correlation: qa-0a9fd219-ed4c-4082-95c6-503630a760fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a9fd219-ed4c-4082-95c6-503630a760fd
Content-Type: application/json

--- request body ---
{"handle":"qa-2a53aec93467","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a9fd219-ed4c-4082-95c6-503630a760fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0a9fd219-ed4c-4082-95c6-503630a760fd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9bd9c51e-2d2c-4f7c-8654-451883e44021

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bd9c51e-2d2c-4f7c-8654-451883e44021
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9bd9c51e-2d2c-4f7c-8654-451883e44021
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
correlation: qa-16bef0f0-4953-4c90-8ecb-1ea6d84096ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16bef0f0-4953-4c90-8ecb-1ea6d84096ff
Content-Type: application/json

--- request body ---
{"handle":"qa-b992ec0d0121","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16bef0f0-4953-4c90-8ecb-1ea6d84096ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16bef0f0-4953-4c90-8ecb-1ea6d84096ff"}
```
