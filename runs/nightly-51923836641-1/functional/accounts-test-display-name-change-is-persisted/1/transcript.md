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
| 1 | `POST /v1/accounts` | 201 | 386 | `qa-e816ceab-54f0-45ac-a839-c6efbe44e9c6` |
| 2 | `POST /v1/auth/token` | 200 | 58 | `qa-52241222-9ea6-4687-950d-0b4ca5664c7e` |
| 3 | `PATCH /v1/accounts/me` | 200 | 52 | `qa-cb397bb5-a6f7-4e3c-8420-9d00774ef7e2` |
| 4 | `GET /v1/accounts/me` | 200 | 11 | `qa-75076323-9a31-42e6-8b71-63436879cce6` |
| 5 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-f1e83cf5-4428-4dc2-87ad-da0d314a0000` |
| 6 | `POST /v1/auth/token` | 401 | 30 | `qa-48844b7a-45c5-4bc7-8477-e7cab7293f8f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e816ceab-54f0-45ac-a839-c6efbe44e9c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e816ceab-54f0-45ac-a839-c6efbe44e9c6
Content-Type: application/json

--- request body ---
{"handle":"qa-845e3c7dcdf8","displayName":"QA 845e3c7dcdf8","password":"****","region":"eu"}

--- response: 201 in 386 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e816ceab-54f0-45ac-a839-c6efbe44e9c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-845e3c7dcdf8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c5533636-0cf9-421b-a520-10581bf0aaea","handle":"qa-845e3c7dcdf8","displayName":"QA 845e3c7dcdf8","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.357761140Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-52241222-9ea6-4687-950d-0b4ca5664c7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52241222-9ea6-4687-950d-0b4ca5664c7e
Content-Type: application/json

--- request body ---
{"handle":"qa-845e3c7dcdf8","password":"****"}

--- response: 200 in 58 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-52241222-9ea6-4687-950d-0b4ca5664c7e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c5533636-0cf9-421b-a520-10581bf0aaea"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-cb397bb5-a6f7-4e3c-8420-9d00774ef7e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb397bb5-a6f7-4e3c-8420-9d00774ef7e2
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 52 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb397bb5-a6f7-4e3c-8420-9d00774ef7e2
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

{"id":"acc_c5533636-0cf9-421b-a520-10581bf0aaea","handle":"qa-845e3c7dcdf8","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.357761140Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-75076323-9a31-42e6-8b71-63436879cce6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75076323-9a31-42e6-8b71-63436879cce6
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-75076323-9a31-42e6-8b71-63436879cce6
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

{"id":"acc_c5533636-0cf9-421b-a520-10581bf0aaea","handle":"qa-845e3c7dcdf8","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.357761140Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f1e83cf5-4428-4dc2-87ad-da0d314a0000

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1e83cf5-4428-4dc2-87ad-da0d314a0000
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f1e83cf5-4428-4dc2-87ad-da0d314a0000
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
correlation: qa-48844b7a-45c5-4bc7-8477-e7cab7293f8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48844b7a-45c5-4bc7-8477-e7cab7293f8f
Content-Type: application/json

--- request body ---
{"handle":"qa-845e3c7dcdf8","password":"****"}

--- response: 401 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48844b7a-45c5-4bc7-8477-e7cab7293f8f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-48844b7a-45c5-4bc7-8477-e7cab7293f8f"}
```
