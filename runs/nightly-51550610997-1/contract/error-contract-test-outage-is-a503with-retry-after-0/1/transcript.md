# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 501 | `qa-2091acbc-7b84-4d75-b522-95873bef5479` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-2df13dd4-d779-448f-98d9-4249ad93e8d6` |
| 3 | `POST /v1/auth/token` | 200 | 82 | `qa-d66440e4-0e19-4b76-9955-767fc03f4d17` |
| 4 | `POST /v1/conversations` | 201 | 72 | `qa-d362a7b9-a9c3-49df-b75a-e9730448b0f5` |
| 5 | `POST /v1/auth/token` | 503 | 34 | `qa-2477e9a1-1c43-4bb2-aa83-a4fbde85bfed` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-bd782b48-6191-4d4c-8e5a-76ea63d6f2a0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1ce2a9d3-1b92-4a56-a1de-a536dd746221` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-6c914daa-2834-433b-8b20-47315768207d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-a40814d8-b2d8-4264-8c81-1a04a6455170` |
| 10 | `POST /v1/auth/token` | 401 | 41 | `qa-e341fa13-7e10-4e82-aa30-e91d2ed4d9fc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2091acbc-7b84-4d75-b522-95873bef5479

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2091acbc-7b84-4d75-b522-95873bef5479
Content-Type: application/json

--- request body ---
{"handle":"qa-aa771d0415fb","displayName":"QA aa771d0415fb","password":"****","region":"eu"}

--- response: 201 in 501 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-2091acbc-7b84-4d75-b522-95873bef5479
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-aa771d0415fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cfbd7878-f29a-4de2-8510-eb40dddbac93","handle":"qa-aa771d0415fb","displayName":"QA aa771d0415fb","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.414293890Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2df13dd4-d779-448f-98d9-4249ad93e8d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2df13dd4-d779-448f-98d9-4249ad93e8d6
Content-Type: application/json

--- request body ---
{"handle":"qa-21bc036b85f7","displayName":"QA 21bc036b85f7","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-2df13dd4-d779-448f-98d9-4249ad93e8d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-21bc036b85f7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d01b7ed0-f6e0-4fd7-8880-f6683359902c","handle":"qa-21bc036b85f7","displayName":"QA 21bc036b85f7","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.851850499Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d66440e4-0e19-4b76-9955-767fc03f4d17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d66440e4-0e19-4b76-9955-767fc03f4d17
Content-Type: application/json

--- request body ---
{"handle":"qa-aa771d0415fb","password":"****"}

--- response: 200 in 82 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d66440e4-0e19-4b76-9955-767fc03f4d17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfbd7878-f29a-4de2-8510-eb40dddbac93"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d362a7b9-a9c3-49df-b75a-e9730448b0f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d362a7b9-a9c3-49df-b75a-e9730448b0f5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-21bc036b85f7","subject":"Error contract","message":"Hi"}

--- response: 201 in 72 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d362a7b9-a9c3-49df-b75a-e9730448b0f5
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
Location: /v1/conversations/cnv_e6546fa6-5204-432b-93cd-c74e6c0a5298
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e6546fa6-5204-432b-93cd-c74e6c0a5298","subject":"Error contract","status":"open","region":"eu","participants":["qa-aa771d0415fb","qa-21bc036b85f7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.093697794Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2477e9a1-1c43-4bb2-aa83-a4fbde85bfed

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: a87a3b72-e3a9-4247-836d-c96ac6e98658
X-Correlation-Id: qa-2477e9a1-1c43-4bb2-aa83-a4fbde85bfed
Content-Type: application/json

--- request body ---
{"handle":"qa-aa771d0415fb","password":"****"}

--- response: 503 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2477e9a1-1c43-4bb2-aa83-a4fbde85bfed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-2477e9a1-1c43-4bb2-aa83-a4fbde85bfed"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bd782b48-6191-4d4c-8e5a-76ea63d6f2a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd782b48-6191-4d4c-8e5a-76ea63d6f2a0
Content-Type: application/json

--- request body ---
{"handle":"qa-21bc036b85f7","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd782b48-6191-4d4c-8e5a-76ea63d6f2a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d01b7ed0-f6e0-4fd7-8880-f6683359902c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ce2a9d3-1b92-4a56-a1de-a536dd746221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ce2a9d3-1b92-4a56-a1de-a536dd746221
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ce2a9d3-1b92-4a56-a1de-a536dd746221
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
correlation: qa-6c914daa-2834-433b-8b20-47315768207d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c914daa-2834-433b-8b20-47315768207d
Content-Type: application/json

--- request body ---
{"handle":"qa-21bc036b85f7","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c914daa-2834-433b-8b20-47315768207d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c914daa-2834-433b-8b20-47315768207d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a40814d8-b2d8-4264-8c81-1a04a6455170

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a40814d8-b2d8-4264-8c81-1a04a6455170
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a40814d8-b2d8-4264-8c81-1a04a6455170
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
correlation: qa-e341fa13-7e10-4e82-aa30-e91d2ed4d9fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e341fa13-7e10-4e82-aa30-e91d2ed4d9fc
Content-Type: application/json

--- request body ---
{"handle":"qa-aa771d0415fb","password":"****"}

--- response: 401 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e341fa13-7e10-4e82-aa30-e91d2ed4d9fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e341fa13-7e10-4e82-aa30-e91d2ed4d9fc"}
```
