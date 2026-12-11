# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-7e866acf-2cc2-4715-b749-9ead552dc2c5` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-64a9bb59-171a-4fd5-9074-186c60a6daac` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-a6efbeb4-7561-4582-bbf3-d403a609c7af` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-b4c3be53-32fa-4d9d-b4d3-87aac6899111` |
| 5 | `GET /v1/conversations` | 503 | 10 | `qa-3f394d97-41f9-4594-a696-e5a58cca366f` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-0c2bd6ee-9fd1-4749-b172-d6957a48038e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-5b9b6adb-025a-4052-9216-2ae412301ce8` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-e938926b-9a72-495e-aadb-ea297c89aa19` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-f0f13439-cd1b-4692-99f2-58ae9da6f6f0` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-9b33ba76-2dc7-43e4-8fd1-85056c894df2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7e866acf-2cc2-4715-b749-9ead552dc2c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e866acf-2cc2-4715-b749-9ead552dc2c5
Content-Type: application/json

--- request body ---
{"handle":"qa-bb296185473d","displayName":"QA bb296185473d","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e866acf-2cc2-4715-b749-9ead552dc2c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Location: /v1/accounts/qa-bb296185473d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95f076e1-27e7-4eff-9043-3f436eba5920","handle":"qa-bb296185473d","displayName":"QA bb296185473d","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.414234015Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-64a9bb59-171a-4fd5-9074-186c60a6daac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64a9bb59-171a-4fd5-9074-186c60a6daac
Content-Type: application/json

--- request body ---
{"handle":"qa-748a8187480f","displayName":"QA 748a8187480f","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-64a9bb59-171a-4fd5-9074-186c60a6daac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Location: /v1/accounts/qa-748a8187480f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c5b08aba-394d-4a3e-97a8-f6ed10f800b2","handle":"qa-748a8187480f","displayName":"QA 748a8187480f","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.450027593Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a6efbeb4-7561-4582-bbf3-d403a609c7af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6efbeb4-7561-4582-bbf3-d403a609c7af
Content-Type: application/json

--- request body ---
{"handle":"qa-bb296185473d","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6efbeb4-7561-4582-bbf3-d403a609c7af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95f076e1-27e7-4eff-9043-3f436eba5920"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b4c3be53-32fa-4d9d-b4d3-87aac6899111

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4c3be53-32fa-4d9d-b4d3-87aac6899111
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-748a8187480f","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4c3be53-32fa-4d9d-b4d3-87aac6899111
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
Location: /v1/conversations/cnv_0ecbf71a-bc8f-4145-b980-e2077d293d9d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0ecbf71a-bc8f-4145-b980-e2077d293d9d","subject":"Error contract","status":"open","region":"eu","participants":["qa-bb296185473d","qa-748a8187480f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.502675825Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-3f394d97-41f9-4594-a696-e5a58cca366f

--- request headers ---
Accept: application/json
X-Fault-Key: 870cfc6e-af98-4e67-96b1-02345780ca93
X-Fault: unavailable-once
X-Correlation-Id: qa-3f394d97-41f9-4594-a696-e5a58cca366f
Content-Type: application/json

--- response: 503 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f394d97-41f9-4594-a696-e5a58cca366f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-3f394d97-41f9-4594-a696-e5a58cca366f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0c2bd6ee-9fd1-4749-b172-d6957a48038e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c2bd6ee-9fd1-4749-b172-d6957a48038e
Content-Type: application/json

--- request body ---
{"handle":"qa-748a8187480f","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c2bd6ee-9fd1-4749-b172-d6957a48038e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c5b08aba-394d-4a3e-97a8-f6ed10f800b2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b9b6adb-025a-4052-9216-2ae412301ce8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b9b6adb-025a-4052-9216-2ae412301ce8
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b9b6adb-025a-4052-9216-2ae412301ce8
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
correlation: qa-e938926b-9a72-495e-aadb-ea297c89aa19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e938926b-9a72-495e-aadb-ea297c89aa19
Content-Type: application/json

--- request body ---
{"handle":"qa-748a8187480f","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e938926b-9a72-495e-aadb-ea297c89aa19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e938926b-9a72-495e-aadb-ea297c89aa19"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f0f13439-cd1b-4692-99f2-58ae9da6f6f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0f13439-cd1b-4692-99f2-58ae9da6f6f0
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f0f13439-cd1b-4692-99f2-58ae9da6f6f0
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
correlation: qa-9b33ba76-2dc7-43e4-8fd1-85056c894df2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b33ba76-2dc7-43e4-8fd1-85056c894df2
Content-Type: application/json

--- request body ---
{"handle":"qa-bb296185473d","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b33ba76-2dc7-43e4-8fd1-85056c894df2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b33ba76-2dc7-43e4-8fd1-85056c894df2"}
```
