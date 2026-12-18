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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-47fad467-a2cb-40aa-bdb2-4d77b8981151` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-7ec5171c-130b-4b9f-9b76-19632aeb7f6b` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-0bba4775-c42d-475a-9da5-65c39ff2c286` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-26ac92f3-0f21-40e0-b804-cc10643fd05f` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 28 | `qa-16b05603-7c10-4ed5-83b6-9033c641b5b4` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-c354d31a-62ca-48bd-8a76-0efa602125e9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-a7a4bd10-9a32-49db-b1d6-8114301792f6` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-38abbcb5-379d-4759-9903-a2681ed084c4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-b4b599ef-3a1d-4530-a553-76b27228e1d2` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-ecbbeb02-2134-41af-83e3-60296e618b6e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-47fad467-a2cb-40aa-bdb2-4d77b8981151

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47fad467-a2cb-40aa-bdb2-4d77b8981151
Content-Type: application/json

--- request body ---
{"handle":"qa-efd45874e75f","displayName":"QA efd45874e75f","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-47fad467-a2cb-40aa-bdb2-4d77b8981151
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Location: /v1/accounts/qa-efd45874e75f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_269d8183-87a9-45ac-8016-0b6737810f4c","handle":"qa-efd45874e75f","displayName":"QA efd45874e75f","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.439195229Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7ec5171c-130b-4b9f-9b76-19632aeb7f6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ec5171c-130b-4b9f-9b76-19632aeb7f6b
Content-Type: application/json

--- request body ---
{"handle":"qa-215c61e8ec3d","displayName":"QA 215c61e8ec3d","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ec5171c-130b-4b9f-9b76-19632aeb7f6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Location: /v1/accounts/qa-215c61e8ec3d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b288f708-7906-4d82-b4d9-30f3aebea7d2","handle":"qa-215c61e8ec3d","displayName":"QA 215c61e8ec3d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.488831675Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0bba4775-c42d-475a-9da5-65c39ff2c286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bba4775-c42d-475a-9da5-65c39ff2c286
Content-Type: application/json

--- request body ---
{"handle":"qa-efd45874e75f","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bba4775-c42d-475a-9da5-65c39ff2c286
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_269d8183-87a9-45ac-8016-0b6737810f4c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-26ac92f3-0f21-40e0-b804-cc10643fd05f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26ac92f3-0f21-40e0-b804-cc10643fd05f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-215c61e8ec3d","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-26ac92f3-0f21-40e0-b804-cc10643fd05f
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
Location: /v1/conversations/cnv_162c395b-78c0-41f7-b5db-7ddf27ed2686
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_162c395b-78c0-41f7-b5db-7ddf27ed2686","subject":"Error contract","status":"open","region":"eu","participants":["qa-efd45874e75f","qa-215c61e8ec3d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.577967109Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_162c395b-78c0-41f7-b5db-7ddf27ed2686/read
correlation: qa-16b05603-7c10-4ed5-83b6-9033c641b5b4

--- request headers ---
Accept: application/json
X-Fault-Key: 5b6ddf38-d253-4db8-b16c-2feb78704ec5
X-Fault: unavailable-once
X-Correlation-Id: qa-16b05603-7c10-4ed5-83b6-9033c641b5b4
Content-Type: application/json

--- response: 503 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16b05603-7c10-4ed5-83b6-9033c641b5b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_162c395b-78c0-41f7-b5db-7ddf27ed2686/read","correlationId":"qa-16b05603-7c10-4ed5-83b6-9033c641b5b4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c354d31a-62ca-48bd-8a76-0efa602125e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c354d31a-62ca-48bd-8a76-0efa602125e9
Content-Type: application/json

--- request body ---
{"handle":"qa-215c61e8ec3d","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-c354d31a-62ca-48bd-8a76-0efa602125e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b288f708-7906-4d82-b4d9-30f3aebea7d2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a7a4bd10-9a32-49db-b1d6-8114301792f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7a4bd10-9a32-49db-b1d6-8114301792f6
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a7a4bd10-9a32-49db-b1d6-8114301792f6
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
correlation: qa-38abbcb5-379d-4759-9903-a2681ed084c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38abbcb5-379d-4759-9903-a2681ed084c4
Content-Type: application/json

--- request body ---
{"handle":"qa-215c61e8ec3d","password":"****"}

--- response: 401 in 33 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38abbcb5-379d-4759-9903-a2681ed084c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-38abbcb5-379d-4759-9903-a2681ed084c4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4b599ef-3a1d-4530-a553-76b27228e1d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4b599ef-3a1d-4530-a553-76b27228e1d2
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4b599ef-3a1d-4530-a553-76b27228e1d2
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
correlation: qa-ecbbeb02-2134-41af-83e3-60296e618b6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecbbeb02-2134-41af-83e3-60296e618b6e
Content-Type: application/json

--- request body ---
{"handle":"qa-efd45874e75f","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ecbbeb02-2134-41af-83e3-60296e618b6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ecbbeb02-2134-41af-83e3-60296e618b6e"}
```
