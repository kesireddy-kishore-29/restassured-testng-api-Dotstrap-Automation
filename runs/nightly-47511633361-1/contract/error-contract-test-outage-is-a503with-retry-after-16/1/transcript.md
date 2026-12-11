# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-26e852af-3c0c-434d-8ec6-e5815337f77a` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-9c6aa6f4-aaad-42e7-950b-b56e423a1fe8` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-70cdc85d-23b8-428c-a549-a64308da08ed` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-ab510013-1cfe-404f-922f-dd4b543cf665` |
| 5 | `GET /v1/admin/stats` | 503 | 8 | `qa-4ae79eab-52e6-47d9-9795-f2f377df97d2` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-2c799a00-d0a5-4739-aa46-8f8796e94dc3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-126a6cd6-0d02-40ab-a6e4-9234ea8d0968` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-915a60e0-506b-4519-b1ba-0ca1052ff6b9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-fab8122b-82a4-4478-b932-d32f7a14bd4b` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-35eb0dae-663b-4551-8cba-c80a08b653af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-26e852af-3c0c-434d-8ec6-e5815337f77a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26e852af-3c0c-434d-8ec6-e5815337f77a
Content-Type: application/json

--- request body ---
{"handle":"qa-eeea2d8c757b","displayName":"QA eeea2d8c757b","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-26e852af-3c0c-434d-8ec6-e5815337f77a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Location: /v1/accounts/qa-eeea2d8c757b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7553020e-5b6d-46b8-a92c-c80f3693c10a","handle":"qa-eeea2d8c757b","displayName":"QA eeea2d8c757b","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.739038438Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9c6aa6f4-aaad-42e7-950b-b56e423a1fe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c6aa6f4-aaad-42e7-950b-b56e423a1fe8
Content-Type: application/json

--- request body ---
{"handle":"qa-768fc0f9980a","displayName":"QA 768fc0f9980a","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c6aa6f4-aaad-42e7-950b-b56e423a1fe8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Location: /v1/accounts/qa-768fc0f9980a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76b3ef09-737f-437a-aba6-8f67475d6220","handle":"qa-768fc0f9980a","displayName":"QA 768fc0f9980a","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.781092394Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-70cdc85d-23b8-428c-a549-a64308da08ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70cdc85d-23b8-428c-a549-a64308da08ed
Content-Type: application/json

--- request body ---
{"handle":"qa-eeea2d8c757b","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-70cdc85d-23b8-428c-a549-a64308da08ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7553020e-5b6d-46b8-a92c-c80f3693c10a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ab510013-1cfe-404f-922f-dd4b543cf665

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab510013-1cfe-404f-922f-dd4b543cf665
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-768fc0f9980a","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab510013-1cfe-404f-922f-dd4b543cf665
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
Location: /v1/conversations/cnv_3316b7cf-e229-4d23-bfc1-1077622f8636
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3316b7cf-e229-4d23-bfc1-1077622f8636","subject":"Error contract","status":"open","region":"eu","participants":["qa-eeea2d8c757b","qa-768fc0f9980a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.842120536Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-4ae79eab-52e6-47d9-9795-f2f377df97d2

--- request headers ---
Accept: application/json
X-Fault-Key: 1cf573ff-7cf2-4d5e-828d-a14fd30425bd
X-Fault: unavailable-once
X-Correlation-Id: qa-4ae79eab-52e6-47d9-9795-f2f377df97d2
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ae79eab-52e6-47d9-9795-f2f377df97d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-4ae79eab-52e6-47d9-9795-f2f377df97d2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2c799a00-d0a5-4739-aa46-8f8796e94dc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c799a00-d0a5-4739-aa46-8f8796e94dc3
Content-Type: application/json

--- request body ---
{"handle":"qa-768fc0f9980a","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c799a00-d0a5-4739-aa46-8f8796e94dc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76b3ef09-737f-437a-aba6-8f67475d6220"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-126a6cd6-0d02-40ab-a6e4-9234ea8d0968

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-126a6cd6-0d02-40ab-a6e4-9234ea8d0968
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-126a6cd6-0d02-40ab-a6e4-9234ea8d0968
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
correlation: qa-915a60e0-506b-4519-b1ba-0ca1052ff6b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-915a60e0-506b-4519-b1ba-0ca1052ff6b9
Content-Type: application/json

--- request body ---
{"handle":"qa-768fc0f9980a","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-915a60e0-506b-4519-b1ba-0ca1052ff6b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-915a60e0-506b-4519-b1ba-0ca1052ff6b9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fab8122b-82a4-4478-b932-d32f7a14bd4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fab8122b-82a4-4478-b932-d32f7a14bd4b
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fab8122b-82a4-4478-b932-d32f7a14bd4b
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
correlation: qa-35eb0dae-663b-4551-8cba-c80a08b653af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35eb0dae-663b-4551-8cba-c80a08b653af
Content-Type: application/json

--- request body ---
{"handle":"qa-eeea2d8c757b","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35eb0dae-663b-4551-8cba-c80a08b653af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-35eb0dae-663b-4551-8cba-c80a08b653af"}
```
