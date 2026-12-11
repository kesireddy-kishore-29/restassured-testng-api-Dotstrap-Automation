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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-2d680958-bd6b-4450-8aa7-38e3540f41d8` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-878256e5-7b7e-47a4-95e3-575ef46267e8` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-efa6fe9e-7de7-4776-9ed5-e4e29b61238d` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-9779841d-0359-4f1a-9506-3696501b3666` |
| 5 | `GET /v1/admin/stats` | 503 | 10 | `qa-14a0092b-3efc-4395-bbf8-a9fcdd4d7cc7` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-b2a28dd0-29cb-4722-9562-88d209015b2b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-10ca4cd7-dcbb-4018-bb31-dd8c2751e3be` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-ed0f73b1-2bdc-469c-b6c1-42e474da6e00` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-8b6e0ee1-38a5-46c7-a970-875039cb62f4` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-a867d573-a8a4-4a4e-9085-0db887f0a8fc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2d680958-bd6b-4450-8aa7-38e3540f41d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d680958-bd6b-4450-8aa7-38e3540f41d8
Content-Type: application/json

--- request body ---
{"handle":"qa-3ec969d0f95b","displayName":"QA 3ec969d0f95b","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d680958-bd6b-4450-8aa7-38e3540f41d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Location: /v1/accounts/qa-3ec969d0f95b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62a6fc6b-b76e-4eb5-a475-c23b9440bc18","handle":"qa-3ec969d0f95b","displayName":"QA 3ec969d0f95b","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.516430563Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-878256e5-7b7e-47a4-95e3-575ef46267e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-878256e5-7b7e-47a4-95e3-575ef46267e8
Content-Type: application/json

--- request body ---
{"handle":"qa-122b795534d5","displayName":"QA 122b795534d5","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-878256e5-7b7e-47a4-95e3-575ef46267e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Location: /v1/accounts/qa-122b795534d5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_43f2dab2-fddb-4db2-be5c-0df4219aad3d","handle":"qa-122b795534d5","displayName":"QA 122b795534d5","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.556421773Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-efa6fe9e-7de7-4776-9ed5-e4e29b61238d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efa6fe9e-7de7-4776-9ed5-e4e29b61238d
Content-Type: application/json

--- request body ---
{"handle":"qa-3ec969d0f95b","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-efa6fe9e-7de7-4776-9ed5-e4e29b61238d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62a6fc6b-b76e-4eb5-a475-c23b9440bc18"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9779841d-0359-4f1a-9506-3696501b3666

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9779841d-0359-4f1a-9506-3696501b3666
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-122b795534d5","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9779841d-0359-4f1a-9506-3696501b3666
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
Location: /v1/conversations/cnv_37beae4b-1367-44b3-be5e-96c1d51714d7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_37beae4b-1367-44b3-be5e-96c1d51714d7","subject":"Error contract","status":"open","region":"eu","participants":["qa-3ec969d0f95b","qa-122b795534d5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.637091544Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-14a0092b-3efc-4395-bbf8-a9fcdd4d7cc7

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 81229809-bdd7-4709-9b12-d8b3529acb92
X-Correlation-Id: qa-14a0092b-3efc-4395-bbf8-a9fcdd4d7cc7
Content-Type: application/json

--- response: 503 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14a0092b-3efc-4395-bbf8-a9fcdd4d7cc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-14a0092b-3efc-4395-bbf8-a9fcdd4d7cc7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b2a28dd0-29cb-4722-9562-88d209015b2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2a28dd0-29cb-4722-9562-88d209015b2b
Content-Type: application/json

--- request body ---
{"handle":"qa-122b795534d5","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2a28dd0-29cb-4722-9562-88d209015b2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_43f2dab2-fddb-4db2-be5c-0df4219aad3d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10ca4cd7-dcbb-4018-bb31-dd8c2751e3be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10ca4cd7-dcbb-4018-bb31-dd8c2751e3be
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-10ca4cd7-dcbb-4018-bb31-dd8c2751e3be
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
correlation: qa-ed0f73b1-2bdc-469c-b6c1-42e474da6e00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed0f73b1-2bdc-469c-b6c1-42e474da6e00
Content-Type: application/json

--- request body ---
{"handle":"qa-122b795534d5","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed0f73b1-2bdc-469c-b6c1-42e474da6e00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed0f73b1-2bdc-469c-b6c1-42e474da6e00"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b6e0ee1-38a5-46c7-a970-875039cb62f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b6e0ee1-38a5-46c7-a970-875039cb62f4
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b6e0ee1-38a5-46c7-a970-875039cb62f4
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
correlation: qa-a867d573-a8a4-4a4e-9085-0db887f0a8fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a867d573-a8a4-4a4e-9085-0db887f0a8fc
Content-Type: application/json

--- request body ---
{"handle":"qa-3ec969d0f95b","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a867d573-a8a4-4a4e-9085-0db887f0a8fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a867d573-a8a4-4a4e-9085-0db887f0a8fc"}
```
