# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 58 | `qa-b2cf2dd2-fc9f-4b68-bfa0-1a35e66a8b9a` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-233e87f4-ceb5-45fa-965b-952d36d8cc07` |
| 3 | `POST /v1/auth/token` | 200 | 69 | `qa-1d2b60b3-077a-408c-bdee-51b6183e594d` |
| 4 | `POST /v1/conversations` | 201 | 49 | `qa-3b989d3b-806b-4cdc-8e31-cd550ae902c6` |
| 5 | `DELETE /v1/accounts/me` | 503 | 23 | `qa-3d11083d-66c8-4c47-b38d-eb4e1194c8e4` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-7da8a59f-702b-46bd-9a2d-d21620d52812` |
| 7 | `DELETE /v1/accounts/me` | 204 | 42 | `qa-bc54ef44-45da-4797-b00b-3fc56c6b82bc` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-4eca7bc4-6513-4515-9b2f-1e2f7aaae454` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-47376223-cb32-4331-a44e-cb0d0fb14cdb` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-4488e9e1-d8ae-473d-8001-d2cd84163a7e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b2cf2dd2-fc9f-4b68-bfa0-1a35e66a8b9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2cf2dd2-fc9f-4b68-bfa0-1a35e66a8b9a
Content-Type: application/json

--- request body ---
{"handle":"qa-be8aa641808d","displayName":"QA be8aa641808d","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2cf2dd2-fc9f-4b68-bfa0-1a35e66a8b9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Location: /v1/accounts/qa-be8aa641808d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cbe87b61-2aca-4f55-b21c-7789e63cd5ec","handle":"qa-be8aa641808d","displayName":"QA be8aa641808d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.613987980Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-233e87f4-ceb5-45fa-965b-952d36d8cc07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-233e87f4-ceb5-45fa-965b-952d36d8cc07
Content-Type: application/json

--- request body ---
{"handle":"qa-2a125a25b803","displayName":"QA 2a125a25b803","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-233e87f4-ceb5-45fa-965b-952d36d8cc07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Location: /v1/accounts/qa-2a125a25b803
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5cc09009-2f43-4fef-a880-6da9374fefa3","handle":"qa-2a125a25b803","displayName":"QA 2a125a25b803","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.664072061Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1d2b60b3-077a-408c-bdee-51b6183e594d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d2b60b3-077a-408c-bdee-51b6183e594d
Content-Type: application/json

--- request body ---
{"handle":"qa-be8aa641808d","password":"****"}

--- response: 200 in 69 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d2b60b3-077a-408c-bdee-51b6183e594d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cbe87b61-2aca-4f55-b21c-7789e63cd5ec"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3b989d3b-806b-4cdc-8e31-cd550ae902c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b989d3b-806b-4cdc-8e31-cd550ae902c6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a125a25b803","subject":"Error contract","message":"Hi"}

--- response: 201 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b989d3b-806b-4cdc-8e31-cd550ae902c6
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
Location: /v1/conversations/cnv_2b4f77a7-5234-4199-8ec8-17cca32d9129
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2b4f77a7-5234-4199-8ec8-17cca32d9129","subject":"Error contract","status":"open","region":"eu","participants":["qa-be8aa641808d","qa-2a125a25b803"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.847684971Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d11083d-66c8-4c47-b38d-eb4e1194c8e4

--- request headers ---
Accept: application/json
X-Fault-Key: 79805844-a9e9-4aa6-bad4-9c66f6881b0b
X-Fault: unavailable-once
X-Correlation-Id: qa-3d11083d-66c8-4c47-b38d-eb4e1194c8e4
Content-Type: application/json

--- response: 503 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d11083d-66c8-4c47-b38d-eb4e1194c8e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-3d11083d-66c8-4c47-b38d-eb4e1194c8e4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7da8a59f-702b-46bd-9a2d-d21620d52812

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7da8a59f-702b-46bd-9a2d-d21620d52812
Content-Type: application/json

--- request body ---
{"handle":"qa-2a125a25b803","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7da8a59f-702b-46bd-9a2d-d21620d52812
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5cc09009-2f43-4fef-a880-6da9374fefa3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc54ef44-45da-4797-b00b-3fc56c6b82bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc54ef44-45da-4797-b00b-3fc56c6b82bc
Content-Type: application/json

--- response: 204 in 42 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc54ef44-45da-4797-b00b-3fc56c6b82bc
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
correlation: qa-4eca7bc4-6513-4515-9b2f-1e2f7aaae454

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eca7bc4-6513-4515-9b2f-1e2f7aaae454
Content-Type: application/json

--- request body ---
{"handle":"qa-2a125a25b803","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4eca7bc4-6513-4515-9b2f-1e2f7aaae454
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4eca7bc4-6513-4515-9b2f-1e2f7aaae454"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-47376223-cb32-4331-a44e-cb0d0fb14cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47376223-cb32-4331-a44e-cb0d0fb14cdb
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-47376223-cb32-4331-a44e-cb0d0fb14cdb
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
correlation: qa-4488e9e1-d8ae-473d-8001-d2cd84163a7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4488e9e1-d8ae-473d-8001-d2cd84163a7e
Content-Type: application/json

--- request body ---
{"handle":"qa-be8aa641808d","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4488e9e1-d8ae-473d-8001-d2cd84163a7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4488e9e1-d8ae-473d-8001-d2cd84163a7e"}
```
