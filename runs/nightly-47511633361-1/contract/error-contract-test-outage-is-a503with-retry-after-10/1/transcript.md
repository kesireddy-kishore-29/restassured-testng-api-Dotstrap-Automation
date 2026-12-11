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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-6edd5c0f-528a-459e-964d-3775c56e8093` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-3d9e6c22-d8bc-4f48-a8dc-a1d29e7a2616` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-37cf4b15-09ea-4cf1-9600-d7816fe60acf` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-4e16faf9-f972-48b0-8c4c-1de5938d832e` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 7 | `qa-e1463a62-c405-4b66-8530-c5d2b487db18` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-0e750b5b-062a-44f6-bb41-16711d57af87` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-38d31128-bcd0-42db-a35a-e12cd0081567` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-131f001b-2743-46d5-bb2a-c6cf93a5bb63` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-d328ecd0-32f6-4cc1-88b0-f64cc55a1954` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-3c317769-9ef8-4f34-b0bb-916ab36ce55c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6edd5c0f-528a-459e-964d-3775c56e8093

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6edd5c0f-528a-459e-964d-3775c56e8093
Content-Type: application/json

--- request body ---
{"handle":"qa-6587c335f2ea","displayName":"QA 6587c335f2ea","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6edd5c0f-528a-459e-964d-3775c56e8093
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Location: /v1/accounts/qa-6587c335f2ea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c0801e99-63ea-4852-8d2e-2e9b15f0b952","handle":"qa-6587c335f2ea","displayName":"QA 6587c335f2ea","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.008711922Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3d9e6c22-d8bc-4f48-a8dc-a1d29e7a2616

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9e6c22-d8bc-4f48-a8dc-a1d29e7a2616
Content-Type: application/json

--- request body ---
{"handle":"qa-e858c71f035d","displayName":"QA e858c71f035d","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d9e6c22-d8bc-4f48-a8dc-a1d29e7a2616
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
Location: /v1/accounts/qa-e858c71f035d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_90786a24-5b60-4441-bbc0-dedd3c201ce3","handle":"qa-e858c71f035d","displayName":"QA e858c71f035d","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.041790208Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-37cf4b15-09ea-4cf1-9600-d7816fe60acf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37cf4b15-09ea-4cf1-9600-d7816fe60acf
Content-Type: application/json

--- request body ---
{"handle":"qa-6587c335f2ea","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-37cf4b15-09ea-4cf1-9600-d7816fe60acf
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c0801e99-63ea-4852-8d2e-2e9b15f0b952"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4e16faf9-f972-48b0-8c4c-1de5938d832e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e16faf9-f972-48b0-8c4c-1de5938d832e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e858c71f035d","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e16faf9-f972-48b0-8c4c-1de5938d832e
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
Location: /v1/conversations/cnv_4841f606-602f-45fc-a586-37915932005f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4841f606-602f-45fc-a586-37915932005f","subject":"Error contract","status":"open","region":"eu","participants":["qa-6587c335f2ea","qa-e858c71f035d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.097259205Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_4841f606-602f-45fc-a586-37915932005f/messages
correlation: qa-e1463a62-c405-4b66-8530-c5d2b487db18

--- request headers ---
Accept: application/json
X-Fault-Key: 505a0d8c-b8c1-4e7a-9f57-d19c66ee29ed
X-Fault: unavailable-once
X-Correlation-Id: qa-e1463a62-c405-4b66-8530-c5d2b487db18
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1463a62-c405-4b66-8530-c5d2b487db18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_4841f606-602f-45fc-a586-37915932005f/messages","correlationId":"qa-e1463a62-c405-4b66-8530-c5d2b487db18"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0e750b5b-062a-44f6-bb41-16711d57af87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e750b5b-062a-44f6-bb41-16711d57af87
Content-Type: application/json

--- request body ---
{"handle":"qa-e858c71f035d","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e750b5b-062a-44f6-bb41-16711d57af87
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_90786a24-5b60-4441-bbc0-dedd3c201ce3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38d31128-bcd0-42db-a35a-e12cd0081567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38d31128-bcd0-42db-a35a-e12cd0081567
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38d31128-bcd0-42db-a35a-e12cd0081567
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
correlation: qa-131f001b-2743-46d5-bb2a-c6cf93a5bb63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-131f001b-2743-46d5-bb2a-c6cf93a5bb63
Content-Type: application/json

--- request body ---
{"handle":"qa-e858c71f035d","password":"****"}

--- response: 401 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-131f001b-2743-46d5-bb2a-c6cf93a5bb63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-131f001b-2743-46d5-bb2a-c6cf93a5bb63"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d328ecd0-32f6-4cc1-88b0-f64cc55a1954

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d328ecd0-32f6-4cc1-88b0-f64cc55a1954
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d328ecd0-32f6-4cc1-88b0-f64cc55a1954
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
correlation: qa-3c317769-9ef8-4f34-b0bb-916ab36ce55c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c317769-9ef8-4f34-b0bb-916ab36ce55c
Content-Type: application/json

--- request body ---
{"handle":"qa-6587c335f2ea","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c317769-9ef8-4f34-b0bb-916ab36ce55c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c317769-9ef8-4f34-b0bb-916ab36ce55c"}
```
