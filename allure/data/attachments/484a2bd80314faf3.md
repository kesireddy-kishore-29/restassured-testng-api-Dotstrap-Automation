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
| 1 | `POST /v1/accounts` | 201 | 463 | `qa-0d64eea2-044f-43b8-80cb-145539a41b9e` |
| 2 | `POST /v1/auth/token` | 200 | 58 | `qa-2b75e6d1-ec71-46b6-bf5d-f4a182d35064` |
| 3 | `PATCH /v1/accounts/me` | 200 | 69 | `qa-aa8ebd6d-c0c4-4c54-9d57-5d73a4846aea` |
| 4 | `GET /v1/accounts/me` | 200 | 29 | `qa-931ec7c1-d2cc-490a-b2b0-3c6a5540bb3d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-68e08d73-abde-4442-b91e-1fc8e3aa0902` |
| 6 | `POST /v1/auth/token` | 401 | 59 | `qa-6c0ccf43-dfa4-4896-a604-08e6d4c342ab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0d64eea2-044f-43b8-80cb-145539a41b9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d64eea2-044f-43b8-80cb-145539a41b9e
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2c564410e0","displayName":"QA 9e2c564410e0","password":"****","region":"eu"}

--- response: 201 in 463 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d64eea2-044f-43b8-80cb-145539a41b9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-9e2c564410e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_89bb299f-c40e-4c92-8000-fc0f84dd30f9","handle":"qa-9e2c564410e0","displayName":"QA 9e2c564410e0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.451800909Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2b75e6d1-ec71-46b6-bf5d-f4a182d35064

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b75e6d1-ec71-46b6-bf5d-f4a182d35064
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2c564410e0","password":"****"}

--- response: 200 in 58 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b75e6d1-ec71-46b6-bf5d-f4a182d35064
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_89bb299f-c40e-4c92-8000-fc0f84dd30f9"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-aa8ebd6d-c0c4-4c54-9d57-5d73a4846aea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa8ebd6d-c0c4-4c54-9d57-5d73a4846aea
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 69 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa8ebd6d-c0c4-4c54-9d57-5d73a4846aea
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

{"id":"acc_89bb299f-c40e-4c92-8000-fc0f84dd30f9","handle":"qa-9e2c564410e0","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.451800909Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-931ec7c1-d2cc-490a-b2b0-3c6a5540bb3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-931ec7c1-d2cc-490a-b2b0-3c6a5540bb3d
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-931ec7c1-d2cc-490a-b2b0-3c6a5540bb3d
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

{"id":"acc_89bb299f-c40e-4c92-8000-fc0f84dd30f9","handle":"qa-9e2c564410e0","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.451800909Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-68e08d73-abde-4442-b91e-1fc8e3aa0902

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68e08d73-abde-4442-b91e-1fc8e3aa0902
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-68e08d73-abde-4442-b91e-1fc8e3aa0902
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
correlation: qa-6c0ccf43-dfa4-4896-a604-08e6d4c342ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c0ccf43-dfa4-4896-a604-08e6d4c342ab
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2c564410e0","password":"****"}

--- response: 401 in 59 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c0ccf43-dfa4-4896-a604-08e6d4c342ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c0ccf43-dfa4-4896-a604-08e6d4c342ab"}
```
