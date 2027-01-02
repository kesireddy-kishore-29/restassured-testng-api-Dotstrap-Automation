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
| 1 | `POST /v1/accounts` | 201 | 582 | `qa-cb2f80d7-f409-4a2b-82fa-bae09387e64e` |
| 2 | `POST /v1/accounts` | 201 | 76 | `qa-a88c3b98-9e67-454d-af29-017f25ad84e5` |
| 3 | `POST /v1/auth/token` | 200 | 90 | `qa-4e5efff2-756f-4b2f-9b38-d02df760e337` |
| 4 | `POST /v1/conversations` | 201 | 83 | `qa-02ba55fd-4ce0-48bd-aa4c-8e250abacf0a` |
| 5 | `POST /v1/auth/token` | 503 | 16 | `qa-2e952b54-ae2e-4bbb-8598-95ad2b0e1477` |
| 6 | `POST /v1/auth/token` | 200 | 61 | `qa-5c0f1de1-2d76-434f-93c2-71b6f839847e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-6fa29db9-8790-4195-8d11-6bc7e27ed5f4` |
| 8 | `POST /v1/auth/token` | 401 | 39 | `qa-0260c8af-e0bc-41c9-be75-e83155ad2db7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-07af8560-8e5e-453f-8bb9-e12207358d81` |
| 10 | `POST /v1/auth/token` | 401 | 41 | `qa-13a04e80-6d48-46ea-b1e5-541e5b860224` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cb2f80d7-f409-4a2b-82fa-bae09387e64e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb2f80d7-f409-4a2b-82fa-bae09387e64e
Content-Type: application/json

--- request body ---
{"handle":"qa-9aceda5a7676","displayName":"QA 9aceda5a7676","password":"****","region":"eu"}

--- response: 201 in 582 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb2f80d7-f409-4a2b-82fa-bae09387e64e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-9aceda5a7676
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5525799f-2e75-45b1-a65e-0f8f0a2f7b0e","handle":"qa-9aceda5a7676","displayName":"QA 9aceda5a7676","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.578688877Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a88c3b98-9e67-454d-af29-017f25ad84e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a88c3b98-9e67-454d-af29-017f25ad84e5
Content-Type: application/json

--- request body ---
{"handle":"qa-58ff313c0b73","displayName":"QA 58ff313c0b73","password":"****","region":"eu"}

--- response: 201 in 76 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a88c3b98-9e67-454d-af29-017f25ad84e5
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
Location: /v1/accounts/qa-58ff313c0b73
X-Served-Region: eu
Content-Length: 181

{"id":"acc_456f834d-11bf-4f52-b27f-ecad45343ab6","handle":"qa-58ff313c0b73","displayName":"QA 58ff313c0b73","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.026591307Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4e5efff2-756f-4b2f-9b38-d02df760e337

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e5efff2-756f-4b2f-9b38-d02df760e337
Content-Type: application/json

--- request body ---
{"handle":"qa-9aceda5a7676","password":"****"}

--- response: 200 in 90 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e5efff2-756f-4b2f-9b38-d02df760e337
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5525799f-2e75-45b1-a65e-0f8f0a2f7b0e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-02ba55fd-4ce0-48bd-aa4c-8e250abacf0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02ba55fd-4ce0-48bd-aa4c-8e250abacf0a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-58ff313c0b73","subject":"Error contract","message":"Hi"}

--- response: 201 in 83 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-02ba55fd-4ce0-48bd-aa4c-8e250abacf0a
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
Location: /v1/conversations/cnv_fc1384f3-486e-4093-a6fb-81b389be9827
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fc1384f3-486e-4093-a6fb-81b389be9827","subject":"Error contract","status":"open","region":"eu","participants":["qa-9aceda5a7676","qa-58ff313c0b73"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.301310673Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2e952b54-ae2e-4bbb-8598-95ad2b0e1477

--- request headers ---
Accept: application/json
X-Fault-Key: 52d65b6b-6b56-4f3f-8f76-f69e78776d6c
X-Fault: unavailable-once
X-Correlation-Id: qa-2e952b54-ae2e-4bbb-8598-95ad2b0e1477
Content-Type: application/json

--- request body ---
{"handle":"qa-9aceda5a7676","password":"****"}

--- response: 503 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e952b54-ae2e-4bbb-8598-95ad2b0e1477
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-2e952b54-ae2e-4bbb-8598-95ad2b0e1477"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5c0f1de1-2d76-434f-93c2-71b6f839847e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c0f1de1-2d76-434f-93c2-71b6f839847e
Content-Type: application/json

--- request body ---
{"handle":"qa-58ff313c0b73","password":"****"}

--- response: 200 in 61 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c0f1de1-2d76-434f-93c2-71b6f839847e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_456f834d-11bf-4f52-b27f-ecad45343ab6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6fa29db9-8790-4195-8d11-6bc7e27ed5f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fa29db9-8790-4195-8d11-6bc7e27ed5f4
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6fa29db9-8790-4195-8d11-6bc7e27ed5f4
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
correlation: qa-0260c8af-e0bc-41c9-be75-e83155ad2db7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0260c8af-e0bc-41c9-be75-e83155ad2db7
Content-Type: application/json

--- request body ---
{"handle":"qa-58ff313c0b73","password":"****"}

--- response: 401 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0260c8af-e0bc-41c9-be75-e83155ad2db7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0260c8af-e0bc-41c9-be75-e83155ad2db7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07af8560-8e5e-453f-8bb9-e12207358d81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07af8560-8e5e-453f-8bb9-e12207358d81
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07af8560-8e5e-453f-8bb9-e12207358d81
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
correlation: qa-13a04e80-6d48-46ea-b1e5-541e5b860224

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13a04e80-6d48-46ea-b1e5-541e5b860224
Content-Type: application/json

--- request body ---
{"handle":"qa-9aceda5a7676","password":"****"}

--- response: 401 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13a04e80-6d48-46ea-b1e5-541e5b860224
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-13a04e80-6d48-46ea-b1e5-541e5b860224"}
```
