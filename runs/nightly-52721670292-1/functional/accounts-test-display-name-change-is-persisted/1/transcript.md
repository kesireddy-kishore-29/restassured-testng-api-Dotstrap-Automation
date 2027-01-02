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
| 1 | `POST /v1/accounts` | 201 | 336 | `qa-5168eb4b-0f68-435c-aed2-12295fc84023` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-d1f19b0e-61d0-474d-80e0-91ac5132ba34` |
| 3 | `PATCH /v1/accounts/me` | 200 | 42 | `qa-54d96c27-0e93-4dd0-a4f8-8054f7a98b7a` |
| 4 | `GET /v1/accounts/me` | 200 | 15 | `qa-3d1f9c17-a421-4b54-b383-3c4139cf481f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-909e46e5-71e0-4450-8cd4-8cd449f40635` |
| 6 | `POST /v1/auth/token` | 401 | 20 | `qa-b9c285d8-2e42-43c5-8878-150b5e3af0b7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5168eb4b-0f68-435c-aed2-12295fc84023

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5168eb4b-0f68-435c-aed2-12295fc84023
Content-Type: application/json

--- request body ---
{"handle":"qa-5e676ffd710f","displayName":"QA 5e676ffd710f","password":"****","region":"eu"}

--- response: 201 in 336 ms ---
Date: Wed, 30 Dec 2026 09:31:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5168eb4b-0f68-435c-aed2-12295fc84023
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
Location: /v1/accounts/qa-5e676ffd710f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0372b20f-407e-4dce-b8c6-871cb1b40a29","handle":"qa-5e676ffd710f","displayName":"QA 5e676ffd710f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:13.856064793Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d1f19b0e-61d0-474d-80e0-91ac5132ba34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1f19b0e-61d0-474d-80e0-91ac5132ba34
Content-Type: application/json

--- request body ---
{"handle":"qa-5e676ffd710f","password":"****"}

--- response: 200 in 49 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1f19b0e-61d0-474d-80e0-91ac5132ba34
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0372b20f-407e-4dce-b8c6-871cb1b40a29"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-54d96c27-0e93-4dd0-a4f8-8054f7a98b7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54d96c27-0e93-4dd0-a4f8-8054f7a98b7a
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-54d96c27-0e93-4dd0-a4f8-8054f7a98b7a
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

{"id":"acc_0372b20f-407e-4dce-b8c6-871cb1b40a29","handle":"qa-5e676ffd710f","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-30T09:31:13.856064793Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-3d1f9c17-a421-4b54-b383-3c4139cf481f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d1f9c17-a421-4b54-b383-3c4139cf481f
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d1f9c17-a421-4b54-b383-3c4139cf481f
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

{"id":"acc_0372b20f-407e-4dce-b8c6-871cb1b40a29","handle":"qa-5e676ffd710f","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-30T09:31:13.856064793Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-909e46e5-71e0-4450-8cd4-8cd449f40635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-909e46e5-71e0-4450-8cd4-8cd449f40635
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-909e46e5-71e0-4450-8cd4-8cd449f40635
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
correlation: qa-b9c285d8-2e42-43c5-8878-150b5e3af0b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9c285d8-2e42-43c5-8878-150b5e3af0b7
Content-Type: application/json

--- request body ---
{"handle":"qa-5e676ffd710f","password":"****"}

--- response: 401 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b9c285d8-2e42-43c5-8878-150b5e3af0b7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b9c285d8-2e42-43c5-8878-150b5e3af0b7"}
```
