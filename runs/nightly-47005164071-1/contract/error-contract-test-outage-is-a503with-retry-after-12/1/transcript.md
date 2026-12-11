# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-41298a26-9abf-42d6-9d50-2c3c9546a4e4` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-114023fe-9619-4c1b-af56-066bdd573d1d` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-f0fd4011-bff5-44d6-ade4-a466c7405111` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-86fe469f-f45c-47a8-aa9b-01b0cf903aba` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 11 | `qa-8c2f3bc3-5371-419a-aa1d-58871a04595c` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-61735cfc-55a0-47fc-94f7-cf26cdce4dee` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-b46a959b-bc1d-41d6-89d6-44e6030789e6` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-484c40f9-9f2c-4deb-8905-cbe0bb5904c0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-78be4da1-f11d-448f-aef3-3ec4c4d11e69` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-0c6bb1f1-f69e-4627-a8dc-9c57d60d809f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-41298a26-9abf-42d6-9d50-2c3c9546a4e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41298a26-9abf-42d6-9d50-2c3c9546a4e4
Content-Type: application/json

--- request body ---
{"handle":"qa-0761d51770c0","displayName":"QA 0761d51770c0","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-41298a26-9abf-42d6-9d50-2c3c9546a4e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Location: /v1/accounts/qa-0761d51770c0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_44418d78-964b-4de6-9927-4cc8dbb9372a","handle":"qa-0761d51770c0","displayName":"QA 0761d51770c0","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.773579803Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-114023fe-9619-4c1b-af56-066bdd573d1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-114023fe-9619-4c1b-af56-066bdd573d1d
Content-Type: application/json

--- request body ---
{"handle":"qa-63d6565ed7fe","displayName":"QA 63d6565ed7fe","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-114023fe-9619-4c1b-af56-066bdd573d1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 8
Location: /v1/accounts/qa-63d6565ed7fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_43889a5e-0fe0-42c6-9dae-8fb1aa6dcd28","handle":"qa-63d6565ed7fe","displayName":"QA 63d6565ed7fe","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.789321297Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f0fd4011-bff5-44d6-ade4-a466c7405111

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0fd4011-bff5-44d6-ade4-a466c7405111
Content-Type: application/json

--- request body ---
{"handle":"qa-0761d51770c0","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0fd4011-bff5-44d6-ade4-a466c7405111
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_44418d78-964b-4de6-9927-4cc8dbb9372a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-86fe469f-f45c-47a8-aa9b-01b0cf903aba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86fe469f-f45c-47a8-aa9b-01b0cf903aba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-63d6565ed7fe","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-86fe469f-f45c-47a8-aa9b-01b0cf903aba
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
Location: /v1/conversations/cnv_79599711-7329-47ec-92e8-5ed8d6a14750
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_79599711-7329-47ec-92e8-5ed8d6a14750","subject":"Error contract","status":"open","region":"eu","participants":["qa-0761d51770c0","qa-63d6565ed7fe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.831016248Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_79599711-7329-47ec-92e8-5ed8d6a14750/close
correlation: qa-8c2f3bc3-5371-419a-aa1d-58871a04595c

--- request headers ---
Accept: application/json
X-Fault-Key: 4954f8c9-06f2-41ea-863d-76a8c292dd38
X-Fault: unavailable-once
X-Correlation-Id: qa-8c2f3bc3-5371-419a-aa1d-58871a04595c
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c2f3bc3-5371-419a-aa1d-58871a04595c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_79599711-7329-47ec-92e8-5ed8d6a14750/close","correlationId":"qa-8c2f3bc3-5371-419a-aa1d-58871a04595c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-61735cfc-55a0-47fc-94f7-cf26cdce4dee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61735cfc-55a0-47fc-94f7-cf26cdce4dee
Content-Type: application/json

--- request body ---
{"handle":"qa-63d6565ed7fe","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-61735cfc-55a0-47fc-94f7-cf26cdce4dee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_43889a5e-0fe0-42c6-9dae-8fb1aa6dcd28"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b46a959b-bc1d-41d6-89d6-44e6030789e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b46a959b-bc1d-41d6-89d6-44e6030789e6
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b46a959b-bc1d-41d6-89d6-44e6030789e6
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
correlation: qa-484c40f9-9f2c-4deb-8905-cbe0bb5904c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-484c40f9-9f2c-4deb-8905-cbe0bb5904c0
Content-Type: application/json

--- request body ---
{"handle":"qa-63d6565ed7fe","password":"****"}

--- response: 401 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-484c40f9-9f2c-4deb-8905-cbe0bb5904c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-484c40f9-9f2c-4deb-8905-cbe0bb5904c0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78be4da1-f11d-448f-aef3-3ec4c4d11e69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78be4da1-f11d-448f-aef3-3ec4c4d11e69
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78be4da1-f11d-448f-aef3-3ec4c4d11e69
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
correlation: qa-0c6bb1f1-f69e-4627-a8dc-9c57d60d809f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c6bb1f1-f69e-4627-a8dc-9c57d60d809f
Content-Type: application/json

--- request body ---
{"handle":"qa-0761d51770c0","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c6bb1f1-f69e-4627-a8dc-9c57d60d809f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c6bb1f1-f69e-4627-a8dc-9c57d60d809f"}
```
