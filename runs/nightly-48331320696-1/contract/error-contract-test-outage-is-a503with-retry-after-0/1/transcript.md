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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-dc82d81d-d860-40e0-92c0-3bbd97b0cdc3` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-606334f7-0200-472c-9d97-eafddfee5a53` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-7d89da61-0695-4c49-858f-bf3fb2974ed3` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-b6c89662-4593-4951-b1ec-90ad5f93a657` |
| 5 | `POST /v1/auth/token` | 503 | 15 | `qa-94f06709-e9d9-4c43-9329-13c084ae463c` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-1885f1a4-fee9-4acd-b697-0612cf92e84b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-303f15e8-f822-4e1d-bd5b-a2498f2f2dbd` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-197c61a6-576f-4ab6-b420-c7c8521a33fa` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-fb05e3eb-a1c6-409d-8068-853e0e86a034` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-a6a0aae7-744b-4a93-abb9-2241a58f7bfb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc82d81d-d860-40e0-92c0-3bbd97b0cdc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc82d81d-d860-40e0-92c0-3bbd97b0cdc3
Content-Type: application/json

--- request body ---
{"handle":"qa-7562fdeda7f7","displayName":"QA 7562fdeda7f7","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc82d81d-d860-40e0-92c0-3bbd97b0cdc3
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
Location: /v1/accounts/qa-7562fdeda7f7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_168b353c-63ae-4cf7-8f44-8f92baf2cc66","handle":"qa-7562fdeda7f7","displayName":"QA 7562fdeda7f7","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.946120426Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-606334f7-0200-472c-9d97-eafddfee5a53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-606334f7-0200-472c-9d97-eafddfee5a53
Content-Type: application/json

--- request body ---
{"handle":"qa-53a781d981f9","displayName":"QA 53a781d981f9","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-606334f7-0200-472c-9d97-eafddfee5a53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Location: /v1/accounts/qa-53a781d981f9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ea4e3030-e8ad-42d8-8cfe-380eceb64e10","handle":"qa-53a781d981f9","displayName":"QA 53a781d981f9","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.991243446Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7d89da61-0695-4c49-858f-bf3fb2974ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d89da61-0695-4c49-858f-bf3fb2974ed3
Content-Type: application/json

--- request body ---
{"handle":"qa-7562fdeda7f7","password":"****"}

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d89da61-0695-4c49-858f-bf3fb2974ed3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_168b353c-63ae-4cf7-8f44-8f92baf2cc66"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b6c89662-4593-4951-b1ec-90ad5f93a657

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6c89662-4593-4951-b1ec-90ad5f93a657
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-53a781d981f9","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6c89662-4593-4951-b1ec-90ad5f93a657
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
Location: /v1/conversations/cnv_78d1193d-595e-49c0-9183-6c1260dfd199
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_78d1193d-595e-49c0-9183-6c1260dfd199","subject":"Error contract","status":"open","region":"eu","participants":["qa-7562fdeda7f7","qa-53a781d981f9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.076687594Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-94f06709-e9d9-4c43-9329-13c084ae463c

--- request headers ---
Accept: application/json
X-Fault-Key: edd5a12b-0984-49a2-a352-2e75b5c9e90d
X-Fault: unavailable-once
X-Correlation-Id: qa-94f06709-e9d9-4c43-9329-13c084ae463c
Content-Type: application/json

--- request body ---
{"handle":"qa-7562fdeda7f7","password":"****"}

--- response: 503 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94f06709-e9d9-4c43-9329-13c084ae463c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-94f06709-e9d9-4c43-9329-13c084ae463c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1885f1a4-fee9-4acd-b697-0612cf92e84b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1885f1a4-fee9-4acd-b697-0612cf92e84b
Content-Type: application/json

--- request body ---
{"handle":"qa-53a781d981f9","password":"****"}

--- response: 200 in 45 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1885f1a4-fee9-4acd-b697-0612cf92e84b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ea4e3030-e8ad-42d8-8cfe-380eceb64e10"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-303f15e8-f822-4e1d-bd5b-a2498f2f2dbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-303f15e8-f822-4e1d-bd5b-a2498f2f2dbd
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-303f15e8-f822-4e1d-bd5b-a2498f2f2dbd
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
correlation: qa-197c61a6-576f-4ab6-b420-c7c8521a33fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-197c61a6-576f-4ab6-b420-c7c8521a33fa
Content-Type: application/json

--- request body ---
{"handle":"qa-53a781d981f9","password":"****"}

--- response: 401 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-197c61a6-576f-4ab6-b420-c7c8521a33fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-197c61a6-576f-4ab6-b420-c7c8521a33fa"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fb05e3eb-a1c6-409d-8068-853e0e86a034

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb05e3eb-a1c6-409d-8068-853e0e86a034
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fb05e3eb-a1c6-409d-8068-853e0e86a034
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
correlation: qa-a6a0aae7-744b-4a93-abb9-2241a58f7bfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6a0aae7-744b-4a93-abb9-2241a58f7bfb
Content-Type: application/json

--- request body ---
{"handle":"qa-7562fdeda7f7","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6a0aae7-744b-4a93-abb9-2241a58f7bfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a6a0aae7-744b-4a93-abb9-2241a58f7bfb"}
```
