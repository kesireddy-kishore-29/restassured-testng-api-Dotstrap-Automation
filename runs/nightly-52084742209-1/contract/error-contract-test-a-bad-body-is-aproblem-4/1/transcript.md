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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-816e274d-097e-40a9-b1e2-1401b594e224` |
| 2 | `POST /v1/accounts` | 201 | 9 | `qa-3b678fdf-c8b8-4d1b-90d3-fc74d08344ed` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-7f469b38-079d-42d1-8e62-8b14e5061faf` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-4a1de18b-1e2f-450d-b6b3-5395086e8c12` |
| 5 | `POST /v1/accounts` | 415 | 23 | `qa-84916ebf-fcb4-448b-a4f2-594c8a7b1991` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-9ac34dd0-2e3c-41ec-b714-01d36fdda07c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-4dde6574-5024-4e1a-bd07-fe360b293975` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-a246c0e9-84f3-406d-8664-e1547b32b1b0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-54785d48-8670-47d0-aa65-0d6776db624d` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-c828169f-af90-47b0-ac46-723ef6b323fd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-816e274d-097e-40a9-b1e2-1401b594e224

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-816e274d-097e-40a9-b1e2-1401b594e224
Content-Type: application/json

--- request body ---
{"handle":"qa-4601f4cfcfb3","displayName":"QA 4601f4cfcfb3","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-816e274d-097e-40a9-b1e2-1401b594e224
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 9
Location: /v1/accounts/qa-4601f4cfcfb3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_456f54b4-2988-431a-ad91-3d7ec36f3bf5","handle":"qa-4601f4cfcfb3","displayName":"QA 4601f4cfcfb3","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.476283309Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3b678fdf-c8b8-4d1b-90d3-fc74d08344ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b678fdf-c8b8-4d1b-90d3-fc74d08344ed
Content-Type: application/json

--- request body ---
{"handle":"qa-4be72e175487","displayName":"QA 4be72e175487","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b678fdf-c8b8-4d1b-90d3-fc74d08344ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 9
Location: /v1/accounts/qa-4be72e175487
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2acbcac-77d7-4bdf-b346-20aa8db39f95","handle":"qa-4be72e175487","displayName":"QA 4be72e175487","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.492121170Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7f469b38-079d-42d1-8e62-8b14e5061faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f469b38-079d-42d1-8e62-8b14e5061faf
Content-Type: application/json

--- request body ---
{"handle":"qa-4601f4cfcfb3","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f469b38-079d-42d1-8e62-8b14e5061faf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_456f54b4-2988-431a-ad91-3d7ec36f3bf5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4a1de18b-1e2f-450d-b6b3-5395086e8c12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a1de18b-1e2f-450d-b6b3-5395086e8c12
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4be72e175487","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a1de18b-1e2f-450d-b6b3-5395086e8c12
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
Location: /v1/conversations/cnv_30d41171-3220-46a0-bf88-b465be4e184f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_30d41171-3220-46a0-bf88-b465be4e184f","subject":"Error contract","status":"open","region":"eu","participants":["qa-4601f4cfcfb3","qa-4be72e175487"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.535734025Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-84916ebf-fcb4-448b-a4f2-594c8a7b1991

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84916ebf-fcb4-448b-a4f2-594c8a7b1991
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84916ebf-fcb4-448b-a4f2-594c8a7b1991
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 9
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-84916ebf-fcb4-448b-a4f2-594c8a7b1991"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9ac34dd0-2e3c-41ec-b714-01d36fdda07c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ac34dd0-2e3c-41ec-b714-01d36fdda07c
Content-Type: application/json

--- request body ---
{"handle":"qa-4be72e175487","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ac34dd0-2e3c-41ec-b714-01d36fdda07c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2acbcac-77d7-4bdf-b346-20aa8db39f95"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4dde6574-5024-4e1a-bd07-fe360b293975

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dde6574-5024-4e1a-bd07-fe360b293975
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4dde6574-5024-4e1a-bd07-fe360b293975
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
correlation: qa-a246c0e9-84f3-406d-8664-e1547b32b1b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a246c0e9-84f3-406d-8664-e1547b32b1b0
Content-Type: application/json

--- request body ---
{"handle":"qa-4be72e175487","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a246c0e9-84f3-406d-8664-e1547b32b1b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a246c0e9-84f3-406d-8664-e1547b32b1b0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-54785d48-8670-47d0-aa65-0d6776db624d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54785d48-8670-47d0-aa65-0d6776db624d
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-54785d48-8670-47d0-aa65-0d6776db624d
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
correlation: qa-c828169f-af90-47b0-ac46-723ef6b323fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c828169f-af90-47b0-ac46-723ef6b323fd
Content-Type: application/json

--- request body ---
{"handle":"qa-4601f4cfcfb3","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c828169f-af90-47b0-ac46-723ef6b323fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c828169f-af90-47b0-ac46-723ef6b323fd"}
```
