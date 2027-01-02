# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-0df852b7-1683-4d64-af9a-2d45b9f8f889` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-b4295f7c-07a2-452b-8acd-6eb17e3464e8` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-a1f5d18f-f45d-45b3-af8e-5e1661c5244c` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-f020ae45-1c43-4340-ae65-b7b741827053` |
| 5 | `GET /v1/conversations/{id}` | 503 | 16 | `qa-bf398f23-c243-47a6-bc21-a71efd2fd7ac` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-0eb29a2b-da10-4572-af83-0b8d456797cb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-da79a009-893b-4f07-a916-60e87a1c1d05` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-6c036a72-cec7-444d-bc91-790f0fb40e95` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-8b9058c1-2514-45b3-9e03-e8f9942ab12c` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-87d49ce9-9ec4-4de7-9a27-91c73b2ce5c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0df852b7-1683-4d64-af9a-2d45b9f8f889

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df852b7-1683-4d64-af9a-2d45b9f8f889
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6f1ff61018","displayName":"QA ab6f1ff61018","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0df852b7-1683-4d64-af9a-2d45b9f8f889
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Location: /v1/accounts/qa-ab6f1ff61018
X-Served-Region: eu
Content-Length: 181

{"id":"acc_85f7fb9d-87a3-4d0d-888f-1173f00a2533","handle":"qa-ab6f1ff61018","displayName":"QA ab6f1ff61018","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.162833281Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b4295f7c-07a2-452b-8acd-6eb17e3464e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4295f7c-07a2-452b-8acd-6eb17e3464e8
Content-Type: application/json

--- request body ---
{"handle":"qa-81e93ffaf148","displayName":"QA 81e93ffaf148","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4295f7c-07a2-452b-8acd-6eb17e3464e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Location: /v1/accounts/qa-81e93ffaf148
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a94d8df-e7bc-41d5-9f30-da9d84b1957f","handle":"qa-81e93ffaf148","displayName":"QA 81e93ffaf148","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.199819401Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a1f5d18f-f45d-45b3-af8e-5e1661c5244c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1f5d18f-f45d-45b3-af8e-5e1661c5244c
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6f1ff61018","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1f5d18f-f45d-45b3-af8e-5e1661c5244c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85f7fb9d-87a3-4d0d-888f-1173f00a2533"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f020ae45-1c43-4340-ae65-b7b741827053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f020ae45-1c43-4340-ae65-b7b741827053
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-81e93ffaf148","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f020ae45-1c43-4340-ae65-b7b741827053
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
Location: /v1/conversations/cnv_9bb3fdda-b9b1-4007-a639-79953d5a954f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9bb3fdda-b9b1-4007-a639-79953d5a954f","subject":"Error contract","status":"open","region":"eu","participants":["qa-ab6f1ff61018","qa-81e93ffaf148"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.287123878Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_9bb3fdda-b9b1-4007-a639-79953d5a954f
correlation: qa-bf398f23-c243-47a6-bc21-a71efd2fd7ac

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ebb755fb-4e56-4bf1-b0d2-298f7201003b
X-Correlation-Id: qa-bf398f23-c243-47a6-bc21-a71efd2fd7ac
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf398f23-c243-47a6-bc21-a71efd2fd7ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9bb3fdda-b9b1-4007-a639-79953d5a954f","correlationId":"qa-bf398f23-c243-47a6-bc21-a71efd2fd7ac"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0eb29a2b-da10-4572-af83-0b8d456797cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eb29a2b-da10-4572-af83-0b8d456797cb
Content-Type: application/json

--- request body ---
{"handle":"qa-81e93ffaf148","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0eb29a2b-da10-4572-af83-0b8d456797cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a94d8df-e7bc-41d5-9f30-da9d84b1957f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da79a009-893b-4f07-a916-60e87a1c1d05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da79a009-893b-4f07-a916-60e87a1c1d05
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da79a009-893b-4f07-a916-60e87a1c1d05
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
correlation: qa-6c036a72-cec7-444d-bc91-790f0fb40e95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c036a72-cec7-444d-bc91-790f0fb40e95
Content-Type: application/json

--- request body ---
{"handle":"qa-81e93ffaf148","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c036a72-cec7-444d-bc91-790f0fb40e95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c036a72-cec7-444d-bc91-790f0fb40e95"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b9058c1-2514-45b3-9e03-e8f9942ab12c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b9058c1-2514-45b3-9e03-e8f9942ab12c
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b9058c1-2514-45b3-9e03-e8f9942ab12c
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
correlation: qa-87d49ce9-9ec4-4de7-9a27-91c73b2ce5c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87d49ce9-9ec4-4de7-9a27-91c73b2ce5c4
Content-Type: application/json

--- request body ---
{"handle":"qa-ab6f1ff61018","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87d49ce9-9ec4-4de7-9a27-91c73b2ce5c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87d49ce9-9ec4-4de7-9a27-91c73b2ce5c4"}
```
