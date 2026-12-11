# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-c6bdc387-8a71-4927-b4f1-c813c8810eff` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-0a3ce7c8-7c5a-44b0-a6b5-9c50a592958e` |
| 3 | `POST /v1/auth/token` | 200 | 78 | `qa-313efc40-f8d1-4882-919f-c135f75764ed` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-09887b30-1db0-438a-b1ec-bc0124b4c1e3` |
| 5 | `POST /v1/accounts` | 415 | 20 | `qa-723194e1-2fd5-40c2-9f75-2a17b8dbd0c8` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-c31ee449-a8ee-40cc-80cf-b431461c8c79` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-3eeb5a06-5bdf-4227-9618-db39460a74f1` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-625e8a9a-a869-4d8b-8dd5-b057d007fb5c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-071eec14-1566-43c4-977b-fc7141e8682e` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-a63dd739-21af-4a15-9944-0443c24ff4a6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c6bdc387-8a71-4927-b4f1-c813c8810eff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6bdc387-8a71-4927-b4f1-c813c8810eff
Content-Type: application/json

--- request body ---
{"handle":"qa-fec8a9a8dc7e","displayName":"QA fec8a9a8dc7e","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6bdc387-8a71-4927-b4f1-c813c8810eff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 7
Location: /v1/accounts/qa-fec8a9a8dc7e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_594fc5d7-b96e-466e-a4b0-3be3b4eaedb5","handle":"qa-fec8a9a8dc7e","displayName":"QA fec8a9a8dc7e","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.564111292Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0a3ce7c8-7c5a-44b0-a6b5-9c50a592958e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a3ce7c8-7c5a-44b0-a6b5-9c50a592958e
Content-Type: application/json

--- request body ---
{"handle":"qa-f253086f1718","displayName":"QA f253086f1718","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a3ce7c8-7c5a-44b0-a6b5-9c50a592958e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 7
Location: /v1/accounts/qa-f253086f1718
X-Served-Region: eu
Content-Length: 181

{"id":"acc_09798fbe-4d08-474a-94b5-9cf57f330678","handle":"qa-f253086f1718","displayName":"QA f253086f1718","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.627094468Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-313efc40-f8d1-4882-919f-c135f75764ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-313efc40-f8d1-4882-919f-c135f75764ed
Content-Type: application/json

--- request body ---
{"handle":"qa-fec8a9a8dc7e","password":"****"}

--- response: 200 in 78 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-313efc40-f8d1-4882-919f-c135f75764ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_594fc5d7-b96e-466e-a4b0-3be3b4eaedb5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-09887b30-1db0-438a-b1ec-bc0124b4c1e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09887b30-1db0-438a-b1ec-bc0124b4c1e3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f253086f1718","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-09887b30-1db0-438a-b1ec-bc0124b4c1e3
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
Location: /v1/conversations/cnv_661538af-f549-4a8b-948b-e29ee5eb1651
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_661538af-f549-4a8b-948b-e29ee5eb1651","subject":"Error contract","status":"open","region":"eu","participants":["qa-fec8a9a8dc7e","qa-f253086f1718"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.805133683Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-723194e1-2fd5-40c2-9f75-2a17b8dbd0c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-723194e1-2fd5-40c2-9f75-2a17b8dbd0c8
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-723194e1-2fd5-40c2-9f75-2a17b8dbd0c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 7
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-723194e1-2fd5-40c2-9f75-2a17b8dbd0c8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c31ee449-a8ee-40cc-80cf-b431461c8c79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c31ee449-a8ee-40cc-80cf-b431461c8c79
Content-Type: application/json

--- request body ---
{"handle":"qa-f253086f1718","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-c31ee449-a8ee-40cc-80cf-b431461c8c79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_09798fbe-4d08-474a-94b5-9cf57f330678"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3eeb5a06-5bdf-4227-9618-db39460a74f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eeb5a06-5bdf-4227-9618-db39460a74f1
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3eeb5a06-5bdf-4227-9618-db39460a74f1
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
correlation: qa-625e8a9a-a869-4d8b-8dd5-b057d007fb5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-625e8a9a-a869-4d8b-8dd5-b057d007fb5c
Content-Type: application/json

--- request body ---
{"handle":"qa-f253086f1718","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-625e8a9a-a869-4d8b-8dd5-b057d007fb5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-625e8a9a-a869-4d8b-8dd5-b057d007fb5c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-071eec14-1566-43c4-977b-fc7141e8682e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-071eec14-1566-43c4-977b-fc7141e8682e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-071eec14-1566-43c4-977b-fc7141e8682e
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
correlation: qa-a63dd739-21af-4a15-9944-0443c24ff4a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a63dd739-21af-4a15-9944-0443c24ff4a6
Content-Type: application/json

--- request body ---
{"handle":"qa-fec8a9a8dc7e","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a63dd739-21af-4a15-9944-0443c24ff4a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a63dd739-21af-4a15-9944-0443c24ff4a6"}
```
