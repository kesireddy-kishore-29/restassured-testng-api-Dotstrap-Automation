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
| 1 | `POST /v1/accounts` | 201 | 367 | `qa-8de99bd1-86a5-401c-96e8-ce51fa635599` |
| 2 | `POST /v1/accounts` | 201 | 80 | `qa-84195cd2-c510-4846-b675-f23a5dee4820` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-b706840e-e099-4b07-b243-006d246a96ec` |
| 4 | `POST /v1/conversations` | 201 | 48 | `qa-045b5799-9eb6-4466-b7b0-57fe156c3167` |
| 5 | `GET /v1/accounts/me` | 503 | 14 | `qa-fa94faf0-29d4-4405-9546-132942e250de` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-67a4a054-9ef5-4da1-bc96-813bbef47293` |
| 7 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-e105fec2-c29c-4cd4-93d9-e33bf4fc760c` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-101df3e6-b1fe-40b4-a72d-a4e2700becff` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-865d3eeb-597c-4ac7-915a-12168e3421f8` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-99f6c63a-9659-4862-a2d2-14030affe29c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8de99bd1-86a5-401c-96e8-ce51fa635599

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8de99bd1-86a5-401c-96e8-ce51fa635599
Content-Type: application/json

--- request body ---
{"handle":"qa-ee617b6209aa","displayName":"QA ee617b6209aa","password":"****","region":"eu"}

--- response: 201 in 367 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-8de99bd1-86a5-401c-96e8-ce51fa635599
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-ee617b6209aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2d9e458-20c9-4f05-b9b2-92b4183539e1","handle":"qa-ee617b6209aa","displayName":"QA ee617b6209aa","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.070958757Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-84195cd2-c510-4846-b675-f23a5dee4820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84195cd2-c510-4846-b675-f23a5dee4820
Content-Type: application/json

--- request body ---
{"handle":"qa-c0bc808b25a7","displayName":"QA c0bc808b25a7","password":"****","region":"eu"}

--- response: 201 in 80 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-84195cd2-c510-4846-b675-f23a5dee4820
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
Location: /v1/accounts/qa-c0bc808b25a7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ca0de0a-9cec-4ebc-b240-ad85a072c5c8","handle":"qa-c0bc808b25a7","displayName":"QA c0bc808b25a7","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.376113759Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b706840e-e099-4b07-b243-006d246a96ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b706840e-e099-4b07-b243-006d246a96ec
Content-Type: application/json

--- request body ---
{"handle":"qa-ee617b6209aa","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b706840e-e099-4b07-b243-006d246a96ec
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2d9e458-20c9-4f05-b9b2-92b4183539e1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-045b5799-9eb6-4466-b7b0-57fe156c3167

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-045b5799-9eb6-4466-b7b0-57fe156c3167
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c0bc808b25a7","subject":"Error contract","message":"Hi"}

--- response: 201 in 48 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-045b5799-9eb6-4466-b7b0-57fe156c3167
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
Location: /v1/conversations/cnv_66d88294-a222-48a7-aac7-af1fc34fa12b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_66d88294-a222-48a7-aac7-af1fc34fa12b","subject":"Error contract","status":"open","region":"eu","participants":["qa-ee617b6209aa","qa-c0bc808b25a7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.539528273Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa94faf0-29d4-4405-9546-132942e250de

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ba16c6fa-34ee-4991-93fc-0a0f913d0380
X-Correlation-Id: qa-fa94faf0-29d4-4405-9546-132942e250de
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa94faf0-29d4-4405-9546-132942e250de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-fa94faf0-29d4-4405-9546-132942e250de"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-67a4a054-9ef5-4da1-bc96-813bbef47293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67a4a054-9ef5-4da1-bc96-813bbef47293
Content-Type: application/json

--- request body ---
{"handle":"qa-c0bc808b25a7","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-67a4a054-9ef5-4da1-bc96-813bbef47293
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ca0de0a-9cec-4ebc-b240-ad85a072c5c8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e105fec2-c29c-4cd4-93d9-e33bf4fc760c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e105fec2-c29c-4cd4-93d9-e33bf4fc760c
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e105fec2-c29c-4cd4-93d9-e33bf4fc760c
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
correlation: qa-101df3e6-b1fe-40b4-a72d-a4e2700becff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-101df3e6-b1fe-40b4-a72d-a4e2700becff
Content-Type: application/json

--- request body ---
{"handle":"qa-c0bc808b25a7","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-101df3e6-b1fe-40b4-a72d-a4e2700becff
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-101df3e6-b1fe-40b4-a72d-a4e2700becff"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-865d3eeb-597c-4ac7-915a-12168e3421f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-865d3eeb-597c-4ac7-915a-12168e3421f8
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-865d3eeb-597c-4ac7-915a-12168e3421f8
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
correlation: qa-99f6c63a-9659-4862-a2d2-14030affe29c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99f6c63a-9659-4862-a2d2-14030affe29c
Content-Type: application/json

--- request body ---
{"handle":"qa-ee617b6209aa","password":"****"}

--- response: 401 in 29 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99f6c63a-9659-4862-a2d2-14030affe29c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99f6c63a-9659-4862-a2d2-14030affe29c"}
```
