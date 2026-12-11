# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-9e77c1b1-e06f-400f-9880-64533211f6a3` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-d6fa7f75-6e64-4284-a133-94134319bd61` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-318ed962-8e2f-42cf-9403-39d18df0b3d8` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-19f0174c-7455-427e-bf9c-1b36ac7de0d1` |
| 5 | `GET /v1/credits/ledger` | 503 | 34 | `qa-be9de8ff-8114-4c28-9a1b-4d418754d0e4` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-fee024b0-a84e-40dc-9db9-5762c0595ecc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d760c0d6-f0ef-4354-8a14-913653dccad0` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-80583dd6-4d89-42ed-8b3c-8f9fdd32be99` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f1479360-139e-4b4d-b712-3946d7ba627a` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-af2dff85-d415-4bac-a97e-4c1190174bd2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e77c1b1-e06f-400f-9880-64533211f6a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e77c1b1-e06f-400f-9880-64533211f6a3
Content-Type: application/json

--- request body ---
{"handle":"qa-660339ad084c","displayName":"QA 660339ad084c","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e77c1b1-e06f-400f-9880-64533211f6a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 8
Location: /v1/accounts/qa-660339ad084c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c931bebb-f5a3-4f60-8e10-ee3f8d3bea1d","handle":"qa-660339ad084c","displayName":"QA 660339ad084c","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.890733638Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d6fa7f75-6e64-4284-a133-94134319bd61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6fa7f75-6e64-4284-a133-94134319bd61
Content-Type: application/json

--- request body ---
{"handle":"qa-c710d0b4f79b","displayName":"QA c710d0b4f79b","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6fa7f75-6e64-4284-a133-94134319bd61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 8
Location: /v1/accounts/qa-c710d0b4f79b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c9172738-034f-4747-bef9-f407b9aea83c","handle":"qa-c710d0b4f79b","displayName":"QA c710d0b4f79b","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.918545520Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-318ed962-8e2f-42cf-9403-39d18df0b3d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-318ed962-8e2f-42cf-9403-39d18df0b3d8
Content-Type: application/json

--- request body ---
{"handle":"qa-660339ad084c","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-318ed962-8e2f-42cf-9403-39d18df0b3d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c931bebb-f5a3-4f60-8e10-ee3f8d3bea1d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-19f0174c-7455-427e-bf9c-1b36ac7de0d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19f0174c-7455-427e-bf9c-1b36ac7de0d1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c710d0b4f79b","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-19f0174c-7455-427e-bf9c-1b36ac7de0d1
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
Location: /v1/conversations/cnv_c36e11c0-ac54-4c73-994a-7d4ac6b5eff7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c36e11c0-ac54-4c73-994a-7d4ac6b5eff7","subject":"Error contract","status":"open","region":"eu","participants":["qa-660339ad084c","qa-c710d0b4f79b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.985222517Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-be9de8ff-8114-4c28-9a1b-4d418754d0e4

--- request headers ---
Accept: application/json
X-Fault-Key: 91e0c744-1b7c-4d14-adc2-3473eed7da55
X-Fault: unavailable-once
X-Correlation-Id: qa-be9de8ff-8114-4c28-9a1b-4d418754d0e4
Content-Type: application/json

--- response: 503 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be9de8ff-8114-4c28-9a1b-4d418754d0e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-be9de8ff-8114-4c28-9a1b-4d418754d0e4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fee024b0-a84e-40dc-9db9-5762c0595ecc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fee024b0-a84e-40dc-9db9-5762c0595ecc
Content-Type: application/json

--- request body ---
{"handle":"qa-c710d0b4f79b","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-fee024b0-a84e-40dc-9db9-5762c0595ecc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c9172738-034f-4747-bef9-f407b9aea83c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d760c0d6-f0ef-4354-8a14-913653dccad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d760c0d6-f0ef-4354-8a14-913653dccad0
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d760c0d6-f0ef-4354-8a14-913653dccad0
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
correlation: qa-80583dd6-4d89-42ed-8b3c-8f9fdd32be99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80583dd6-4d89-42ed-8b3c-8f9fdd32be99
Content-Type: application/json

--- request body ---
{"handle":"qa-c710d0b4f79b","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80583dd6-4d89-42ed-8b3c-8f9fdd32be99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80583dd6-4d89-42ed-8b3c-8f9fdd32be99"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f1479360-139e-4b4d-b712-3946d7ba627a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1479360-139e-4b4d-b712-3946d7ba627a
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f1479360-139e-4b4d-b712-3946d7ba627a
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
correlation: qa-af2dff85-d415-4bac-a97e-4c1190174bd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af2dff85-d415-4bac-a97e-4c1190174bd2
Content-Type: application/json

--- request body ---
{"handle":"qa-660339ad084c","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af2dff85-d415-4bac-a97e-4c1190174bd2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-af2dff85-d415-4bac-a97e-4c1190174bd2"}
```
