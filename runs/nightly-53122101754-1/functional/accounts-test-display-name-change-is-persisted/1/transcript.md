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
| 1 | `POST /v1/accounts` | 201 | 369 | `qa-3286a92d-b1c4-46ee-b2c0-cbf182cd628d` |
| 2 | `POST /v1/auth/token` | 200 | 37 | `qa-54f126a0-caa4-436b-8159-e64242ab30ad` |
| 3 | `PATCH /v1/accounts/me` | 200 | 51 | `qa-11046795-0b7f-4d4f-ae2d-c49946582b20` |
| 4 | `GET /v1/accounts/me` | 200 | 15 | `qa-c0478e5c-7c8f-49cc-95b9-f62656257e19` |
| 5 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-793bec87-cd6a-4046-be07-81e0256ef73d` |
| 6 | `POST /v1/auth/token` | 401 | 26 | `qa-b6f81ac7-9a2d-41c3-a8d7-dec8db158804` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3286a92d-b1c4-46ee-b2c0-cbf182cd628d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3286a92d-b1c4-46ee-b2c0-cbf182cd628d
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f8ce084d39","displayName":"QA e7f8ce084d39","password":"****","region":"eu"}

--- response: 201 in 369 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3286a92d-b1c4-46ee-b2c0-cbf182cd628d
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
Location: /v1/accounts/qa-e7f8ce084d39
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98d6778f-79a4-4d88-b4c6-0ef89b8108d2","handle":"qa-e7f8ce084d39","displayName":"QA e7f8ce084d39","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.099220219Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-54f126a0-caa4-436b-8159-e64242ab30ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54f126a0-caa4-436b-8159-e64242ab30ad
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f8ce084d39","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-54f126a0-caa4-436b-8159-e64242ab30ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98d6778f-79a4-4d88-b4c6-0ef89b8108d2"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-11046795-0b7f-4d4f-ae2d-c49946582b20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11046795-0b7f-4d4f-ae2d-c49946582b20
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 51 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-11046795-0b7f-4d4f-ae2d-c49946582b20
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

{"id":"acc_98d6778f-79a4-4d88-b4c6-0ef89b8108d2","handle":"qa-e7f8ce084d39","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.099220219Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-c0478e5c-7c8f-49cc-95b9-f62656257e19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0478e5c-7c8f-49cc-95b9-f62656257e19
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0478e5c-7c8f-49cc-95b9-f62656257e19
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

{"id":"acc_98d6778f-79a4-4d88-b4c6-0ef89b8108d2","handle":"qa-e7f8ce084d39","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.099220219Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-793bec87-cd6a-4046-be07-81e0256ef73d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-793bec87-cd6a-4046-be07-81e0256ef73d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-793bec87-cd6a-4046-be07-81e0256ef73d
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
correlation: qa-b6f81ac7-9a2d-41c3-a8d7-dec8db158804

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6f81ac7-9a2d-41c3-a8d7-dec8db158804
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f8ce084d39","password":"****"}

--- response: 401 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6f81ac7-9a2d-41c3-a8d7-dec8db158804
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b6f81ac7-9a2d-41c3-a8d7-dec8db158804"}
```
