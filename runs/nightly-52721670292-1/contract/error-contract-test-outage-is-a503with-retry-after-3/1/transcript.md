# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 406 | `qa-81ad3f3e-cfaf-4d55-9372-e4e4ad434477` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-c56fcb18-5e4d-4f1a-8c0e-aee13cc8ad8e` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-79da9ab6-bccf-4b62-853c-33fcb307bc22` |
| 4 | `POST /v1/conversations` | 201 | 58 | `qa-a8df2d60-39e3-4a08-b8a9-bd2cd238d11c` |
| 5 | `PATCH /v1/accounts/me` | 503 | 37 | `qa-33fce17e-cc41-47f5-8d4b-c06293c34e44` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-93673f3c-a6e6-4437-81a5-f1c1b46ee341` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-e33bfe65-b3e5-45d8-b8fe-7f88cde37edb` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-9cd009c3-3f63-4965-803c-12d2d779bcd8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-165f7ee0-59bd-4678-8b7a-619dcfa0ea9e` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-ce238011-293d-453e-9f33-7c0c5cd38158` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-81ad3f3e-cfaf-4d55-9372-e4e4ad434477

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81ad3f3e-cfaf-4d55-9372-e4e4ad434477
Content-Type: application/json

--- request body ---
{"handle":"qa-e6d6ec036867","displayName":"QA e6d6ec036867","password":"****","region":"eu"}

--- response: 201 in 406 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-81ad3f3e-cfaf-4d55-9372-e4e4ad434477
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-e6d6ec036867
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae4a6e93-afee-4519-85ff-5ee613e414d5","handle":"qa-e6d6ec036867","displayName":"QA e6d6ec036867","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.418228917Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c56fcb18-5e4d-4f1a-8c0e-aee13cc8ad8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c56fcb18-5e4d-4f1a-8c0e-aee13cc8ad8e
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd05e6dd560","displayName":"QA 2fd05e6dd560","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c56fcb18-5e4d-4f1a-8c0e-aee13cc8ad8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-2fd05e6dd560
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a630d5d3-c4b0-472d-ac4a-f42b8cbeba8e","handle":"qa-2fd05e6dd560","displayName":"QA 2fd05e6dd560","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.837353893Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-79da9ab6-bccf-4b62-853c-33fcb307bc22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79da9ab6-bccf-4b62-853c-33fcb307bc22
Content-Type: application/json

--- request body ---
{"handle":"qa-e6d6ec036867","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-79da9ab6-bccf-4b62-853c-33fcb307bc22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae4a6e93-afee-4519-85ff-5ee613e414d5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a8df2d60-39e3-4a08-b8a9-bd2cd238d11c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8df2d60-39e3-4a08-b8a9-bd2cd238d11c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2fd05e6dd560","subject":"Error contract","message":"Hi"}

--- response: 201 in 58 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8df2d60-39e3-4a08-b8a9-bd2cd238d11c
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
Location: /v1/conversations/cnv_672a647a-9530-4ef5-ba5f-011e8805e313
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_672a647a-9530-4ef5-ba5f-011e8805e313","subject":"Error contract","status":"open","region":"eu","participants":["qa-e6d6ec036867","qa-2fd05e6dd560"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.026983081Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-33fce17e-cc41-47f5-8d4b-c06293c34e44

--- request headers ---
Accept: application/json
X-Fault-Key: 5d957b86-a814-496b-b46c-ea62ef86a641
X-Fault: unavailable-once
X-Correlation-Id: qa-33fce17e-cc41-47f5-8d4b-c06293c34e44
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 37 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33fce17e-cc41-47f5-8d4b-c06293c34e44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-33fce17e-cc41-47f5-8d4b-c06293c34e44"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-93673f3c-a6e6-4437-81a5-f1c1b46ee341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93673f3c-a6e6-4437-81a5-f1c1b46ee341
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd05e6dd560","password":"****"}

--- response: 200 in 47 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-93673f3c-a6e6-4437-81a5-f1c1b46ee341
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a630d5d3-c4b0-472d-ac4a-f42b8cbeba8e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e33bfe65-b3e5-45d8-b8fe-7f88cde37edb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e33bfe65-b3e5-45d8-b8fe-7f88cde37edb
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e33bfe65-b3e5-45d8-b8fe-7f88cde37edb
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
correlation: qa-9cd009c3-3f63-4965-803c-12d2d779bcd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cd009c3-3f63-4965-803c-12d2d779bcd8
Content-Type: application/json

--- request body ---
{"handle":"qa-2fd05e6dd560","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cd009c3-3f63-4965-803c-12d2d779bcd8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9cd009c3-3f63-4965-803c-12d2d779bcd8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-165f7ee0-59bd-4678-8b7a-619dcfa0ea9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-165f7ee0-59bd-4678-8b7a-619dcfa0ea9e
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-165f7ee0-59bd-4678-8b7a-619dcfa0ea9e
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
correlation: qa-ce238011-293d-453e-9f33-7c0c5cd38158

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce238011-293d-453e-9f33-7c0c5cd38158
Content-Type: application/json

--- request body ---
{"handle":"qa-e6d6ec036867","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce238011-293d-453e-9f33-7c0c5cd38158
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce238011-293d-453e-9f33-7c0c5cd38158"}
```
