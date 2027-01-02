# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-e10db033-200d-4827-9396-95eb79dddf62` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-af44faa7-c6ce-436a-9586-419a59597022` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-74990b20-0d4d-4c8d-a59e-46f146563f35` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-978ea0df-9dee-41e3-add5-3c39d326b286` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 19 | `qa-87009b38-533d-4dca-b125-6ba67e6ed291` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-7536bec8-587a-4e68-bb40-acc77725927d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-7eb0a399-ff1e-48ae-b138-9f67a50812ed` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-32ee45c7-6345-4dde-85b2-78b644e08981` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-b8b9da64-03ce-4423-b7af-b577126a4523` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-6a8fcd4a-c1e0-4a1d-81f4-c9e261ed4d05` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e10db033-200d-4827-9396-95eb79dddf62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e10db033-200d-4827-9396-95eb79dddf62
Content-Type: application/json

--- request body ---
{"handle":"qa-db929264a89c","displayName":"QA db929264a89c","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e10db033-200d-4827-9396-95eb79dddf62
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
Location: /v1/accounts/qa-db929264a89c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f0bfd56c-5127-40cf-a3e2-b09e9a2f9434","handle":"qa-db929264a89c","displayName":"QA db929264a89c","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.280894086Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-af44faa7-c6ce-436a-9586-419a59597022

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af44faa7-c6ce-436a-9586-419a59597022
Content-Type: application/json

--- request body ---
{"handle":"qa-083b8581bac7","displayName":"QA 083b8581bac7","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-af44faa7-c6ce-436a-9586-419a59597022
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Location: /v1/accounts/qa-083b8581bac7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6c1cbf54-21b5-449b-b19e-6bffffe609c2","handle":"qa-083b8581bac7","displayName":"QA 083b8581bac7","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.336711002Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-74990b20-0d4d-4c8d-a59e-46f146563f35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74990b20-0d4d-4c8d-a59e-46f146563f35
Content-Type: application/json

--- request body ---
{"handle":"qa-db929264a89c","password":"****"}

--- response: 200 in 41 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-74990b20-0d4d-4c8d-a59e-46f146563f35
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f0bfd56c-5127-40cf-a3e2-b09e9a2f9434"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-978ea0df-9dee-41e3-add5-3c39d326b286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-978ea0df-9dee-41e3-add5-3c39d326b286
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-083b8581bac7","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-978ea0df-9dee-41e3-add5-3c39d326b286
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
Location: /v1/conversations/cnv_9a1283fb-152d-4a58-82ca-d239818a7020
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9a1283fb-152d-4a58-82ca-d239818a7020","subject":"Error contract","status":"open","region":"eu","participants":["qa-db929264a89c","qa-083b8581bac7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.461050655Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9a1283fb-152d-4a58-82ca-d239818a7020/read
correlation: qa-87009b38-533d-4dca-b125-6ba67e6ed291

--- request headers ---
Accept: application/json
X-Fault-Key: efe4a90f-5e8e-475d-aa5d-dd73698b6fef
X-Fault: unavailable-once
X-Correlation-Id: qa-87009b38-533d-4dca-b125-6ba67e6ed291
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87009b38-533d-4dca-b125-6ba67e6ed291
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9a1283fb-152d-4a58-82ca-d239818a7020/read","correlationId":"qa-87009b38-533d-4dca-b125-6ba67e6ed291"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7536bec8-587a-4e68-bb40-acc77725927d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7536bec8-587a-4e68-bb40-acc77725927d
Content-Type: application/json

--- request body ---
{"handle":"qa-083b8581bac7","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7536bec8-587a-4e68-bb40-acc77725927d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c1cbf54-21b5-449b-b19e-6bffffe609c2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7eb0a399-ff1e-48ae-b138-9f67a50812ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eb0a399-ff1e-48ae-b138-9f67a50812ed
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7eb0a399-ff1e-48ae-b138-9f67a50812ed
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
correlation: qa-32ee45c7-6345-4dde-85b2-78b644e08981

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32ee45c7-6345-4dde-85b2-78b644e08981
Content-Type: application/json

--- request body ---
{"handle":"qa-083b8581bac7","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-32ee45c7-6345-4dde-85b2-78b644e08981
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-32ee45c7-6345-4dde-85b2-78b644e08981"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8b9da64-03ce-4423-b7af-b577126a4523

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8b9da64-03ce-4423-b7af-b577126a4523
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8b9da64-03ce-4423-b7af-b577126a4523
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
correlation: qa-6a8fcd4a-c1e0-4a1d-81f4-c9e261ed4d05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a8fcd4a-c1e0-4a1d-81f4-c9e261ed4d05
Content-Type: application/json

--- request body ---
{"handle":"qa-db929264a89c","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a8fcd4a-c1e0-4a1d-81f4-c9e261ed4d05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a8fcd4a-c1e0-4a1d-81f4-c9e261ed4d05"}
```
