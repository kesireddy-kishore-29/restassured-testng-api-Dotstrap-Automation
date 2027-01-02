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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-94744211-a707-430b-8277-26b0f04edfec` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-299bc8cc-b650-4c3f-888f-96ffaa89b059` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-57601845-e10f-4655-94d6-7a2392c54204` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-b0719cd1-344d-4e46-8bd1-71aa2ebbb436` |
| 5 | `GET /v1/admin/stats` | 503 | 21 | `qa-a2a3cdbf-f8cc-461b-a3b5-50eeeec1862c` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-20d3281e-88d8-4b11-ba18-163657e40939` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-e96cfb90-8b30-4a92-9e6a-dfd7738753cf` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-9375e005-c4e4-4fb5-b41b-5c837f4ca4f2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b004e22b-3584-4fb3-b76b-d1f067ba9ece` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-d08b4beb-93d3-4f2b-a17d-4338ae8d25a6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-94744211-a707-430b-8277-26b0f04edfec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94744211-a707-430b-8277-26b0f04edfec
Content-Type: application/json

--- request body ---
{"handle":"qa-d77bd24643a6","displayName":"QA d77bd24643a6","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-94744211-a707-430b-8277-26b0f04edfec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Location: /v1/accounts/qa-d77bd24643a6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a71f73cd-2be9-4359-b970-056bb14727d2","handle":"qa-d77bd24643a6","displayName":"QA d77bd24643a6","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.186099019Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-299bc8cc-b650-4c3f-888f-96ffaa89b059

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-299bc8cc-b650-4c3f-888f-96ffaa89b059
Content-Type: application/json

--- request body ---
{"handle":"qa-762a22a924ac","displayName":"QA 762a22a924ac","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-299bc8cc-b650-4c3f-888f-96ffaa89b059
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Location: /v1/accounts/qa-762a22a924ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c5342937-781a-43c8-9a7d-4ffb9dd78bfa","handle":"qa-762a22a924ac","displayName":"QA 762a22a924ac","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.224235233Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-57601845-e10f-4655-94d6-7a2392c54204

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57601845-e10f-4655-94d6-7a2392c54204
Content-Type: application/json

--- request body ---
{"handle":"qa-d77bd24643a6","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-57601845-e10f-4655-94d6-7a2392c54204
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a71f73cd-2be9-4359-b970-056bb14727d2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b0719cd1-344d-4e46-8bd1-71aa2ebbb436

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0719cd1-344d-4e46-8bd1-71aa2ebbb436
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-762a22a924ac","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0719cd1-344d-4e46-8bd1-71aa2ebbb436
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
Location: /v1/conversations/cnv_fd106fcc-3ea2-4942-a823-a05a2ae8f351
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fd106fcc-3ea2-4942-a823-a05a2ae8f351","subject":"Error contract","status":"open","region":"eu","participants":["qa-d77bd24643a6","qa-762a22a924ac"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:21.297109820Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-a2a3cdbf-f8cc-461b-a3b5-50eeeec1862c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 0f6fd0b8-603d-4fb1-819c-8cd5524bf87b
X-Correlation-Id: qa-a2a3cdbf-f8cc-461b-a3b5-50eeeec1862c
Content-Type: application/json

--- response: 503 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2a3cdbf-f8cc-461b-a3b5-50eeeec1862c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-a2a3cdbf-f8cc-461b-a3b5-50eeeec1862c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-20d3281e-88d8-4b11-ba18-163657e40939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20d3281e-88d8-4b11-ba18-163657e40939
Content-Type: application/json

--- request body ---
{"handle":"qa-762a22a924ac","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-20d3281e-88d8-4b11-ba18-163657e40939
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c5342937-781a-43c8-9a7d-4ffb9dd78bfa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e96cfb90-8b30-4a92-9e6a-dfd7738753cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e96cfb90-8b30-4a92-9e6a-dfd7738753cf
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e96cfb90-8b30-4a92-9e6a-dfd7738753cf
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
correlation: qa-9375e005-c4e4-4fb5-b41b-5c837f4ca4f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9375e005-c4e4-4fb5-b41b-5c837f4ca4f2
Content-Type: application/json

--- request body ---
{"handle":"qa-762a22a924ac","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9375e005-c4e4-4fb5-b41b-5c837f4ca4f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9375e005-c4e4-4fb5-b41b-5c837f4ca4f2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b004e22b-3584-4fb3-b76b-d1f067ba9ece

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b004e22b-3584-4fb3-b76b-d1f067ba9ece
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b004e22b-3584-4fb3-b76b-d1f067ba9ece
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
correlation: qa-d08b4beb-93d3-4f2b-a17d-4338ae8d25a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d08b4beb-93d3-4f2b-a17d-4338ae8d25a6
Content-Type: application/json

--- request body ---
{"handle":"qa-d77bd24643a6","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d08b4beb-93d3-4f2b-a17d-4338ae8d25a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d08b4beb-93d3-4f2b-a17d-4338ae8d25a6"}
```
