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
| 1 | `POST /v1/accounts` | 201 | 345 | `qa-12183498-40f4-4177-8374-b1a8c4ef8b30` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-5af5227e-c8ed-4ae4-a414-30de3b6381ee` |
| 3 | `POST /v1/auth/token` | 200 | 59 | `qa-3603b958-3e17-4255-be2f-68a3cd0639c6` |
| 4 | `POST /v1/conversations` | 201 | 61 | `qa-e46ed8d6-a790-4b80-9fcb-2f8874c3edf2` |
| 5 | `PATCH /v1/accounts/me` | 503 | 43 | `qa-e2e1f6d5-b969-48d8-bdbe-721d2d67a6cd` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-06b5cf91-1a6e-4323-8d8e-38c0da77faad` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-a54f8334-9db7-4498-bb0c-835a4930efd7` |
| 8 | `POST /v1/auth/token` | 401 | 56 | `qa-4a67d04c-1216-4fb6-81fb-be18afe62d05` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-07799b34-b717-4a50-a165-40f926b1870f` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-e0431721-086c-4d09-927a-683a6fc66a9b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-12183498-40f4-4177-8374-b1a8c4ef8b30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12183498-40f4-4177-8374-b1a8c4ef8b30
Content-Type: application/json

--- request body ---
{"handle":"qa-26a5da134d45","displayName":"QA 26a5da134d45","password":"****","region":"eu"}

--- response: 201 in 345 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-12183498-40f4-4177-8374-b1a8c4ef8b30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Location: /v1/accounts/qa-26a5da134d45
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04186460-1d2b-4c71-9017-096261da9303","handle":"qa-26a5da134d45","displayName":"QA 26a5da134d45","region":"eu","role":"user","createdAt":"2026-12-27T08:58:57.991113136Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5af5227e-c8ed-4ae4-a414-30de3b6381ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5af5227e-c8ed-4ae4-a414-30de3b6381ee
Content-Type: application/json

--- request body ---
{"handle":"qa-17aa31408458","displayName":"QA 17aa31408458","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-5af5227e-c8ed-4ae4-a414-30de3b6381ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-17aa31408458
X-Served-Region: eu
Content-Length: 181

{"id":"acc_78f1aa9b-f322-4a86-b4e8-ebea4f91d135","handle":"qa-17aa31408458","displayName":"QA 17aa31408458","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.358139268Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3603b958-3e17-4255-be2f-68a3cd0639c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3603b958-3e17-4255-be2f-68a3cd0639c6
Content-Type: application/json

--- request body ---
{"handle":"qa-26a5da134d45","password":"****"}

--- response: 200 in 59 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-3603b958-3e17-4255-be2f-68a3cd0639c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04186460-1d2b-4c71-9017-096261da9303"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e46ed8d6-a790-4b80-9fcb-2f8874c3edf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e46ed8d6-a790-4b80-9fcb-2f8874c3edf2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-17aa31408458","subject":"Error contract","message":"Hi"}

--- response: 201 in 61 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-e46ed8d6-a790-4b80-9fcb-2f8874c3edf2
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
Location: /v1/conversations/cnv_7fa3222f-819e-44b2-84f5-d9fbe7569ad0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7fa3222f-819e-44b2-84f5-d9fbe7569ad0","subject":"Error contract","status":"open","region":"eu","participants":["qa-26a5da134d45","qa-17aa31408458"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.529502669Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-e2e1f6d5-b969-48d8-bdbe-721d2d67a6cd

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 9659f832-4be0-478f-bdc5-14a5cf670e2d
X-Correlation-Id: qa-e2e1f6d5-b969-48d8-bdbe-721d2d67a6cd
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 43 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2e1f6d5-b969-48d8-bdbe-721d2d67a6cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-e2e1f6d5-b969-48d8-bdbe-721d2d67a6cd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-06b5cf91-1a6e-4323-8d8e-38c0da77faad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06b5cf91-1a6e-4323-8d8e-38c0da77faad
Content-Type: application/json

--- request body ---
{"handle":"qa-17aa31408458","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-06b5cf91-1a6e-4323-8d8e-38c0da77faad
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_78f1aa9b-f322-4a86-b4e8-ebea4f91d135"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a54f8334-9db7-4498-bb0c-835a4930efd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a54f8334-9db7-4498-bb0c-835a4930efd7
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a54f8334-9db7-4498-bb0c-835a4930efd7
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
correlation: qa-4a67d04c-1216-4fb6-81fb-be18afe62d05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a67d04c-1216-4fb6-81fb-be18afe62d05
Content-Type: application/json

--- request body ---
{"handle":"qa-17aa31408458","password":"****"}

--- response: 401 in 56 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a67d04c-1216-4fb6-81fb-be18afe62d05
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4a67d04c-1216-4fb6-81fb-be18afe62d05"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07799b34-b717-4a50-a165-40f926b1870f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07799b34-b717-4a50-a165-40f926b1870f
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07799b34-b717-4a50-a165-40f926b1870f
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
correlation: qa-e0431721-086c-4d09-927a-683a6fc66a9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0431721-086c-4d09-927a-683a6fc66a9b
Content-Type: application/json

--- request body ---
{"handle":"qa-26a5da134d45","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0431721-086c-4d09-927a-683a6fc66a9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0431721-086c-4d09-927a-683a6fc66a9b"}
```
