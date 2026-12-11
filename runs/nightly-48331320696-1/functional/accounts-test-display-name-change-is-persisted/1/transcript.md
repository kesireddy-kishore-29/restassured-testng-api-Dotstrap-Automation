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
| 1 | `POST /v1/accounts` | 201 | 391 | `qa-0a165ed1-62ef-4411-bb9a-1c0443dcf6f9` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-919ff11c-3418-4626-98f3-7d2309faf114` |
| 3 | `PATCH /v1/accounts/me` | 200 | 31 | `qa-f74dec19-f5be-41a3-b78c-3832d767623e` |
| 4 | `GET /v1/accounts/me` | 200 | 21 | `qa-5479693d-bde0-4523-a76f-35840fb0d27a` |
| 5 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-15ae533d-d5cb-4e95-b8b1-621a866c83d6` |
| 6 | `POST /v1/auth/token` | 401 | 21 | `qa-7c8cc461-a05c-4c96-af87-d4ab464a3c44` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0a165ed1-62ef-4411-bb9a-1c0443dcf6f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a165ed1-62ef-4411-bb9a-1c0443dcf6f9
Content-Type: application/json

--- request body ---
{"handle":"qa-bb423bd8e5a1","displayName":"QA bb423bd8e5a1","password":"****","region":"eu"}

--- response: 201 in 391 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a165ed1-62ef-4411-bb9a-1c0443dcf6f9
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
Location: /v1/accounts/qa-bb423bd8e5a1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7af11bb1-35ef-4725-b7f3-e3f5e3407c0f","handle":"qa-bb423bd8e5a1","displayName":"QA bb423bd8e5a1","region":"eu","role":"user","createdAt":"2026-12-09T15:03:23.527787621Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-919ff11c-3418-4626-98f3-7d2309faf114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-919ff11c-3418-4626-98f3-7d2309faf114
Content-Type: application/json

--- request body ---
{"handle":"qa-bb423bd8e5a1","password":"****"}

--- response: 200 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-919ff11c-3418-4626-98f3-7d2309faf114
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7af11bb1-35ef-4725-b7f3-e3f5e3407c0f"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-f74dec19-f5be-41a3-b78c-3832d767623e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f74dec19-f5be-41a3-b78c-3832d767623e
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f74dec19-f5be-41a3-b78c-3832d767623e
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

{"id":"acc_7af11bb1-35ef-4725-b7f3-e3f5e3407c0f","handle":"qa-bb423bd8e5a1","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-09T15:03:23.527787621Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-5479693d-bde0-4523-a76f-35840fb0d27a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5479693d-bde0-4523-a76f-35840fb0d27a
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5479693d-bde0-4523-a76f-35840fb0d27a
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

{"id":"acc_7af11bb1-35ef-4725-b7f3-e3f5e3407c0f","handle":"qa-bb423bd8e5a1","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-09T15:03:23.527787621Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-15ae533d-d5cb-4e95-b8b1-621a866c83d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15ae533d-d5cb-4e95-b8b1-621a866c83d6
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-15ae533d-d5cb-4e95-b8b1-621a866c83d6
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
correlation: qa-7c8cc461-a05c-4c96-af87-d4ab464a3c44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c8cc461-a05c-4c96-af87-d4ab464a3c44
Content-Type: application/json

--- request body ---
{"handle":"qa-bb423bd8e5a1","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c8cc461-a05c-4c96-af87-d4ab464a3c44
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c8cc461-a05c-4c96-af87-d4ab464a3c44"}
```
