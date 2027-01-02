# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 302 | `qa-44aa61d7-f864-4ece-af96-005c70944ed0` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-417729b8-d117-40ab-97b8-84637fabcf6f` |
| 3 | `PATCH /v1/accounts/me` | 200 | 31 | `qa-d97b5058-d39e-459c-aa9e-4182c417f711` |
| 4 | `GET /v1/accounts/me` | 200 | 15 | `qa-895da074-3e29-461e-9f52-161e76aee3b7` |
| 5 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-5851305d-5297-4e0e-8bab-15c7dce3c276` |
| 6 | `POST /v1/auth/token` | 401 | 35 | `qa-1f438539-6db9-4a4e-b294-9fe5d30457f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-44aa61d7-f864-4ece-af96-005c70944ed0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44aa61d7-f864-4ece-af96-005c70944ed0
Content-Type: application/json

--- request body ---
{"handle":"qa-1720991846ff","displayName":"QA 1720991846ff","password":"****","region":"eu"}

--- response: 201 in 302 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-44aa61d7-f864-4ece-af96-005c70944ed0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-1720991846ff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_20858429-4e0c-4a57-b407-d9d4881e943c","handle":"qa-1720991846ff","displayName":"QA 1720991846ff","region":"eu","role":"user","createdAt":"2026-12-28T09:57:16.141603187Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-417729b8-d117-40ab-97b8-84637fabcf6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-417729b8-d117-40ab-97b8-84637fabcf6f
Content-Type: application/json

--- request body ---
{"handle":"qa-1720991846ff","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-417729b8-d117-40ab-97b8-84637fabcf6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_20858429-4e0c-4a57-b407-d9d4881e943c"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-d97b5058-d39e-459c-aa9e-4182c417f711

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d97b5058-d39e-459c-aa9e-4182c417f711
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-d97b5058-d39e-459c-aa9e-4182c417f711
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
Content-Length: 179

{"id":"acc_20858429-4e0c-4a57-b407-d9d4881e943c","handle":"qa-1720991846ff","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-28T09:57:16.141603187Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-895da074-3e29-461e-9f52-161e76aee3b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-895da074-3e29-461e-9f52-161e76aee3b7
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-895da074-3e29-461e-9f52-161e76aee3b7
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
Content-Length: 179

{"id":"acc_20858429-4e0c-4a57-b407-d9d4881e943c","handle":"qa-1720991846ff","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-28T09:57:16.141603187Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5851305d-5297-4e0e-8bab-15c7dce3c276

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5851305d-5297-4e0e-8bab-15c7dce3c276
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5851305d-5297-4e0e-8bab-15c7dce3c276
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1f438539-6db9-4a4e-b294-9fe5d30457f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f438539-6db9-4a4e-b294-9fe5d30457f9
Content-Type: application/json

--- request body ---
{"handle":"qa-1720991846ff","password":"****"}

--- response: 401 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f438539-6db9-4a4e-b294-9fe5d30457f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f438539-6db9-4a4e-b294-9fe5d30457f9"}
```
