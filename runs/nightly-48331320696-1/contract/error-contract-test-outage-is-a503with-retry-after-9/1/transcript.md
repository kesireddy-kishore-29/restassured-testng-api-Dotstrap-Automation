# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-bc871d1d-d8e2-4294-b991-33b6d0dcfd80` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-80d71f5a-1351-41e1-9587-95efce640533` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-6b0f719a-c346-4420-95c5-8534f6a0d705` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-7948b965-b397-41c7-9ae7-ded3bbf664b6` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 13 | `qa-49ece720-238f-4ad6-a7ea-bd09b8631f5e` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-71ba3e5a-446c-412e-a890-b806c2664177` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-9ec4b1d4-c7b0-471c-8e90-70b4a7c2d61e` |
| 8 | `POST /v1/auth/token` | 401 | 40 | `qa-119100f7-2f98-4300-a1fa-fec11321b1b8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-3b5b0a32-06e3-483e-8d7f-60e6b2e26252` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-0744bd31-925d-4491-9dc3-998cff921316` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc871d1d-d8e2-4294-b991-33b6d0dcfd80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc871d1d-d8e2-4294-b991-33b6d0dcfd80
Content-Type: application/json

--- request body ---
{"handle":"qa-52dfa4961b47","displayName":"QA 52dfa4961b47","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc871d1d-d8e2-4294-b991-33b6d0dcfd80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Location: /v1/accounts/qa-52dfa4961b47
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c8cb5c32-7e48-4c6e-b0a9-439f64066e95","handle":"qa-52dfa4961b47","displayName":"QA 52dfa4961b47","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.733715795Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-80d71f5a-1351-41e1-9587-95efce640533

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80d71f5a-1351-41e1-9587-95efce640533
Content-Type: application/json

--- request body ---
{"handle":"qa-e821e8d850a7","displayName":"QA e821e8d850a7","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-80d71f5a-1351-41e1-9587-95efce640533
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Location: /v1/accounts/qa-e821e8d850a7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_723d22ac-b792-4d80-a506-077f7dc594b3","handle":"qa-e821e8d850a7","displayName":"QA e821e8d850a7","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.786963628Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6b0f719a-c346-4420-95c5-8534f6a0d705

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b0f719a-c346-4420-95c5-8534f6a0d705
Content-Type: application/json

--- request body ---
{"handle":"qa-52dfa4961b47","password":"****"}

--- response: 200 in 35 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b0f719a-c346-4420-95c5-8534f6a0d705
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c8cb5c32-7e48-4c6e-b0a9-439f64066e95"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7948b965-b397-41c7-9ae7-ded3bbf664b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7948b965-b397-41c7-9ae7-ded3bbf664b6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e821e8d850a7","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7948b965-b397-41c7-9ae7-ded3bbf664b6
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
Location: /v1/conversations/cnv_a3d2b1ca-c63a-4fa3-86c7-95e85660195b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a3d2b1ca-c63a-4fa3-86c7-95e85660195b","subject":"Error contract","status":"open","region":"eu","participants":["qa-52dfa4961b47","qa-e821e8d850a7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.855444210Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_a3d2b1ca-c63a-4fa3-86c7-95e85660195b/messages
correlation: qa-49ece720-238f-4ad6-a7ea-bd09b8631f5e

--- request headers ---
Accept: application/json
X-Fault-Key: afedec1e-3075-44d8-94b2-976c08f33aec
X-Fault: unavailable-once
X-Correlation-Id: qa-49ece720-238f-4ad6-a7ea-bd09b8631f5e
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49ece720-238f-4ad6-a7ea-bd09b8631f5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_a3d2b1ca-c63a-4fa3-86c7-95e85660195b/messages","correlationId":"qa-49ece720-238f-4ad6-a7ea-bd09b8631f5e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-71ba3e5a-446c-412e-a890-b806c2664177

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71ba3e5a-446c-412e-a890-b806c2664177
Content-Type: application/json

--- request body ---
{"handle":"qa-e821e8d850a7","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-71ba3e5a-446c-412e-a890-b806c2664177
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_723d22ac-b792-4d80-a506-077f7dc594b3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ec4b1d4-c7b0-471c-8e90-70b4a7c2d61e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ec4b1d4-c7b0-471c-8e90-70b4a7c2d61e
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ec4b1d4-c7b0-471c-8e90-70b4a7c2d61e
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
correlation: qa-119100f7-2f98-4300-a1fa-fec11321b1b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-119100f7-2f98-4300-a1fa-fec11321b1b8
Content-Type: application/json

--- request body ---
{"handle":"qa-e821e8d850a7","password":"****"}

--- response: 401 in 40 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-119100f7-2f98-4300-a1fa-fec11321b1b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-119100f7-2f98-4300-a1fa-fec11321b1b8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3b5b0a32-06e3-483e-8d7f-60e6b2e26252

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b5b0a32-06e3-483e-8d7f-60e6b2e26252
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3b5b0a32-06e3-483e-8d7f-60e6b2e26252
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
correlation: qa-0744bd31-925d-4491-9dc3-998cff921316

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0744bd31-925d-4491-9dc3-998cff921316
Content-Type: application/json

--- request body ---
{"handle":"qa-52dfa4961b47","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0744bd31-925d-4491-9dc3-998cff921316
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0744bd31-925d-4491-9dc3-998cff921316"}
```
