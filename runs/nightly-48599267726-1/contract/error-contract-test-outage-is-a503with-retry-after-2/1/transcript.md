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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-c9975f87-27b5-48ad-9aa8-0a1d20be66ee` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-48c4e086-a4d1-4911-afb9-9972579b33e4` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-b5104cf8-0ed8-404c-807b-024c328257c4` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-f6bc6e29-f46a-41b4-bc58-a144ee656b6f` |
| 5 | `GET /v1/accounts/me` | 503 | 17 | `qa-3833522d-3ce5-4e5a-8f48-2f64e599c538` |
| 6 | `POST /v1/auth/token` | 200 | 83 | `qa-652e367b-806e-41d8-a461-b3f6f40dae9b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 72 | `qa-d195a7ff-6d02-422c-9b4f-c5f53ae09ded` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-e0f53ab9-669c-46f0-a9e3-b1a6817ec66a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-adf69a11-5611-4f73-a039-859eb017d67a` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-7f37f793-1848-4ce3-8f23-be8abfb97999` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c9975f87-27b5-48ad-9aa8-0a1d20be66ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9975f87-27b5-48ad-9aa8-0a1d20be66ee
Content-Type: application/json

--- request body ---
{"handle":"qa-2726b0d45b33","displayName":"QA 2726b0d45b33","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9975f87-27b5-48ad-9aa8-0a1d20be66ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-2726b0d45b33
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bedc7fea-a094-4bcd-a81e-a04678d4828d","handle":"qa-2726b0d45b33","displayName":"QA 2726b0d45b33","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.623571380Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-48c4e086-a4d1-4911-afb9-9972579b33e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48c4e086-a4d1-4911-afb9-9972579b33e4
Content-Type: application/json

--- request body ---
{"handle":"qa-cf8dcc7c58c9","displayName":"QA cf8dcc7c58c9","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-48c4e086-a4d1-4911-afb9-9972579b33e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-cf8dcc7c58c9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_79e21c6f-e9ac-4797-b840-0d4b5b0e14c5","handle":"qa-cf8dcc7c58c9","displayName":"QA cf8dcc7c58c9","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.714375890Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b5104cf8-0ed8-404c-807b-024c328257c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5104cf8-0ed8-404c-807b-024c328257c4
Content-Type: application/json

--- request body ---
{"handle":"qa-2726b0d45b33","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5104cf8-0ed8-404c-807b-024c328257c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bedc7fea-a094-4bcd-a81e-a04678d4828d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f6bc6e29-f46a-41b4-bc58-a144ee656b6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6bc6e29-f46a-41b4-bc58-a144ee656b6f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cf8dcc7c58c9","subject":"Error contract","message":"Hi"}

--- response: 201 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6bc6e29-f46a-41b4-bc58-a144ee656b6f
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
Location: /v1/conversations/cnv_121ce89a-eef8-4f6d-9b0b-a5f2fe8a8ae4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_121ce89a-eef8-4f6d-9b0b-a5f2fe8a8ae4","subject":"Error contract","status":"open","region":"eu","participants":["qa-2726b0d45b33","qa-cf8dcc7c58c9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.781933237Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-3833522d-3ce5-4e5a-8f48-2f64e599c538

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1ef7f307-9d0d-460a-8c2d-cd9679adf8b6
X-Correlation-Id: qa-3833522d-3ce5-4e5a-8f48-2f64e599c538
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3833522d-3ce5-4e5a-8f48-2f64e599c538
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-3833522d-3ce5-4e5a-8f48-2f64e599c538"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-652e367b-806e-41d8-a461-b3f6f40dae9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-652e367b-806e-41d8-a461-b3f6f40dae9b
Content-Type: application/json

--- request body ---
{"handle":"qa-cf8dcc7c58c9","password":"****"}

--- response: 200 in 83 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-652e367b-806e-41d8-a461-b3f6f40dae9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_79e21c6f-e9ac-4797-b840-0d4b5b0e14c5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d195a7ff-6d02-422c-9b4f-c5f53ae09ded

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d195a7ff-6d02-422c-9b4f-c5f53ae09ded
Content-Type: application/json

--- response: 204 in 72 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d195a7ff-6d02-422c-9b4f-c5f53ae09ded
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
correlation: qa-e0f53ab9-669c-46f0-a9e3-b1a6817ec66a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0f53ab9-669c-46f0-a9e3-b1a6817ec66a
Content-Type: application/json

--- request body ---
{"handle":"qa-cf8dcc7c58c9","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0f53ab9-669c-46f0-a9e3-b1a6817ec66a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0f53ab9-669c-46f0-a9e3-b1a6817ec66a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-adf69a11-5611-4f73-a039-859eb017d67a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adf69a11-5611-4f73-a039-859eb017d67a
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-adf69a11-5611-4f73-a039-859eb017d67a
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
correlation: qa-7f37f793-1848-4ce3-8f23-be8abfb97999

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f37f793-1848-4ce3-8f23-be8abfb97999
Content-Type: application/json

--- request body ---
{"handle":"qa-2726b0d45b33","password":"****"}

--- response: 401 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f37f793-1848-4ce3-8f23-be8abfb97999
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7f37f793-1848-4ce3-8f23-be8abfb97999"}
```
