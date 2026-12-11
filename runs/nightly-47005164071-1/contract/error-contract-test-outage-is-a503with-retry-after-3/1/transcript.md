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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-6b17d021-104d-4e88-b503-7f3f41332188` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-79ddbf7b-801c-490d-9412-6d181c19c5a4` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-94e1d830-408b-4d44-8e0a-db12a03e35b4` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-b8ca1be4-5854-440f-9882-7675f263042f` |
| 5 | `PATCH /v1/accounts/me` | 503 | 30 | `qa-f5f0db29-28c3-46ec-8038-97e1e9280d54` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-28097b5d-9a39-4a7c-b148-0455fdd0cfb3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-d7c67218-cdfb-4397-a5d3-79a737b40ba1` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-c4ac249c-fdb5-4c01-baa0-69335495fcc6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-12cbc8c5-d49c-462c-8a5d-24a366dc52d8` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-26f1dd83-91de-4768-91a2-d39f831a89a6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6b17d021-104d-4e88-b503-7f3f41332188

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b17d021-104d-4e88-b503-7f3f41332188
Content-Type: application/json

--- request body ---
{"handle":"qa-765abec0bbbc","displayName":"QA 765abec0bbbc","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b17d021-104d-4e88-b503-7f3f41332188
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-765abec0bbbc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a93119a-690e-4683-a2ec-4bae62ae9f8e","handle":"qa-765abec0bbbc","displayName":"QA 765abec0bbbc","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.906741847Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-79ddbf7b-801c-490d-9412-6d181c19c5a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79ddbf7b-801c-490d-9412-6d181c19c5a4
Content-Type: application/json

--- request body ---
{"handle":"qa-e564d010b6eb","displayName":"QA e564d010b6eb","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-79ddbf7b-801c-490d-9412-6d181c19c5a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Location: /v1/accounts/qa-e564d010b6eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57eb912e-50d8-45b2-96ff-6f2406c9f20b","handle":"qa-e564d010b6eb","displayName":"QA e564d010b6eb","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.945636911Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-94e1d830-408b-4d44-8e0a-db12a03e35b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94e1d830-408b-4d44-8e0a-db12a03e35b4
Content-Type: application/json

--- request body ---
{"handle":"qa-765abec0bbbc","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-94e1d830-408b-4d44-8e0a-db12a03e35b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a93119a-690e-4683-a2ec-4bae62ae9f8e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b8ca1be4-5854-440f-9882-7675f263042f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8ca1be4-5854-440f-9882-7675f263042f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e564d010b6eb","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8ca1be4-5854-440f-9882-7675f263042f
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
Location: /v1/conversations/cnv_e306771c-1909-4900-836d-2930b6660e98
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e306771c-1909-4900-836d-2930b6660e98","subject":"Error contract","status":"open","region":"eu","participants":["qa-765abec0bbbc","qa-e564d010b6eb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.026853757Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-f5f0db29-28c3-46ec-8038-97e1e9280d54

--- request headers ---
Accept: application/json
X-Fault-Key: ea86a0e3-d095-4e5e-9ae2-c06cee37ded1
X-Fault: unavailable-once
X-Correlation-Id: qa-f5f0db29-28c3-46ec-8038-97e1e9280d54
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 30 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5f0db29-28c3-46ec-8038-97e1e9280d54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-f5f0db29-28c3-46ec-8038-97e1e9280d54"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-28097b5d-9a39-4a7c-b148-0455fdd0cfb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28097b5d-9a39-4a7c-b148-0455fdd0cfb3
Content-Type: application/json

--- request body ---
{"handle":"qa-e564d010b6eb","password":"****"}

--- response: 200 in 45 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-28097b5d-9a39-4a7c-b148-0455fdd0cfb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57eb912e-50d8-45b2-96ff-6f2406c9f20b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d7c67218-cdfb-4397-a5d3-79a737b40ba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7c67218-cdfb-4397-a5d3-79a737b40ba1
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d7c67218-cdfb-4397-a5d3-79a737b40ba1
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
correlation: qa-c4ac249c-fdb5-4c01-baa0-69335495fcc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4ac249c-fdb5-4c01-baa0-69335495fcc6
Content-Type: application/json

--- request body ---
{"handle":"qa-e564d010b6eb","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4ac249c-fdb5-4c01-baa0-69335495fcc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c4ac249c-fdb5-4c01-baa0-69335495fcc6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12cbc8c5-d49c-462c-8a5d-24a366dc52d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12cbc8c5-d49c-462c-8a5d-24a366dc52d8
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12cbc8c5-d49c-462c-8a5d-24a366dc52d8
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
correlation: qa-26f1dd83-91de-4768-91a2-d39f831a89a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26f1dd83-91de-4768-91a2-d39f831a89a6
Content-Type: application/json

--- request body ---
{"handle":"qa-765abec0bbbc","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26f1dd83-91de-4768-91a2-d39f831a89a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-26f1dd83-91de-4768-91a2-d39f831a89a6"}
```
