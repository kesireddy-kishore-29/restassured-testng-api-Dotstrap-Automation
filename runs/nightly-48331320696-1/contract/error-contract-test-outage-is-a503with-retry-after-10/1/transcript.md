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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-f205642f-9f1a-4bfb-9836-8f4ce69adac3` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-87a2ec6d-7e1a-4b20-97a2-aa53d7dd960b` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-3296e1e8-36de-42d7-a0ec-06219c1c4d9d` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-0ed6a3fd-8190-4fa4-a0ae-ef5fc147e790` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 8 | `qa-681bbd7f-89c7-48f1-a7d9-adb06b3b6fd1` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-894cd9f5-e955-4aa3-a4d4-fb3f43207042` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-8a0b92f1-1387-4c6c-b6a0-ce399cf22698` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-eba20d38-b87c-48dc-9ff6-129fc146e542` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e47a19fb-c774-4c60-b888-cd0e8250f287` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-593f5e20-1c6b-40ec-bc33-f6c2c40a52ac` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f205642f-9f1a-4bfb-9836-8f4ce69adac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f205642f-9f1a-4bfb-9836-8f4ce69adac3
Content-Type: application/json

--- request body ---
{"handle":"qa-2085ee1da15e","displayName":"QA 2085ee1da15e","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f205642f-9f1a-4bfb-9836-8f4ce69adac3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Location: /v1/accounts/qa-2085ee1da15e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b2b681ed-495c-4492-96d7-29173fd67022","handle":"qa-2085ee1da15e","displayName":"QA 2085ee1da15e","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.757218185Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-87a2ec6d-7e1a-4b20-97a2-aa53d7dd960b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87a2ec6d-7e1a-4b20-97a2-aa53d7dd960b
Content-Type: application/json

--- request body ---
{"handle":"qa-dddb478b86d0","displayName":"QA dddb478b86d0","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-87a2ec6d-7e1a-4b20-97a2-aa53d7dd960b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Location: /v1/accounts/qa-dddb478b86d0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df58ecf9-6734-4a97-aa84-bff61238a442","handle":"qa-dddb478b86d0","displayName":"QA dddb478b86d0","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.782577345Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3296e1e8-36de-42d7-a0ec-06219c1c4d9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3296e1e8-36de-42d7-a0ec-06219c1c4d9d
Content-Type: application/json

--- request body ---
{"handle":"qa-2085ee1da15e","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3296e1e8-36de-42d7-a0ec-06219c1c4d9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b2b681ed-495c-4492-96d7-29173fd67022"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0ed6a3fd-8190-4fa4-a0ae-ef5fc147e790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ed6a3fd-8190-4fa4-a0ae-ef5fc147e790
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-dddb478b86d0","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ed6a3fd-8190-4fa4-a0ae-ef5fc147e790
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
Location: /v1/conversations/cnv_65142f32-d0eb-4735-8cfd-792416234f42
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_65142f32-d0eb-4735-8cfd-792416234f42","subject":"Error contract","status":"open","region":"eu","participants":["qa-2085ee1da15e","qa-dddb478b86d0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.819405792Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_65142f32-d0eb-4735-8cfd-792416234f42/messages
correlation: qa-681bbd7f-89c7-48f1-a7d9-adb06b3b6fd1

--- request headers ---
Accept: application/json
X-Fault-Key: 136a1e10-b5bc-45e2-b279-f19233086606
X-Fault: unavailable-once
X-Correlation-Id: qa-681bbd7f-89c7-48f1-a7d9-adb06b3b6fd1
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-681bbd7f-89c7-48f1-a7d9-adb06b3b6fd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_65142f32-d0eb-4735-8cfd-792416234f42/messages","correlationId":"qa-681bbd7f-89c7-48f1-a7d9-adb06b3b6fd1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-894cd9f5-e955-4aa3-a4d4-fb3f43207042

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-894cd9f5-e955-4aa3-a4d4-fb3f43207042
Content-Type: application/json

--- request body ---
{"handle":"qa-dddb478b86d0","password":"****"}

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-894cd9f5-e955-4aa3-a4d4-fb3f43207042
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df58ecf9-6734-4a97-aa84-bff61238a442"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8a0b92f1-1387-4c6c-b6a0-ce399cf22698

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a0b92f1-1387-4c6c-b6a0-ce399cf22698
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8a0b92f1-1387-4c6c-b6a0-ce399cf22698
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
correlation: qa-eba20d38-b87c-48dc-9ff6-129fc146e542

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eba20d38-b87c-48dc-9ff6-129fc146e542
Content-Type: application/json

--- request body ---
{"handle":"qa-dddb478b86d0","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eba20d38-b87c-48dc-9ff6-129fc146e542
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eba20d38-b87c-48dc-9ff6-129fc146e542"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e47a19fb-c774-4c60-b888-cd0e8250f287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e47a19fb-c774-4c60-b888-cd0e8250f287
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e47a19fb-c774-4c60-b888-cd0e8250f287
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
correlation: qa-593f5e20-1c6b-40ec-bc33-f6c2c40a52ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-593f5e20-1c6b-40ec-bc33-f6c2c40a52ac
Content-Type: application/json

--- request body ---
{"handle":"qa-2085ee1da15e","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-593f5e20-1c6b-40ec-bc33-f6c2c40a52ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-593f5e20-1c6b-40ec-bc33-f6c2c40a52ac"}
```
