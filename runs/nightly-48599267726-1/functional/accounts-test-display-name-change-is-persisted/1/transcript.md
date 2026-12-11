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
| 1 | `POST /v1/accounts` | 201 | 325 | `qa-72886fbc-946d-4aa8-b13f-d6f2665d67a2` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-8fb5cebc-aee1-425f-aa11-cac22885f058` |
| 3 | `PATCH /v1/accounts/me` | 200 | 27 | `qa-3c382bc7-fb39-48bc-b2e1-f8d24fe110c9` |
| 4 | `GET /v1/accounts/me` | 200 | 6 | `qa-b498391b-fdc3-4de9-9ca5-faeac6e1e543` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-94baae08-b0f3-4c8d-ba7f-612a170b510a` |
| 6 | `POST /v1/auth/token` | 401 | 30 | `qa-2e19d13f-aba0-446a-aa28-a5ccfaf37210` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-72886fbc-946d-4aa8-b13f-d6f2665d67a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72886fbc-946d-4aa8-b13f-d6f2665d67a2
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc23cd585aa","displayName":"QA 3dc23cd585aa","password":"****","region":"eu"}

--- response: 201 in 325 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-72886fbc-946d-4aa8-b13f-d6f2665d67a2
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
Location: /v1/accounts/qa-3dc23cd585aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_80f7831b-17a4-4f87-8174-71b6b9fc3352","handle":"qa-3dc23cd585aa","displayName":"QA 3dc23cd585aa","region":"eu","role":"user","createdAt":"2026-12-10T16:58:15.393038541Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8fb5cebc-aee1-425f-aa11-cac22885f058

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fb5cebc-aee1-425f-aa11-cac22885f058
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc23cd585aa","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fb5cebc-aee1-425f-aa11-cac22885f058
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_80f7831b-17a4-4f87-8174-71b6b9fc3352"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3c382bc7-fb39-48bc-b2e1-f8d24fe110c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c382bc7-fb39-48bc-b2e1-f8d24fe110c9
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c382bc7-fb39-48bc-b2e1-f8d24fe110c9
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

{"id":"acc_80f7831b-17a4-4f87-8174-71b6b9fc3352","handle":"qa-3dc23cd585aa","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-10T16:58:15.393038541Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-b498391b-fdc3-4de9-9ca5-faeac6e1e543

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b498391b-fdc3-4de9-9ca5-faeac6e1e543
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b498391b-fdc3-4de9-9ca5-faeac6e1e543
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

{"id":"acc_80f7831b-17a4-4f87-8174-71b6b9fc3352","handle":"qa-3dc23cd585aa","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-10T16:58:15.393038541Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-94baae08-b0f3-4c8d-ba7f-612a170b510a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94baae08-b0f3-4c8d-ba7f-612a170b510a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-94baae08-b0f3-4c8d-ba7f-612a170b510a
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
correlation: qa-2e19d13f-aba0-446a-aa28-a5ccfaf37210

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e19d13f-aba0-446a-aa28-a5ccfaf37210
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc23cd585aa","password":"****"}

--- response: 401 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e19d13f-aba0-446a-aa28-a5ccfaf37210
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2e19d13f-aba0-446a-aa28-a5ccfaf37210"}
```
